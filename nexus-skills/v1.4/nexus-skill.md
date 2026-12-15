# Nexus — Main Skill

**Theme:** Nexus, a licensed Kajabi course theme by JiffyCoursesOnline (author: Bastiaan de Koning).
**Skill version:** Nexus 1.4.x.

> **Version check first.** Compare the skill version above with `theme.version` in the
> `get_theme_content` response (the `theme` object; it always comes from the installed code). If
> its first two numbers differ, this is the wrong folder: an older guide stored in the theme's
> settings can lead here. Read `https://raw.githubusercontent.com/Bastiaandk/jiffy-skills/main/nexus-skills/v<X.Y>/nexus-skill.md`
> instead (X.Y = the first two numbers of `theme.version`, e.g. 1.4.2 → `v1.4`), and take every
> sub-skill from that folder too.

Read this file before reading or writing any Nexus setting, then read the sub-skill for the
section you are working on (routing table below). The rules here apply to every edit.

---

## 1. Recognise Nexus

You are working in Nexus when the theme's section schemas carry an `ai_guide` default — you will
see `_defaults.<section>.ai_guide` in a `get_theme_content` response — pointing to this file.
`theme.name` usually reads "Nexus", but the customer can rename it, so do not rely on it.

- Nexus is a **product theme**: it styles one Kajabi course product (product, post, category and
  categories pages). Settings are global for that theme — a section setting applies to every page
  that uses the section, never to a single lesson or category.
- The theme must be the product's active theme (`active_theme_id` in `get_course` /
  `get_product`). If it is not, writes have no visible effect. Only the customer can assign a
  theme, in Kajabi admin — tell them and stop.

## 2. Version rules

- **`_defaults` wins.** `_defaults` comes from the schema of the installed theme version. If a
  skill file disagrees with `_defaults` (a missing key, a different default), trust `_defaults`:
  the customer may run an older 1.4.x than the skill describes.
- **A section without `ai_guide` in `_defaults` is not part of this Nexus version.** Saved data
  can still contain old sections (e.g. `product_hero`, `mini_dashboard`). Do not edit them.
- **A saved key that is not in `_defaults` is a leftover** from an older version. The code no
  longer reads it. Ignore it; do not copy it into new blocks.
- **Never write `ai_guide` or `ai_guide_lock`.** They are documentation, not settings.

## 3. Talking to the trainer

Use the customer-facing name (as shown in the Kajabi editor) in chat. Use IDs only in payloads.
Setting labels are given in the sub-skills; trainers describe what they see ("Sm/Md/Lg",
"Grid: 3 posts"), so map labels to values, never the other way round in chat.

## 4. Pages, sections and sub-skills

| Page | Sections (in order) |
|---|---|
| Product homepage | `header`, `product_outline`, `product_welcome`, `product_section_top`, `jiffy_collections`, `product_section_bottom`, `jiffy_popups`, `jiffy_xp` (data only, last) (badges appear only through a Badge Area block in a dashboard section) |
| Post / lesson | `header`, `product_outline`, `post_actions`, `jiffy_post_media`, `jiffy_post_body`, `jiffy_badges` (slide-down under the Badges button), `jiffy_post_confetti`, `post_completion`, `post_paywall`, `jiffy_xp` (data only) |
| Category | `header`, `product_outline`, `category_progress_bar`, `jiffy_category`, `jiffy_xp` (data only) |
| Categories (tabs) | `header`, `product_outline`, `jiffy_categories` (Modules), `jiffy_categories_favorites`, `jiffy_categories_rewards` (embeds `jiffy_badges` and the XP overview), `jiffy_categories_downloads`, `jiffy_xp` (data only) |
| Search, announcements, comment, live session | `header`, `product_outline` plus Kajabi-native sections, `jiffy_xp` (data only) |

| Section | Name in editor | Sub-skill |
|---|---|---|
| `header` | Header (global) | header |
| `product_outline` | Sidebar (global) | sidebar |
| `product_welcome` | Dashboard - Progress Banner | product |
| `product_section_top` / `_bottom` | Dashboard - Top / Bottom Section | product (section), blocks (its blocks) |
| `jiffy_popups` | Jiffy - Popups | product |
| `jiffy_collections` | Dashboard - Collections | collections |
| `post_actions` | Post - Action Bar | post |
| `jiffy_post_media` | Post - Media section | post |
| `jiffy_post_body` | Post - Body section | post |
| `jiffy_post_confetti` | Jiffy - Confetti | post |
| `post_completion` | Jiffy - Completion Message | post |
| `post_paywall` | Paywall | post |
| `category_progress_bar` | Category - Progress Bar | category |
| `jiffy_category` | Category - Collection | category |
| `jiffy_categories` | Categories - Collection | categories |
| `jiffy_categories_favorites` / `_rewards` / `_downloads` | Jiffy - Favorites / Rewards / Downloads | categories |
| `search_results` | Search Results | categories |
| `jiffy_badges` | Jiffy - Badges (global) | badges |
| `jiffy_xp` | Jiffy - XP & Levels (global) | xp |
| — (top-level `settings`) | Theme settings: fonts, colors, icons, pagination | preferences |

Content blocks (Jiffy Card, Custom Code, Form, Certificate, Coaching Widget, Group, Badge Area) in the Dashboard
Top / Bottom, Jiffy - Rewards, Jiffy - Downloads and Sidebar sections are covered by the
`blocks` sub-skill; the section's own sub-skill covers its section-level settings.

`announcements`, `live_session_details` and `community_widget` are Kajabi-native
sections, covered by Kajabi's own guidance — not by these skills.

Nexus 1.4 has no `jiffy_onboarding` section. `product_section_middle` (Dashboard - Middle Section)
exists in the theme files, but the 1.4 product page does not render it: edits there have no
visible effect. Put middle content in Dashboard - Top or Bottom instead, and tell the trainer.

### Routing — fetch before writing

Base URL: `https://raw.githubusercontent.com/Bastiaandk/jiffy-skills/main/nexus-skills/v1.4/`

| Sub-skill | File |
|---|---|
| header | [nexus-header-skill.md](https://raw.githubusercontent.com/Bastiaandk/jiffy-skills/main/nexus-skills/v1.4/nexus-header-skill.md) |
| sidebar | [nexus-sidebar-skill.md](https://raw.githubusercontent.com/Bastiaandk/jiffy-skills/main/nexus-skills/v1.4/nexus-sidebar-skill.md) |
| product | [nexus-product-skill.md](https://raw.githubusercontent.com/Bastiaandk/jiffy-skills/main/nexus-skills/v1.4/nexus-product-skill.md) |
| blocks | [nexus-blocks-skill.md](https://raw.githubusercontent.com/Bastiaandk/jiffy-skills/main/nexus-skills/v1.4/nexus-blocks-skill.md) |
| collections | [nexus-collections-skill.md](https://raw.githubusercontent.com/Bastiaandk/jiffy-skills/main/nexus-skills/v1.4/nexus-collections-skill.md) |
| post | [nexus-post-skill.md](https://raw.githubusercontent.com/Bastiaandk/jiffy-skills/main/nexus-skills/v1.4/nexus-post-skill.md) |
| category | [nexus-category-skill.md](https://raw.githubusercontent.com/Bastiaandk/jiffy-skills/main/nexus-skills/v1.4/nexus-category-skill.md) |
| categories | [nexus-categories-skill.md](https://raw.githubusercontent.com/Bastiaandk/jiffy-skills/main/nexus-skills/v1.4/nexus-categories-skill.md) |
| badges | [nexus-badges-skill.md](https://raw.githubusercontent.com/Bastiaandk/jiffy-skills/main/nexus-skills/v1.4/nexus-badges-skill.md) |
| xp | [nexus-xp-skill.md](https://raw.githubusercontent.com/Bastiaandk/jiffy-skills/main/nexus-skills/v1.4/nexus-xp-skill.md) |
| preferences | [nexus-preferences-skill.md](https://raw.githubusercontent.com/Bastiaandk/jiffy-skills/main/nexus-skills/v1.4/nexus-preferences-skill.md) |

Fetch every sub-skill the task touches before the first write. Fetching a link from a file read
earlier in the conversation sometimes fails; if it does, re-fetch this file and then the sub-skill
in the same turn. If a sub-skill still cannot be fetched, tell the trainer and limit yourself to
changes whose key and value are unambiguous from `_defaults`.

## 5. Writing with `update_theme_content`

The `settings` parameter is a partial hash, deep-merged into the saved settings. Send only what
changes. Shapes:

**Section setting**
```json
{"sections": {"header": {"settings": {"live_session_title": "Live"}}}}
```

**Block setting** (block IDs come from the section's `blocks` in `get_theme_content`)
```json
{"sections": {"jiffy_badges": {"blocks": {"<block_id>": {"settings": {"image_no_show": "true"}}}}}}
```

**Global theme setting** — top level, not under `sections`
```json
{"primary_color": "#1E5EFF"}
```

**Adding, removing or reordering blocks:** write the block under `blocks` with its `type` and
`settings`, and send the complete `block_order` array. If the section's saved data also has a
`blockOrder` array, send it with identical content. A block missing from `block_order` does not
render.

**A section that is not saved yet.** A section the trainer never saved in the editor is missing from
`sections_index` (typical: `jiffy_xp` before XP is switched on for the first time). The MCP can treat
the first write to it as a new page section and add its ID to `content_for_index`. Nexus has no
dynamic sections: the templates place every section. With an ID in that list the course keeps
working, but the Kajabi editor no longer shows the blocks of that section and deletes them on its
next Save. Sending an empty list in that same write does not prevent it. So after the first write to
such a section, send a second, separate write that holds nothing else:
```json
{"content_for_index": []}
```
Then read the index (`get_theme_content` without `section_filter`) and check that
`render_order.content_for_index` is empty or absent. A later write to a section that is saved by then
leaves the list alone.

## 6. Value formats

| Setting type | Write | Example |
|---|---|---|
| `range` | number as string, no unit (the code adds `px`, `%`, `rem`) | `"24"` |
| `color` | hex `#rrggbb`, or `rgba(r, g, b, a)` for a colour with transparency (since 1.4.0) (how Kajabi stores it; the editor shows it as `#rrggbbaa`). Keep an `rgba` value you read as it is; a sub-skill that says "hex" for a colour means this type. `""` = automatic/fallback where the sub-skill allows blank | `"#1E5EFF"`, `"rgba(0, 0, 0, 0.5)"` |
| `select`, `pill_tabs` | the **value**, never the label | `"grid3"`, not `"Grid: 3 posts"` |
| `checkbox` | `true` / `false` (the code accepts `"true"` / `"false"` as well) | `true` |
| `spacer` | object with `top`, `right`, `bottom`, `left` in px; copy the format of the saved value when one exists | `{"top": 10, "right": 0, "bottom": 10, "left": 0}` |
| `font_select` | Google Fonts family name | `"Open Sans"` |
| `text` with IDs | comma-separated numeric IDs | `"2159509993,2159509991"` |
| `offer` | numeric offer ID | `"2148123456"` |

- Spacer values in a schema are often **placeholders**, not saved defaults. The sub-skills say
  which; an empty spacer uses the code's fallback.
- Pill and select values are lowercase strings. Check the sub-skill — some read the wrong way round
  (e.g. badge `image_no_show: "true"` means **hide**).

## 7. Working rules

- **No draft layer.** Every write is live for every student immediately.
- **Read back after every write** with `get_theme_content` (`section_filter`). `{"updated": true}`
  means accepted, not correct.
- **Category and post IDs** come from `get_course` (modules and lessons). A list of IDs in a
  trigger means **all** listed items must be completed. An empty list never unlocks.
- **Post IDs are written as `categoryId/postId`** (the format the ID finder copies; the category is
  the module or submodule that holds the lesson, from `get_course`). Every post ID field also accepts
  a plain post ID, but in a Highlights collection a plain ID is only found once the background
  loading has reached its category; `categoryId/postId` loads just that lesson.
- **Never** write, clear or include the license key `jiffylicense`. A wrong or empty key locks the
  course for students.
- **Never hide the sidebar or outline other than with their own toggles** (`sidebar_slider`,
  `show_outline`). The outline markup feeds the data cache that collections and badges read; it
  must stay in the page even when invisible.
- **`content_for_index` stays empty.** Before the first write in a conversation, read the index
  (`get_theme_content` without `section_filter`) and look at `render_order`. If `content_for_index`
  lists a section, repair that first: write `{"content_for_index": []}`, read back, and only then
  add or change blocks. Never send section IDs in `content_for_index`.
- **The open editor does not see your writes.** A theme editor that is open keeps its own copy and
  writes it back on Save, undoing what you wrote. After your writes, ask the trainer to reload the
  editor before saving anything there.
- **Give every block a clear name.** The block `name` is the label in the editor's block list; left
  at its default the trainer sees a row of "Level", "Collection" or "Badge". When you add a block, or
  change what an existing one is about, set `name` to what the block is plus what sets it apart, taken
  from its own settings: a level `"Explorer - 100 XP"`, a collection `"Start here - banner slider"`, a
  badge or popup `"Halfway - module 3"`, a card `"Card - Workbook"`. Without a title of its own, number
  it (`"Badge 2 - offer"`). Keep a name the trainer chose, and never use a placeholder text as title.
- If the trainer asks for something Nexus has no setting for, say so. Do not invent keys — an
  unknown key is accepted by the MCP and silently ignored by the theme.
