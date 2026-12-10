# Nexus — Collections Skill

> **Before any write:** if you have not fetched the main skill [`nexus-skill.md`](https://raw.githubusercontent.com/Bastiaandk/jiffy-skills/main/nexus-skills/v1.4/nexus-skill.md) in this
> conversation, fetch it now. It holds the payload shapes, value formats and working rules
> (send only changed keys, read back after every write), which this file does not repeat.

## Section: `jiffy_collections` — "Dashboard - Collections"
Product homepage only. A stack of configurable collections: each `collection_banner` block is one
collection with its own content source, style and styling. Collection settings are **block-level**;
the section holds the outer margins and, from 1.4.0, the **Collection filter** (a bar above the
collections that lets a student show one group of collections, or everything from a group onward). Cards are filled client-side from the outline data cache
(`NexusDataCache`), so a collection depends on the sidebar outline markup being in the page.

### Desktop Layout
| Setting ID | Label | Type | Values / range | Default | Notes |
|---|---|---|---|---|---|
| `background_gradient` | Gradient | select | `"none"`, `"linear"` | `"none"` | A linear gradient on top of the collection background. With a gradient the slider edges fade with a mask, like a collection without own colour. |
| `background_gradient_color` | Gradient second color | color | hex or `""` | `""` | Blank: an automatic lighter (dark base) or darker (light base) shade. Hidden when the gradient is `"none"`. |
| `background_gradient_angle` | Gradient angle | range | 0–360 | `"135"` | Hidden when the gradient is `"none"`. |
| `margin_desktop` | Outside spacing all collections | spacer | px | placeholder 10/10/10/10 | Margin around the whole section. Blank side = 10. |

### Mobile Layout
| Setting ID | Label | Type | Values / range | Default | Notes |
|---|---|---|---|---|---|
| `margin_mobile` | Outside spacing all collections | spacer | px | placeholder 10/10/10/10 | ≤767px. Blank side = 10. |

### Collection filter (since 1.4.0)
Section level; on a theme below 1.4.0 these settings do not exist, do not write them. The bar renders above all collections and lists the distinct **Filter titles** of the
collection blocks (`filter_title`, see the block table) in block order, first appearance wins. A
collection without a title never gets a button and is always shown. The student's choice is kept in
`localStorage` (`nexus-filter-v1-{productId}-{memberId}`) and applied before the collections paint;
Display Conditions still apply underneath. **The bar needs at least two titles**; with fewer it renders
nothing (the editor shows a note). Everything below `filter_mode` is hidden while it is `off`.

| Setting ID | Label | Type | Values / range | Default | Notes |
|---|---|---|---|---|---|
| `filter_mode` | Filter | select | `"off"` (Off), `"only"` (Show only), `"from"` (From here on) | `"off"` | `only`: the chosen group alone. `from`: the chosen group and every later one; earlier groups hide and their buttons dim. Default state for a student is always "All". |
| `filter_style` | Style | pill_tabs | `"tabs"` (Tabs), `"buttons"` (Buttons), `"dropdown"` (Dropdown) | `"tabs"` | Mobile uses the same style; tabs and buttons become one line that scrolls sideways. |
| `filter_all_text` | "All" button text | text | | `"All"` | Tabs/Buttons: empty = no All button (a second click on the active button shows everything). Dropdown: always its first option, the way back to everything; empty shows "All". Shown dimmed while nothing is chosen. |
| `filter_align` | Alignment | align | `left` / `center` / `right` | `left` | |
| `filter_sticky` | Make filter sticky | pill_tabs | `"yes"` / `"no"` | `"no"` | Sticks under the sticky header (`--nexus-header-offset`), same construction as the post action bar. |
| `filter_remember` | Remember choice | pill_tabs | `"yes"` / `"no"` / `"auto"` | `"yes"` | `no`: every visit starts at "All", nothing is stored. `auto`: after the collections load, Nexus selects the first group (button order) that still has an unfinished lesson or module card, or "All" when everything is finished; the result is stored for the next visit's first paint. A manual choice holds for the browser session (sessionStorage), the next visit is automatic again. |
| `filter_font_size` | Font size | range | 12–20 px | `"14"` | Buttons and dropdown. |
| `filter_radius` | Button border radius | range | 0–30 | `"20"` | Buttons and dropdown; tabs keep fixed top corners. |
| `filter_active_bg` | Active color | color | hex, blank | `""` | Blank = theme accent colour (`settings.accent_color`). Buttons: fill; Tabs: underline. |
| `filter_active_gradient` | Active gradient | select | `"none"`, `"linear"` | `"none"` | Buttons only (hidden for tabs/dropdown). Fills the active button with a linear gradient from the active colour. |
| `filter_active_gradient_color` | Active gradient second color | color | hex, blank | `""` | Blank = an automatic lighter or darker shade of the active colour. Hidden while `filter_active_gradient` = none. |
| `filter_active_gradient_angle` | Active gradient angle | range | 0–360 | `"135"` | Hidden while `filter_active_gradient` = none. |
| `filter_active_text` | Active text color | color | hex, blank | `""` | Buttons only (hidden for tabs/dropdown). Blank = light or dark to match the active colour. |
| `filter_bg` | Button color | color | hex, blank | `""` | Blank = transparent. Inactive buttons, tabs and the dropdown. Tabs with a colour (or a gradient) get an outline on top and sides; the underline stays the active marker. |
| `filter_gradient` | Button gradient | select | `"none"`, `"linear"` | `"none"` | All styles: buttons, tabs and the dropdown (under its arrow). Without `filter_bg` the gradient runs on the page colour. A gradient button dims a little on hover. |
| `filter_gradient_color` | Button gradient second color | color | hex, blank | `""` | Blank = an automatic lighter or darker shade of the button colour. Hidden while `filter_gradient` = none. |
| `filter_gradient_angle` | Button gradient angle | range | 0–360 | `"135"` | Hidden while `filter_gradient` = none. |
| `filter_text` | Button text color | color | hex, blank | `""` | Blank = light or dark to match `filter_bg` when set, else the page text colour. Lines (button border, tab outline and baseline) follow this setting or the page text colour, never the automatic text. |
| `filter_spacing` | Spacing below filter | range | 0–40 px | `"16"` | |

### Block: `collection_banner` — "Collection"

**Name the block.** In the editor's block list every collection is called "Collection" by default, so a
trainer sees a list of identical names. The name is the block's `name`, next to `type` and `settings`
(not a setting). A block you add gets a clear name right away. For an existing block that is still
called "Collection", propose a name and set it when the trainer agrees; never rename a block the trainer
named. Take the heading text when there is one ("Continue where you left off"), otherwise the content
and style ("Favorites - grid", "Outline - slider"). Keep it short.

#### Ungrouped (block elements)
| Setting ID | Label | Type | Values / range | Default | Notes |
|---|---|---|---|---|---|
| `collection_content` | Collection content | select | `"demo"` (Demo), `"outline"` (Outline: lessons), `"outline_categories"` (Outline: category cards), `"category"` (Selected: categories), `"highlights"` (Selected: lessons (highlights)), `"favorites"` (Personal: favorites), `"continue_watching"` (Personal: continue watching), `"replay"` (Personal: replay (random)) | `"demo"` | What the collection shows. See content matrix below. |
| `collection_type` | Collection style | select | `"sliderbanner"` (Slider: banner), `"slider3"` (Slider: 3 posts), `"slider4"` (Slider: 4 posts), `"lines"` (Grid: post lines), `"grid2"` (Grid: 2 posts), `"grid3"` (Grid: 3 posts), `"grid4"` (Grid: 4 posts) | `"sliderbanner"` | Layout. Decides which styling settings apply; see style matrix. 1.3 has no `sliderfocus` (see Pitfalls). |
| `hashtags` | Filter post body on | text | hashtags, comma or space separated | `"#hashtag1, #hashtag2"` | Highlights only: includes every post whose body contains one of the tags (exact text, including the `#`). Found through the product search, then filtered on the exact tag. The search ignores the `#` and other special characters and matches the start of a word (`#light` also returns "lighthouse" and "lighting"), and only the first 100 lessons it returns are checked (2 search pages). So make each tag unique and long (`#light2intro`, not `#light`), without a dash, and never the start of another tag: a collection on `#intro` also shows lessons tagged `#intro2`. With a short or ordinary tag lessons beyond those 100 are not found, silently — list such lessons in `lesson_ids` as `categoryId/postId` instead. Hidden unless `collection_content` = `highlights`. |
| `lesson_ids` | Add post IDs | text | post IDs, comma or space separated | `""` | Highlights only; combined with `hashtags` (a post matching either is shown). Write each as `categoryId/postId` (since 1.4.0): only those lesson pages are loaded, one request per lesson. A plain post ID is looked up in the background cache only (slow or incomplete on very large courses). Hidden unless `collection_content` = `highlights`. |
| `category_id` | Add category IDs | text | category IDs, comma or space separated (normalised to commas) | `""` | `category` only. Main or subcategory IDs; shown in the order entered. Hidden unless `collection_content` = `category`. |
| `max_posts` | Max posts in a row | range | 1–100 | `"16"` | Cap on cards. For `outline` the cap is **per category row**. Hidden when `collection_content` = `outline_categories`. |
| `outline_paginate_count` | Max rows per page | range | 4–16 | `"8"` | `outline` only: categories (rows) per page; more pages get theme pagination. Blank = 8. Hidden when `collection_content` = `replay`, `continue_watching`, `demo`, `favorites`; shown but ignored for `category`, `highlights` and `outline_categories`. |
| `show_finished` | Finished posts & categories | pill_tabs | `"show"` (Show), `"hide"` (Hide) | `"show"` | `hide` drops completed posts and fully completed (sub)categories; for `outline_categories` it drops completed top-level categories. Always forced to show in the editor. Hidden when `collection_content` = `replay`, `continue_watching`, `demo`, `favorites` (but still read — see Pitfalls). |
| `lesson_navigation` | Next / previous lesson | pill_tabs | `"outline"` (Outline), `"collection"` (This collection) | `"outline"` | Since 1.4.0. `collection`: a lesson opened from this collection gets Previous / Next (Post - Action Bar), the Next button of the completion popups and Up next along this collection instead of the outline. The list is taken at the click: card order, not cut by `max_posts`, locked and dripping lessons left out, finished lessons left out only with `show_finished` = hide. After the last lesson Next goes to the first unfinished lesson of the course; Previous is hidden on the first. A click in another collection or the sidebar ends it. Use for learning routes (a bonus series, a week); leave `outline` on Favorites and Continue watching. Hidden for `outline` and `outline_categories`. |
| `show_two` | Mobile posts per row | pill_tabs | `"one"` (1), `"two"` (2) | `"two"` | ≤767px. Hidden when `collection_type` = `lines`, `slider3`, `slider4`, `sliderbanner`. |
| `heading` | Collection heading | rich_text | HTML | `"<h4>Collection Title</h4>"` | Title above the collection. |
| `filter_title` | Filter title | text | one or more titles, comma separated | `""` | Since 1.4.0; Collection filter only (section setting `filter_mode`). The button text for this collection; same title on several blocks = one button. Empty = no button, always shown. Matching is case- and spacing-insensitive (`Level 3` = `level 3`); titles of several words work, quotes, backslashes and `<` `>` are ignored in the match. |

#### Display Conditions
| Setting ID | Label | Type | Values / range | Default | Notes |
|---|---|---|---|---|---|
| `visibility` | Visibility | pill_tabs | `"show"` (Show), `"conditional"` (Conditional) | `"show"` | `conditional` enables the trigger below. In the editor the block always shows, with an info line. |
| `visibility_action` | When condition is met | pill_tabs | `"show"` (Show), `"hide"` (Hide) | `"show"` | Hidden when `visibility` = `show`. |
| `visibility_trigger` | Trigger | select | `"offer"` (Offer), `"category"` (Category completed), `"post"` (Post completed), `"date"` (Date period, since 1.4.0), `"level"` (Level reached, since 1.4.0) | `"offer"` | Hidden when `visibility` = `show`. |
| `visibility_offer` | Select offer | offer | numeric offer ID | `""` | Condition = student owns the offer. Hidden unless conditional + trigger `offer`. |
| `visibility_categories` | Category IDs | text | IDs, **comma**-separated | `""` | All must be completed (top-level or direct subcategories). Hidden unless conditional + trigger `category`. |
| `visibility_posts` | Post IDs | text | IDs, **comma**-separated | `""` | All must be completed; checked client-side from the cache. Hidden unless conditional + trigger `post`. |
| `visibility_date_start` | Start date | text | date, write `YYYY-MM-DD` | `""` | Since 1.4.0; trigger `date`. Checked server-side against today in **UTC** (switches at midnight UTC). Blank = no start ("until"). Kajabi also reads `01-12-2026` (day first) and `December 1, 2026`, but write ISO: `03-04-2027` is read as 3 April. An unreadable date hides a Show block and shows a red editor note. Hidden unless trigger `date`. |
| `visibility_date_end` | End date | text | date, write `YYYY-MM-DD` | `""` | Since 1.4.0; trigger `date`. Inclusive. Blank = no end ("from"). Both blank = condition never met (red editor note). Hidden unless trigger `date`. |
| `visibility_level` | Level | range | 1–10 | `"2"` | Since 1.4.0; trigger `level`. Met from this level on: level N is the Nth step of the XP ladder as numbered on the Rewards tab (1 = start level, incl. the automatic base level). Checked in the browser by `nexus-xp.js`: a "show" block arrives hidden. Needs XP & Levels on (Jiffy - XP & Levels): without it a "show" block never shows and a "hide" block always shows; the editor note says "XP & Levels is off" in red, or names the level ("= Achiever (300 XP)"). Hidden unless trigger `level`. |

#### Outline Title Styling
All four hidden unless `collection_content` = `outline` or `outline_categories`. They only affect `outline` (the category title above each row); on `outline_categories` they do nothing.

| Setting ID | Label | Type | Values / range | Default | Notes |
|---|---|---|---|---|---|
| `outline_title_show` | Show category titles | pill_tabs | `"show"` (Show), `"hide"` (Hide) | `"show"` | |
| `outline_title_font_size` | Title font size | range | 12–32 px | `"20"` | Blank = 20. |
| `outline_title_bold` | Bold title | pill_tabs | `"bold"` (Bold), `"regular"` (Regular) | `"bold"` | |
| `outline_title_color` | Title color | color | hex or `""` | `""` | Blank = automatic light/dark heading colour. |

#### Card Styling
| Setting ID | Label | Type | Values / range | Default | Notes |
|---|---|---|---|---|---|
| `banner_auto_scroll` | Auto-scroll banner | pill_tabs | `"scroll"` (Scroll), `"no-scroll"` (No scroll) | `"scroll"` | sliderbanner only (all `banner_*` + `show_banner_dots`: hidden unless `collection_type` = `sliderbanner`). |
| `show_banner_dots` | Pagination dots | pill_tabs | `"show"` (Show), `"hide"` (Hide) | `"show"` | No dots with ≤1 card. |
| `banner_height` | Banner height (320px) | range | 200–600 px, step 10 | `"320"` | Half height on mobile. |
| `banner_image_position` | Vertical alignment (33%) | range | 0–100 (%) | `"25"` | Vertical `object-position` of the image. |
| `banner_blur` | Background image blur | range | 0–20 px | `"10"` | Blur of the image behind the text. |
| `banner_dots_color` | Pagination dots color | color | hex | `"#999999"` | |
| `show_focus_title` | Focus title | pill_tabs | `"show"`, `"hide"` | `"show"` | Belongs to the focus slider, which 1.4 does not offer: all `show_focus_*` / `focus_*` are hidden in the editor for every style. Not used. |
| `show_focus_description` | Focus description | pill_tabs | `"show"`, `"hide"` | `"show"` | Gates **category-card** descriptions in every style (see Pitfalls). |
| `show_focus_description_mobile` | Focus description on mobile | pill_tabs | `"show"`, `"hide"` | `"hide"` | Also hidden when `show_focus_description` = `hide`. Also read by sliderbanner. |
| `show_focus_border` | Focus border | pill_tabs | `"show"`, `"hide"` | `"show"` | Read by sliderbanner: draws the `item_border_*` border on its cards. |
| `show_focus_post_info` | Focus post info | pill_tabs | `"show"`, `"hide"` | `"show"` | Also read by sliderbanner. |
| `focus_text_display` | Focus Text Display | select | `"always"` (Always visible), `"hover"` (Show on hover) | `"always"` | Also read by sliderbanner. |
| `focus_title_font_size` | Title font size | range | 12–32 px | `"22"` | Not used (focus slider only). |
| `focus_body_font_size` | Description font size | range | 10–20 px | `"14"` | Not used (focus slider only). |
| `text_placement` | Text placement | select | `"hover"` (Show on hover), `"on_image"` (Show on image), `"below"` (Below image) | `"on_image"` | Hover: on touch screens and phones the text sits below the image. Blank = `on_image`. Hidden when `collection_type` = `lines`, `sliderbanner`. |
| `text_align` | Text alignment | align | `"left"`, `"center"`, `"right"` | `"left"` | Blank = left. |
| `show_title` | Title | pill_tabs | `"show"`, `"hide"` | `"show"` | Card titles. |
| `show_preview_border` | Preview border | pill_tabs | `"show"`, `"hide"` | `"hide"` | Focus slider only: hidden in the editor for every style in 1.4. Not used. |
| `show_preview_post_info` | Preview post info | pill_tabs | `"show"`, `"hide"` | `"hide"` | Not used (focus slider only). |
| `preview_text_display` | Preview Text Display | select | `"always"` (Always visible), `"hover"` (Show on hover) | `"hover"` | Not used (focus slider only). |
| `title_font_size` | Title font size | range | 10–32 px | `"14"` | Blank = 18. |
| `title_bold` | Title bold | pill_tabs | `"bold"` (Bold), `"normal"` (Normal) | `"bold"` | |
| `title_font_size_mobile` | Title font size (mobile) | range | 6–32 px | `"12"` | ≤991px. Blank = 12. |
| `title_bold_mobile` | Title bold (mobile) | pill_tabs | `"bold"`, `"normal"` | `"normal"` | ≤991px. |
| `show_description` | Description | pill_tabs | `"show"`, `"hide"` | `"hide"` | Post descriptions (body excerpt). |
| `show_description_mobile` | Description (mobile) | pill_tabs | `"show"`, `"hide"` | `"hide"` | ≤767px; can only hide what desktop shows. Hidden when `show_description` = `hide`. |
| `body_font_size` | Description font size | range | 10–20 px | `"12"` | Blank = 13–14 depending on style. |
| `truncate` | Truncate description | text | number of characters | `""` | Blank = 100 (200 for sliderbanner). |
| `show_duration` | Post info: duration | pill_tabs | `"show"`, `"hide"` | `"show"` | On category cards: lesson count. |
| `show_favorite` | Post info: favorite | pill_tabs | `"show"`, `"hide"` | `"show"` | |
| `show_completed` | Post info: completed | pill_tabs | `"show"`, `"hide"` | `"show"` | |
| `show_post_info_mobile` | Post info (mobile) | pill_tabs | `"show"`, `"hide"` | `"hide"` | ≤991px. |
| `show_progress_bar` | Progress bar | pill_tabs | `"show"`, `"hide"` | `"hide"` | Bar on the image of partly watched posts (0–100% exclusive). Hidden when `collection_type` = `sliderbanner`. |
| `progress_bar_color` | Progress bar color | color | hex | `"#ffffff"` | Hidden when sliderbanner or `show_progress_bar` = `hide`. |
| `show_hover_animation` | Hover animation | pill_tabs | `"show"` (Show), `"hide"` (Off) | `"show"` | Scale-up on hover (grid, slider3/4; no scale on `lines`). Hidden when `collection_type` = `sliderbanner`. |
| `show_card_shadow` | Card shadow | pill_tabs | `"show"`, `"hide"` | `"show"` | |
| `item_background_color` | Card background color | color | hex or `""` | `"#000000"` | Blank = theme page background. |
| `text_color` | Card text color | color | hex or `""` | `""` | Blank = automatic light/dark text based on card background. |
| `item_border_type` | Border type | select | `"none"`, `"solid"`, `"dotted"`, `"dashed"`, `"double"`, `"ridge"` | `"none"` | Blank = `solid`. |
| `item_border_width` | Border width | range | 0–50 px | — | Blank = 1 (sliderbanner 0). |
| `item_border_color` | Border color | color | hex or `""` | — | Blank = `#cccccc`. |
| `item_border_radius` | Border radius | range | 0–100 px | `"10"` | |
| `padding_text` | Inner spacing text | spacer | px | placeholder 10/10/10/10 | Padding around card text. Blank side = 10 (20 on sliderbanner). |

#### Collection Background
| Setting ID | Label | Type | Values / range | Default | Notes |
|---|---|---|---|---|---|
| `background_color` | Background color | color | hex or `""` | `""` | Box around the whole collection. Blank = transparent. |
| `show_shadow` | Section shadow | pill_tabs | `"show"`, `"hide"` | `"hide"` | |
| `border_type` | Border type | select | `"none"`, `"solid"`, `"dotted"`, `"dashed"`, `"double"`, `"ridge"` | `"none"` | |
| `border_width` | Border width | range | 0–50 px | `"1"` | Blank = 4. |
| `border_color` | Border color | color | hex or `""` | `"#cccccc"` | Blank = black. |
| `border_radius` | Border radius | range | 0–100 px | `"4"` | Blank = 4. |

#### Collection Styling
| Setting ID | Label | Type | Values / range | Default | Notes |
|---|---|---|---|---|---|
| `item_spacing` | Spacing between cards on desktop | range | 0–30 px | `"15"` | |
| `item_spacing_mobile` | Spacing between cards on mobile | range | 0–30 px | `"10"` | Blank = `item_spacing`. |
| `padding_desktop` | Inside spacing | spacer | px | placeholder 10/10/10/10 | Padding inside the collection box. Blank side = 10. |

### Content matrix — filter fields per `collection_content`
| Value | Shows | `category_id` | `hashtags` / `lesson_ids` | `max_posts` | `outline_paginate_count` | `show_finished` | Outline Title Styling |
|---|---|---|---|---|---|---|---|
| `demo` | All posts in outline order | — | — | yes | — | hidden* | — |
| `outline` | One row per top-level category: its posts, then subcategories as cards. **Max one per page.** | — | — | per row | yes | yes | yes |
| `outline_categories` | One card per top-level category (rendered server-side) | — | — | — | — | yes | — |
| `category` | Posts of the listed categories, then their subcategories as cards | yes | — | yes | — | yes | — |
| `highlights` | Posts matching a listed post ID or a hashtag in the body, in outline order | — | yes | yes | — | yes | — |
| `favorites` | Posts the student favourited | — | — | yes | — | hidden* | — |
| `continue_watching` | Started, not completed posts | — | — | yes | — | hidden* | — |
| `replay` | Completed posts, shuffled once per day (seeded per collection), then cut at `max_posts` | — | — | yes | — | hidden* | — |

\* hidden in the editor, but a saved `hide` is still applied — see Pitfalls.

### Style matrix — setting groups per `collection_type`
| Settings | sliderbanner | slider3 / slider4 | lines | grid2–4 |
|---|---|---|---|---|
| `banner_*`, `show_banner_dots` | yes | — | — | — |
| `show_focus_*`, `focus_*` | read, hidden** | — | — | — |
| `text_placement` | — | yes | — | yes |
| `show_progress_bar`, `progress_bar_color`, `show_hover_animation` | — | yes | yes | yes |
| `show_two` | — | — | — | yes |
| Other Card Styling, Collection Background, Collection Styling | yes | yes | yes | yes |

\*\* sliderbanner reads `show_focus_border`, `show_focus_post_info`, `focus_text_display`, `show_focus_description_mobile` and `show_focus_description` even though the editor hides them.

### Example — add a collection block
Send the complete `block_order` (existing IDs from `get_theme_content` plus the new one); mirror it in `blockOrder` if the saved data has one.

```json
{"sections": {"jiffy_collections": {
  "blocks": {"1759920000001": {"type": "collection_banner", "name": "Continue where you left off", "settings": {
    "heading": "<h4>Continue where you left off</h4>",
    "collection_content": "continue_watching",
    "collection_type": "slider3",
    "max_posts": "12",
    "show_finished": "show",
    "show_progress_bar": "show"
  }}},
  "block_order": ["<existing_id_1>", "<existing_id_2>", "1759920000001"]
}}}
```

## Pitfalls
- **Highlights show open lessons only.** A lesson in a locked or scheduled (drip) module is left out, for hashtags and for `categoryId/postId`, until its module opens; a collection with only such lessons hides entirely. Hashtag lessons appear in outline order (inside a module the student has not loaded yet on a very large course: search order). A hashtag added to a lesson can take a day to show for students who already loaded that hashtag.
- **Locked modules in `outline`** show at most `max_posts` locked cards, or 50 when `max_posts` is `"0"`.
- **Very large courses** (above 6,000 lessons or 250 category pages, or one that does not fit in the browser's storage): only the modules the student has opened are in the cache. `favorites`, `replay` and `continue_watching` then show what was opened on this device, a `visibility_posts` condition may never resolve, and plain post IDs in `lesson_ids` are not found. Write `lesson_ids` as `categoryId/postId` and trigger conditions on a category or an offer.
- **One `outline` collection per page.** A second `outline` block renders nothing live (only a red warning in the editor). `outline_categories` has no such limit. To show lessons from specific modules, use `category`.
- `show_finished` only applies where the editor shows it; on `replay`, `continue_watching`, `demo` and `favorites` a saved value is ignored.
- **Filter fields are content-specific.** `hashtags`/`lesson_ids` are ignored outside `highlights`, `category_id` outside `category`. The `hashtags` default `"#hashtag1, #hashtag2"` matches nothing real — replace or clear it for highlights.
- **Empty collections disappear.** A non-outline collection with no matching posts hides entirely (heading included); `outline` hides empty rows and the whole block when all rows are empty; `outline_categories` omits the heading when no card remains. Favorites/continue watching/replay are per student, so an empty result for the trainer is normal.
- **sliderbanner reads hidden focus settings**: its card border only draws when `show_focus_border` = `show`, post info follows `show_focus_post_info`, hover text follows `focus_text_display`, mobile description follows `show_focus_description_mobile` (default `hide`). Change these via the API if the trainer asks; they cannot in the editor.
- **Category-card descriptions** (`outline_categories`, subcategory cards in `outline`/`category`) follow `show_focus_description`, not `show_description`, in every style.
- **Display condition IDs are comma-only**, unlike `category_id`/`lesson_ids`. A conditional block with no offer/IDs never renders live.
- **Max posts on `outline` is per row**, not total; total length is set by `outline_paginate_count` (rows per page).
- **No focus slider in 1.4.** `collection_type` has no `"sliderfocus"` option; never write it. The `show_focus_*` / `focus_*` / `show_preview_*` / `preview_text_display` settings exist but are hidden for every style; only the ones sliderbanner reads (above) have any effect. If the trainer asks for a focus slider, it is not in this Nexus version yet.
- Block saved without a key: JS falls back to `grid3`/`demo`/no limit, not to the schema defaults. Always write `collection_content` and `collection_type` on new blocks.
- **Collection filter order is block order.** For `from` ("From here on") the button order is the level order, so reorder blocks, not titles. A block with two titles sits at the position of its first title.
- **A filter title on a condition-hidden collection** (offer or category not met) produces no button; a post-based condition is checked by JS, so that button does appear even when the collection is hidden later.
- Renaming or removing a title invalidates a student's stored choice: they land on "All" on the next visit.
- **Buttons follow the collections.** A group whose collections all turn out empty for this student (every lesson finished with `show_finished` = hide, a post condition not met) loses its button once the collections have loaded. An active choice that disappears moves on to the next group under `from`, and falls back to "All" under `only`.
- **Auto reads the cards.** Finished lesson and module cards carry `data-completed`; a group counts as "open" when one visible card lacks it. Lessons only visible through a hidden-finished filter never count, which is what you want.
