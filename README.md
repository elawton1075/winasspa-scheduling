# Wina's Therapeutic Thai Massage & Spa

Site copy, branding and scheduling config for the spa. This repo is the source of
truth. Acuity and Airo only store what is pasted into them, and neither remembers
why a value is what it is, so every non-obvious decision is written down here.

| Surface | URL |
|---|---|
| Website | `https://winastherapeuticmassage.com` |
| Booking | `https://app.squarespacescheduling.com/schedule/6b24f1f3` |
| Gift store | `https://app.squarespacescheduling.com/catalog/6b24f1f3` |
| Acuity branding and Custom CSS admin | `https://secure.acuityscheduling.com/preferences.php?tab=advanced` |
| Airo builder share | Redacted. The share link is an editable admin link, keep it out of this repo. Ask Eleanor for it. |

## Which file goes where

| File | Paste into | Notes |
|---|---|---|
| `acuity-advanced-css-nocomments.css` | Acuity > Account Settings > Advanced > Custom CSS | **This is the one to paste.** Comments stripped, same rules as the annotated copy. |
| `acuity-advanced-css.css` | Nothing | Annotated reference copy. Too large to read in the Acuity field. |
| `acuity-description.html` | Acuity > Scheduling Page > Scheduling instructions | Booking page instructions. |
| `acuity-catalog-description.html` | Acuity > business description field | Back link and gift terms. **Shared with the booking page**, see below. |
| `site-pages-copy.md` | Nothing | Page copy, deep-link table (section 7), nav plan (section 8), order to apply changes (section 6). |
| `booking-instructions.html`, `acuity-description-old.html` | Nothing | Older versions. Reference only. |
| `logo/`, `download.png` | Nothing | Brand source, the navy oval logo, plus mockups. |
| `*.jpg`, `*.jpeg` | Nothing | Sign, storefront and therapist photos. Brand reference only. |

## The Acuity Custom CSS field mangles what you paste

Every item below was found the hard way in December 2026. Each one fails silently
or takes the whole sheet down, so treat these as hard rules for anything added.

1. **`@import` is rejected outright.** The field answers "CSS is invalid. Please
   double check this is CSS styling only." Found by bisection: one plain rule
   saved, the same rule with two `@import` lines above it did not. Fonts are
   loaded with `@font-face` blocks pointing at the woff2 files Google serves.
   `@font-face` is on Acuity's documented supported list, a remote import is not.

   If the fonts ever stop loading, the version segment in each URL (v14 Marcellus,
   v24 Poppins) is Google's font revision and changes when a family is
   re-rendered. Re-fetch from `fonts.googleapis.com/css2` with a Chrome user
   agent and swap the URLs.

2. **Every `>` and `+` is stored HTML-escaped.** A child combinator arrives as an
   entity reference, so the rule is dead text and never applies. 31 rules were
   silently dead from this. Use descendant selectors, tag lists, or stable element
   ids (`#show-all-appointments-button`, `#show-all-products-button`) instead.

3. **Backslashes are stripped.** A CSS escape such as the arrow arrives broken.
   The banner uses the literal `←` character instead.

4. **A literal newline inside a `content` string terminates it early** and kills
   the rule. This removed the terms card from the page entirely.

5. **`:has()` is rejected**, and the validator refuses the entire sheet over it,
   which also breaks the working booking styling. Do not reintroduce it.

Also: never target a `css-*` class. Those are runtime-generated emotion hashes
(`css-7f8gq7`, `css-hkqyca`, and the rest). Confirmed by grepping both pylon
bundles: none appear in the shipped JavaScript, and they change on every deploy.

**Verify any change by fetching the live page and reading the inline
`<style type="text/css">` block.** That is what Acuity actually stored, and it is
the only reliable check. Both pages are client-rendered, so the DOM itself has to
be read from a browser.

## How Acuity renders booking and the gift store

Booking and the store are two bundles of the same app, "pylon". Booking loads
`main.en-US.*.js`, the store loads `catalog.en-US.*.js`.

- **Both render `<div id="pylon">`.** It is not a booking-only scope. A rule that
  must avoid the store needs a surface-specific ancestor.
- Custom CSS is delivered to both, inlined in the page source.
- Class names, all from Acuity's supported list
  (`https://developers.acuityscheduling.com/docs/custom-css`, append `.md` for
  plain markdown):

| Element | Class |
|---|---|
| Product or appointment card | `.select-item`, `.select-item-box` |
| Name or title | `.appointment-type-name` (a `<p>` inside `.select-item`) |
| Price or duration | `.duration-container` |
| Description | `.type-description` |
| Section label above a list | `.select-label` |
| Appointment type container | `.select-type` |
| Therapist or calendar container | `.select-calendar` |
| Business name and logo | `.business-name`, `.business-logo`, `.business-container` |
| Step title | `.step-title` |

There is **no** `.product-name` and **no** `.price-container`.

- Therapist rows are `div.select-calendar` containing `div.select-item.select-item-box`.
- Product cards are `li.select-item` with **no** `.select-type` or
  `.select-calendar` ancestor.
- Booking emits **no** `.select-label` at all. Category lists are flat
  `fieldset > ul > li > div.select-item` and each section name is a `.step-title`
  h2. On the booking category step, cards have no `.select-type` or
  `.select-calendar` ancestor either, so rules scoped to those containers hit only
  the duration and therapist steps.
- On the store, each category renders its own `.select-label`, and the product
  list is a sibling `ul`, not a child.

## The back link and gift terms do work on the store

Checked against the live catalog page. This corrects an earlier note in this
repo's own docs that claimed it was impossible.

The catalog's `Header` component renders `.business-description-container` from
the business `description` field, the same component and field the booking page
uses. Verified in the catalog bundle, which destructures
`{billingLevel, description, logoUrl, name, showBusinessName}` off the business
object. The live page returns that field with a real `<a href>`, so
`acuity-catalog-description.html` gives a genuinely clickable back link.

What is still not possible, and why the HTML route matters:

| Route | Result |
|---|---|
| CSS pseudo-element banner | Cannot carry an `href`. Hard browser limit, so it looked clickable and did nothing. |
| Product description field | Renders as plain text, no HTML. Tags would show literally. |
| Business logo | A bare `img`, no wrapper, no click handler. |

**Tradeoff: the business description field is shared.** Whatever goes in it
appears on the booking page too. Check both surfaces after pasting.

## Known open problem: terms print once per category

The gift store has four categories, and each one renders its own
`.select-label`, so a block scoped to `.select-label` prints four times instead of
once. Accepted tradeoff for now.

The obvious fix, `div:has(> .select-label):first-child > .select-label`, is dead
twice over: Acuity's validator rejects `:has()` outright, and `:first-of-type`
does not help because each category wrapper holds exactly `[label, ul]`, so the
label is its wrapper's first div of type either way. That still matches one per
category.

The real fix is the per-package Description field in Acuity, not CSS.

## Gift store content

Every gift certificate deal card repeats the identical description, "Our gift
certificate deals offer you savings compared to regular pricing. We recommend
this offer to anyone who anticipates visiting us on a regular basis." That is
per-package content in Acuity, four cards with the same text. Only editing the
packages changes it.

Package settings worth knowing, from Acuity's packages docs:

- **Total number of appointments** applies the number *per appointment type*.
  Three types set to 5 gives 15 appointments, not 5.
- **Total dollar amount** gives one shared pool and is the only option clients can
  put toward an add-on.
- **Expires after** is days from purchase. Blank means never. The stated terms say
  five years, so that field should be 1825.
- Editing a package changes it for everyone who already bought it.
- To stop selling, set Access to Unavailable. Deleting kills unspent codes.

## Live Acuity state

Last verified 2026-12-04, and the CSS field re-checked against the live page.

- Branding: scheduler background `#BB91D9`, button accent `#6C1F9D`, header text
  `#414141`, scheduler text `#060606`. The November lime/orange palette and the
  Oswald import are gone.
- Price ladder: 30/45/60/90/120 min = $75/$105/$145/$195/$265. Add-ons $30 folded
  in, $40 extra 15 min, $75 extra 30 min. Instruction $250/$375.
- Booking categories, eight, one session each: `BOOK CLINICAL THERAPEUTIC MASSAGE
  SESSION`, `BOOK THERAPEUTIC ASSISTED STRETCHING SESSION`, `BOOK THERAPEUTIC
  CRANIOSACRAL/MIGRAINE SESSION`, `BOOK THERAPEUTIC DEEP TISSUE MASSAGE SESSION`,
  `BOOK THERAPEUTIC FOOT MASSAGE SESSION`, `BOOK THERAPEUTIC PRENATAL MASSAGE
  SESSION`, `BOOK THERAPEUTIC SWEDISH MASSAGE SESSION`, `BOOK THERAPEUTIC
  TRADITIONAL THAI MASSAGE SESSION`. The deep links in `site-pages-copy.md`
  section 7 encode these names.
- Store categories in display order: `CURRENT SPECIAL: Holiday Special (Offer ends
  01/10/2027)`, then `PURCHASE GIFT CERTIFICATE DEALS` (includes the misnamed
  `$550 Discount Deal`), `PURCHASE GIFT CERTIFICATES`, and
  `PRACTITIONER & CAREGIVER INSTRUCTION (offered by Wina)`.

## Things that look broken but are not

- Acuity Branding settings can override the CSS custom properties. The palette in
  the sheet shows lavender, but the live page showed white borders because
  Branding was set to white. Change it in Branding, not in the sheet.
- The `.css-7f8gq7` rule targets a runtime hash. Harmless while it matches,
  silently dead when it does not.
- The booking page hides the business description on some steps by design. That
  is not the field being empty.

## Open items

1. Click one deep link from section 7 of `site-pages-copy.md` in a browser, and
   test the documented `?appointmentType=category:<name>` form against it. Keep
   whichever lands on the right step. The only unverified step.
2. Book page: embed the scheduler with Acuity's official embed snippet, per
   section 9 of the copy doc. Airo confirmed custom-HTML support 2026-12-04.
3. Rename the `$550 Discount Deal` in the store.
4. Set every service and calendar colour to `#17103a` in Acuity > Services and
   Acuity > Calendars, then delete the rainbow-neutralising rule from the sheet.
5. Airo: nav shape, the Services and Rates links, and the Book-page embed,
   sections 7 through 9 of the copy doc.
6. Tidy the stored description field: it currently holds two back links to the
   same site and a leftover `/testing link`, so the terms appear twice on the
   live page.