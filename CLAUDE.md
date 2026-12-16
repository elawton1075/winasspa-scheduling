# Wina's Therapeutic Thai Massage & Spa

Site copy, branding and scheduling config for Wina's spa. This folder is the
source of truth. Acuity and Airo only store what is pasted into them, and
neither remembers why.

Live surfaces:

| Surface | URL |
|---|---|
| Booking | `https://app.squarespacescheduling.com/schedule/6b24f1f3` |
| Gift store | `https://app.squarespacescheduling.com/catalog/6b24f1f3` |
| Website | `https://winastherapeuticmassage.com` |
| Acuity CSS admin | `https://secure.acuityscheduling.com/preferences.php?tab=advanced` |
| Airo builder share | Redacted. The share link is an editable admin link, keep it out of this repo. Ask Eleanor for it. |

## Files

| File | Role |
|---|---|
| `acuity-advanced-css.css` | Annotated reference copy of the stylesheet. Not pasted directly, it is too large to be worth reading in the Acuity field. |
| `acuity-advanced-css-nocomments.css` | **Paste this one.** Same rules, comments stripped. Verified rule-for-rule identical to the annotated file. |
| `acuity-description.html` | Booking page scheduling instructions. Goes in Acuity > Scheduling Page > Scheduling instructions. |
| `acuity-catalog-description.html` | Gift store back link and terms. Written for a field that does not render it. See the dead ends section. |
| `booking-instructions.html`, `acuity-description-old.html` | Older versions. Reference only, do not paste. |
| `site-pages-copy.md` | Page copy, deep-link table, nav plan, order to apply changes. |
| `logo/`, `download.png` | Brand source, the navy oval logo, plus business-card and merch mockups. |
| `*.jpg`, `*.jpeg` | Sign, storefront and therapist photos. Brand reference only. |

## ACUITY CUSTOM CSS FIELD: READ THIS FIRST

The Custom CSS field at `preferences.php?tab=advanced` transforms what you
paste before saving it. Every one of these was found the hard way in
December 2026, and each one silently breaks CSS.

1. **`@import` is rejected outright.** The field answers "CSS is invalid.
   Please double check this is CSS styling only." Found by bisection: one
   plain rule saved, the same rule with two `@import` lines above it did
   not. Fonts are loaded with `@font-face` blocks pointing at the woff2
   files Google serves. `@font-face` is on Acuity's documented supported
   list, a remote import is not.

2. **Every `>` and `+` is HTML-escaped.** A child combinator arrives
   stored as an entity reference, so the rule is dead text and never
   applies. 31 rules in this sheet were silently dead because of this.
   Use descendant selectors, tag lists, or stable element ids instead.

3. **Backslashes are stripped.** A CSS escape such as the arrow arrives
   broken. The banner uses the literal `←` character instead.

4. **A literal newline inside a `content` string terminates the string
   early** and kills the rule. This removed the terms card from the page
   entirely. Multi-line content in a pseudo-element is not possible here.

5. **The `:has()` pseudo-class is rejected** and takes the whole sheet
   down with it, including working booking styling.

Practical rules for anything added to this sheet:

- No `@import`, no `:has()`, no child or sibling combinators.
- No backslashes, no angle brackets, no ampersands anywhere, comments
  included.
- `content` strings are single-line.
- Do not target `css-*` classes. They are runtime-generated emotion hashes
  and change on every Acuity deploy.

Verify a change by fetching the live page and reading the inline
`<style type="text/css">` block. That is what Acuity actually stored, and
it is the only reliable check.

## HOW ACUITY RENDERS THE TWO SURFACES

Booking and the gift store are two bundles of the same app, "pylon".

- Booking loads `main.en-US.*.js`, the store loads `catalog.en-US.*.js`.
- **Both render `<div id="pylon">`.** `#pylon` is not a booking-only scope.
  A rule that must avoid the store needs a surface-specific ancestor.
- Custom CSS is delivered to both. The full sheet is inlined in the page.
- Both pages are client-rendered. The server HTML has no app markup, so
  the DOM has to be read from a browser.

Class names, all from Acuity's documented supported list:

| Element | Class |
|---|---|
| Product or appointment card | `.select-item`, `.select-item-box` |
| Name or title | `.appointment-type-name` |
| Price or duration | `.duration-container` |
| Description | `.type-description` |
| Section label above a list | `.select-label` |
| Appointment type container | `.select-type` |
| Therapist or calendar container | `.select-calendar` |
| Buttons | `.btn` |
| Business name and logo | `.business-name`, `.business-logo`, `.business-container` |
| Step title | `.step-title` |

Structure that matters:

- Therapist rows are `div.select-calendar` containing `div.select-item.select-item-box`.
- Product cards are `li.select-item` with **no** `.select-type` or
  `.select-calendar` ancestor.
- A category label is `div.select-label` wrapping one `p`. The product list
  is a sibling `ul`, not a child.
- Each category renders its own `.select-label`.

## THE GIFT STORE BACK LINK WORKS, VIA THE DESCRIPTION FIELD

Checked against the live catalog page, which corrects an earlier note here
that claimed a clickable back link was impossible. It is possible, just not
in CSS.

The catalog's `Header` component renders `.business-description-container`
from the business `description` field, the same component and the same
field the booking page uses. Verified in the catalog bundle, which
destructures `{billingLevel, description, logoUrl, name, showBusinessName}`
off the business object. The live page returns that field with a real
`<a href>`, so `acuity-catalog-description.html` produces a genuinely
clickable back link. Paste it into the business description field.

Tradeoff: that field is shared with the booking page, so whatever goes in
it appears on both surfaces. Check both after pasting.

Routes that are still dead:

| Route | Result |
|---|---|
| CSS pseudo-element | Cannot carry an `href`. Hard browser limit. This is why the banner was removed from the sheet. |
| Product description field | Renders as plain text, no HTML. Tags would show literally. |
| Business logo | A bare `img`, no wrapper, no click handler. |
| `:has()` to target the first category only | Rejected by the validator. |

Embedding the store on winastherapeuticmassage.com would also give a real
link, since Airo supports custom HTML. Acuity documents embedding for
`/schedule` only, so `/catalog` would need testing. Not pursued.

## GIFT STORE CONTENT

Every gift certificate deal card repeats the identical description, "Our
gift certificate deals offer you savings compared to regular pricing. We
recommend this offer to anyone who anticipates visiting us on a regular
basis." That is per-package content in Acuity, four cards with the same
text. Only editing the packages changes it. CSS cannot.

Package settings worth knowing, from Acuity's packages docs:

- **Total number of appointments** applies the number *per appointment
  type*. Three types set to 5 gives 15 appointments, not 5.
- **Total dollar amount** gives one shared pool and is the only option
  clients can put toward an add-on.
- **Expires after** is days from purchase. Blank means never. The stated
  terms say five years, so that field should be 1825.
- Editing a package changes it for everyone who already bought it.
- To stop selling, set Access to Unavailable. Deleting kills unspent codes.

## THINGS THAT LOOK BROKEN BUT ARE NOT

- Acuity Branding settings can override the CSS custom properties. The
  palette in this sheet shows lavender, but the live page showed white
  borders because Branding was set to white. Change it in Branding, not
  here.
- The `.css-7f8gq7` rule targets a runtime hash. It is harmless while it
  matches and silently dead when it does not.
- The booking page hides the business description on some steps by design.
  That is not the field being empty.