# SEO Meta Fields — Research Summary

Based on Google Search Central docs and Open Graph protocol. Captured during 2026-05-23 session.

## Fields That Matter

| Field | Source | Purpose | Why keep |
|-------|--------|---------|----------|
| `meta_title` | Google Search Central | Title in search results | Strongest on-page ranking signal. Google uses it as the clickable headline. Keep under 60 chars. |
| `meta_description` | Google Search Central | Snippet below title | Doesn't directly rank but drives CTR. 150-160 chars. Google may auto-generate if missing. |
| `og:title` | Open Graph Protocol | Social share title (FB/LinkedIn) | Overrides meta_title when shared. Falls back to meta_title if empty. |
| `og:description` | Open Graph Protocol | Social share description | Overrides meta_description for social cards. |
| `og:image` | Open Graph Protocol | Share preview image | 1200×630 recommended. Required for rich link previews on Facebook/LinkedIn. |

## Fields Explicitly Excluded

| Field | Why excluded |
|-------|-------------|
| `keywords` | Google dropped <meta keywords> in 2009 due to spam. Bing/Yahoo also ignore it. No search engine uses it for ranking. |
| `robots` | Only useful if you want to NOINDEX a page. For CMS pages you're managing, they should always be indexable. Added complexity for zero value. |
| `canonical_url` | Prevents duplicate content issues. Only matters if the same content lives at multiple URLs. Irrelevant for this project's setup. |
| `og:type` | Tells platforms if it's a website, article, profile, etc. Barely affects how previews render. Not worth a form field. |
| `twitter_card` | Controls Twitter card layout (summary vs summary_large_image). Only needed if sharing on Twitter/X. Not worth the field for internal tools. |

## Sources

- [Google Search Central — How to Write Meta Descriptions](https://developers.google.com/search/docs/appearance/snippet)
- [The Open Graph Protocol](https://ogp.me/)
