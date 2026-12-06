# Nexus — Categories Page Skill

> **Before any write:** if you have not fetched the main skill [`nexus-skill.md`](https://raw.githubusercontent.com/Bastiaandk/jiffy-skills/main/nexus-skills/v999.4/nexus-skill.md) in this
> conversation, fetch it now. It holds the payload shapes, value formats and working rules
> (send only changed keys, read back after every write), which this file does not repeat.

## How the tabs work

The categories page (`/categories`) renders all four sections; a script in `templates/categories.liquid` shows one tab based on the URL:

| URL | Visible section |
|---|---|
| `/categories` | `jiffy_categories` (Modules) |
| `/categories?favorites` | `jiffy_categories_favorites` |
| `/categories?rewards` | `jiffy_categories_rewards` |
| `/categories?downloads` | `jiffy_categories_downloads` |

The sidebar links to these URLs. The page title and breadcrumb label per tab are header settings (`favorites_title`, `favorites`, etc. → header sub-skill). All settings are section-level and global; card style settings live in `section.settings`, never in blocks.

In the Kajabi editor the URL parameter is not available, so each tab has a "Preview … in editor" checkbox (`show_favorites_admin`, `show_awards_admin`, `show_downloads_admin`) that forces that tab visible **in the editor only**. Turn on one at a time; with several on, the last section in page order (Favorites → Rewards → Downloads) wins and the header gets several tab classes at once, so the title can be wrong. They have no effect on the live site.

---

## Section: `jiffy_categories` — "Categories - Collection"

Modules tab. One card per top-level category of the product (not per post), in course order. No blocks, no filters.

### Top-level settings (no group)
| Setting ID | Label | Type | Values / range | Default | Notes |
|---|---|---|---|---|---|
| `collection_type` | Collection style | select | `"slider3"` (Slider: 3 posts), `"slider4"` (Slider: 4 posts), `"lines"` (Grid: post lines), `"grid2"` (Grid: 2 posts), `"grid3"` (Grid: 3 posts), `"grid4"` (Grid: 4 posts) | `"grid3"` | Only these six values. |
| `show_two` | Mobile posts per row | pill_tabs | `"one"` (1), `"two"` (2) | `"two"` | Mobile ≤767px. Hidden when `collection_type` = `lines`/`slider3`/`slider4`. |
| `heading` | Collection heading | rich_text | — | `""` | Shown above the cards; text colour auto-contrasts with `background_color` (or page background). |

### Card Styling
The Banner Layout (`banner_*`), Focus Card Settings (`*focus*`) and Preview Card Settings (`*preview*`) fields are in the schema but always hidden: they only apply to banner/focus styles, which are not selectable. Do not write them.

| Setting ID | Label | Type | Values / range | Default | Notes |
|---|---|---|---|---|---|
| `text_placement` | Text placement | select | `"hover"` (Show on hover), `"on_image"` (Show on image), `"below"` (Below image) | `"on_image"` | Hover: on touch screens and phones the text sits below the image. Blank → `on_image`. Hidden when `collection_type` = `lines`. |
| `text_align` | Text alignment | align | `"left"`, `"center"`, `"right"` | `"left"` | Blank → left. |
| `show_title` | Title | pill_tabs | `"show"`, `"hide"` | `"show"` | |
| `title_font_size` | Title font size | range | 10–32 px | `"14"` | Desktop. Blank → 18. |
| `title_bold` | Title bold | pill_tabs | `"bold"`, `"normal"` | `"bold"` | |
| `title_font_size_mobile` | Title font size (mobile) | range | 6–32 px | `"12"` | Applies ≤991px. Blank → 12. |
| `title_bold_mobile` | Title bold (mobile) | pill_tabs | `"bold"`, `"normal"` | `"normal"` | Applies ≤991px. |
| `show_description` | Description | pill_tabs | `"show"`, `"hide"` | `"hide"` | Modules: category description. |
| `show_description_mobile` | Description (mobile) | pill_tabs | `"show"`, `"hide"` | `"hide"` | Can only hide on mobile (≤767px); needs `show_description` = `show`. Hidden when `show_description` = `hide`. |
| `body_font_size` | Description font size | range | 10–20 px | `"12"` | Blank → 14. |
| `truncate` | Truncate description | text | number as string | `""` | Max characters of the description. Blank → 100. |
| `show_duration` | Post info: duration | pill_tabs | `"show"`, `"hide"` | `"show"` | Modules: shows the number of posts in the category. |
| `show_favorite` | Post info: favorite | pill_tabs | `"show"`, `"hide"` | `"show"` | No effect on Modules (categories cannot be favorited). |
| `show_completed` | Post info: completed | pill_tabs | `"show"`, `"hide"` | `"show"` | Modules: "completed/total" with check icon. |
| `show_post_info_mobile` | Post info (mobile) | pill_tabs | `"show"`, `"hide"` | `"hide"` | `hide` removes the info row ≤991px. |
| `show_progress_bar` | Progress bar | pill_tabs | `"show"`, `"hide"` | `"hide"` | Post cards only; no effect on Modules (category cards have no bar). |
| `progress_bar_color` | Progress bar color | color | hex | `"#ffffff"` | Hidden when `show_progress_bar` = `hide`. |
| `show_hover_animation` | Hover animation | pill_tabs | `"show"` (Show), `"hide"` (Off) | `"show"` | Not applied to `lines`. |
| `show_card_shadow` | Card shadow | pill_tabs | `"show"`, `"hide"` | `"show"` | |
| `item_background_color` | Card background color | color | hex or `""` | `"#000000"` | Blank → theme `page_background`. Also the colour of the text gradient on image. |
| `text_color` | Card text color | color | hex or `""` | `""` | Blank → `text_light`/`text_dark`, auto-contrast with the card background. |
| `item_border_type` | Border type | select | `"none"`, `"solid"`, `"dotted"`, `"dashed"`, `"double"`, `"ridge"` | `"none"` | Blank → `solid` (so blank ≠ None). |
| `item_border_width` | Border width | range | 0–50 px | — | Blank → 1. |
| `item_border_color` | Border color | color | hex or `""` | — | Blank → `#cccccc`. |
| `item_border_radius` | Border radius | range | 0–100 px | `"10"` | |
| `padding_text` | Inner spacing text | spacer | px | placeholder 10/10/5/10 | Padding around card text. Blank side → 10. |

### Background Settings
| Setting ID | Label | Type | Values / range | Default | Notes |
|---|---|---|---|---|---|
| `background_color` | Background color | color | hex or `""` | `""` | Behind the whole collection. Blank → transparent. |
| `background_gradient` | Gradient | select | `"none"`, `"linear"` | `"none"` | A linear gradient on top of the collection background. With a gradient the slider edges fade with a mask, like a collection without own colour. |
| `background_gradient_color` | Gradient second color | color | hex or `""` | `""` | Blank: an automatic lighter (dark base) or darker (light base) shade. Hidden when the gradient is `"none"`. |
| `background_gradient_angle` | Gradient angle | range | 0–360 | `"135"` | Hidden when the gradient is `"none"`. |
| `show_shadow` | Section shadow | pill_tabs | `"show"`, `"hide"` | `"hide"` | |
| `border_type` | Border type | select | `"none"`, `"solid"`, `"dotted"`, `"dashed"`, `"double"`, `"ridge"` | `"none"` | |
| `border_width` | Border width | range | 0–50 px | `"1"` | Blank → 4. |
| `border_color` | Border color | color | hex or `""` | `"#cccccc"` | Blank → black. |
| `border_radius` | Border radius | range | 0–100 px | `"4"` | Blank → 4. |

### Collection Styling
| Setting ID | Label | Type | Values / range | Default | Notes |
|---|---|---|---|---|---|
| `item_spacing` | Spacing between cards on desktop | range | 0–30 px | `"15"` | Gap between cards. |
| `item_spacing_mobile` | Spacing between cards on mobile | range | 0–30 px | `"10"` | ≤767px. Blank → `item_spacing`. |
| `padding_desktop` | Collection padding | spacer | px | placeholder 10/10/10/10 | Inside the collection box. Blank side → 10. |

### Desktop Layout
| Setting ID | Label | Type | Values / range | Default | Notes |
|---|---|---|---|---|---|
| `margin_desktop` | Outside spacing | spacer | px | placeholder 10/10/10/10 | Margin around the section. Blank side → 10. |

### Mobile Layout
| Setting ID | Label | Type | Values / range | Default | Notes |
|---|---|---|---|---|---|
| `margin_mobile` | Outside spacing | spacer | px | placeholder 10/10/10/10 | ≤767px. Blank side → 10. |

---

## Section: `jiffy_categories_favorites` — "Jiffy - Favorites"

Favorites tab. Post cards for every post the student has favorited, filled client-side from the outline data cache. No blocks, no heading field (the page title comes from the header).

Same settings, groups, values and fallbacks as `jiffy_categories`, with these differences:

| Setting ID | Label | Type | Values / range | Default | Notes |
|---|---|---|---|---|---|
| `show_favorites_admin` | Preview favorites in editor | checkbox | `true`/`false` | `"false"` | Top-level. Editor-only tab preview (see "How the tabs work"). |
| `empty_favorites_text` | Empty favorites message | text | — | `"You have no favorite lessons yet."` | Top-level. Shown when there are no favorites. Blank → the whole section is hidden instead. |
| `collection_type` | Collection style | select | same six values | `"grid4"` | Different default. |
| `heading` | — | — | — | — | Not present. |
| `padding_text` | Inner spacing text | spacer | px | placeholder 10/10/10/10 | Placeholder only differs. |

Card fields act on posts here: `show_duration` = video duration, `show_favorite` = favorite heart, `show_completed` = completed check, `show_progress_bar` = video progress. `truncate` cuts the post body, which is pre-cut to 300 characters, so values above 300 have no extra effect. Blank `item_spacing` → 10.

---

## Section: `search_results` — "Search Results"
The search page. No blocks. Same settings as `jiffy_categories_favorites` (card, background and layout groups), without
`show_favorites_admin` and `empty_favorites_text`, plus:

| Setting ID | Label | Type | Values / range | Default | Notes |
|---|---|---|---|---|---|
| `paginate_by` | Paginate items by | range | 6–24 | `"10"` | |

## Section: `jiffy_categories_rewards` — "Jiffy - Rewards"

Rewards tab, three frames: the global badges section (`jiffy_badges`), the XP overview (when XP & Levels is on) and the row of blocks. The XP overview always comes before the blocks; `badges_position` places the badges. The section's own Background, border and padding settings frame **only the blocks**. Around the three frames sits a fixed 10px, between them 20px. Without background, gradient, image, border or shadow the blocks frame has 0 padding by default, otherwise 10. Blocks: yes.

### Group: XP & Level Styling
The XP overview on the Rewards tab. Only visible when `jiffy_xp.xp_enabled` = `"show"`; points, levels and
the XP icon and bar colours live in `jiffy_xp` (xp sub-skill). The overview sits above the blocks, below the badges when `badges_position` = `"top"`:
the head (title, total, level, bar), the progress blocks, then five panels two by two — module progress and XP chart,
bonus lessons and extra rewards, levels. Every panel is a dropdown, closed until the student clicks its title. Each panel has its own Show/Hide; a panel alone on its row (its neighbour hidden or empty)
takes the full width, and on mobile every panel does. Every setting below except
`xp_overview` is hidden when `xp_overview` = `"hide"`; the texts of a hidden part are hidden too.

| Setting ID | Label | Type | Values / range | Default | Notes |
|---|---|---|---|---|---|
| `xp_show_max` | Maximum XP | pill_tabs | `"show"`, `"hide"` | `"show"` | The "/ 1,120" after the total. |
| `xp_show_sources` | Progress blocks | pill_tabs | `"show"`, `"hide"` | `"show"` | One row of blocks under the bar: lessons, modules, badges, bonus lessons, extra rewards (done / total) and course (% of lessons done). A block without points or items hides; the others share the row. Two per row on mobile. |
| `xp_show_modules` | Module progress | pill_tabs | `"show"`, `"hide"` | `"show"` | Panel. Every module (top-level category with at least one lesson, subcategory lessons included) in outline order: the title as a link, a mini bar in the XP bar colours, done / total, a check when complete. A locked module shows a lock, a scheduled one a calendar, both without a link. More than 10 modules: the list starts at the first open module (all done: the last 10), the completed ones before it fold into one line, and a button shows all. |
| `xp_show_chart` | XP chart | pill_tabs | `"show"`, `"hide"` | `"show"` | Panel "XP breakdown": a donut of all XP in the course with the total in the middle; each source an arc of what it earned, the rest the track. Six lightness steps of `jiffy_xp.bar_color`, dark to light: lessons, modules, badges, bonus lessons, extra rewards, course. A legend gives each source earned / maximum XP; the progress blocks get a matching dot. |
| `xp_show_bonus` | Bonus lessons | pill_tabs | `"show"`, `"hide"` | `"show"` | Panel. The bonus lessons of `jiffy_xp` as links with their XP, a check when done, a lock when locked. Read from the outline cache, so a lesson can appear a moment after the page. Hidden when there are no bonus lessons. |
| `xp_show_offers` | Extra rewards | pill_tabs | `"show"`, `"hide"` | `"show"` | Panel. The `xp_offer` blocks of `jiffy_xp`: owned ones with a check; the others with their XP, the hint under the name and the name as a link when the block has one. A block set to "When earned" appears once owned. Hidden when there are none. |
| `xp_show_levels` | Levels list | pill_tabs | `"show"`, `"hide"` | `"show"` | Panel: the level ladder. |
| `xp_title` | Title | text | — | `"Your progress"` | |
| `xp_source_lessons` / `_modules` / `_course` / `_badges` / `_bonus` / `_offers` | Name: lessons / modules / course / badges / bonus lessons / extra rewards | text | — | `"Lessons"`, `"Modules"`, `"Course"`, `"Badges"`, `"Bonus lessons"`, `"Extra rewards"` | Used by the progress blocks and the chart legend, so they stay visible when the blocks are hidden. |
| `xp_modules_title` | Module progress title | text | — | `"Modules"` | |
| `xp_modules_done` | Completed modules line | text | — | `"{n} modules completed"` | The fold line above a long list. `{n}` is the number. |
| `xp_modules_all` | Show all button | text | — | `"Show all {n} modules"` | `{n}` is the number of modules. |
| `xp_modules_less` | Show less button | text | — | `"Show less"` | |
| `xp_chart_title` | XP chart title | text | — | `"XP breakdown"` | |
| `xp_bonus_title` | Bonus lessons title | text | — | `"Bonus lessons"` | |
| `xp_offers_title` | Extra rewards title | text | — | `"Extra rewards"` | |
| `xp_ladder_title` | Levels title | text | — | `"Levels"` | |
| `xp_background_color` | Background color | color | hex or `""` | `""` | Blank: none. |
| `xp_background_gradient` | Background Gradient | select | `"none"`, `"linear"` | `"none"` | A linear gradient on top of the overview background. |
| `xp_background_gradient_color` | Background Gradient second color | color | hex or `""` | `""` | Blank: an automatic lighter (dark base) or darker (light base) shade. Hidden when the gradient is `"none"`. |
| `xp_background_gradient_angle` | Background Gradient angle | range | 0–360 | `"135"` | Degrees. Hidden when the gradient is `"none"`. |
| `xp_text_color` | Text color | color | hex or `""` | `""` | Blank: theme text color. |
| `xp_block_background` | Background color (XP panels styling) | color | hex or `""` | `""` | The progress blocks and the panels. Blank: no background, the panels sit flush. With a colour the blocks and panels get it (panels with padding) and the text turns light or dark to match. |
| `xp_block_gradient` | Gradient (XP panels styling) | select | `"none"`, `"linear"` | `"none"` | A linear gradient on top of the blocks background (blank: page colour). |
| `xp_block_gradient_color` | Gradient second color (XP panels styling) | color | hex or `""` | `""` | Blank: an automatic lighter (dark base) or darker (light base) shade. Hidden when the gradient is `"none"`. |
| `xp_block_gradient_angle` | Gradient angle (XP panels styling) | range | 0–360 | `"135"` | Degrees. Hidden when the gradient is `"none"`. |
| `xp_shadow` | Add shadow | checkbox | `true` / `false` | `"false"` | |
| `xp_border_type` | Border type | select | `"none"`, `"solid"`, `"dotted"`, `"dashed"`, `"double"`, `"ridge"` | `"none"` | |
| `xp_border_width` | Border width | range | 0–50 px | `"1"` | Hidden when `xp_border_type` = `"none"`. |
| `xp_border_color` | Border color | color | hex or `""` | `""` | Blank: the overview's text colour (`xp_text_color` or the theme text colour). Hidden when `xp_border_type` = `"none"`. |
| `xp_border_radius` | Border radius | range | 0–40 px | `"8"` | Section, progress blocks and panels. |
| `xp_padding` | Padding | spacer | top/right/bottom/left px | placeholder 20 | Empty side: 20px. |

The `ba_*` override is all-or-nothing: as soon as any of the three is set, the badge area gets a forced background — `ba_background_color`, or theme `text_area_background` when that one is blank. With all three empty/off, the badges section keeps its own colours. An own colour or gradient here replaces the badges section's own gradient on this tab.

### Group: Badge Area Styling
Hidden in the editor when `badges_position` = `"none"`.

| Setting ID | Label | Type | Values / range | Default | Notes |
|---|---|---|---|---|---|
| `ba_background_color` | Background color | color | hex or `""` | — | Overrides the badges section background on this tab only. |
| `ba_background_gradient` / `ba_background_gradient_color` / `ba_background_gradient_angle` | Gradient / second color / angle | | | `"none"` / `""` / `"135"` | A linear gradient on the badge area (on `ba_background_color`, blank: `text_area_background`); replaces the badges section's own gradient here. |
| `ba_text_color` | Text color | color | hex or `""` | — | Overrides badge text colour on this tab only. Blank → auto-contrast with the badge-area background. |
| `ba_shadow` | Show shadow | checkbox | `true`/`false` | `false` | Shadow on the badge area. |
| `ba_border_radius` | Border radius | text | px, number only | `""` | This tab only. Blank: the Jiffy Badges section. |
| `ba_padding` | Padding | spacer | px | — | This tab only. Blank side: the Jiffy Badges section. |

With `badges_position` = `"none"` the badges still render hidden, so XP & Levels can count their XP.

### Group: Bonus & Certificate Styling
The frame around the blocks (bonuses, certificate). Hidden when `bonus_area` = `"hide"`. Headers Layout, Background, Border and shadow, Spacing.

| Setting ID | Label | Type | Values / range | Default | Notes |
|---|---|---|---|---|---|
| `vertical` | Vertical alignment | select | `"start"` (Top), `"center"` (Center), `"end"` (Bottom) | `"start"` | Ignored when `equal_height` is on. |
| `horizontal` | Horizontal alignment | select | `"start"` (Left), `"center"` (Center), `"end"` (Right), `"between"` (Space Between), `"around"` (Space Around) | `"start"` | |
| `equal_height` | Equal height blocks | checkbox | `true`/`false` | `"false"` | Stretches blocks in a row to equal height. |
| `two_column_mobile` | Mobile view | pill_tabs | `"columns"` (Columns), `"cascade"` (Cascade) | `"cascade"` | ≤767px. Cascade stacks blocks; Columns keeps block widths side by side. |
| `showbgimage` | Show background image | checkbox | `true`/`false` | `"false"` | |
| `bgimage` | Background image | image_picker | — | `""` | Hidden when `showbgimage` = false. |
| `bgimage_blur` | Background image blur | range | 0–20 px | `"0"` | Hidden when `showbgimage` = false. |
| `background_color` | Background color | color | hex or `""` | — | Overlay on top of the image. Blank → transparent; text colour auto-contrasts with page background. |
| `background_gradient` | Gradient | select | `"none"`, `"linear"` | `"none"` | A linear gradient on top of the section background (own colour, else the page colour). Hidden and inactive while `showbgimage` is on: the image wins. |
| `background_gradient_color` | Gradient second color | color | hex or `""` | `""` | Blank: an automatic lighter (dark base) or darker (light base) shade. Hidden when the gradient is `"none"`. |
| `background_gradient_angle` | Gradient angle | range | 0–360 | `"135"` | Degrees. Hidden when the gradient is `"none"`. |
| `shadow` | Add shadow | checkbox | `true`/`false` | `"false"` | |
| `border_type` | Border type | select | `"none"`, `"solid"`, `"dotted"`, `"dashed"`, `"double"`, `"ridge"` | `"none"` | |
| `border_width` | Border width | range | 0–50 px | `"4"` | Blank → no border. |
| `border_color` | Border color | color | hex or `""` | `""` | Blank → black. |
| `border_radius` | Border radius | range | 0–100 px | `"4"` | Blank → 0. |
| `padding_desktop` | Inside spacing | spacer | px | placeholder 10/10/10/10 | Frames the blocks only. Blank side → 10, or 0 when the frame has no background, image, border or shadow. |

### Section settings (no group)
In this order: Preview, Badge Area, XP & Level Area, Bonus Area.

| Setting ID | Label | Type | Values / range | Default | Notes |
|---|---|---|---|---|---|
| `show_awards_admin` | Preview Rewards in editor | checkbox | `true`/`false` | `"false"` | Editor-only tab preview. |
| `badges_position` | Badge Area | select | `"top"` (Top: above the XP overview), `"middle"` (Middle: between the XP overview and the blocks), `"bottom"` (Bottom: below the blocks), `"none"` (Hidden) | `"top"` | Where `jiffy_badges` renders. Badge content and badge styling → badges sub-skill; the `ba_*` colours below. |
| `xp_overview` | XP & Level Area | pill_tabs | `"show"`, `"hide"` | `"show"` | Always above the blocks. Only visible when `jiffy_xp.xp_enabled` = `"show"`; its texts and styling are in the XP & Levels Overview group below. |
| `bonus_area` | Bonus Area | pill_tabs | `"show"`, `"hide"` | `"show"` | Hide: the blocks and their frame are not shown; the Bonus & Certificate Styling group hides too. |

### Group: Rewards Spacing
Outside spacing of the whole tab: header "Outside spacing" with `margin_desktop` (label Desktop) and `margin_mobile` (label Mobile).

| Setting ID | Label | Type | Values / range | Default | Notes |
|---|---|---|---|---|---|
| `margin_desktop` | Desktop | spacer | px | placeholder 10/10/10/10 | Blank side → 10. |
| `margin_mobile` | Mobile | spacer | px | placeholder 10/10/10/10 | ≤767px. Blank side → 10. |

### Blocks
`gamify_card` ("Jiffy Card"), `code` ("Jiffy Custom Code"), `gamify_certificate` ("Jiffy Certificate") and `coaching_scheduling_widget` ("Coaching Scheduling Widget") → **`nexus-blocks-skill.md`**. Their schemas are identical to the dashboard blocks, including `width` `"4"`, `background_color` `"#ffffff"` and `margin_desktop`/`margin_mobile` default 5/5/5/5. `block_break` (Place on its own row) works here. No Group, Form or Badge Area blocks.

---

## Section: `jiffy_categories_downloads` — "Jiffy - Downloads"

Downloads tab. A row of Jiffy Cards (typically one per download), plus Jiffy Custom Code blocks. Blocks: yes. No badges.

The settings of the Bonus & Certificate Styling group of `jiffy_categories_rewards` (without `bonus_area`) plus `margin_desktop` / `margin_mobile`, in the groups Section Settings, Background, Desktop Layout and Mobile Layout; here they frame the whole section. With `show_downloads_admin` ("Preview Downloads in editor", checkbox, default `"false"`) instead of `show_awards_admin`. Groups, values, defaults and fallbacks are identical, including `border_width` `"4"`.

### Block: `gamify_card` — "Jiffy Card"
All settings → **`nexus-blocks-skill.md`**; the other block type here is `code` (Jiffy Custom Code). Identical to the dashboard `gamify_card`, including `margin_desktop` / `margin_mobile` default 5/5/5/5.

`block_break` works here.

---

## Pitfalls

- `collection_type` accepts only `lines`, `grid2`–`grid4`, `slider3`, `slider4`. Never write `sliderbanner`/`sliderfocus` or `banner_*`/`focus_*`/`*preview*` fields. Older saves may still hold `sliderbanner` (the old default); write one of the six values to replace it.
- Modules and Favorites: write card styling to `sections.<id>.settings` — the post/category cards there are not blocks. (Rewards and Downloads do have Jiffy Card blocks; those are block settings, see the blocks sub-skill.)
- Modules cards are categories: post-only fields (`show_favorite`, `show_progress_bar`, `progress_bar_color`) do nothing there; `show_duration` shows the post count.
- Blank `item_border_type` means solid 1px `#cccccc`, not "no border". Write `"none"` to remove card borders.
- Leave every `*_admin` preview checkbox off (`false`, boolean) after use, and never turn on more than one.
- Tab titles and breadcrumb labels are header settings, not settings of these sections.
- To remove a tab for students, hide its sidebar link (sidebar sub-skill); these sections have no show/hide setting.
- Rewards badge content (which badges, unlock rules) is the `jiffy_badges` section → badges sub-skill. Only position and colour overrides live here.
