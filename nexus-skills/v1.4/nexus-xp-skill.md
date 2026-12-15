# Nexus — XP & Levels Skill

> **Before any write:** if you have not fetched the main skill [`nexus-skill.md`](https://raw.githubusercontent.com/Bastiaandk/jiffy-skills/main/nexus-skills/v1.4/nexus-skill.md) in this
> conversation, fetch it now. It holds the payload shapes, value formats and working rules
> (send only changed keys, read back after every write), which this file does not repeat.

## Section: `jiffy_xp` — "Jiffy - XP & Levels (global)"
One global section with the global XP settings: points, levels, bonus lessons, offer XP, level-up, texts and the
accent color. It shows nothing itself except the level-up popup. It sits on every course page: last on the product,
categories, category, search, announcements, comment and live session page (last in the editor sidebar)
and on the post page right after the completion popup, above the paywall. Students earn XP for their progress; levels turn that XP into a title.
XP is recalculated on every page load from Kajabi's own progress data, so it always matches the
course and is never lost. Lessons come from the course progress, modules from the sidebar outline that
is in every page anyway (also when the sidebar or the outline is hidden), so XP adds no loop over the course:

```
XP = completed lessons × xp_per_lesson
   + completed modules × xp_per_module
   + xp_course_complete once the course is 100%
   + xp of every unlocked badge          (block setting xp in jiffy_badges, default 0; never for a level badge)
   + points of every completed bonus lesson (xp_bonus blocks, on top of the lesson XP)
   + points of every owned offer          (xp_offer blocks)
```

A module is a top-level category with at least one post; posts in its subcategories count too.
Categories and lessons in `xp_exclude_categories` / `xp_exclude_posts` are left out of the first three
lines: they give no lesson XP, an excluded module is no module, and neither is needed for the module or
course XP.

Where students see it (each place has its own show/hide setting, see the other skills):
- **Title bar, every course page** — `header.show_xp`: a compact XP pill at the far right of the title bar
  (header skill: show/hide and its button styling; below 992px icon and number only). Hovering it shows
  the level, a bar and the XP to the next level. The pill shows the total on every page; only the product
  and the post page celebrate (floating "+XP", sparks, level-up).
- **Product homepage** — a total the student
  has not seen here yet counts up 0.5 s after the page has loaded; XP earned since the last visit
  (e.g. a badge unlocked by an automation) also floats "+X" from the pill. **The level-up popup appears only
  here**: a level reached on the post page waits until the next visit to the product page (noted
  at completion). With a level-up the popup comes **first** and the pill keeps its old total; when
  it closes, XP icons fly from the level circle to the pill and the count starts.
- **Post page** — "+XP" floats from the pill when a lesson is completed. `post_completion.show_xp`: a large "+XP" with the XP icon,
  a "You reached …" label on a new level and the XP to the next level in the completion popup (no
  total, no bar: those live on the pill). While the popup is open the pill keeps its old total;
  Cancel (or Esc, or a click beside the popup) lets XP icons fly from the "+XP" to the pill, which
  then counts up. Leaving with Next, the Dashboard button or the countdown carries the XP to the
  next page (sessionStorage, 2 minutes): there the icons fly in from the middle of the screen to the
  pill. Unmarking the lesson takes its XP off at once (lesson, plus a module or course it
  completed, plus bonus points), counting down. The level-up popup follows on the product page.
- **Rewards tab** — `jiffy_categories_rewards.xp_overview` (show/hide; above the blocks, badges above or below it) plus its `xp_*` texts and
  styling (categories skill): the full overview with XP, level and bar, progress blocks (lessons,
  modules, badges, bonus lessons, extra rewards, course %), and five dropdown panels (closed until clicked): module progress, an XP breakdown donut
  (earned XP per source in lightness steps of `bar_color`), the bonus lessons as links, the extra rewards
  (the `xp_offer` blocks) and the level ladder.

XP is not visible in the Kajabi mobile app or a branded app: those ignore the theme.

### Top of the editor (no group)
| Setting ID | Label | Type | Values / range | Default | Notes |
|---|---|---|---|---|---|
| `xp_enabled` | Use XP & Levels | pill_tabs | `"show"` (Yes), `"hide"` (No) | `"hide"` | Master switch. `"hide"` removes all XP markup and scripts from every page. |
| `xp_preview_levelup` | Preview level-up popup in editor | pill_tabs | `"show"`, `"hide"` | `"hide"` | Editor only, on the product and post page; opens and closes the popup as soon as the setting changes, showing the step from the previous level to the current one. |

### Points
| Setting ID | Label | Type | Values / range | Default | Notes |
|---|---|---|---|---|---|
| `xp_per_lesson` | XP per completed lesson | range | 0–100 | `"10"` | |
| `xp_per_module` | XP per completed module | range | 0–500 | `"50"` | |
| `xp_course_complete` | XP for completing the course | range | 0–1000 | `"200"` | |
| `xp_exclude_categories` | Exclude categories from XP | text | comma-separated category IDs | `""` | Under the header "Exclude from XP". A top-level category (module) leaves the XP entirely: no lesson XP, no module XP, not needed for the course XP. A subcategory takes only its own lessons out of its module. Evaluated server-side. |
| `xp_exclude_posts` | Exclude lessons from XP | text | comma-separated post IDs (`categoryId/postId` also accepted) | `""` | Excluded lessons give no lesson XP and are not needed for their module or the course. Evaluated in the browser from the sidebar outline cache, like bonus lessons. A bonus lesson that is also excluded keeps only its bonus XP. |

### Animations
| Setting ID | Label | Type | Values / range | Default | Notes |
|---|---|---|---|---|---|
| `xp_animations` | Animations | pill_tabs | `"show"` (Yes), `"hide"` (No) | `"show"` | Every page remembers per session what the student last saw there (a page that has not shown the new total yet starts from the total before the last gain); when the total is higher, it counts up from that value (1.5 s, starting 0.5 s after the page has loaded) while the pill or total throbs and shows the number in the accent colour, ends with a pulse, and the bar fills along; on a real gain the pill also sheds sparks. A refresh stays still. In the completion popup the gain, the total, the level and a bar count along. Always off for visitors with reduced motion. |

### Level-up
| Setting ID | Label | Type | Values / range | Default | Notes |
|---|---|---|---|---|---|
| `xp_levelup_title` | Level-up title | text | — | `"Level up!"` | |
| `xp_levelup_text` | Level-up text | text | — | `"You reached {level}"` | `{level}` = name of the new level. Also used in the completion popup. |
| `xp_levelup_button` | Level-up button | text | — | `"Keep going"` | Closes the popup. |

The popup shows on the product page only, also for a level reached on a post page (kept in localStorage until then; several level-ups merge into one popup). It opens with the box scaling in, the level icon bouncing in with a ring burst, then "Level 1 · Starter → Level 2 · Explorer" and the XP to the next level (`xp_next_text` / `xp_max_text`) fading in; confetti as set. With `xp_animations` off or reduced motion it simply appears.
| `xp_levelup_confetti` | Confetti on level-up | checkbox | `true` / `false` | `"true"` | |
| `xp_levelup_confetti_style` | Confetti style | select | `"cannon"`, `"fireworks"`, `"school"`, `"rain"`, `"stars"`, `"random"` (picks one of the five styles each time) | `"cannon"` | |
| `xp_levelup_confetti_color` | Confetti color | color | hex or `""` | `""` | Blank: primary color. |
| `box_background` | Popup background | color | hex or `""` | `""` | Blank: white. |
| `box_text_color` | Popup text color | color | hex or `""` | `""` | Blank: dark grey. |

### Texts
| Setting ID | Label | Default | Notes |
|---|---|---|---|
| `xp_label` | XP label | `"XP"` | Unit after every number. |
| `xp_level_label` | Level label | `"Level"` | "Level 3 · Achiever". |
| `xp_next_text` | Next level text | `"{points} XP to {level}"` | `{points}` = XP still needed, `{level}` = next level. |
| `xp_max_text` | Highest level text | `"Highest level reached"` | |
| `xp_base_level` | Start level name | `"Starter"` | The level every student begins in when the lowest Level block starts above 0 XP. |

### Styling
Two headers. The icon itself is a theme setting: `icon_xp` in Settings → Jiffy - Icons (see the preferences skill).

| Setting ID | Label | Type | Default | Notes |
|---|---|---|---|---|
| `xp_icon_color` | Icon color | color | `""` | Header "XP icon". The XP icon (title bar pill without "Create button" or with Button style Outline, completion popup, Rewards total, XP points overview) and its effects: sparks and pulse ring. Text (the floating "+XP", the count-up number, the popup's "+XP" number) always keeps its own text colour. On a solid pill the icon follows the button text instead. The icons flying in after a popup take the colour of the icon they land in. Blank: the colour of the text around it (title text, Rewards text), so it always stays readable. |
| `bar_color` | Bar color | color | `""` | Header "Progress bar". The filled part of the bar (hover popover, completion popup, Rewards overview and its module mini bars). Blank: primary color. The Rewards XP breakdown donut uses six lightness steps of this colour's hue. Level icons without their own `icon_color`, and the level-up popup's icon circle and button, use this colour too. |
| `bar_gradient` | Bar gradient | select | `"none"` | `"none"` or `"linear"`. Fill only, always left to right (no angle setting). |
| `bar_gradient_color` | Bar gradient second color | color | `""` | Blank: a clearly lighter (dark bar, 50% white) or darker (light bar, 35% black) shade. Hidden while `bar_gradient` = none. |
| `bar_track_color` | Track color | color | `""` | The empty part of the bar, one flat colour; also the module mini bars and (softened) the track of the Rewards XP breakdown donut. Blank: `#bbbbbb`. |


### Block: `xp_level` — "Level"
| Setting ID | Label | Type | Default | Notes |
|---|---|---|---|---|
| `name` | Level name | text | `"Starter"` | A new block is the 0 XP start level by default; add the next levels above it. |
| `min_xp` | XP needed | text | `"0"` | Whole number. Blocks are sorted by this value, not by their order. |
| `icon` | Icon | select | `"fas fa-star"` | `"fas fa-star"` (Star), `"fas fa-gem"`, `"fas fa-bolt"`, `"fas fa-medal"`, `"fas fa-trophy"`, `"fas fa-crown"`, `"fas fa-seedling"`, `"fas fa-compass"`, `"fas fa-rocket"`, `"fas fa-fire"`, `"fas fa-shield-alt"`, `"fas fa-heart"`, `"custom"`. |
| `icon_custom` | Custom icon | text | — | A Font Awesome class, e.g. `"fas fa-dragon"`; a full `<i class="…">` tag is accepted too. Only used with `icon` = `"custom"`. |
| `icon_color` | Icon color | color | `""` | Blank: the bar color (`bar_color`). Use per-level colours for a bronze/silver/gold feel. |

Without any Level block Nexus uses Starter 0 (seedling), Explorer 100 (compass), Achiever 300
(medal), Master 600 (crown) in the accent colour. **The first Level block replaces all four
defaults.** When the lowest block starts above 0 XP, Nexus puts a start level under it at 0 XP
(`xp_base_level`, default "Starter", seedling icon), so reaching the lowest block is a real
level-up; a block at `min_xp` `"0"` replaces that start level.

The level icon shows large in the level-up popup, before the level name in the completion popup,
in the Rewards ladder (levels not reached yet are dimmed) and in the Rewards head, and small in
the hover popover of the pill. On a level-up the icon shakes once (part of
`xp_animations`).

### Block: `xp_bonus` — "Bonus lessons"
| Setting ID | Label | Type | Default | Notes |
|---|---|---|---|---|
| `posts` | Post IDs | text | `""` | Comma-separated post IDs. |
| `points` | Bonus XP per post | range 0–500 | `"25"` | On top of the normal lesson XP. |

### Block: `xp_offer` — "Offer XP"
XP for owning an offer, without a badge. Typical use: a ghost offer granted by an automation after a
form, a live session or an assignment, so students earn XP for things outside the lessons. Checked by
Liquid on every page (`currently_owned?`), so it needs no badge on the page and no outline cache. XP that
came in between visits floats "+X" on the next visit, and a level-up follows on the product page.
The Rewards tab lists the blocks under Extra rewards (`jiffy_categories_rewards.xp_show_offers`).

| Setting ID | Label | Type | Default | Notes |
|---|---|---|---|---|
| `offer` | Offer | offer | `""` | The offer ID. A block without an offer is skipped. |
| `points` | XP for this offer | range 0–500 | `"25"` | |
| `name` | Name | text | `""` | Name in Extra rewards. Blank: the offer title. |
| `hint` | How to earn it | text | `""` | Under the name until the student owns the offer. |
| `link` | Link | action | `""` | The name links here until the student owns the offer (a form, a lesson, a checkout). |
| `visibility` | Show in Extra rewards | pill_tabs | `"always"` | `"always"`, or `"earned"`: a surprise, left out of the list and the maximum XP until owned. The editor always shows it. |

Do not combine an `xp_offer` block with an Offer badge (`jiffy_badges`) on the same offer: both count, so
the student earns the XP twice. Use the badge when a visible badge is wanted, the block otherwise.
A badge can also unlock at a level (`visibility_trigger` = `"level"` in `jiffy_badges`); such a badge gives no XP.

### Example: turn XP on with three levels
Read the section first and send every existing block ID plus the new ones in `block_order`.
```json
{"sections": {"jiffy_xp": {
  "settings": {"xp_enabled": "show"},
  "blocks": {
    "lvl1": {"type": "xp_level", "name": "Starter - 0 XP", "settings": {"name": "Starter", "min_xp": "0"}},
    "lvl2": {"type": "xp_level", "name": "Explorer - 150 XP", "settings": {"name": "Explorer", "min_xp": "150"}},
    "lvl3": {"type": "xp_level", "name": "Master - 500 XP", "settings": {"name": "Master", "min_xp": "500"}}
  },
  "block_order": ["lvl1", "lvl2", "lvl3"]
}}}
```
On a course where XP was never saved, the section is new to the saved data: follow this write with a
second, separate write `{"content_for_index": []}` and check the index (see "A section that is not
saved yet" in the main skill). Without it the levels work for students but the editor does not show
the Level blocks and deletes them on Save.

## Choosing level thresholds
In the theme editor, the **XP points** button in the Jiffy toolbar (next to Find IDs) shows what the
course is worth with the current settings: XP per module with a running total, the course bonus,
bonus lessons, badges and offers, and for each level when it is reached. Thresholds at the running total
of a module end make a level feel like a chapter finished. Without the editor, estimate the
maximum as lessons × `xp_per_lesson` + modules × `xp_per_module` + `xp_course_complete` + badge XP (all without the excluded categories and lessons)
+ bonus XP + offer XP, and keep the highest level at or below it.

## Pitfalls
- Off by default: nothing shows until `xp_enabled` = `"show"`.
- A Kajabi quiz completes the lesson even with a failing score, so it earns lesson XP too.
- A module with 0 posts earns nothing; a locked or scheduled module can only be completed once released.
- Unmarking a lesson lowers the XP again; replaying a completed lesson earns nothing.
- On a very large course (above 6,000 lessons or 250 category pages, or one that does not fit in the browser's storage) the cache holds only the modules the student has opened: bonus lessons, excluded lessons and post-triggered badges may not resolve there, and the XP total can be off. Avoid them on such a course; lesson, module and course XP come from the page itself and stay right.
- Bonus lessons and post-triggered badges are read from the sidebar outline cache. On a fresh session
  they can take a few seconds to count; the last total the student saw is shown meanwhile.
- `min_xp` above the course maximum makes that level unreachable; the XP points overview flags it.
- Badge XP is set per badge in `jiffy_badges` (`xp`), not here.
- Use `xp_exclude_categories` for a "Start here", resources or live-replay module that students never
  finish; otherwise nobody earns the course XP. Excluding a category is exact at once; an excluded lesson
  counts as completed (no XP) until the outline cache has found it, so the total never runs ahead.
- On an excluded lesson the completion popup shows no XP block (unless it is a bonus lesson: then only
  the bonus XP).
