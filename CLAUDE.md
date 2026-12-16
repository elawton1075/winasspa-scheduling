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
| `acuity-catalog-description.html` | Business description field. Booking surface only, the store does not render it. See the dead ends section. |
| `acuity-catalog-checkout-terms.html` | `catalogCheckoutTerms` field. Gift certificate terms shown at store checkout. |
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

## THE STORE DOES NOT RENDER THE DESCRIPTION FIELD. DO NOT RETRY THIS.

Settled 2026-12-15 by looking at the rendered store page. Nothing appears
between the business name and the product list, on any category, filtered
or unfiltered. The business `description` field is stored and delivered to
the catalog, and the catalog does not render it.

**This was got wrong once already, and the mistake is worth understanding
so it does not repeat.** The catalog page's `BUSINESS` JSON object contains
a `description` key holding the full field, and the `Header` component in
the catalog bundle destructures it. Both are true. Neither means the field
appears. Data being delivered is not the same as the UI showing it, and
reading the payload made it look confirmed when it was not. The earlier
note in this file, that the store does not render the field, was correct.

Consequence: the back link and gift terms cannot be shown on the store via
that field at all. `acuity-catalog-description.html` only ever affects the
booking surface, where the field does render.

## THE STORE HAS ITS OWN TERMS FIELD: `catalogCheckoutTerms`

A separate field from the business description, and the one that actually
holds gift certificate terms for the store. Found 2026-12-15 while cleaning
up a dead link that had been left in it.

The payload key is `catalogCheckoutTerms`, delivered on both surfaces. Its
content is `acuity-catalog-checkout-terms.html`.

Do not confuse the three description-ish fields, this has caused churn:

| Field | Payload key | Where it shows |
|---|---|---|
| Business description | `description` | Booking only. The store does not render it. |
| Checkout terms | `catalogCheckoutTerms` | Gift certificate terms for the store. |
| Scheduling instructions | separate, Acuity > Scheduling Pages | Booking page instructions. |

Leftover test content had accumulated in `catalogCheckoutTerms`: a
paragraph whose href was `/testing%20link` with the real site URL as its
visible text, so it looked like a working link and went nowhere. It also
carried a back link and a gift intro duplicating the scheduling
instructions. Cleaned to terms only.

If a stray link shows up on the store again, check this field first.

## THERE IS NO SURFACE-SPECIFIC CSS SCOPE

Custom CSS reaches both surfaces and nothing in the delivered HTML can tell
them apart. Compared side by side, booking and catalog both emit
`<div id="secondo-container">`, both render `#pylon`, same `<body>`, and the
only difference in the server HTML is which JS bundle loads,
`main.en-US.*` versus `catalog.en-US.*`. A script tag is not a selector.

So any rule scoped to `.select-label`, `#pylon`, or the shared containers
lands on booking as well. This is the mechanism behind the gift banner
appearing on the appointment step: the rules were not wrong, they were
unscopeable. Do not write a rule that is meant for one surface only.

## GIFT TERMS ON THE STORE: DEFERRED

Eleanor's call 2026-12-15, leave the store without terms for now. Scheduling
is clean and that was the priority.

If this is picked up later, the route that actually renders is the
per-product Description field in Acuity. It shows under the product name on
each store card. It repeats the text on every card in the category, so it is
a trade of repetition for visibility. Terms on winastherapeuticmassage.com
and linked is the other option.

Routes that are dead on the store:

| Route | Result |
|---|---|
| Business description field | Delivered to the catalog and not rendered. See above. |
| CSS pseudo-element | Cannot carry an `href`. Hard browser limit. Also unscopeable, so it leaked onto booking. |
| Product description field | Renders as plain text, no HTML. Tags would show literally. |
| Business logo | A bare `img`, no wrapper, no click handler. |
| `:has()` to target the first category only | Rejected by the validator. |
| Any CSS meant for one surface only | No surface-specific selector exists. See above. |

Embedding the store on winastherapeuticmassage.com would also give a real
link, since Airo supports custom HTML. Acuity documents embedding for
`/schedule` only, so `/catalog` would need testing. Not pursued.

## THE "BACK TO APPOINTMENTS" BUTTON CANNOT APPEAR ON THE STORE

Not a styling problem. Acuity's own code decides whether to render the
button, and on the catalog it decides no.

Read out of `catalog.en-US.*.js`, the cart step definition:

    allowsBack: ({business}) => Object.keys(business.appointmentTypes).length > 0

The catalog page's `BUSINESS` payload has `"appointmentTypes":{}`, empty, so
that is false and the button is never created. There is no element for CSS
to style. The booking payload has all eight appointment types, so the same
rule is true there and the button renders. Same code, different data.

`products` and `calendars` are both populated in the catalog payload. Only
`appointmentTypes` is stripped, so this is Acuity's server choosing what
each surface receives, not a setting on the account. Nothing in the admin
can turn it on.

Acuity handles the empty case on purpose elsewhere. The confirmation step
falls back to a different label and action, "Back to Products & Packages",
which calls `stepRestart` instead of navigating to `/schedule`. So the
missing button on the cart step looks like an oversight in Acuity rather
than a decision, but either way it is not reachable from CSS.

Why forcing it would be wrong even if it were possible: the button's href
is `/schedule/{ownerKey}`. It would throw someone buying a gift certificate
straight into the booking flow, mid-purchase.

The `#pylon-nav [aria-label="Back to Appointments"]` and
`#back-to-appointments-button` rules in the sheet are therefore **not**
dead code. They style the real button on booking, which does render. They
just do nothing on the store, and cannot.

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