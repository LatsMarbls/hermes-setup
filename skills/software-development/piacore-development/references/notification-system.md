# Notification System Architecture

Route-based notification system using `config/notifications.php` for channel/chunk/stub definitions.

## Notifier API

```php
$notifier = new Notifier;
$notifier->to($admin)
    ->route('import_completed')
    ->smartTags([
        'subject' => 'Import Success!',
        'body' => 'Successfully imported 50 record(s).',
        'first_name' => $admin->first_name,
        'last_name' => $admin->last_name,
        'import_count' => 50,
        'received_at' => now()->format('F j, Y'),
        'url' => url('/import-export'),
    ])
    ->send();
```

## Channels

- `DatabaseChannel` — stores to `notifications` table. Pass data as RAW ARRAY to `$record['data']` (NOT `json_encode`). The Notification model's `$casts = ['data' => 'array']` handles encoding.
- `MailChannel` — sends via `Mail::send()` (HTML) / `Mail::raw()` (fallback). Logs to `storage/logs/email/{date}.log` when mail fails.
- `SmsChannel` — logs fallback.

## Stub Resolution

Stubs are resolved by `BaseNotification::getStub()`:
1. Project published: `resources/views/vendor/piacore/notifications/{channel}/{route_key}.stub`
2. Package default: `stubs/notifications/{channel}/{route_key}.stub`

## Stub Ownership (Package vs App Level)

The package owns **only** the notification routes it directly triggers:
- `import_completed` / `import_failed` — triggered by `ImportJob`
- `admin_reset_password` — triggered by password reset

Project-specific notification stubs live at the **app level**, NOT in the package:
- `resources/views/vendor/piacore/notifications/database/{route_key}.stub`
- `resources/views/vendor/piacore/notifications/mail/{route_key}.stub`

This includes: `new_request_submitted`, `payroll_generated`, `payroll_failed`.
Move them out of the package's `stubs/` directory into the project's published path.

## Stub Format

Database stubs — `{{subject}}\n\n{{body}}` (plain text, two lines). The `toDatabase()` data is the source of truth for structured fields. No JSON in stubs anymore.

Mail stubs — HTML content rendered inside `layout.blade.php`. Use `{{url}}` for button links. Use `{{first_name}} {{last_name}}` for personalization. The `layout.blade.php` lives in the package at `stubs/notifications/mail/layout.blade.php` and must use proper Blade syntax: `{{ $tags['subject'] ?? 'Notification' }}` (with `$` prefix, not `{{tags.subject}}`).

## Notification Data Structure

```json
{
    "subject": "Import Success!",
    "body": "Successfully imported 50 record(s).",
    "first_name": "Admin",
    "last_name": "User",
    "import_count": 50,
    "received_at": "May 23, 2026",
    "url": "/import-export"
}
```

## Frontend (NotificationBell.vue)

- Fetches unread notifications via `/notifications` (JSON)
- Shows subject (semibold, line-clamp-1) + body (line-clamp-2 truncated)
- "View all notifications" link → `/notifications/all` (Inertia page, paginated)
- Polls every 30 seconds
- **Click = navigate to `/notifications/all/{id}`** (detail view, not JSON endpoint)

### ❌ WRONG: Don't use `router.post()` for marking as read

The `read()` and `readAll()` endpoints return `JsonResponse`. Using `router.post()` from Inertia will try to render that JSON as a page:

```typescript
// ❌ BROKEN: Inertia renders the JSON response as a page
function handleNotificationClick(n: NotificationItem) {
    if (n.action_url) {
        router.visit(n.action_url);
    }
    markAsRead(n.id);  // router.post() → JSON response → white box
}
```

### ✅ CORRECT: Navigate to the detail view, backend marks as read

```typescript
// ✅ Navigate to the detail page — backend controller marks it as read
function handleNotificationClick(n: NotificationItem) {
    router.visit(`/notifications/all/${n.id}`, {
        preserveState: false,
    });
}
```

The `NotificationController@all()` method accepts an optional `{notification?}` route parameter. When provided:
- Fetches that specific notification
- Marks it as read (`$n->update(['read_at' => now()])`)
- Returns `selected_notification` prop to the Inertia page

### Route definition

```php
Route::get('/all/{notification?}', 'all')->name('all');
```

The `?` makes the parameter optional — visiting `/notifications/all` shows only the list, `/notifications/all/{id}` shows the list + detail.

## 3-Panel Notification Layout

The notifications page uses a 3-column layout:

```
[AppSidebar] [Notification List] [Notification View]
```

### Layout structure (Admin/Notifications/Index.vue)

```html
<div class="flex h-full flex-1 flex-col md:flex-row">
  <!-- Left panel: notification list (scrollable, 80/96 width on desktop) -->
  <div class="w-full md:w-80 md:border-r">
    <!-- Header with count + "Mark all read" -->
    <!-- Scrollable list items with type icons (CheckCircle/XCircle/Bell) -->
    <!-- Badges for error/success status -->
    <!-- Pagination at bottom -->
  </div>

  <!-- Right panel: notification detail (appears on click) -->
  <div class="flex-1 overflow-y-auto">
    <!-- Empty state when no selection: "Select a notification" -->
    <!-- Detail: type badge, subject, full body with <br> for newlines -->
    <!-- Action link ("Go to related page") -->
    <!-- Meta card: type, received date, read status -->
  </div>
</div>
```

- Mobile responsive: list hidden when viewing a detail, back button shown
- Uses `Badge` component for error (destructive) / success (secondary) status
- Uses `Separator` between list items
- Pagination at bottom of list panel (compact: prev/next buttons with page count)
- `v-html` for body display (converts `\n` to `<br>`)

### Controller data flow

```php
public function all(Request $request): Response
{
    $notifications = $admin->notifications()->latest()->paginate(20)
        ->through(fn ($n) => $this->formatNotification($n));

    $selectedNotification = null;
    $selectedId = $request->route('notification');

    if ($selectedId) {
        $n = $admin->notifications()->where('id', $selectedId)->first();
        if ($n) {
            $selectedNotification = $this->formatNotification($n);
            if ($selectedNotification['read_at'] === null) {
                $n->update(['read_at' => now()]);
            }
        }
    }

    return Inertia::render('Admin/Notifications/Index', [
        'notifications' => $notifications,
        'selected_notification' => $selectedNotification,
        'unread_count' => $admin->unreadNotifications()->count(),
    ]);
}
```

## Key Rules

- Route-based notifications: `type` column = route key (e.g. `import_completed`), NOT class name
- `Notifier::notify()` is deprecated for route-based usage — use `(new Notifier)->to()->route()->smartTags()->send()` instead
- Dedicated notification classes (ImportCompleted, ImportFailed) still work for custom toMail()/toDatabase() logic
- `type()` method on anonymous classes in `buildFromRoute()` returns the route key
