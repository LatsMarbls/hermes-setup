# Config-Driven CMS Block Architecture

## The Pattern

Instead of storing arbitrary JSON blocks in the database and hoping the frontend can render them, define block types with typed fields in a config file (`config/cms.php`). The config is the source of truth for:

- What block types exist (`heading`, `rich_text`, `image`, `list`)
- What fields each block has (`text`, `select`, `file`, `repeater`)
- Validation rules (`required`, `options`)
- UI hints (`placeholder`, `label`)

The database stores only the block instance data (field values), not the field definitions.

## Block Config Structure

```php
// config/cms.php
'blocks' => [
    'list' => [
        'label' => 'List',
        'icon' => 'list',
        'component' => 'Cms/Blocks/List',       // Vue rendering component
        'fields' => [
            'items' => [
                'type' => 'repeater',              // Dynamic array of items
                'label' => 'List Items',
                'fields' => [                       // Sub-fields for each item
                    'text' => ['type' => 'text', 'label' => 'Text', 'required' => true],
                    'has_image' => [
                        'type' => 'select',
                        'label' => 'Include Image?',
                        'options' => [
                            ['value' => 'no', 'label' => 'No'],
                            ['value' => 'yes', 'label' => 'Yes'],
                        ],
                    ],
                    'image' => ['type' => 'file', 'label' => 'Image'],
                ],
            ],
        ],
    ],
],
```

## Supported Field Types

| Type | Config Shape | UI | Notes |
|------|-------------|-----|-------|
| `text` | `{type: 'text', label: '...', required: bool, placeholder: '...'}` | Text input | Simple string values |
| `textarea` | `{type: 'textarea', label: '...', required: bool}` | Multi-line textarea | HTML content |
| `select` | `{type: 'select', label: '...', options: [{value, label}]}` | Dropdown | Default to first option |
| `file` | `{type: 'file', label: '...', required: bool}` | Upload button + preview | NO text input — upload-only |
| `repeater` | `{type: 'repeater', label: '...', fields: {subFieldKey: config}}` | Dynamic list with add/remove | Sub-fields can be text/select/file |

## Conditional Field Visibility

When a field's visibility depends on another field's value, use `v-show` in the BlockEditor:

```vue
<div v-else-if="subField.type === 'file'"
    v-show="subKey !== 'image' || item.has_image === 'yes'"
>
```

Keep the condition generic: `v-show="subKey !== X || item[Y] === Z"` so it works for any repeatable file field.

## Upload-Only Files (No URL Inputs)

For file fields in the block editor:
- Show a dashed-border upload button ("Click to upload image")
- While uploading: show a spinner on the button, disable it
- After upload: show a preview thumbnail with "Image uploaded" label and a remove button
- NO text input for pasting URLs — force actual file uploads

This avoids confusion between "upload a file" vs "paste a link" and ensures all images are stored on the server.

## Repeater Sub-Field Defaults

When adding a new repeater item, initialize defaults based on field type:

```js
function addRepeaterItem(block, fieldKey, fieldConfig) {
    const items = block.data[fieldKey] ?? [];
    const defaults = {};
    for (const [key, f] of Object.entries(fieldConfig.fields)) {
        defaults[key] = f.type === 'select' ? (f.options?.[0]?.value ?? '') : '';
    }
    items.push(defaults);
    block.data[fieldKey] = items;
}
```

Select fields default to the first option value (not empty string) so the conditional visibility (v-show) works correctly from the start.

## Data Flow

```
config/cms.php ── defines block types and fields
    │
    ▼
PageController ── passes blocks config + existing page content to BlockEditor
    │
    ▼
BlockEditor.vue ── reads field config to render editors, writes data to block.data
    │
    ▼
PageService ── stores blocks as JSON in pages.content column
    │
    ▼
CmsPageController ── loads page, resolves template, passes content to frontend
    │
    ▼
Template.vue ── iterates page.content, renders each block via blockComponentMap
```

## Template-Level Fields (Beyond Block Editor)

Some CMS systems need BOTH free-form block editing AND structured page templates with typed fields. The approach:

### Two Modes Per Template

Each template in `config/cms.php` gets a `use_block_editor` flag:

```php
'templates' => [
    // Free-form block editor mode — users add/arrange blocks
    'default' => [
        'label' => 'Free-form Blocks',
        'use_block_editor' => true,
        'fields' => [],  // ignored — BlockEditor handles this
    ],
    // Structured template mode — config defines fields, users fill values
    'about' => [
        'label' => 'About Us',
        'description' => 'Company about page.',
        'component' => 'Cms/Templates/About',
        'use_block_editor' => false,
        'fields' => [
            'hero_heading' => ['type' => 'text', 'label' => 'Hero Heading', 'required' => true],
            'hero_image' => ['type' => 'file', 'label' => 'Hero Image', 'required' => true],
            'body' => ['type' => 'textarea', 'label' => 'Body Content'],
            'team' => [
                'type' => 'repeater',
                'label' => 'Team Members',
                'fields' => [
                    'name' => ['type' => 'text', 'label' => 'Name'],
                    'photo' => ['type' => 'file', 'label' => 'Photo'],
                    'role' => ['type' => 'text', 'label' => 'Role'],
                ],
            ],
        ],
    ],
],
```

### DynamicForm Component

A `DynamicForm.vue` component takes the field definitions and renders the appropriate inputs (text, textarea, select, file, repeater). It reuses the same field-rendering logic from `BlockEditor.vue` but at the template level rather than the block level.

Key differences from BlockEditor:
- **Single level** — fields are at the top level of `content`, not nested inside blocks
- **No drag-reorder** — each template has a fixed set of fields
- **Data shape** — `content` is a Record<string, any> (key-value), not an array of block objects
- **Conditional fields** — `v-show` binds to the item's own field value (e.g., `item.has_image === 'yes'`)

### Vue Component Per Template

Each structured template has its own Vue component that knows exactly what fields to render:

```vue
<script setup lang="ts">
defineProps<{ page: { content: Record<string, any> } }>();
</script>
<template>
    <div class="about-page">
        <img :src="page.content.hero_image" :alt="page.content.hero_heading" />
        <h1>{{ page.content.hero_heading }}</h1>
        <div v-html="page.content.body"></div>
        <div v-for="member in page.content.team">
            <img :src="member.photo" />
            <h3>{{ member.name }}</h3>
            <p>{{ member.role }}</p>
        </div>
    </div>
</template>
```

### When to Use Which

| Scenario | Mode |
|----------|------|
| Landing pages, marketing pages, blog posts | Free-form blocks (`use_block_editor: true`) |
| About Us, Contact, Privacy Policy, FAQ | Structured template (`use_block_editor: false`) |
| Pages with consistent structure across instances | Structured template |
| Pages where editors need freedom to rearrange | Free-form blocks |

### Data Flow for Structured Templates

```
config/cms.php ── template defines fields + their types
    │
    ▼
PageController ── passes templateConfigs (full template definitions) to admin pages
    │
    ▼
Create/Edit.vue ── checks template.use_block_editor
    ├── true → BlockEditor
    └── false → DynamicForm with template.fields
    │
    ▼
PageService ── stores content as JSON object: {"heading": "...", "image": "/storage/..."}
    │
    ▼
CmsPageController ── passes content key-value object to template component
    │
    ▼
Template.vue ── knows exactly what fields to render
```

### Common Pitfall: Switching Between Modes

When a user switches a page's template from one mode to the other:
- **Block editor → Structured:** The old `content` array won't match the new template's fields. The DynamicForm receives an empty object or a mismatch. The watch handler should reset content.
- **Structured → Block editor:** The old key-value object needs to become an array. The watch handler should reset to `[]`.

Implement in Create.vue:
```js
watch(() => form.template, () => {
    if (usesBlockEditor.value) {
        form.content = [];
    } else {
        form.content = {};
    }
});
```

1. Add to `config/cms.php` with label, icon, component path, and fields
2. Create Vue rendering component in `resources/js/Components/Cms/Blocks/`
3. Register in `blockComponentMap` in both `Default.vue` and `FullWidth.vue` templates
4. No changes needed to BlockEditor — it auto-renders editors from field config
