# SEO Meta Architecture

## Effective Meta Fields (Research-Backed)

Based on Google Search Central, Open Graph Protocol (ogp.me), and Twitter Cards documentation. These are the fields that actually matter for a typical Laravel CMS or job board:

| Field | Source | Purpose | Example |
|-------|--------|---------|---------|
| `meta_title` | Google Search Central | `<title>` tag — primary ranking signal, shown in SERP as clickable headline | `"About Us — HRIS"` |
| `meta_description` | Google Search Central | `<meta name="description">` — 150-160 char snippet below title in SERP, drives click-through rate | `"HRIS is a complete HR management platform for Philippine companies."` |
| `og:title` | Open Graph Protocol | Title when shared on Facebook, LinkedIn, Discord — often same as meta_title | |
| `og:description` | Open Graph Protocol | Description in social share cards | |
| `og:image` | Open Graph Protocol | 1200×630 px image in social share cards. **Missing OG tags cause social platforms to guess** — often picking wrong images/text. | URL to image |

### Fields explicitly NOT needed

| Field | Why dropped |
|-------|------------|
| `canonical_url` | Only matters if same content is at multiple URLs (rare for basic CMS) |
| `robots` | `index,follow` is the default for every public page — managing it per-page is overkill |
| `og:type` | Barely affects preview rendering — `website` is correct for 99% of pages |
| `twitter:card` | Twitter reads `og:image` by default — separate config is redundant |
| `meta_keywords` | **Dead for ranking since 2009.** Not worth the UI complexity. |

**Key research findings:**
- meta_description is NOT a direct ranking factor but directly influences **click-through rate**, which affects rankings
- og:image should be 1200×630px (1.91:1 ratio) for optimal display on Facebook/LinkedIn
- Missing OG tags cause social platforms to guess the content (often wrong — they pick random images/text)
- The best SEO investment per-page is: a good meta_title + meta_description + ensuring the keyword appears in headings and body content

## Polymorphic SeoMeta Model

### When to Use

Instead of storing SEO data as a JSON column on each model (e.g., `pages.meta`), extract it to a separate `seo_meta` table with a polymorphic relationship. This keeps the main table clean and allows any model type (Page, Career, etc.) to have SEO meta without schema changes.

### Migration

```php
Schema::create('seo_meta', function (Blueprint $table) {
    $table->id();
    $table->morphs('metaable');
    $table->string('meta_title')->nullable();
    $table->text('meta_description')->nullable();
    $table->string('og_title')->nullable();
    $table->text('og_description')->nullable();
    $table->string('og_image')->nullable();
    $table->timestamps();
    $table->unique(['metaable_id', 'metaable_type']);
});
```

### Model

```php
class SeoMeta extends Model
{
    protected $fillable = [
        'meta_title', 'meta_description',
        'og_title', 'og_description', 'og_image',
    ];

    public function metaable(): MorphTo
    {
        return $this->morphTo();
    }
}
```

### HasSeoMeta Trait

```php
trait HasSeoMeta
{
    public function seoMeta(): MorphOne
    {
        return $this->morphOne(SeoMeta::class, 'metaable');
    }

    public function getSeoMeta(): array
    {
        $meta = $this->seoMeta;
        if (! $meta) {
            return [
                'meta_title' => $this->title ?? '',
                'meta_description' => $this->description ?? '',
                'og_title' => '',
                'og_description' => '',
                'og_image' => '',
            ];
        }
        return $meta->only([
            'meta_title', 'meta_description',
            'og_title', 'og_description', 'og_image',
        ]);
    }
}
```

### Models That SHOULD vs SHOULD NOT use HasSeoMeta

| Model | HasSeoMeta? | Why |
|-------|-------------|-----|
| Page | ✅ | Public CMS pages — searchable & shareable |
| Career | ✅ | Public job postings — candidates find these via search |
| Application | ❌ | Private job applications — SEO meta has no purpose here |

### Saving via Service Layer

In the service's `update()` or `store()` method, sync seoMeta after saving the main record:

```php
protected function syncSeoMeta(Model $record, array $data): void
{
    $metaPayload = $data['meta'] ?? null;
    if (! $metaPayload || ! is_array($metaPayload)) return;

    $seoFields = ['meta_title', 'meta_description', 'og_title', 'og_description', 'og_image'];
    $seoData = [];
    foreach ($seoFields as $field) {
        if (array_key_exists($field, $metaPayload)) {
            $seoData[$field] = $metaPayload[$field];
        }
    }
    if (empty($seoData)) return;

    $record->seoMeta()->updateOrCreate(
        ['metaable_id' => $record->id, 'metaable_type' => get_class($record)],
        $seoData
    );
}
```

For Career (where meta fields are flat form fields, not nested `meta.`): same approach but read from top-level keys `$data['meta_title']`, `$data['meta_description']`.

### Resource Transformation

```php
'meta' => $this->relationLoaded('seoMeta') && $this->seoMeta
    ? $this->seoMeta->only(['meta_title', 'meta_description'])
    : ['meta_title' => '', 'meta_description' => ''],
```

Also expose the full fields on CareerEditResource for the edit form:
```php
'meta_title' => $this->seoMeta?->meta_title,
'meta_description' => $this->seoMeta?->meta_description,
'og_title' => $this->seoMeta?->og_title,
'og_description' => $this->seoMeta?->og_description,
'og_image' => $this->seoMeta?->og_image,
```

### Migration from JSON Column

If migrating from a model that had SEO meta as a JSON column (e.g., `pages.meta`):

1. Create the `seo_meta` migration
2. Remove `'meta'` from the model's `$fillable` and `$casts`
3. Create the `HasSeoMeta` trait
4. Data migration to transfer existing JSON:
```php
Page::whereNotNull('meta')->each(fn ($page) => {
    $decoded = json_decode($page->getRawOriginal('meta'), true);
    if ($decoded) {
        $page->seoMeta()->create([
            'meta_title' => $decoded['meta_title'] ?? null,
            'meta_description' => $decoded['meta_description'] ?? null,
        ]);
    }
});
```
5. Update resource, service, controller

## Public API Endpoint

### Controller: Return JSON

```php
class CmsPageController extends Controller
{
    public function show(string $slug)
    {
        $page = Page::published()->with('seoMeta')
            ->where('slug', $slug)->firstOrFail();
        $footer = Page::where('slug', '_footer')->first();

        return response()->json([
            'page' => [
                'id' => $page->id,
                'title' => $page->title,
                'slug' => $page->slug,
                'content' => $page->content ?? [],
                'meta' => $page->getSeoMeta(),
            ],
            'footer' => $footer?->content ?? [],
            'template' => $template['component'] ?? null,
        ]);
    }
}
```

### Route: Outside auth/API key middleware

```php
// routes/api.php
Route::prefix('v1/pages')
    ->name('api.v1.pages.')
    ->controller(CmsPageController::class)
    ->group(fn () => Route::get('/{slug}', 'show')->name('show'));

// Then the auth-guarded routes
Route::prefix('v1')->middleware('valid.api.key')->group(base_path('routes/api/v1.php'));
```

## Salary Field Pattern (Careers)

When a Career/Job model needs a salary field with Fixed/Range support:

**Storage:** Single nullable string column (`$table->string('salary')->nullable()`)
- Fixed: `"15000"`
- Range: `"12000-15000"`
- Empty: `null`

**Frontend UI pattern (Vue):**
- Toggle button group: **Fixed** | **Range** | **Clear**
- Fixed mode: one `<Input type="number">` for the amount
- Range mode: two `<Input type="number">` inputs (Min, Max)
- On submit: format and store in `form.salary`
- On load: `val.split('-')` — if 2 parts, range mode; else fixed mode

**Display:**
- `"15000"` → `₱15,000`
- `"12000-15000"` → `₱12,000 - ₱15,000`
- `null` → `-`
