# Notification Bell Integration

Pattern for adding a notification bell to the admin header with live polling, unread badge, and dropdown list. Works with PiaCore's DatabaseChannel which stores notifications in the `notifications` table via Laravel's `Notifiable` trait.

## Architecture

```
NotificationController (JSON API)
    ├─ GET  /notifications          → fetch latest 10 unread + count
    ├─ POST /notifications/{id}/read → mark one as read
    └─ POST /notifications/read-all  → mark all as read
           │
           ▼
NotificationBell.vue (Vue component)
    ├─ Bell / BellRing icon (lucide-vue-next)
    ├─ Red badge with unread count
    ├─ Dropdown with notification list
    ├─ Polls every 30 seconds
    └─ "Mark all as read" button
           │
           ▼
Placed in AppSidebarHeader.vue (admin layout) or AppHeader.vue (top-bar layout)
```

## Backend Setup

### 1. Controller

```php
// app/Http/Controllers/Admin/NotificationController.php
class NotificationController extends Controller
{
    public function index(Request $request): JsonResponse
    {
        $admin = $request->user('admin');
        $notifications = $admin->notifications()
            ->whereNull('read_at')
            ->latest()
            ->take(10)
            ->get()
            ->map(fn ($n) => [
                'id' => $n->id,
                'type' => $n->type,
                'title' => $n->data['title'] ?? 'Notification',
                'message' => $n->data['message'] ?? '',
                'action_url' => $n->data['action_url'] ?? null,
                'created_at' => $n->created_at->diffForHumans(),
            ]);

        return response()->json([
            'notifications' => $notifications,
            'unread_count' => $admin->unreadNotifications()->count(),
        ]);
    }

    public function read(Request $request, string $id): JsonResponse
    {
        $admin = $request->user('admin');
        $admin->notifications()->where('id', $id)->update(['read_at' => now()]);
        return response()->json(['success' => true, 'unread_count' => $admin->unreadNotifications()->count()]);
    }

    public function readAll(Request $request): JsonResponse
    {
        $admin = $request->user('admin');
        $admin->unreadNotifications()->update(['read_at' => now()]);
        return response()->json(['success' => true, 'unread_count' => 0]);
    }
}
```

### 2. Routes (inside `auth:admin` middleware group)

```php
Route::prefix('notifications')
    ->name('notifications.')
    ->controller(NotificationController::class)
    ->group(function (): void {
        Route::get('/', 'index')->name('index');
        Route::post('/{id}/read', 'read')->name('read');
        Route::post('/read-all', 'readAll')->name('read-all');
    });
```

Place these after your existing resource routes, before the closing `});` of the auth group.

### 3. Share unread count via Inertia

In `app/Http/Middleware/HandleInertiaRequests.php`:

```php
'notifications' => [
    'unread_count' => $admin?->unreadNotifications()->count() ?? 0,
],
```

This gives the Vue component the immediate unread count on page load.

## Frontend Setup

### 1. NotificationBell.vue

```vue
<script setup lang="ts">
import { usePage, router } from '@inertiajs/vue3';
import { Bell, BellRing, CheckCheck, ExternalLink, Inbox } from 'lucide-vue-next';
import { onMounted, onUnmounted, ref } from 'vue';
import { Button } from '@/components/ui/button';
import {
    DropdownMenu, DropdownMenuContent, DropdownMenuItem,
    DropdownMenuLabel, DropdownMenuSeparator, DropdownMenuTrigger,
} from '@/components/ui/dropdown-menu';
```

Key patterns:
- **GET polling**: Use `fetch()` with `Accept: application/json` + `X-Requested-With: XMLHttpRequest` headers (standard Laravel AJAX detection). Don't need CSRF for GET.
- **POST (mark as read)**: Use `router.post()` from Inertia — handles CSRF automatically. Pass `preserveState: true` + `preserveScroll: true` to avoid full page reload.
- **Polling interval**: 30 seconds via `setInterval` in `onMounted`, cleared in `onUnmounted`.
- **Icons**: `Bell` (no unread), `BellRing` (amber when unread), badge uses red dot with count (cap at 99+).
- **Empty state**: Shows `Inbox` icon + "No new notifications — You're all caught up!".
- **Scroll cap**: `max-h-80 overflow-y-auto` on the notification list (max 10 items).

### 2. Place in the admin header component

Which header to use depends on the layout:

| Layout | Header component | Insertion point |
|--------|-----------------|-----------------|
| **Admin sidebar layout** (`AppSidebarLayout.vue`) | `AppSidebarHeader.vue` | Between action items and `NavUser` |
| **Top-bar layout** (`AppHeaderLayout.vue`) | `AppHeader.vue` | Between search button and avatar `DropdownMenu` |

**For the HRIS admin panel (AppSidebarLayout)**, place the bell in `resources/js/components/AppSidebarHeader.vue`:

```vue
<!-- After action items loop, before NavUser -->
<NotificationBell />
<NavUser v-if="showUserMenu" />
```

Import:

```vue
import NotificationBell from '@/components/NotificationBell.vue';
```

**For the top-bar layout (AppHeaderLayout)**, place in `resources/js/components/AppHeader.vue`:

```vue
<!-- Between search div and avatar DropdownMenu -->
<NotificationBell />

<DropdownMenu>...</DropdownMenu>
```

**Layout verification**: Check which layout the admin uses by looking at `resources/js/layouts/AppLayout.vue` → it re-exports one of `app/AppSidebarLayout.vue` or `app/AppHeaderLayout.vue`. The sidebar layout with `AppSidebarHeader` is the default for admin panels.

Layout:
```
┌──────────────────────────────────────────────────────────┐
│  [Logo]    Dashboard    [🔍] [🔔 3]  [👤 Avatar ▼]    │
└──────────────────────────────────────────────────────────┘
```

## How It Ties Together

```
ImportAction runs
    │
    ▼
EmployeeImport::notify() fires ImportCompleted or ImportFailed
    │
    ▼
DatabaseChannel writes to `notifications` table
    │
    ▼
NotificationBell polls GET /notifications every 30s
    │
    ▼
Badge updates → admin clicks bell → sees notification
    │
    ▼
Admin clicks notification → POST /notifications/{id}/read → marks read + navigates
```

## Pitfalls

- **Check which layout the admin uses BEFORE editing headers** — Don't assume `AppHeader.vue` is the admin header. In the HRIS project, admin uses `AppSidebarLayout` → `AppSidebarHeader.vue`, NOT `AppHeader.vue`. Verify by checking `resources/js/layouts/AppLayout.vue` — it re-exports one of `app/AppSidebarLayout.vue` or `app/AppHeaderLayout.vue`. The sidebar layout with `AppSidebarHeader` is the default for admin pages.
- **CSRF on POST**: Using `router.post()` from Inertia handles CSRF automatically. If using `fetch()` for POST instead, you need to include the `XSRF-TOKEN` cookie value as `X-XSRF-TOKEN` header.
- **No ziggy/route() helper**: The project doesn't use ziggy. Use hardcoded paths like `/notifications`, `/import-export`, etc.
- **Notifications table must exist**: Run `php artisan migrate` — Laravel's default notifications migration should be present.
- **Admin model needs Notifiable trait**: PiaCore's Admin model already has `use Notifiable;` so the `notifications()` relationship is available.
- **Polling is not real-time**: 30s polling is a reasonable balance. For instant updates, add Laravel Echo + WebSockets, but that's heavy for this use case.
- **stub rendering limitation**: `renderStub()` does simple `str_replace("{{tag}}", (string)$value)` — array values become the literal string "Array". The dedicated notification classes (`ImportCompleted`, `ImportFailed`) override `toMail()` and `toDatabase()` to handle structured data directly rather than relying on stubs for complex content.
