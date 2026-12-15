# Linktopay Checkout — AI skill

**Theme:** Linktopay Checkout by Linktopay (theme author: Bastiaan de Koning) · **Version line:** 5.8.x
**Type:** a Kajabi landing page with the Linktopay payment form inside it

> **Version check first.** Compare the version line above with `theme.version` in the
> `get_theme_content` response (`v5.8.2` → line 5.8). If it differs, read
> `https://raw.githubusercontent.com/Bastiaandk/jiffy-skills/main/linktopay-skills/v<X.Y>/linktopay-skill.md`
> instead (X.Y = the first two numbers of `theme.version`). No folder for that line: follow
> `_defaults` and the rules below that do not depend on a setting.

This file covers only the Linktopay parts of the page. Everything else on it (header, footer,
text, images, testimonials, Kajabi blocks) is a standard Kajabi landing page: Kajabi's own
guidance and `_defaults` cover it.

---

## 1. What Linktopay is, and who does what

Linktopay is an external checkout for Kajabi. It takes the payment through the creator's own
Mollie account (iDEAL | Wero, Bancontact, cards and more), handles VAT and invoices, and then
gives the buyer access in Kajabi. Kajabi keeps the products, access, emails and website.

- **One checkout page = one product.** Every product the creator sells has its own landing page
  made from this template. A second product is a duplicate of the page with its own product in
  the Linktopay Editor and its own webhook.
- **The offer in Kajabi is free.** It only grants access. The price, installments and
  subscriptions are set in the Linktopay Editor, never in the offer. Creators often call this
  free offer the **ghost offer**.
- **Kajabi checkout features do not work with Linktopay:** prices and payment plans in the
  offer, Kajabi coupons, order bumps and Kajabi upsells, cart abandonment emails, the Kajabi
  affiliate program, and Kajabi's sales reports. Linktopay has its own discount, coupon codes
  C1–C3, upsell, referrals and dashboard.

## 2. Three places, and what you can do in each

| Place | What lives there | You (via MCP) |
|---|---|---|
| **Theme settings** of the landing page | Linktopay Editor section (`ltp_main`), the blocks `linktopay`, `ltp_upsell_choice`, `review` | Read and write |
| **Linktopay Editor** (the iframe from `app.linktopay.nl` inside the page editor) | The product: name, price, VAT, invoices, discount, coupons, extra fields, **the Kajabi activation webhook** | **Nothing.** You cannot read or write it. Guide the creator step by step. |
| **Kajabi admin** | The free offer, its automations, its **activation URL**, forms | Create and read offers, automations and forms where the connector allows it. The activation URL is **not** returned by the MCP: the creator copies it. |

Never claim you have set a price, a VAT rate, a coupon or the webhook: those exist only in the
Linktopay Editor. Tell the creator exactly what to fill in, in which tab, and ask them to confirm.

## 3. Recognise the page

- `theme.name` is usually "Linktopay Checkout", `theme.themeable_type` is `LandingPage`.
- The section `ltp_main` (name in the editor: **Linktopay Editor**) carries this file's
  `ai_guide`. It is rendered on every Linktopay page, above the header, and only in the editor.
- The checkout itself is a block of type `linktopay` inside a normal `section`, usually named
  "Linktopay Checkout (do not hide)". **Never hide or delete it**: without it there is no form.
- `_defaults` lists the block defaults as `section/linktopay`, `section/ltp_upsell_choice` and
  `section/review`. `_defaults` wins over this file when they disagree.

## 4. Theme settings you may write

### Linktopay Editor (`ltp_main`)

| Key | Label | Values / notes |
|---|---|---|
| `ltpmainshow` | Show Editor | `hide` · `main` · `upsell` (label "Combi"). Editor-only: switches which product the Linktopay Editor shows. Visitors never see it. Set it to `main` or `upsell` only when the creator is about to work in the Linktopay Editor; `hide` shows the page as customers see it. |
| `ltptypage` | Main Product - Thank You Page | Where the buyer lands after buying the main product. A Kajabi action/URL (`/resource_redirect/...` or a full URL). Empty = the site's homepage. |
| `ltptypageupsell` | Optional: Combined Thank You Page | Same, for the combi product. Empty = the main thank you page. |
| `btn_background_color`, `btn_text_color` | Button Color, Button Text | Checkout button colours. Empty = the theme's primary colour and light text. |
| `ltplanguage` | Editor Language | `en` · `nl`. Language of the Linktopay Editor only, not of the checkout. |

The thank you page is set **here**, sent to Linktopay when the creator saves the Linktopay
Editor. Post-purchase settings in the Kajabi offer do not apply.

### Linktopay Checkout block (`linktopay`)

Text above the form (`text`), an optional image above (`image`, `hide_image`) and below
(`image_bottom`, `hide_image_bottom`) the form, for example payment method logos, plus the usual
Kajabi background, border, layout and animation keys. The form itself is not a setting.

### Linktopay Upsell Choice block (`ltp_upsell_choice`) — the recommended upsell

The buyer picks the main product or the combi (main + upsell) **before** filling in the form, so
they fill it in once. On the live page it hides the old upsell checkbox of the Simulate Cart.

| Key | Label |
|---|---|
| `main_title`, `main_sub`, `main_price` | Main Title, Main Subtitle (optional), Main Price |
| `upsell_title`, `upsell_sub`, `upsell_price` | Combi Title, Combi Subtitle (optional), Combi Price |
| `show_upsell_image`, `upsell_image` | Show Combi Image, Combi Image |
| `start_choice` | Start Selection: `none` (Customer chooses first, recommended; the form stays hidden until a choice), `main`, `upsell` |
| `placeholder_text` | Text shown before a choice is made |
| `notice_text` | Text shown after switching option (the other form has to be filled in again) |
| `accent_color` | Selected Color |

### Linktopay Simulate Cart block (`review`)

A cart summary next to the form. It **calculates nothing**: every name, price, total and VAT line
is text the creator types. Main lines: `review_item1`/`review_result1` (name, price),
`review_item2`/`review_result2` (optional line), `review_item5`/`review_result5` (total),
`review_item6`/`review_result6` (optional VAT line). Upsell lines: `review_item3`/`review_result3`,
`review_item4`/`review_result4`, `review_item7`/`review_result7` (combined total),
`review_item8`/`review_result8`. `activate_upsell` shows the upsell checkbox with `upsell_text`
and `upsellimage`; `edit_upsell` shows the upsell lines in the editor only.

### Rules for these blocks

- **At most one upsell choice per page:** either one Upsell Choice block, or one Simulate Cart
  with Activate Upsell on, not both and not two of either. The editor shows a red warning
  otherwise.
- **Prices are text.** Every price in these blocks must match the price in the Linktopay Editor
  (main product and combi product). When the creator changes a price, remind them to change it
  in both places.
- Both blocks are optional and hidden by default in the template. Unhide one only when the
  creator sells an upsell.

### Assistant access: `ltp-usid`

Top-level setting, per checkout page. In the editor: group **Linktopay Overwrite**, field
**Enter code** (the course calls it "Linktopay override › Second account ID"). Default: empty.

- The Linktopay account is linked to the **main user** of the Kajabi account. The Linktopay Editor
  opens the account of whoever is logged in. An assistant with their own Kajabi login (two-step
  verification on) therefore sees no products, or an empty account.
- The fix is the main user's Kajabi user ID in this field. The editor then opens the main user's
  account for everyone who works on the page. It only works for people who can already log in to
  that Kajabi account.
- **Empty** = the logged-in user's own account (the normal case). **A value** = set on purpose so
  assistants can work in the editor. Both are fine; do not report a value as a problem.
- **Write it only when the user asks** and gives the code (the "Find your user ID" tool from the
  course lesson "Give your assistant access" shows it), or asks to copy it from another checkout
  page on the same site. Never guess it.
- **Never clear or change an existing value** without asking: assistants lose access to the
  editor, and a wrong ID opens another account.
- Relevant when the user reports that the Linktopay Editor is empty or shows the wrong products
  for an assistant: check this field on that page.

### Never write

- `ai_guide`, `ai_guide_lock`: they point to this file.

## 5. The Linktopay Editor (creator does this; you explain)

Path: Website › Landing Pages › the checkout page › ••• › Edit design › **Linktopay Editor** in
the sidebar › Show Editor: **Main** (or **Combi** for the combined product). The editor opens at
the top of the page. Tabs, from left to right:

| Tab | What goes in |
|---|---|
| Form | Product name (on the invoice), checkout language (EN, NL, DE, FR), **Test mode** (on at the start: payments are simulated), optional phone / date of birth, hide address fields, default country, one free field |
| Amount | Price **excluding VAT**. One-time, installments (every 1, 2 or 3 months, number of payments), monthly or yearly subscription, or a combination the buyer chooses from |
| VAT | Standard (creator's country), Digital service (buyer's country for consumers) or a custom rate. Option to hide VAT (consumers only; still enter the price excl. VAT, use the third decimal for a round total). Company details + valid EU VAT number = reverse charge |
| Invoices | Invoice on by default; off, or an extra line of text |
| Maximum | Sales limit, e.g. 30 seats |
| Discount | Fixed amount or percentage. For installments and subscriptions use a **percentage**: a fixed amount is taken off every payment |
| C1, C2, C3 | Up to three coupon codes, each with its own discount and optional end date |
| Extra | Free fields: Text, Select, Radio, Email, Check. Options separated by commas; end the last option with a colon to let the buyer type their own answer. Not visible? Linktopay switches it on per account on request |
| Kajabi | The **activation webhook** of the free offer (see §6) |

**Save twice:** first the save button below the Linktopay Editor (stores the product at
Linktopay), then the page in Kajabi. "Save page to show checkout" in the editor means the page is
not saved yet or has no product.

**Test:** with Test mode on, buy the product with a new email address each time (Kajabi sends
login details only once per address, e.g. `name+test1@gmail.com`). Then switch Test mode off.

## 6. Access in Kajabi: the free offer and its webhook

1. **One-time setting:** Settings › Checkout › "Automatically sign up customers to your email
   list when they purchase a paid Offer" must be on.
2. **Create a free offer** that grants the product(s). Via MCP: `create_offer` with free pricing
   and the product IDs; it is created as a draft. Ask before publishing it. Name it clearly, e.g.
   "Online course (LTP)".
3. **Automations** on the offer use the trigger **Offer is granted**, never "Offer is purchased"
   (that only fires for Kajabi's own payments).
4. **The activation URL — the creator copies it.** Sales › Pricing › Offers › the offer › ••• ›
   Webhooks › Inbound Webhooks › copy **Activation URL** (the top field, not the Deactivation
   URL), then Cancel. It starts with `https://checkout.kajabi.com/webhooks/offers/`.
5. **Paste it** in the Kajabi tab of the Linktopay Editor, then save twice (§5).
6. **Link to the checkout** with a button or card to the landing page. An offer block cannot link
   to a landing page.

The webhook passes only the buyer's **name and email** to Kajabi. Extra fields, address and
chosen dates do not come along; for that, see §8.

## 7. Upsell: main product + combi

Linktopay sells a combi as a separate product, not as an add-on:

- **Linktopay:** two products on the same page. Show Editor **Main** = the main product. Show
  Editor **Combi** = main + upsell, with the combined name and the **combined price**. Each has
  its own webhook.
- **Kajabi:** two free offers: one granting the main product, one granting main + upsell. The
  combi offer's activation URL goes in the Kajabi tab of the Combi editor.
- **On the page:** unhide the Linktopay Upsell Choice block (recommended), or the Simulate Cart
  with Activate Upsell. Fill in the same names and prices as in the editor.
- **Thank you pages:** `ltptypage` for the main product, optionally `ltptypageupsell` for the
  combi.

## 8. All checkout data in Kajabi via Mollie and Zapier

Use this route only when the creator wants to act in Kajabi on what the buyer filled in: a chosen
date for a live training, answers to extra questions, or a shipping address.

Requirements: a paid Zapier plan (Kajabi is a premium app there) and Kajabi Growth or higher
(automations with conditions).

1. **Linktopay:** add the free fields in the Extra tab. **Leave the Kajabi tab empty** for this
   product: the Kajabi form gives access, and a webhook as well would send two access emails.
2. **Mollie:** nothing to build. Linktopay already sends each payment with the buyer's email and
   the field answers. The Mollie account must be live.
3. **Kajabi:** a form with a custom field per free field, with the **same name**. The form's
   settings grant the offer (switch off "Send offer grant email" when an automation sends the
   welcome email). Zapier needs the Kajabi API key and secret (Settings › Site Details).
4. **Zapier:** trigger Mollie › New Payment (Live Mode yes) → Filter: Status exactly matches
   `paid` and the product contains the product name → Kajabi › Create Form Submission with email,
   name and each custom field mapped. One Zap per product.
5. **Kajabi automations** on the form with a condition on the field value, e.g. "Training date
   contains January" → subscribe to sequence or add tag.

Not instant: Zapier polls Mollie every few minutes; mention that on the thank you page. Payments
paid later can be missed by the filter; Mollie has a Zapier template that checks status later.

You can build the Kajabi form and automations where the connector allows it. You cannot build
the Zap or touch Mollie: give the creator the steps.

## 9. Talking to the creator

- Use the names the creator sees: Linktopay Editor, Show Editor (Hide / Main / Combi), the tab
  names, Linktopay Checkout, Linktopay Upsell Choice, Linktopay Simulate Cart. IDs only in API
  calls.
- Reply in the creator's language. The Linktopay Setup course on linktopay.eu covers every step
  in English and Dutch; point to it for screenshots.
- Account details (contacts, Mollie keys, logo, invoice numbering) are set once in the Linktopay
  Editor before activation; after activation they are changed by Linktopay support
  (info@linktopay.nl).

## 10. Before any write

- **Writes are immediate.** A landing page theme has no draft layer. Ask before writing to a
  published checkout page.
- **Send only changed keys.** `update_theme_content` deep-merges a partial settings hash.
- **Read back after every write** with `get_theme_content` (`section_filter`).
- **The theme schema wins:** if this file and `_defaults` disagree, follow `_defaults`.
