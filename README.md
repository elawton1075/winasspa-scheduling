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
| `acuity-catalog-description.html` | Acuity > business description field | Back link and booking copy. **Booking surface only**, the store does not render this field. See below. |
| `acuity-catalog-checkout-terms.html` | Acuity > `catalogCheckoutTerms` field | Gift certificate terms for the store checkout. Terms only, no back link. |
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

## The store does not render the description field

Nothing appears on the gift store between the business name and the product
list. The business `description` field is stored and delivered to the catalog,
and the catalog does not render it. Checked against the rendered page.

Worth understanding how this got recorded as working, because the same wrong
turn is easy to take again: the catalog page's `BUSINESS` JSON contains the
full `description` field, and the `Header` component in the catalog bundle
destructures it. Both true, neither means it displays. Data being delivered
is not the same as the UI showing it.

So `acuity-catalog-description.html` affects the booking surface only, where
the field does render. It cannot put a back link or terms on the store.

There is also **no surface-specific CSS scope**. Booking and catalog both
emit `<div id="secondo-container">`, both render `#pylon`, and the only
difference in the delivered HTML is which JS bundle loads. Any rule scoped to
the shared containers lands on both surfaces, which is how the gift banner
ended up on the booking appointment step.

Gift terms on the store are **deferred**. If picked up, the route that
renders is the per-product Description field in Acuity, which repeats on
every card. Terms on the website and linked is the other option.

## Why the CSS banner was deleted

The sheet used to paint the gift banner and terms with pseudo-elements on
`.select-label`. Those rules are gone. They could not be fixed, only deleted:

- Custom CSS reaches both surfaces with no way to tell them apart, so the
  banner appeared on the booking appointment step.
- A pseudo-element cannot carry an `href`, so a banner styled like a link did
  nothing when clicked.
- The store renders four category labels, so a `.select-label` scope printed
  the terms four times. Narrowing that needs `:has()`, which Acuity's
  validator rejects outright, and `:first-of-type` does not help because each
  category wrapper holds exactly one label.

## There is no "back to appointments" button on the store

Acuity renders that button itself, and decides whether to show it with:

    allowsBack: ({business}) => Object.keys(business.appointmentTypes).length > 0

The catalog payload has `"appointmentTypes":{}`, so it is false and no button
is created. The booking payload has all eight appointment types, so the same
rule shows it there. `products` and `calendars` are populated in the catalog
payload too, only `appointmentTypes` is stripped, so Acuity's server chooses
per surface. No account setting controls it.

The `#pylon-nav [aria-label="Back to Appointments"]` rules in the sheet still
matter. They style the real button on booking. They do nothing on the store
and cannot.

Forcing one would also be wrong if it were possible: the button links to
`/schedule/{ownerKey}`, which would drop a gift certificate buyer into the
booking flow mid-purchase.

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
- Booking categories, eight, one session each. Renamed 2026-12-15 to Title
  Case, keeping the `Therapeutic` prefix and dropping the `BOOK ... SESSION`
  wrapper: `Clinical Therapeutic Massage`, `Therapeutic Assisted Stretching`,
  `Therapeutic Craniosacral / Migraine`, `Therapeutic Deep Tissue Massage`,
  `Therapeutic Foot Massage`, `Therapeutic Prenatal Massage`,
  `Therapeutic Swedish Massage`, `Therapeutic Traditional Thai Massage`.
  Each matches its content key exactly. The deep links in
  `site-pages-copy.md` section 7 encode these names.
- Store categories in display order: `CURRENT SPECIAL: Holiday Special (Offer ends
  01/10/2027)`, then the gift certificate deals, gift certificates, and
  `PRACTITIONER & CAREGIVER INSTRUCTION (offered by Wina)`.

## Things that look broken but are not

- Acuity Branding settings can override the CSS custom properties. The palette in
  the sheet shows lavender, but the live page showed white borders because
  Branding was set to white. Change it in Branding, not in the sheet.
- The `.css-7f8gq7` rule targets a runtime hash. Harmless while it matches,
  silently dead when it does not.
- The booking page hides the business description on some steps by design. That
  is not the field being empty.

## Live state of the Acuity pastes, verified 2026-12-15

Everything below was diffed against what Acuity actually stored, fetched from
the live pages, not assumed.

| Paste | State |
|---|---|
| Custom CSS | live. Stored copy matches `acuity-advanced-css-nocomments.css` rule for rule, 74 rules, nothing stale left over. All eight UI fixes and the mobile breakpoint are in. |
| Scheduling instructions | live. `gift bundles` no longer appears anywhere on the page. |
| `catalogCheckoutTerms` | **not pasted.** The dead `/testing%20link` paragraph is still stored. |
| Business description | not pasted. Low value, booking only, and it duplicates the scheduling instructions. |

The Airo deep links are published and correct. Read from the live site bundle:
all eight build with `encodeURIComponent`, and every target matches a live
Acuity category exactly.

## Open items

1. **Rename the Acuity categories and prices.** This is a list of typed edits in
   Acuity admin, none of it can be done from this repo. Full table in
   `site-pages-copy.md`. Products: five prices need thousands separators,
   `$550 Discount Deal` becomes `$550 Gift Certificate Deal`, and `$265 Gift
   Certificate` has a trailing space. Categories: the eight booking categories go
   Title Case, and the store categories lose their caps. Therapists: `Chira at
   Farmington` has a trailing space. Rows 1 to 9 are safe. Renaming appointment
   types is the risky part, it can affect bookings and packages already tied to
   the old name.
2. **Repoint the Airo deep links.** Section 7 of `site-pages-copy.md` has the new
   encoded segments. Every existing Airo button still points at the old
   `BOOK%20CLINICAL%20...` form and will miss once the rename lands.
3. **Verify a deep link in a real browser before trusting any of them.** The
   `?appointmentType=` param form is confirmed dead, it returns a byte-identical
   page for any value. The path form is what section 7 documents, and it is
   still unconfirmed because Acuity filters client-side.
4. Book page: embed the scheduler with Acuity's official embed snippet, per
   section 9 of the copy doc. Airo confirmed custom-HTML support 2026-12-04.
5. Set every service and calendar colour to `#17103a` in Acuity > Services and
   Acuity > Calendars, then delete the rainbow-neutralising rule from the sheet.
6. Airo: nav shape, the Services and Rates links, and the Book-page embed,
   sections 7 through 9 of the copy doc.
7. `Wina training at Farmington` shows as a bookable therapist, the other three
   do not carry that suffix. Looks like a test entry left in.
8. Gift terms on the store product list, deferred. The business description
   field does not render there and CSS cannot be scoped to one surface. The
   `catalogCheckoutTerms` field holds the terms for checkout, which is a
   different place. Remaining option is the per-product Description field in
   Acuity, which repeats on every card.
9. **Paste `acuity-catalog-checkout-terms.html`.** Confirmed still open: the
   dead `/testing%20link` paragraph is still stored in `catalogCheckoutTerms`
   as of the last check. This is the one paste not done.