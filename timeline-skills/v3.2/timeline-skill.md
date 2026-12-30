# Timeline Funnel — AI skill

**Theme:** Timeline Funnel by JiffyCoursesOnline (theme author) · **Version line:** 3.2.x
**Type:** a Kajabi landing page used as a setup wizard for an evergreen countdown funnel

> **Version check first.** Compare the version line above with `theme.version` in the
> `get_theme_content` response. If it differs, read
> `https://raw.githubusercontent.com/Bastiaandk/jiffy-skills/main/timeline-skills/v<X.Y>/timeline-skill.md`
> instead (X.Y = the first two numbers of `theme.version`). No folder for that line: follow
> `_defaults` and the parts of this file that do not depend on a setting.

---

## 1. What this page is

Timeline Funnel gives every subscriber a personal deadline. The clock starts when that person opts
in, not on a fixed date.

**The page you are looking at is not a page for visitors.** It is a setup wizard with 8 steps. Its
settings generate code and links, and the creator copies those to the real funnel:

| Part of the funnel | What it needs from the wizard |
|---|---|
| **Kajabi form** with its own Timeline field | Nothing. The field's number goes *into* the wizard (Field ID) |
| **Opt-in page** (or a Zap) | The trigger code from Step 3 |
| **Special offer page** | Part 1 (redirect guard) and Part 2 (timer) from Step 6 |
| **Emails** | The personal link from Step 7 |
| **Page after expiry** (optional) | Nothing. Its URL goes *into* the wizard |

How it runs: the subscriber submits the form → a personal code with the start time is saved in the
Timeline field of the contact → the offer page reads that code from the link (`?t=...`) → Part 1
calculates the deadline and shows the page or handles the expiry → Part 2 shows the countdown.

**The most important rule: a setting changed here changes nothing in the live funnel until the
matching code is copied and pasted again** (§5). Never report a change as live after only writing
the setting.

**This page always stays a draft.** Never publish it: no `update_landing_page` with `publish_at` on
this page, also not as part of "make my funnel live". The wizard and its Copy buttons work in the
editor of a draft page. Going live means publishing the opt-in page and the special offer page. If
the user asks to publish this page, explain that and ask which page they mean. Already published?
Tell the user it can go back to draft, and do that only after a yes.

## 2. Start here

Read the wizard first: `get_theme_content` with `section_filter: "timeline_countdown"`. A key that
is missing from `settings` has the value in `_defaults`. Then work out which job this is:

| The user wants | Do |
|---|---|
| A new funnel | §3 intake, then §4 playbook |
| To change something | §5 |
| To fix something | §6 audit, then §7 |
| To know how it works | Explain from §1; write nothing |

**Then check whether the setup is complete.** The wizard shows red messages in the editor for missing
settings; you do not see those, so check the values yourself. Empty or missing means **not finished**,
not "a choice":

| Incomplete when | Wizard | What to do |
|---|---|---|
| `tlenable_end_action` is `redirect` and `tlaction` is empty | Step 4, red | Ask for the redirect URL, or whether the page should stay open (`none`). The template starts like this. Until it is solved, expired visitors get a page that keeps reloading |
| `timelinestart` is `form` and `optin_url` is empty | Step 3, red | Ask for the opt-in page URL |
| `special_offer_url` is empty | Step 7, red | Ask for the offer page URL. Without it there is no email link |
| `hidequery` is on and `setcookie` is off | Step 6, red | Turn the cookie on |
| Redirect tracking is enabled and `tlredirect_extra_params` has invalid names | Step 4, red | Correct or remove names that contain characters other than letters, numbers, `_` or `-`, or equal `t` |
| `timelineform` is empty, or that form has no field `custom_<tlcustom>` | Step 1, no red message | Do Steps 1 and 2 of the playbook. The template's own form and Field ID belong to another site |
| Days, hours and minutes are all 0 and `tltimeendday` is off | No message | Ask for the duration |

Name what is incomplete in your first answer. **Do not let the creator copy Part 1 or call the funnel
ready while something in this table is open.** Never fill in a made-up URL to get rid of a message.

If the request is only "look at this page", say in two or three sentences what the page is, what is
already filled in and what is still missing, and ask what they want to do.

**One setup page per funnel.** Wizard already filled for another funnel? Ask the creator to duplicate
the page in Kajabi and work on the copy. The MCP cannot duplicate pages, and `create_landing_page`
does not carry this theme. Never overwrite another funnel's settings.

## 3. Intake for a new funnel

Look up what you can (forms, landing pages, sequences), then ask everything that is left in **one
message**, with a default per question. Write nothing until the user answers or accepts the defaults.

1. **What is the offer**, and what does the subscriber get for opting in?
2. **How long does the offer last?** Default: 3 days, plus the time until midnight.
3. **What starts the clock?** A Kajabi opt-in form (default), or Zapier for a start outside Kajabi.
4. **Which pages exist already?** Opt-in page, special offer page, page after expiry.
5. **What happens at the deadline?** Default: redirect to a page without the special price.
6. **Which emails** should go out? Default: one at the start, one halfway, one on the last day. The
   form uses Single Opt-In (§4, Step 1).
7. **Style:** brand colours for the timer and the language of the labels.

Tell the user where the timer stops: it closes the *page*, not the Kajabi offer. Someone who has the
direct checkout link can still buy. So put the checkout link only on the special offer page, not in
emails. And a deadline should be real: do not suggest one that means nothing.

## 4. Playbook: build a funnel

**Who copies and pastes?** Steps marked "creator" are for the creator, unless you can operate their
browser (for example Claude in Chrome). Then offer to do the copying and pasting yourself:

1. **Ask first.** Name the pages you will change and what goes where. Wait for a yes.
2. Reload the wizard in the Kajabi editor, so the code has the latest settings. Click the **Copy
   button** and paste in the Custom Code block on the target page. **Never type, rebuild or shorten
   the code**, and do not send it through `update_theme_content`.
3. The button shows **Copied ✓** for 3 seconds when it worked. "Copy failed, try again" means nothing
   was copied: do not paste. Opening the opt-in page with `?jiffytestmode` shows a browser message
   that can block you until someone clicks OK; tell the creator beforehand.
4. Replacing code: remove the old code from the block completely before you paste.
5. Save the page, then check the pasted code with the audit in §6.

If copying or pasting fails, give the creator the instructions instead. No browser access: the
creator does it, as described per step.

Do the steps in this order. Confirm the plan with the user before you create or change anything on
their site.

### Step 1 — Form and Timeline field (you)

1. Every funnel needs its **own** custom field. Two funnels with the same field overwrite each
   other's deadlines.
2. Check `get_form` first: a field made for this funnel may already exist on the form or under
   `available_fields`.
3. No field yet: create it with `update_form` (existing form) or `create_form` (new form), through
   `custom_fields`: type `TextField`, `required: false`, and a recognisable title such as
   "Timeline - Spring offer". **Never make it required**: visitors do not see it.
4. Read the form back with `get_form`. The **Field ID is the number in the field's `handle`**:
   `custom_7` → Field ID `7`. Do not use the field's long `id`.
5. **Use Single Opt-In.** This is our advice for every Timeline Funnel. New Kajabi forms are set to
   Double Opt-In by default, and the MCP cannot see or change it. Ask the creator to set it in
   Kajabi: Marketing › Forms › the form › Opt-in Settings › **Single Opt-In**.
   **Warn the creator who wants to keep Double Opt-In:** the timer starts when the form is submitted,
   but for someone who is not subscribed yet, the contact, the Timeline field and the emails only
   follow after they confirm by email. The time until then is lost. Advise against Double Opt-In with
   a short timer, such as 1 hour: the offer can be over before the first email arrives. If they still
   choose it, use a longer duration and plan the emails for late confirmation.
6. Check that visitors can submit the form: a required dropdown without options blocks every opt-in.

### Step 2 — Field ID and cookie (you)

Write `timelineform` (the form's ID), `tlcustom` (the Field ID) and keep `setcookie` on. The wizard's
Step 1 shows the same number in the editor.

### Step 3 — Start of the funnel (you + creator)

- **Form:** set `timelinestart: "form"` and `optin_url` (full URL of the opt-in page). On the opt-in
  page, the form block needs this form (`form`) and the special offer page as thank-you page
  (`thank_you`). You can set both with `update_theme_content` on that page; ask first when the page
  is published. Use the **full URL**, not an internal page link. Opt-in and offer page must be on
  the **same Kajabi site and domain**: the trigger keeps only the path of the thank-you URL.
- **Creator:** Step 3 › **Copy Trigger for Opt-in Form** › paste in a Custom Code block at the
  **end** of the opt-in page. One copy of the trigger works for every form on that page that has the
  Timeline field; other forms are skipped. Set the special offer page as thank-you page on each of
  those form blocks. Triggers copied before 3.2.8 only support the first form on the page.
- **Zapier:** set `timelinestart: "zapier"`. Creator: **Copy Trigger for Zapier** › paste in a Code
  by Zapier step (JavaScript) › map its output `timeline` to the Timeline field of the contact in
  the Kajabi step. You cannot build the Zap.

### Step 4 — Duration and expiry (you)

Set the duration and the action at the deadline (§8). Check:

- **Redirect needs a URL.** `tlenable_end_action: "redirect"` with an empty `tlaction` makes the
  offer page reload endlessly for expired visitors. The setup is incomplete until it is filled (§2).
- The redirect URL is a **different page**, and that page does not contain Part 1.
- **"Till midnight"** extends the offer to 23:59 of its last day, in the visitor's time zone. Opt-in
  Monday 10:00 with 1 day and 3 hours = Tuesday 13:00, so the offer ends Tuesday 23:59.
- **Preserve tracking parameters on redirect** is optional and off by default. When on, it forwards
  `utm_*`, `fbclid`, `gclid`, `gbraid`, `wbraid`, `msclkid` and valid additional names from the offer
  URL. Incoming values replace matching destination parameters. Only values present on the offer
  page are forwarded. Discuss consent and privacy before forwarding them to another domain.

### Step 5 — Look of the timer (you)

Set colours, sizes and label texts (§8). The wizard shows a live preview; ask the user to check it
there. Settle this before the creator copies Part 2.

### Step 6 — Special offer page (creator)

Before you ask the creator to copy, read the wizard back and check that Steps 2, 4 and 5 are final.
Then:

1. **Copy Part 1 — Top of page** › paste **once**, in a Custom Code block **at the very top** of the
   special offer page, above all other content.
2. **Copy Part 2 — Timer display** › paste in a Custom Code block wherever the timer should appear;
   more than one is fine. Part 2 does nothing without Part 1.

Leave Part 1 off the opt-in page, the page after expiry and this setup page.

### Step 7 — Emails (you + creator)

1. Set `special_offer_url`: the full URL of the offer page, **without** anything after a `?`.
2. The email link is `<special_offer_url>?t={{custom_<Field ID>}}`, for example
   `https://www.example.com/offer?t={{custom_7}}`. Use it for **every** link to the offer page.
3. Create the sequence and its emails as drafts if the user wants that. Afterwards read each email
   back: the link must still contain the literal `{{custom_7}}`, not `%7B%7Bcustom_7%7D%7D`.
4. **Every email must arrive before the deadline.** Compare the day offsets with the duration.
5. The form must start the sequence: an automation "form is submitted" → "subscribe to sequence".
   Different forms on the opt-in page each need their own automation.
6. Sequence emails you add are drafts. The creator opens and saves each one in Kajabi.

Only contacts who came through the trigger have a code. Existing contacts who get the link in a
broadcast have an empty field and are treated as **expired**. Send them through the opt-in page
first.

### Step 8 — Test (creator)

Use a browser that is not logged in to Kajabi.

1. **Looks and expiry settings:** open both pages with `?jiffytestmode` behind the URL. This clears
   the timeline cookies and always shows the full duration. It never redirects.
2. **The real thing:** opt in with a new email address and check that (a) you land on the offer page
   with a running timer, (b) the Timeline field of the contact is filled, (c) the link in the first
   email opens the page with the same remaining time. With several forms, test each one, each time
   as a new visitor: a new email address and no timeline cookie (open the opt-in page once with
   `?jiffytestmode`, then again without it). With Double Opt-In, confirm the email before you check
   the contact; until then the submission shows "Pending confirmation" and there is no contact.
3. **Expiry:** the only true test is a short duration (for example 2 minutes, midnight off), with
   Part 1 copied again. Put the real duration back afterwards **and copy Part 1 again**.

### Finish

Run the audit in §6. Then report: what you set, what the creator still has to copy and where, the
email link, the two test links, and anything you could not check.

## 5. Changing an existing funnel: what has to be copied again

| Changed setting | Copy and paste again |
|---|---|
| Duration, midnight, expiry action, redirect URL, messages, redirect tracking settings | **Part 1** |
| Hide Timeline Code from URL | **Part 1** |
| Timer colours, sizes, labels, days/seconds, animation | **Part 2**, at every place it is used |
| Cookie on/off or cookie days | **Trigger for opt-in form** and **Part 1** |
| Field ID | **Trigger for opt-in form**, **Part 1** and **every email link**; for Zapier: the field mapping in the Zap |
| Special offer page URL | Every email link, and the thank-you page of the opt-in form |
| Second form added to the opt-in page | Nothing if the trigger is from 3.2.8 or later. Older trigger: **Trigger for opt-in form**. Check the new form itself with §4, Steps 1, 3 and 7 |
| Opt-in page URL, Admin Preview Width | Nothing (only used inside the wizard) |

- **"Replace" means: remove the old code first.** With two copies of Part 1
  on a page, the first (often the old one) keeps deciding.
- **A new duration also counts for people who are already in the funnel.** The code stores the start
  time, not the deadline. Shorter can expire people at once, longer reopens the offer for some.
  Warn the user before they paste.
- **Changing the Field ID of a running funnel** cuts off everyone who is in it: their code is in the
  old field. Advise against it unless the old number was wrong.

End every change with the exact list: button name → page → place.

## 6. Audit: compare the live pages with the wizard

You cannot read the generated code in the wizard, but you **can** read what was pasted. Find the
opt-in and offer pages (`list_landing_pages`, match on URL), take `active_theme_id` from
`get_landing_page` and read the page with `get_theme_content`. Pasted code is in blocks of type
`code`, setting `code`. Look at the `const settings = {...}` part.

**Opt-in page**
- A code block contains `Timeline code for Kajabi form and landing page`, and it is visible.
- `tlcustom` = the Field ID; `setcookie` and `setcookiedays` match the wizard.
- Every form block that belongs to the funnel uses a form with the field `custom_<Field ID>`, not
  required, and has the full URL of the special offer page in `thank_you`.
- More than one form block on the page, also when one is not part of the funnel? The trigger must
  contain `connectForm`. If it does not, it was copied before 3.2.8 and only the first form on the
  page works.

**Special offer page**
- Exactly one block contains `Timeline Guard Script - Part 1`. It is the first content of the page
  and is not hidden (section, block, desktop and mobile).
- `setcookienumber` = the Field ID; `tltimeday`, `tltimehour`, `tltimemin`, `tltimeendday`,
  `tlenable_end_action` and `tlaction` match the wizard.
- Check that the copied Part 1 matches the redirect tracking setting; when enabled, it contains
  `incomingTrackingParams` and the valid additional names in `additionalTrackingParams`.
- At least one block contains `Part 2: Timer display`, below Part 1.

**Emails:** each link to the offer page ends in `?t={{custom_<Field ID>}}`.

A difference means: the wizard was changed after the last copy. Ask which version is right before
advising to paste again; the live page may be the intended one.

The page may be on a site or in a place you cannot read (another platform, a Zap). Say what you
could not check.

## 7. Troubleshooting

Run the audit first; it finds most causes. Explain the cause in the words of the wizard.

| Symptom | Likely cause |
|---|---|
| Timer shows `--` and does not count | Part 1 is missing on that page |
| Everyone is redirected at once | No code in the link; wrong Field ID; or the offer really expired |
| Redirected right after opting in | Wrong Field ID; trigger missing on the opt-in page; thank-you page is an internal link or on another domain |
| First form works, second form redirects or keeps reloading | The trigger was copied before 3.2.8: copy it again and replace the old code |
| Submission is there, but no contact and no emails | The form uses Double Opt-In and the subscriber has not confirmed yet. The timer is already running: advise Single Opt-In |
| Nobody can submit the form | A required field cannot be filled in, for example a dropdown without options |
| Offer page keeps reloading | Expiry action is Redirect, but the redirect URL is empty or is the offer page itself |
| Existing contacts are redirected from a broadcast | They never opted in through the trigger, so their field is empty |
| Page flashes before the redirect | Part 1 is not at the very top |
| Redirected after a refresh | "Hide Timeline Code from URL" is on and the cookie is off |
| Timer starts again after a second opt-in | Cookie is off, another browser or device, or the offer page was never visited after the first opt-in |
| Always the full duration | Seen in the Kajabi editor, a preview, or with `?jiffytestmode` |
| Email link shows or sends the merge tag literally | Link was not copied exactly, or the braces were encoded |
| Two funnels mix up | Both use the same Field ID |
| Redirect message shows "X" instead of a number | Part 1 was copied before 3.2.7: copy it again |
| Tracking codes (UTM) disappear from the offer URL | Old Part 1 removes the whole query when Hide is on; copy the current Part 1 again |
| Tracking codes are missing after a redirect | Enable Preserve tracking parameters in Step 4, check they are present on the offer URL, and copy Part 1 again. Additional names must be valid |
| Offer with "till midnight" ends at an odd time instead of 23:59 | Part 1 was copied before 3.2.7 and the duration has hours or minutes: copy it again |
| Test link redirects | Part 1 was copied before 3.2.5: copy it again |

Not solved? The creator can mail hello@jiffycoursesonline.com with the URLs of the opt-in page, the
offer page and the redirect page.

**What the cookie does and does not do.** It keeps the first start time when someone opts in again in
the same browser. Another browser or device gives a new timer. Do not promise more than that.

## 8. Settings reference (`timeline_countdown`)

Values are strings in the API, also numbers; checkboxes accept `true`/`false`.

| Step | Key | Label · values |
|---|---|---|
| 1 | `timelineform` | Timeline Form · form ID |
| 2 | `tlcustom` | Field ID · number from `custom_<n>` |
| 2 | `setcookie`, `setcookiedays` | Use cookie to secure timer · Days expiration 1–365 (default 90; longer than the offer) |
| 3 | `timelinestart` | Start the funnel with · `form`, `zapier` |
| 3 | `optin_url` | Opt-in page URL · full URL, for the test link only |
| 4 | `tltimeday`, `tltimehour`, `tltimemin` | Days 0–500 · Hours 0–24 · Minutes 0–60 |
| 4 | `tltimeendday` | Add remaining time till customers midnight · extends the offer to 23:59 of its last day, in the visitor's time zone |
| 4 | `tlenable_end_action` | Action on expiry · `none`, `redirect` |
| 4 | `tlaction` | Redirect url · full URL, required with `redirect` |
| 4 | `tlredirect_preserve_tracking`, `tlredirect_extra_params` | Preserve tracking parameters on redirect · default off; extra names comma-separated, letters/numbers/underscore/hyphen only, `t` reserved |
| 4 | `tlredirect_delay`, `tlredirect_delay_seconds`, `tlredirect_delay_message` | Message before redirect · 1–30 seconds · text, `{n}` = seconds left |
| 4 | `tlenable_expired_message`, `tlexpired_message` | Only with `none`: full-screen message that covers the page |
| 5 | `tlnumber_size`, `tlnumber_weight`, `number_color` | Numbers · 0–150 px · 100–900 · color |
| 5 | `tlnumber_space`, `number_background_color`, `number_border_radius` | Cell Size 0–150 px (larger than the number size to have effect) · color · 0–50 % (50 = round) |
| 5 | `tlborder_width`, `tlborder_color`, `tlshadow_size`, `tlshadow_color` | Border 0–10 px · shadow 0–20 px |
| 5 | `tllabel_size`, `tllabel_spacing`, `label_color` | Labels · 0–150 px · 0–30 px · color |
| 5 | `field_space`, `field_bg_color` | Timer Padding · Timer Background |
| 5 | `showdays`, `showseconds`, `showseparator` | Checkboxes. Keep days on when the duration is 24 hours or more |
| 5 | `animationtype` | `none`, `flip`, `ring`. For ring: `ring_color`, `ring_track_color`, `ring_width` 1–8 |
| 5 | `days`, `hours`, `minutes`, `seconds` | Label texts, in the language of the offer page |
| 5 | `gridwidth` | Admin Preview Width · wizard only |
| 6 | `hidequery` | Hide only the Timeline `t` parameter from URL; other parameters remain · only together with `setcookie` |
| 7 | `special_offer_url` | Special Offer Page URL · full URL without `?` |

With `none` and no expired message, the page simply stays open after the deadline and only the timer
disappears. Mention that when the user picks it.

**Ignore** old saved keys the theme no longer uses: `setcookienumber`, `tlemail`, `tlcustomemail`,
`timeline_url`, `flipnumber`, `hidetimer`, `showcircle`. Do not write or remove them.

**Never write** `ai_guide`, `ai_guide_lock` (they point to this file) or `jiffylicense` (the
registration key, a global setting). Do not repeat the registration key in chat.

## 9. Rules for every write

- **Never write or reconstruct the generated code yourself**, also not from code you read on a page
  or from this file. The code always comes from the Copy buttons in the wizard, clicked by the
  creator or by you in their browser (§4). Do not edit a pasted block to change a value.
- **Writes are immediate** on every page. The setup page has no visitors, but the opt-in and offer
  pages do: ask before writing to a published page.
- **Send only changed keys.** `update_theme_content` deep-merges:
  `{"settings": {"sections": {"timeline_countdown": {"settings": {"tltimeday": "3"}}}}}`
- **Read back after every write** with `get_theme_content` (`section_filter`).
- **The theme schema wins:** if this file and `_defaults` disagree, follow `_defaults`.
- **Toolsets:** the connector keeps at most 3 active. You need `themes` all the time; switch between
  `forms`, `pages` and `emails` per step.

## 10. Talking to the creator

- Reply in the creator's language. Use the names from the wizard: "Step 6", "Part 1", "Field ID",
  "Copy Trigger for Opt-in Form". No setting keys, file names or script terms.
- Give copy instructions one at a time, as: which button → which page → where on that page → save.
- The wizard is at Website › Landing Pages › the Timeline Funnel page › Edit design. Ask the creator
  to **reload the editor** after you changed settings, before they copy anything: an editor that was
  already open can still hold the old values.
- Say clearly what is done, what the creator still has to do, and what is not tested yet.
