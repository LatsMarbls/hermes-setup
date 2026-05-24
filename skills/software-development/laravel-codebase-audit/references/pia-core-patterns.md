# PiaCore Frontend Conventions

This project uses **PiaCore** as its CRUD admin framework. Every index/list page and edit page must follow these patterns — not doing so will be corrected.

## Index/List Pages

### Imports
```vue
import { Button } from '@/components/ui/button';
import { Card, CardContent } from '@/components/ui/card';
import { useRoleAccess } from '@/composables/useRoleAccess';
import AppLayout from '@/layouts/AppLayout.vue';
import { create, destroy, edit, index, restore } from '@/routes/{resource}';
import type { BreadcrumbItem } from '@/types';
import { Head, Link, router, usePage } from '@inertiajs/vue3';
import DataBadge from 'piacore/components/DataBadge.vue';
import DataHeader from 'piacore/components/DataHeader.vue';
import type { DataTableActionsConfig, DataTableColumn } from 'piacore/components/DataTable.vue';
import DataTablePanel from 'piacore/components/DataTablePanel.vue';
import { useAuth } from 'piacore/composables/useAuth';
import type { PaginatedData } from 'piacore/Interface/Pagination';
import type { Option } from 'piacore/Interface/Selector';
import { computed, h, ref } from 'vue';
```

### Template Structure
```vue
<Head title="{Resource}" />
<AppLayout :breadcrumbs="breadcrumbs">
    <div class="flex h-full flex-1 flex-col p-4 md:p-6">
        <Card>
            <DataHeader variant="card" title="{Resource}" description="...">
                <template #actions>
                    <Button v-if="canCreate" as-child>
                        <Link :href="create().url">Add {Resource}</Link>
                    </Button>
                </template>
            </DataHeader>
            <CardContent class="space-y-4 -mt-3">
                <DataTablePanel
                    :tabs="tabs"
                    layout="inline"
                    :active-tab="activeTab"
                    :activity-log="true"
                    :search-placeholder="searchPlaceholder"
                    :search-query="search"
                    :filters="filters"
                    :sorts="sorts"
                    :show-date-range="false"
                    :columns="columns"
                    :paginated="data"
                    :actions="tableActions"
                    row-key="id"
                    empty-message="..."
                    @page-change="handlePageChange"
                />
            </CardContent>
        </Card>
    </div>
</AppLayout>
```

### Columns Definition
Use `h()` (render function) for cell rendering — NOT template interpolation in column defs:
```vue
const columns: DataTableColumn[] = [
    {
        key: 'title',
        label: 'Title',
        headerClass: 'min-w-60',
        cell: ({ row }) => {
            const item = row as ResourceType;
            return h('div', { class: 'flex flex-col' }, [
                h('span', { class: 'font-medium capitalize' }, item.title),
                h('span', { class: 'text-muted-foreground text-xs' }, `/${item.slug}`),
            ]);
        },
    },
    {
        key: 'status',
        label: 'Status',
        cell: ({ row }) => h(DataBadge, {
            badge: (row as ResourceType).status,
        }),
    },
    {
        key: 'actions',
        headerClass: 'text-right',
        cellClass: 'text-muted-foreground',
    },
];
```

### Tabs
```vue
const activeTab = computed<string>(() => {
    const url = new URL(page.url, window.location.origin);
    return url.searchParams.get('tab') ?? 'default';
});

const tabs = computed(() => [
    {
        key: 'default',
        label: 'All',
        count: props.data.count?.defaultCount ?? 0,
    },
    {
        key: 'archived',
        label: 'Archived',
        count: props.data.count?.archivedCount ?? 0,
    },
    {
        key: 'activity_logs',
        label: 'Activity Log',
    },
]);
```

### Filters
```vue
const filters = [
    {
        key: 'status',
        label: 'Status',
        icon: Badge,
        options: props.statuses ?? [],
    },
];
```

### Table Actions
```vue
const tableActions = computed<DataTableActionsConfig | undefined>(() => {
    const archivedTab = activeTab.value === 'archived';
    return {
        showRoute: canEdit ? (row) => edit({ id: (row as ResourceType).id }).url : undefined,
        deleteRoute: !archivedTab && canArchive ? (row) => destroy({ id: (row as ResourceType).id }).url : undefined,
        restoreRoute: archivedTab && canRestore ? (row) => restore({ id: (row as ResourceType).id }).url : undefined,
        destructiveAction: archivedTab ? 'restore' : 'delete',
        deleteConfirmMessage: '...',
        restoreConfirmMessage: '...',
    };
});
```

### Page Change Handler
```vue
function handlePageChange(url: string | null): void {
    if (url) {
        router.visit(url, { preserveState: true });
    }
}
```

### Custom Actions (Icon Buttons per Row)

For **inline status toggles** or other per-row actions that aren't edit/show/delete, use `customActions` with `showWhen`. Each entry can have a conditional icon that appears next to the existing action buttons (Eye/Pencil/Trash).

Use separate actions with opposite `showWhen` conditions when the icon/label must differ by row state:

```vue
import { Globe, Lock } from 'lucide-vue-next';
import { draft, publish } from '@/routes/{resource}';

const tableActions = computed<DataTableActionsConfig | undefined>(() => ({
    showRoute: (row) => edit({ id: (row as ResourceType).id }).url,
    customActions: [
        {
            key: 'publish',
            label: '',  // icon-only — label used as title tooltip
            icon: Globe,
            onClick: (row) => router.post(publish({ id: (row as ResourceType).id }).url, {}, { preserveScroll: true }),
            showWhen: (row) => {
                // Only show in non-archived, non-active-status rows
                return (row as ResourceType).status_value !== 1 && activeTab.value !== 'archived';
            },
        },
        {
            key: 'draft',
            label: '',
            icon: Lock,
            onClick: (row) => router.post(draft({ id: (row as ResourceType).id }).url, {}, { preserveScroll: true }),
            showWhen: (row) => {
                return (row as ResourceType).status_value === 1 && activeTab.value !== 'archived';
            },
        },
    ],
}));
```

**Key details:**
- `key` must be unique per action
- `icon` renders as a ghost icon button in the actions column, alongside Eye/Pencil
- `label` is used as the button's `title` attribute when an icon is set
- `showWhen` can be a function `(row) => boolean` or a plain boolean
- `onClick` receives the full row — use it for `router.post` / `router.patch` calls
- Use `{ preserveScroll: true }` to prevent page jumping on toggle
- If `onClick` is not provided, falls back to `route` + `method` for GET/POST navigation

**When NOT to use customActions:**
- Avoid for basic edit/show/delete — those have dedicated `showRoute`, `editRoute`, `deleteRoute`, `restoreRoute` config keys
- Avoid for actions that should be a page-level button in `DataHeader`'s `#actions` slot

## Edit/Show Pages

### Imports
```vue
import { Button } from '@/components/ui/button';
import { Card, CardContent, CardDescription, CardHeader, CardTitle } from '@/components/ui/card';
import { Input } from '@/components/ui/input';
import { Label } from '@/components/ui/label';
import AppLayout from '@/layouts/AppLayout.vue';
import { edit, index, update } from '@/routes/{resource}';
import type { BreadcrumbItem } from '@/types';
import { Head, router, useForm, usePage } from '@inertiajs/vue3';
import { Pencil, Save } from 'lucide-vue-next';
import ActivityLogTable from 'piacore/components/ActivityLogTable.vue';
import DataBadge from 'piacore/components/DataBadge.vue';
import DataHeader from 'piacore/components/DataHeader.vue';
import DataSelector from 'piacore/components/DataSelector.vue';
import DataTableControls from 'piacore/components/DataTableControls.vue';
import type { Option } from 'piacore/Interface/Selector';
```
**No `ArrowLeft` import** — Back buttons are NOT used on edit/show pages. Breadcrumbs handle navigation back. Back is only used on Create pages.

### Template Structure
```vue
<Head :title="pageTitle" />
<AppLayout :breadcrumbs="breadcrumbs">
    <div class="flex h-full flex-1 flex-col gap-6 p-4 md:p-6">
        <DataHeader variant="form" :title="data?.name" subtitle="..." :use-avatar="false">
            <template #badge>
                <DataBadge :badge="data?.status" />
            </template>
            <template #actions>
                <!-- See Header Actions Rule below -->
            </template>
        </DataHeader>

        <DataTableControls :tabs="tabs" :active-tab="activeTab" show-tabs :show-date-range="false" :show-search="false" />

        <div v-if="activeTab === 'activity_logs'"><ActivityLogTable /></div>

        <div v-else class="mx-auto w-full max-w-4xl space-y-6">
            <!-- VIEW MODE — label hierarchy: descriptor above value -->
            <Card v-if="!isEditing" class="border-dashed">
                <CardHeader><CardTitle>Section Title</CardTitle><CardDescription>...</CardDescription></CardHeader>
                <CardContent class="grid gap-5">
                    <div class="grid grid-cols-1 gap-4 md:grid-cols-2">
                        <div>
                            <p class="text-xs font-medium text-muted-foreground mb-1">Field Label</p>
                            <p class="text-sm">{{ data?.field }}</p>
                        </div>
                        <div>
                            <p class="text-xs font-medium text-muted-foreground mb-1">Another Field</p>
                            <p class="text-sm">{{ data?.anotherField }}</p>
                        </div>
                    </div>
                </CardContent>
            </Card>

            <!-- Edit mode: Form with Input, DataSelector, etc. -->
            <form v-else @submit.prevent="submit" class="space-y-6">
                <Card>
                    <CardHeader><CardTitle>Section Title</CardTitle><CardDescription>...</CardDescription></CardHeader>
                    <CardContent class="grid gap-4">
                        <Input id="field" v-model="form.field" />
                        <DataSelector id="status" v-model="form.status" :options="[...]" label="Status" ... />
                    </CardContent>
                </Card>
                <div class="flex justify-end gap-3">
                    <Button type="button" variant="outline" @click="cancelEdit">Cancel</Button>
                    <Button type="submit" :disabled="form.processing">Update</Button>
                </div>
            </form>
        </div>
    </div>
</AppLayout>
```

### View Mode Label Hierarchy (CRITICAL)

In view mode (when NOT editing), every label-value pair must use this exact hierarchy:

```html
<!-- GOOD — label is descriptor above value -->
<div>
    <p class="text-xs font-medium text-muted-foreground mb-1">Label Text</p>
    <p class="text-sm">Value goes here</p>
</div>
```

**NEVER use `<Label>` component in view mode** — `<Label>` is for form inputs only (has `for` attribute, same sizing as inputs). In view mode, labels are **descriptors** (small, muted, uppercase optional) and values are the main content.

**Grid wrapping rule:** When inside a `grid-cols-*` container, each label+value pair MUST be wrapped in a `<div>` so the pair occupies one grid cell (label above value). NEVER put label and value as direct children of the grid:

```html
<!-- WRONG — label and value are separate grid cells (side-by-side) -->
<div class="grid grid-cols-2 gap-4">
    <p class="text-xs font-medium text-muted-foreground mb-1">Field</p>
    <p class="text-sm">{{ value }}</p>
</div>

<!-- RIGHT — each pair is one grid cell (label above value) -->
<div class="grid grid-cols-2 gap-4">
    <div>
        <p class="text-xs font-medium text-muted-foreground mb-1">Field A</p>
        <p class="text-sm">{{ valueA }}</p>
    </div>
    <div>
        <p class="text-xs font-medium text-muted-foreground mb-1">Field B</p>
        <p class="text-sm">{{ valueB }}</p>
    </div>
</div>
```

**Pitfall:** When a subagent or automated script replaces `<Label>` with `<p>` tags, it often leaves them as direct grid children. Always check: if the pair is inside a `grid-cols-*` div, wrap each pair in its own `<div>`.

### Header Actions Rule

**No Back button on edit/show pages** — breadcrumbs already handle navigation. Back is only kept on create pages.

**Action count determines layout:**
- **1-2 actions** → inline buttons in the `#actions` slot (side by side)
- **3+ actions** → dropdown menu with `⋮` (`MoreHorizontal`) trigger

**Action labels must be descriptive:** "Edit Information", "Edit Device", "Edit Contact", "Send Reset Password" — NOT bare "Edit", "Device", "Contact", "Password".

**1-2 actions (inline buttons):**
```vue
<template #actions>
    <div v-if="!isEditing" class="flex items-center gap-2">
        <Button variant="outline" size="sm" @click="isEditing = true">
            <Pencil class="mr-1.5 size-4" />
            Edit Information
        </Button>
        <Button
            :variant="isPublished ? 'outline' : 'default'"
            size="sm"
            @click="handleToggleStatus"
        >
            <component :is="isPublished ? X : Send" class="mr-1.5 size-4" />
            {{ isPublished ? 'Move to Draft' : 'Publish' }}
        </Button>
    </div>
</template>
```

**3+ actions (dropdown menu):**
```vue
<template #actions>
    <DropdownMenu v-if="!isEditing && canEdit">
        <DropdownMenuTrigger as-child>
            <Button variant="outline" size="sm">
                <MoreHorizontal class="size-4" />
            </Button>
        </DropdownMenuTrigger>
        <DropdownMenuContent align="end" class="min-w-40">
            <DropdownMenuItem v-for="action in actions" :key="action.label" @click="action.onClick">
                <component :is="action.icon" class="mr-2 size-4" />
                {{ action.label }}
            </DropdownMenuItem>
        </DropdownMenuContent>
    </DropdownMenu>
</template>
```

```vue
import { MoreHorizontal } from 'lucide-vue-next';
import {
    DropdownMenu, DropdownMenuContent, DropdownMenuItem, DropdownMenuTrigger,
} from '@/components/ui/dropdown-menu';

const headerActions = computed(() => [
    { label: 'Edit Information', icon: Pencil, onClick: () => (isEditing.value = true) },
    { label: 'Edit Device', icon: LaptopMinimalCheck, onClick: () => { /* ... */ } },
    { label: 'Edit Contact', icon: Phone, onClick: () => { /* ... */ } },
    { label: 'Send Reset Password', icon: KeyRound, onClick: handleResetPassword },
]);
```

### Publish/Draft Toggle on Index Table

For models with a DRAFT/PUBLISHED status enum (Page, Career), the toggle should be on the **Index page** — NOT inside the Edit page header.

On the Index page, use a **native `role="switch"` button** styled to match the shadcn Switch. Put it in a dedicated "Toggle" column after "Created", with a centered header. The Status column (DataBadge) remains as a separate column.

```vue
{
    key: 'published',
    label: 'Toggle',
    headerClass: 'text-center',
    cellClass: 'text-center',
    cell: ({ row }) => {
        const item = row as ResourceType;
        const isPublished = item.status_value === 1;
        const isArchived = activeTab.value === 'archived';

        return h('div', { class: 'flex justify-center' }, [
            h('button', {
                type: 'button',
                role: 'switch',
                disabled: isArchived,
                'aria-checked': isPublished,
                onClick: () => toggleStatus(item),
                class: isArchived
                    ? 'inline-flex h-5 w-9 items-center rounded-full border-2 border-transparent opacity-50 cursor-not-allowed bg-input'
                    : `inline-flex h-5 w-9 items-center rounded-full border-2 border-transparent transition-colors cursor-pointer focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 focus-visible:ring-offset-background ${
                        isPublished ? 'bg-primary' : 'bg-input'
                    }`,
            }, [
                h('span', {
                    'aria-hidden': 'true',
                    class: `pointer-events-none block h-4 w-4 rounded-full bg-background shadow-lg ring-0 transition-transform ${
                        isPublished ? 'translate-x-4' : 'translate-x-0'
                    }`,
                }),
            ]),
        ]);
    },
},
```

```vue
function toggleStatus(item: ResourceType): void {
    if (item.status_value === 1) {
        router.post(draftRoute({ id: item.id }).url, {}, { preserveScroll: true });
    } else {
        router.post(publishRoute({ id: item.id }).url, {}, { preserveScroll: true });
    }
}
```

**Prefer this native approach over the shadcn Switch component** when using `h()` render functions — the native button with `role="switch"` avoids Reka UI controlled-component issues with `onUpdate:checked` in render functions, and it automatically reflects the correct state on re-render after Inertia visits.

### Table Actions with Menu Variant

When an Index table has 3+ row-level actions (Edit, publish/draft toggle, Delete), use the `'menu'` variant to show a 3-dot dropdown instead of inline icon buttons:

```vue
const tableActions = computed<DataTableActionsConfig | undefined>(() => {
    return {
        variant: 'menu',
        editRoute: (row) => edit({ id: (row as ResourceType).id }).url,
        deleteRoute: (row) => destroy({ id: (row as ResourceType).id }).url,
        destructiveAction: 'delete',
        deleteConfirmMessage: 'Are you sure?',
        customActions: [
            {
                key: 'publish',
                label: 'Publish',
                icon: Globe,
                onClick: (row) => router.post(publishRoute({ id: (row as ResourceType).id }).url, {}),
                showWhen: (row) => (row as ResourceType).status_value !== 1,
            },
            {
                key: 'draft',
                label: 'Draft',
                icon: Lock,
                onClick: (row) => router.post(draftRoute({ id: (row as ResourceType).id }).url, {}),
                showWhen: (row) => (row as ResourceType).status_value === 1,
            },
        ],
    };
});
```

When using `'menu'` variant, custom actions should have their `label` set to the visible text (not empty) since they render as DropdownMenuItems showing icon + label text. Empty labels are acceptable only for `'inline'` variant where icons suffice.

### CareerStatus Enum (following PageStatus pattern)

Any new status enum should follow the exact same pattern as `PageStatus`:

```php
namespace App\Enums\Status;

use PiaCore\Concerns\HasOptions;
use PiaCore\Enums\Concerns\HasMeta;

enum CareerStatus: int
{
    use HasMeta;
    use HasOptions;

    case DRAFT = 0;
    case PUBLISHED = 1;

    protected static function metaMap(): array
    {
        return [
            self::DRAFT->value => [
                'label' => 'Draft',
                'variant' => 'badge-draft',
            ],
            self::PUBLISHED->value => [
                'label' => 'Published',
                'variant' => 'badge-active',
            ],
        ];
    }
}
```

When creating a new status enum:
1. Create the enum file in `app/Enums/Status/`
2. Add migration to replace a boolean `is_active` column with `unsignedTinyInteger('status')->default(0)`
3. Update model `$fillable` and `$casts` 
4. Update request validation: use `Rule::enum(StatusEnum::class)`
5. Add `publish()` and `draft()` methods to the controller + routes
6. Update resources: `$this->status?->badge()` for index, `$this->status?->badge()` + `$this->status?->value` for edit
7. Update frontend: replace `is_active` references with status badge + toggle
8. Default new records to PUBLISHED in the service: `'status' => $data['status'] ?? CareerStatus::PUBLISHED->value`

### Form Submission
```vue
const form = useForm({...});

function submit(): void {
    form.patch(update({ id: data?.id as number }).url, {
        onSuccess: () => { isEditing.value = false; },
    });
}

function cancelEdit(): void {
    // Reset form to original data + clear errors
    form.reset();
    form.clearErrors();
    isEditing.value = false;
}
```

### Tabs Pattern
```vue
const tabs = computed(() => [
    { key: 'default', label: 'Information' },
    { key: 'activity_logs', label: 'Activity Log' },
]);

const activeTab = computed<string>(() => {
    const url = new URL(page.url, window.location.origin);
    return url.searchParams.get('tab') ?? 'default';
});
```

## shadcn-vue Component Usage

**RULE:** If a component exists in `resources/js/components/ui/`, use it — never fall back to raw HTML.

### Available Components (check before writing any Vue template)
```
alert, avatar, badge, breadcrumb, button, card, checkbox, collapsible,
dialog, dropdown-menu, input, input-otp, label, navigation-menu, select,
separator, sheet, sidebar, skeleton, spinner, table, tabs, tooltip
```

### Common Usage Patterns
```vue
<!-- Buttons -->
<Button variant="outline" size="sm">Cancel</Button>
<Button variant="default" :disabled="form.processing">Save</Button>

<!-- Input -->
<Input id="name" v-model="form.name" required :disabled="form.processing" />

<!-- Select (uses Reka UI) -->
<Select v-model="form.status">
    <SelectTrigger class="w-full">
        <SelectValue placeholder="Select..." />
    </SelectTrigger>
    <SelectContent>
        <SelectItem value="0">Option A</SelectItem>
        <SelectItem value="1">Option B</SelectItem>
    </SelectContent>
</Select>

<!-- Badge -->
<Badge :variant="data.status.variant">{{ data.status.label }}</Badge>

<!-- Card sections (for view/edit layouts) -->
<Card class="border-dashed">
    <CardHeader><CardTitle>Title</CardTitle><CardDescription>Description</CardDescription></CardHeader>
    <CardContent class="grid gap-4">...</CardContent>
</Card>

<!-- Labels -->
<Label for="field">Field Name <span class="text-destructive ml-0.5">*</span></Label>
```

### What NOT to do
```vue
<!-- BAD — raw HTML instead of shadcn -->
<input class="flex h-9 w-full rounded-md border..." />
<button class="inline-flex items-center..." @click="...">Save</button>
<select class="flex h-9 w-full rounded-md border...">
    <option>Option</option>
</select>
<span class="inline-flex items-center rounded-full border px-2 py-0.5...">Badge</span>
<label>Field Name</label>

<!-- GOOD — shadcn components -->
<Input v-model="form.name" />
<Button @click="submit">Save</Button>
<Select v-model="form.status"><SelectTrigger>...</SelectTrigger>...</Select>
<Badge :variant="data.status.variant">Status</Badge>
<Label for="field">Field Name</Label>
```

## Modal-Based CRUD for Simple Entities

**When to use:** An entity has only 1-3 fields (e.g., Department = just `name`, Position = `name` + `department_id`). The overhead of separate Create/Edit pages isn't justified — use a shadcn-vue Dialog on the Index page instead.

**Pattern:**
- Keep the backend store/update/destroy routes and controllers (they handle form submissions)
- Make the controller's `create()` and `edit()` methods redirect to index (the old view files get deleted)
- Manage form state with Inertia `useForm` on the Index page
- Open/close the dialog with reactive refs (`showModal`, `editingRecord`)

### Controller Redirect Pattern

```php
use Illuminate\Http\RedirectResponse;
use Illuminate\Support\Facades\Redirect;

public function create(): RedirectResponse
{
    return Redirect::route('resource.index');
}

public function edit(): RedirectResponse
{
    return Redirect::route('resource.index');
}
```

Keep store/update/destroy/restore methods unchanged — they still handle the actual form submissions and redirect back to index.

### Index Page with Modal Template

```vue
<script setup lang="ts">
import {
    Dialog,
    DialogContent,
    DialogDescription,
    DialogFooter,
    DialogHeader,
    DialogTitle,
} from '@/components/ui/dialog';
import { Input } from '@/components/ui/input';
import { Label } from '@/components/ui/label';
import { store as storeRoute, update as updateRoute } from '@/routes/resource';
import { router, useForm } from '@inertiajs/vue3';
import { Pencil, Plus } from 'lucide-vue-next';
import { ref } from 'vue';

// ─── Modal State ───────────────────────────────────────
const showModal = ref(false);
const editingRecord = ref<ResourceType | null>(null);
const isEditing = computed(() => editingRecord.value !== null);

const form = useForm({
    name: '',
    // ... other fields
});

function openCreateModal(): void {
    editingRecord.value = null;
    form.name = '';
    // ... reset other fields
    form.clearErrors();
    showModal.value = true;
}

function openEditModal(record: ResourceType): void {
    editingRecord.value = record;
    form.name = record.name;
    // ... populate fields from record
    form.clearErrors();
    showModal.value = true;
}

function closeModal(): void {
    showModal.value = false;
    editingRecord.value = null;
    form.reset();
    form.clearErrors();
}

function submitForm(): void {
    if (isEditing.value) {
        form.patch(updateRoute({ id: editingRecord.value!.id }).url, {
            onSuccess: () => closeModal(),
        });
    } else {
        form.post(storeRoute().url, {
            onSuccess: () => closeModal(),
        });
    }
}
</script>

<template>
    <!-- ... index page content ... -->

    <!-- "Add" button → no longer links to create page -->
    <Button @click="openCreateModal">
        <Plus class="mr-1 h-4 w-4" />
        Add Resource
    </Button>

    <!-- DataTable — replace editRoute with a custom action -->
    <DataTablePanel
        :actions="{
            deleteRoute: ...,
            customActions: [
                {
                    key: 'edit',
                    label: '',
                    icon: Pencil,
                    onClick: (row) => openEditModal(row as ResourceType),
                },
            ],
        }"
        ...
    />

    <!-- Modal Dialog -->
    <Dialog :open="showModal" @update:open="closeModal">
        <DialogContent class="sm:max-w-md">
            <DialogHeader>
                <DialogTitle>{{ isEditing ? 'Edit Resource' : 'Add Resource' }}</DialogTitle>
                <DialogDescription>
                    {{ isEditing ? 'Update the resource details.' : 'Enter the details for the new resource.' }}
                </DialogDescription>
            </DialogHeader>

            <form @submit.prevent="submitForm">
                <div class="space-y-4 py-4">
                    <!-- form fields with Input, DataSelector, etc. -->
                </div>

                <DialogFooter>
                    <Button type="button" variant="outline" @click="closeModal" :disabled="form.processing">
                        Cancel
                    </Button>
                    <Button type="submit" :disabled="form.processing">
                        {{ form.processing ? 'Saving...' : (isEditing ? 'Update' : 'Create') }}
                    </Button>
                </DialogFooter>
            </form>
        </DialogContent>
    </Dialog>
</template>
```

### Cleanup Checklist

When converting a resource from page-based to modal-based CRUD:

1. ✅ **Controller:** Change `create()` and `edit()` to redirect to index. Remove `CreateAction` and `EditAction` imports. Add `RedirectResponse` and `Redirect` imports.
2. ✅ **Remove** `resources/js/pages/Admin/{Resource}/Create.vue` and `Edit.vue`
3. ✅ **Update** `Index.vue` — add Dialog + form + modal state management
4. ✅ **Update** DataHeader `#actions` slot — button calls `openCreateModal()` instead of `<Link :href="create().url">`
5. ✅ **Update** table actions — replace `editRoute` with a `customActions` entry using Pencil icon + `onClick`
6. ✅ **Clean up** route imports — remove `create` and `edit` from `@/routes/resource` (keep `store`, `update`, `destroy`, `restore`, `index`)

**Pitfalls:**
- Do NOT delete the store/update/destroy/restore backend routes — they're still needed for Inertia form submissions
- The `form.reset()` method resets to the original values passed to `useForm()`. For create modals, you must explicitly set fields to default values. For edit modals, populate from the record.
- `DialogContent` should use `@update:open` (not `@update:open-change`) to handle closing via Escape/click-outside
- When the entity has a selector (e.g., department for positions), use `DataSelector` inside the modal — it works the same as on a full page
- The `onSuccess` callback on `form.post()` / `form.patch()` should call `closeModal()` to reset state after submission

## Permissions Pattern
```vue
const { hasPermission } = useAuth();
const { canAccessRoles } = useRoleAccess();

const canCreate = computed(() => hasPermission('can-create-resource'));
const canEdit = computed(() => hasPermission('can-update-resource'));
const canArchive = computed(() => hasPermission('can-archive-resource'));
const canRestore = computed(() => hasPermission('can-restore-resource'));
```

## Salary Fixed/Range Toggle Field

**When to use:** A model has a salary/monetary field that can be either a fixed amount or a range. Store as a single nullable string in the DB: `"15000"` or `"12000-15000"` or `null`.

### Database Column
```php
$table->string('salary')->nullable()->after('description');
```

### Validation Rule
```php
'salary' => ['nullable', 'string', 'max:50'],
```

### Frontend: Button Group Toggle

Use shadcn `Button` components styled as a toggle group — NOT a `<select>` or `RadioGroup`. The active button gets `bg-primary text-primary-foreground` classes.

```vue
<script setup lang="ts">
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';
import { Label } from '@/components/ui/label';
import { ref } from 'vue';

const salaryType = ref<'fixed' | 'range'>('fixed');

const form = useForm({
    salary: '',
    salary_fixed: '',
    salary_min: '',
    salary_max: '',
});
</script>

<template>
    <div class="space-y-3">
        <Label>Salary</Label>

        <!-- Toggle buttons -->
        <div class="flex gap-2">
            <Button
                type="button"
                variant="outline"
                size="sm"
                :class="salaryType === 'fixed' ? 'bg-primary text-primary-foreground hover:bg-primary/90' : ''"
                @click="salaryType = 'fixed'; form.salary_fixed = ''; form.salary_min = ''; form.salary_max = ''"
            >
                Fixed
            </Button>
            <Button
                type="button"
                variant="outline"
                size="sm"
                :class="salaryType === 'range' ? 'bg-primary text-primary-foreground hover:bg-primary/90' : ''"
                @click="salaryType = 'range'; form.salary_fixed = ''; form.salary_min = ''; form.salary_max = ''"
            >
                Range
            </Button>
            <Button
                type="button"
                variant="ghost"
                size="sm"
                class="text-muted-foreground"
                @click="form.salary_fixed = ''; form.salary_min = ''; form.salary_max = ''; form.salary = ''"
            >
                Clear
            </Button>
        </div>

        <!-- Fixed: single number input -->
        <div v-if="salaryType === 'fixed'" class="space-y-1">
            <Input
                v-model="form.salary_fixed"
                type="number" min="0"
                placeholder="e.g. 15000"
            />
            <p class="text-xs text-muted-foreground">Enter the monthly salary amount.</p>
        </div>

        <!-- Range: two number inputs -->
        <div v-else class="grid grid-cols-2 gap-3">
            <Input v-model="form.salary_min" type="number" min="0" placeholder="Min e.g. 12000" />
            <Input v-model="form.salary_max" type="number" min="0" placeholder="Max e.g. 15000" />
            <p class="col-span-2 text-xs text-muted-foreground">
                Enter the minimum and maximum monthly salary range.
            </p>
        </div>
    </div>
</template>
```

### Form Submit Logic

Before submission, concatenate the values into the single `salary` string:

```ts
function submit(): void {
    if (salaryType.value === 'fixed' && form.salary_fixed) {
        form.salary = form.salary_fixed;
    } else if (salaryType.value === 'range' && form.salary_min && form.salary_max) {
        form.salary = `${form.salary_min}-${form.salary_max}`;
    } else {
        form.salary = '';
    }
    form.post(store().url);
}
```

### Edit Mode: Parsing Existing Value

When loading an existing record, parse the stored string back into the appropriate mode:

```ts
function parseSalary(val: string | null | undefined): { type: 'fixed' | 'range'; fixed: string; min: string; max: string } {
    if (!val) return { type: 'fixed', fixed: '', min: '', max: '' };
    const parts = val.split('-');
    if (parts.length === 2) {
        return { type: 'range', fixed: '', min: parts[0].trim(), max: parts[1].trim() };
    }
    return { type: 'fixed', fixed: val.trim(), min: '', max: '' };
}

const salaryParsed = parseSalary(record.salary);
const salaryType = ref<'fixed' | 'range'>(salaryParsed.type);

const form = useForm({
    salary_fixed: salaryParsed.fixed,
    salary_min: salaryParsed.min,
    salary_max: salaryParsed.max,
});
```

### Table Column Display

In the Index page, format the salary string into a human-readable PHP currency format:

```ts
{
    key: 'salary',
    label: 'Salary',
    cellClass: 'text-muted-foreground',
    cell: ({ row }) => {
        const val = (row as ResourceType).salary;
        if (!val) return '-';
        const parts = val.split('-');
        if (parts.length === 2) {
            return `₱${Number(parts[0]).toLocaleString()} - ₱${Number(parts[1]).toLocaleString()}`;
        }
        return `₱${Number(val).toLocaleString()}`;
    },
},
```

**Pitfall:** The `.toLocaleString()` in the Index column display will show commas (e.g., `₱12,000`). This is correct for display but the stored value should always be a plain number string without formatting. The model resource should return the raw string, not the formatted value.

## SeoMeta Model Notes

### Adding HasSeoMeta to a Model

Add the trait to any model that has public-facing pages needing SEO metadata:

```php
use App\Models\Concerns\HasSeoMeta;

class Career extends Model
{
    use HasSeoMeta;
}
```

No migration changes needed — the `seo_meta` table is polymorphic.

### Fallback Limitations in getSeoMeta()

The `HasSeoMeta` trait's `getSeoMeta()` method derives fallback values from model properties:

```php
'meta_title' => $this->title ?? '',
'meta_description' => $this->description ?? ($this->excerpt ?? ''),
```

This assumes the model has `title`, `description`, or `excerpt` columns. For models that lack these (e.g., Career has `description` but no `title`), the fallback `meta_title` will be empty. If a model uses a different field name (e.g., `position.name`), override `getSeoMeta()` in that model or create a custom fallback implementation.

### Resource Integration

When loading seoMeta on edit pages, eager-load the relationship in the controller:

```php
$page = Page::with('seoMeta')->findOrFail($id);
```

The JSON resource should return the meta data in the same shape as the old JSON-column approach for backward compatibility:

```php
'meta' => $this->relationLoaded('seoMeta') && $this->seoMeta
    ? $this->seoMeta->only(['meta_title', 'meta_description'])
    : ['meta_title' => '', 'meta_description' => ''],
```
