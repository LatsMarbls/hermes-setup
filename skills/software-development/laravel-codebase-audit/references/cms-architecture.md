# Config-Driven CMS Architecture

## Core Principle

Pages are **seeded from config**, not created/deleted by admins. Each template in `config/cms.php` defines its own typed fields. The admin fills values — they don't change structure or create/destroy pages.

## Config Structure

```php
// config/cms.php
'pages' => [
    'about-us' => ['title' => 'About Us', 'slug' => 'about-us', 'template' => 'about', 'status' => 1],
    'location' => ['title' => 'Location', 'slug' => 'location', 'template' => 'location', 'status' => 1],
],
'globals' => [
    'footer' => ['title' => 'Footer', 'slug' => '_footer', 'template' => 'footer', 'status' => 1],
],
'templates' => [
    'about' => [
        'label' => 'About Us',
        'component' => 'Cms/Templates/About',
        'use_block_editor' => false,
        'fields' => [
            'hero_heading' => ['type' => 'text', 'label' => 'Hero Heading', 'required' => true],
            'hero_image' => ['type' => 'file', 'label' => 'Hero Image', 'required' => true],
            'body' => ['type' => 'textarea', 'label' => 'Body Content'],
        ],
    ],
],
```

## Route Implications

Only these routes exist:
```
GET    /pages                   → index (list)
GET    /pages/{page}/edit       → edit (view/edit toggle)
PATCH  /pages/{page}            → update (save content/meta)
POST   /pages/{page}/publish    → publish (sets status=1)
POST   /pages/{page}/draft      → draft (sets status=0)
POST   /pages/upload            → file upload
```

No create, store, destroy, or restore — pages are seeded by `php artisan cms:sync`.

## Seeder Command

`App\Console\Commands\SyncCmsPages` reads `config('cms.pages')` + `config('cms.globals')`, then `updateOrCreate`s each page. Builds default content from template field definitions. Safe to run repeatedly.

## Edit Page: View Mode

View mode (default) shows a **read-only field renderer** — not a public template component. Use `ViewFields.vue`:

```vue
<ViewFields :content="pageData?.content ?? {}" :fields="templateFields" />
```

`ViewFields` renders:
- `text` fields → plain text
- `textarea` → HTML in a prose container
- `select` → capitalized label
- `file` → `<img>` tag
- `repeater` → list of cards with optional images

No public layout chrome (no header/nav/footer). No "Page Information" label card. Just the content.

## Edit Page: Edit Mode

Edit mode has:
1. **Title + Slug** inputs (top)
2. **DynamicForm** with template fields (middle) — auto-generated from config
3. **SEO Meta** section (below content) — meta title + description
4. **Publish/Draft** — handled by **separate buttons in the header**, not a form field
5. **Cancel + Save Changes** buttons (bottom)

The publish/draft buttons call dedicated POST endpoints — not part of the update form. The header shows a `DataBadge` with the current status.

## Upload-Only File Fields

File fields in both DynamicForm (edit mode) and BlockEditor use:
- Dashed-border "Click to upload image" button
- Spinner during upload
- Thumbnail preview with "Image uploaded" text + remove button
- NO URL text input

**Two approaches for file storage:**

### Approach A: Separate Upload Endpoint (traditional)

Files upload to a dedicated `POST /pages/upload` endpoint, which stores them via `Storage::put()` and returns a URL to store in the content field.

```
Upload button → POST /pages/upload → Storage::put() → returns URL → stored in content
```

Requires: upload route, controller method, Storage config, file cleanup on delete.

### Approach B: Inline Data URLs (simpler, recommended)

Files are converted to base64 data URLs client-side via `FileReader.readAsDataURL()` and stored directly in the content field. No server-side upload endpoint needed.

```
Upload button → FileReader.readAsDataURL() → base64 string → stored in content field directly
```

**Implementation in DynamicForm.vue:**

```vue
<script setup lang="ts">
function handleFileUpload(fieldKey: string) {
    const input = document.createElement('input');
    input.type = 'file';
    input.accept = 'image/*';
    input.onchange = async () => {
        const file = input.files?.[0];
        if (!file) return;
        uploading.value = fieldKey;
        const reader = new FileReader();
        reader.onload = () => {
            props.formData[fieldKey] = reader.result;  // base64 data URL
            uploading.value = null;
        };
        reader.readAsDataURL(file);
    };
    input.click();
}
</script>
```

**Pros of Approach B:**
- No upload route, controller method, or server-side storage needed
- Fewer things to maintain and fewer failure modes
- Data is self-contained in the content field
- Works immediately without filesystem config

**Cons:**
- Larger content field size (base64 is ~33% larger than binary)
- No server-side file management (orphan cleanup, CDN serving)
- Only suitable for small images (hero icons, thumbnails, team photos)

**Choose based on image size and volume:**
- Small/incidental images (hero banners, profile photos, team headshots) → Approach B
- Large images, galleries, user uploads → Approach A

## Route Implications

Routes vary by approach:

**With upload endpoint (Approach A):**
```
GET    /pages                   → index (list)
GET    /pages/{page}/edit       → edit (view/edit toggle)
PATCH  /pages/{page}            → update (save content/meta)
POST   /pages/{page}/publish    → publish (sets status=1)
POST   /pages/{page}/draft      → draft (sets status=0)
POST   /pages/upload            → file upload
```

**Without upload endpoint (Approach B, data URLs):**
```
GET    /pages                   → index (list)
GET    /pages/{page}/edit       → edit (view/edit toggle)
PATCH  /pages/{page}            → update (save content/meta)
POST   /pages/{page}/publish    → publish (sets status=1)
POST   /pages/{page}/draft      → draft (sets status=0)
```
No `create`, `store`, `destroy`, `restore` -- pages are seeded by `php artisan cms:sync`.

## Developing Blocks

Public-facing templates (About.vue, Location.vue, Footer.vue) receive page data as props and render it with PublicLayout wrapping. Admin edit page uses ViewFields instead — no public layout.
