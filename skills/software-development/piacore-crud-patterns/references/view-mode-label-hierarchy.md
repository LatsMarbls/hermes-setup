# View Mode Label Hierarchy

Established 2026-05-23 after user corrected the display format across all edit/show pages.

## The Problem

In view mode (when not editing), `<Label>` components and `<div class="py-1 text-sm">` values looked identical — same size, same weight, same color. Both rendered as paragraph-style text with no visual hierarchy.

## The Fix

Replace every `<Label>Text</Label>` + `<div class="py-1 text-sm">value</div>` block in view mode with:

```html
<p class="text-xs font-medium text-muted-foreground mb-1">Text</p>
<p class="text-sm">{{ value }}</p>
```

Label: `text-xs font-medium text-muted-foreground` — acts as a descriptor annotation  
Value: `text-sm` — the main readable content  
The `mb-1` gives a small gap between label and value.

## Files Changed

All 10 edit/show pages across the project:

- Career Edit
- Employee Edit
- Holiday Edit
- KPI Edit
- Settings KPI Edit
- Performance Review Edit
- Page Edit (uses ViewFields component — already had correct hierarchy)
- Application Show
- Payroll Show
- Request Show

## Pattern File (ViewFields.vue)

The ViewFields component for CMS pages already had the correct hierarchy from the start:
- Labels: `text-xs font-medium text-muted-foreground uppercase tracking-wider`
- Values: `text-sm`

This was already correct and needed no changes.

## Edge Cases

- **Salary display** (Career): function call `formatSalaryDisplay(careerData?.salary)` wrapped in `<p class="text-sm">`
- **SEO meta subfields**: inline sub-labels use `text-xs text-muted-foreground` span inside a `text-sm` paragraph
- **Repeater items**: labels stay uppercase `tracking-wider`, values rendered as cards in a grid
- **Show pages with no edit mode**: Apply same pattern globally — `<Label class="text-muted-foreground">` also gets replaced
