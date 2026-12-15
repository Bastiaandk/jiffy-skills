# Nexus — Header Skill

> **Before any write:** if you have not fetched the main skill [`nexus-skill.md`](https://raw.githubusercontent.com/Bastiaandk/jiffy-skills/main/nexus-skills/v1.4/nexus-skill.md) in this
> conversation, fetch it now. It holds the payload shapes, value formats and working rules
> (send only changed keys, read back after every write), which this file does not repeat.

## Section: `header` — "Header (global)"
Top bar of the content column (the title bar): page title (h1), breadcrumbs, the mobile sidebar toggle and, at the far right, the student's XP pill. Global: rendered on the product, post, category, categories, search, announcements, comment and live session pages. No blocks.

### Per page: title and breadcrumbs

Favorites, Rewards and Downloads are **not separate pages**: they are tabs of the one categories page (`?favorites`, `?rewards`, `?downloads`; no parameter = Modules). The header shows the title and crumb of the active tab.

The h1 title (`*_title` fields, group Page titles) and the breadcrumb label (group Breadcrumbs & toggle) are **separate fields**. Renaming "Modules" means `categories_title` (h1) and/or `categories` (crumb) — ask which, or change both.

| Page | h1 title | Breadcrumbs (when `show_breadcrumbs` is on) |
|---|---|---|
| Product homepage | `logo_text`, or the `logo` image when `product_header` = `"logo"` | Never shown live (may show in the editor preview) |
| Post | Post title (automatic) | `home` / `categories` (link) / category title / post title |
| Comment | Same as post (the page carries the post) | Same as post |
| Category | Category title (automatic) | `home` / `categories` (link) / category title |
| Categories — Modules tab | `categories_title` | `home` / `categories` |
| Categories — Favorites tab | `favorites_title` | `home` / `favorites` |
| Categories — Rewards tab | `rewards_title` | `home` / `rewards` |
| Categories — Downloads tab | `downloads_title` | `home` / `downloads` |
| Search | `searched_title` followed by the search terms | `home` / `search` |
| Announcements | `announcements_title` | `home` / `announcements` |
| Live session | `live_session_title` | `home` / `live_session_title` |

On every page except the product homepage the theme hides the in-page post, category and search titles, because the header h1 shows them.

### Product page title
Only for the course home page: a title or your logo.
| Setting ID | Label | Type | Values / range | Default | Notes |
|---|---|---|---|---|---|
| `product_header` | Product page header | pill_tabs | `"title"` (Title), `"logo"` (Logo) | `"title"` | Product homepage only. |
| `logo_text` | Product page title | text | — | `"Nexus"` | h1 on the product homepage; also the fallback h1 on any page not listed above. Hidden when `product_header` = `"logo"`. |
| `logo` | Logo image | image_picker | suggested 360×80 | — | Blank falls back to the theme's `logo.png`. Hidden when `product_header` = `"title"`. |
| `logo_height` | Logo height | range | 15–100 px | `"40"` | Max height of the logo image. Hidden when `product_header` = `"title"`. |

### Page titles
| Setting ID | Label | Type | Values / range | Default | Notes |
|---|---|---|---|---|---|
| `categories_title` | Categories | text | — | `"Modules"` | h1 of the Modules tab. |
| `searched_title` | Search | text | — | `"Search"` | h1 on search; the search terms are appended. |
| `announcements_title` | Announcements | text | — | `"Announcements"` | h1 on announcements. |
| `live_session_title` | Live session | text | — | `"Live Session"` | h1 on the live session page. |
| `favorites_title` | Favorites | text | — | `"Favorites"` | h1 of the Favorites tab. |
| `rewards_title` | Rewards | text | — | `"Rewards"` | h1 of the Rewards tab. |
| `downloads_title` | Downloads | text | — | `"Downloads"` | h1 of the Downloads tab. |

### Breadcrumbs & toggle
| Setting ID | Label | Type | Values / range | Default | Notes |
|---|---|---|---|---|---|
| `show_breadcrumbs` | Show breadcrumbs | checkbox | — | `"true"` | Off hides breadcrumbs on every page. |
| `home` | Home text | text | — | `"Home"` | First crumb, links to the product homepage. |
| `categories` | Categories text | text | — | `"Categories"` | Crumb for the Modules tab; on post/category pages it links to the categories page. |
| `search` | Search text | text | — | `"Search"` | |
| `announcements` | Announcements text | text | — | `"Announcements"` | |
| `favorites` | Favorites text | text | — | `"Favorites"` | Favorites tab crumb. |
| `rewards` | Rewards text | text | — | `"Rewards"` | Rewards tab crumb. |
| `downloads` | Downloads text | text | — | `"Downloads"` | Downloads tab crumb. |
| `divider` | Divider | text | — | `"/"` | Shown between crumbs. |

### XP settings
The student's XP total as a pill at the far right of the title bar, on every course page (product, post, category, categories, search, announcements, comment, live session). Filled by Jiffy - XP & Levels: it stays hidden while `jiffy_xp.xp_enabled` = `"hide"` (see the xp skill). Hovering (or focusing) the pill opens a card with the level, a bar and the XP to the next level. Below 992px the pill shows the icon and the number only, without the XP label. Its look is set under "Info styling" in the group Header Styling. This is the only place for the running total besides the Rewards tab: the progress banner and the action bar have no XP setting.
| Setting ID | Label | Type | Values / range | Default | Notes |
|---|---|---|---|---|---|
| `show_xp` | XP & level | pill_tabs | `"show"`, `"hide"` | `"show"` | Hide removes the pill from every page; XP is still counted and shows on the Rewards tab and in the completion popup. |

### Header Styling
| Setting ID | Label | Type | Values / range | Default | Notes |
|---|---|---|---|---|---|
| `sticky_header` | Make header sticky | pill_tabs | `"yes"` (Yes), `"no"` (No) | `"no"` | Header sticks to the top while scrolling. |
| `background_color` | Background color | color | hex or blank | `""` | Blank uses global `sidebar_background` (Navigation background). There is no separate global header colour. |
| `text_color` | Text color | color | hex or blank | — | h1 colour on all pages. Blank: derived from `background_color` (dark → global `text_light`, light → `text_dark`); if that is blank too, derived the same way from global `sidebar_background`. |
| `title_font_size` | Title font size | range | 10–100 px | `"24"` | Desktop only; at ≤767px the h1 is fixed at 1.8em. |
| `breadcrumb_color` | Breadcrumb color | color | hex or blank | — | Linked crumbs and dividers. Blank: same chain as `text_color` (header background → global `sidebar_background`). |
| `breadcrumb_color_active` | Breadcrumb active & toggle color | color | hex or blank | — | Last (current) crumb and the mobile sidebar toggle icon. Blank: last crumb uses global `accent_color`. |
| `breadcrumbs_font_size` | Breadcrumb font size | range | 12–32 px | `"12"` | 80% of this at ≤767px. |
| `pill_button` | Create button | pill_tabs | `"true"` (Yes), `"false"` (No) | `"true"` | No: plain text in the colour of the title, no background; the XP icon keeps the XP Icon color. The other `pill_*` settings are hidden with No. |
| `pill_style` | Button style | pill_tabs | `"solid"`, `"outline"` | `"solid"` | Solid: the XP icon follows the button text. Outline: the icon keeps the XP Icon color (`jiffy_xp.xp_icon_color`). |
| `pill_size` | Button size | pill_tabs | `"small"`, `"medium"`, `"large"` | `"medium"` | |
| `pill_color` | Button color | color | hex or blank | `""` | Blank: the theme accent color. |
| `pill_gradient` | Button gradient | select | `"none"`, `"linear"` | `"none"` | Solid style only. |
| `pill_gradient_color` | Button gradient second color | color | hex or blank | `""` | Blank: an automatic lighter or darker shade of the button color. Only with `pill_gradient` = `"linear"`. |
| `pill_gradient_angle` | Button gradient angle | range | 0–360 | `"135"` | Only with `pill_gradient` = `"linear"`. |
| `pill_text_color` | Button text color | color | hex or blank | `""` | Solid style only. Blank: light or dark to match the button color. |
| `pill_radius` | Button border radius | range | 0–30 px | `"30"` | |

Four headings in this group: "Header" (`sticky_header`, `background_color`), "Page title" (`text_color`, `title_font_size`), "Breadcrumbs" (the three `breadcrumb*` styling settings, which stay visible with breadcrumbs off because the active colour also colours the mobile sidebar toggle) and "Info styling" (the `pill_*` settings). They style the XP pill and stay visible when it is hidden.

### Refresh option in preview
| Setting ID | Label | Type | Values / range | Default | Notes |
|---|---|---|---|---|---|
| `preview_refresh` | Show in preview | pill_tabs | `"show"`, `"hide"` | `"hide"` | The "Refresh preview" button at the top right when the trainer previews the course as an admin. Students never see it. Hidden by default because it lies over the XP pill. |

## Pitfalls
- "Show the XP in the banner / in the action bar" is not possible: the XP pill lives in the title bar only (`show_xp`, and the `pill_*` settings under "Info styling" in Header Styling). Points, levels and texts are in Jiffy - XP & Levels (xp skill).
- "The Refresh preview button is gone": set `preview_refresh` = `"show"`.
- "Change the Favorites/Rewards/Downloads page title" is a header setting (`*_title`), not a setting of the Jiffy - Favorites/Rewards/Downloads sections.
- Changing an h1 title does not change the matching breadcrumb, and the other way round. Post and category titles come from Kajabi content, not from header settings.
- On the live session page the breadcrumb shows the "Live session" title (`live_session_title`), like search and announcements show their own label.
- Blank colours are derived from the background, not inherited from a "header" global. To change the header background together with the sidebar, change global `sidebar_background` (preferences skill); to change only the header, set `background_color`.
- Header settings are global: there is no per-page or per-module title colour or size.
