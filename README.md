# Global Kenyan — Elementor Pro Template Kit

Importable Elementor Pro templates that recreate the static HTML mockup as a dynamic WordPress site.

## Files

| File | What it is | Import where |
|---|---|---|
| `gk-loop-card.json` | Loop item template — the card used by the carousel and all grids (featured image + category badge + title) | Elementor > Templates > Saved Templates > Import |
| `gk-header.json` | Sticky header: logo, wordmark, Top 100 button, menu, search | Same, then assign in Theme Builder |
| `gk-footer.json` | Navy footer: brand blurb + Explore / Diaspora / Company link columns + copyright | Same, then assign in Theme Builder |
| `gk-homepage.json` | Homepage: category sidebar with ad slot, Kenya ni Home banner, Today's Top Picks carousel, 3 article grids | Elementor > Templates > Add New > Page > Import, or edit a page with Elementor and use the template |

## Requirements

- WordPress 6.x
- Elementor **3.16+** (templates use Flexbox Containers — enable from Elementor > Settings > Features if not already active)
- **Elementor Pro** (Theme Builder, Loop Grid, Loop Carousel, sticky header, nav menu widget)

## Import order (important)

1. Import `gk-loop-card.json` **first** — the homepage widgets reference a loop template that must exist before you can select it.
2. Import `gk-header.json`, `gk-footer.json`, `gk-homepage.json`.
3. Go to **Elementor > Tools > General** and click **Regenerate CSS & Data**.

## Post-import setup checklist

1. **Fonts:** Elementor > Site Settings > Global Fonts, or add *Outfit* from Google Fonts and set it as Primary/Headings font. Body font: Georgia (serif).
2. **Logo:** Elementor > Site Settings > Site Identity — upload the GK globe logo. Both header and footer use the Site Logo widget, so one upload updates both.
3. **Loop template:** Edit the homepage. Each **Loop Carousel** and **Loop Grid** widget will prompt "Select Template" — choose **GK Loop Card**. There are 1 carousel + 4 grids.
4. **Menu:** Appearance > Menus — create a menu (e.g. `primary`) with your pages/Shop link and assign it to the *Primary* location. The header nav-menu widget uses it, with a burger toggle on mobile.
5. **Header/Footer display conditions:** Templates > Theme Builder — open the GK header and footer, set Display Condition: **Entire Site**.
6. **Homepage:** Settings > Reading > set the page using the GK Homepage template as your front page.
7. **Categories:** create the post categories `Travel, Live, Study, Work, Participate, Do Business, Funding, Leaders` — the sidebar categories widget lists them automatically, and post cards show their category as the badge.
8. **Per-section queries:** in the carousel and each Loop Grid, open Query > Source: Posts, and filter by category/tag to control what each section shows (e.g. a `watch` category for "Global Kenyan Voices").
9. **Images:** the collage tiles in the banner and the sidebar ad use placeholder images — replace them with real photos (edit each Image widget, or drop your own images into the banner container).
10. **Links:** the Top 100 button, search icon, and footer links point to `#` — set real URLs.

## Design tokens (for Site Settings > Global Colors)

- Kenyan red: `#CE1126`
- Kenyan green: `#007A33`
- Ink / headings: `#1A1A1A`, `#1a1a2e`
- Navy (footer): `#1b1b4d`
- Gold star accent: `#f5b301`
- Lines/borders: `#e4e6ea`
- Band background: `#f5f6f7`
