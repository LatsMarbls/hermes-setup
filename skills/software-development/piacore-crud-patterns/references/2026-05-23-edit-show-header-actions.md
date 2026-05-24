# Edit/Show Page Header Actions Convention

Established in session 2026-05-23 after multiple corrections from the user.

## The Rule

| Actions count | Display style |
|--------------|---------------|
| 1 | Inline button |
| 2+ | Dropdown menu (`⋮` → items) |
| Create pages | Back button kept (inline) |
| Edit/Show pages | No Back button (breadcrumbs handle navigation) |

## Action Label Shortening

The user wants single-word labels wherever possible:

- `Edit Information` → `Edit`
- `Edit Device` → `Device`  
- `Contact Person` → `Contact`
- `Reset Password` → `Password`
- `Edit Content` → stays (Page Edit has only this one action)

## Implementation

**Before** (inline via `:actions` prop):
```vue
<DataHeader :actions="headerActions">
```

**After** (via `#actions` slot + DropdownMenu for 2+ actions):
```vue
<DataHeader>
    <template #actions>
        <DropdownMenu>
            <DropdownMenuTrigger as-child>
                <Button variant="outline" size="sm">
                    <MoreHorizontal class="size-4" />
                </Button>
            </DropdownMenuTrigger>
            <DropdownMenuContent align="end" class="min-w-40">
                <DropdownMenuItem v-for="action in headerActions" @click="action.onClick">
                    <component :is="action.icon" class="mr-2 size-4" />
                    {{ action.label }}
                </DropdownMenuItem>
            </DropdownMenuContent>
        </DropdownMenu>
    </template>
</DataHeader>
```

For 1 action, just render the inline button directly without dropdown wrapper:
```vue
<template #actions>
    <Button variant="default" size="sm" @click="isEditing = true">
        <Pencil class="mr-1.5 size-4" />
        Edit Content
    </Button>
</template>
```

## Pages Toggle Column

The Pages Index has a separate `Toggle` column using a native `role="switch"` button (not the shadcn-vue Switch which had unreliable checked state in `h()` render functions). The original `Status` DataBadge column is kept alongside it.

Column order: Title → Template → Status (DataBadge) → Created → Toggle (switch) → Actions

## Career Salary Display

Salary stored as string `"15000"` or `"12000-15000"`. Frontend parses on load, formats display as `₱15,000` or `₱12,000 - ₱15,000`.
