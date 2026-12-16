# Wina's — booking & gift certificate pages

Source of every service, price, add-on, location and product below: the catalog JSON
embedded in `https://app.squarespacescheduling.com/schedule/6b24f1f3` (owner id
redacted, ask Eleanor for the Acuity account id), fetched 2026-11-13 and re-fetched
2026-12-04. Store and branding facts
below carry the 2026-12-04 state. Nothing here is invented.

---

## 1. Two things the data tells you before you write a word

**Every session costs the same.** All eight client services share one ladder:

| 30 min | 45 min | 60 min | 90 min | 120 min |
|---|---|---|---|---|
| $75 | $105 | $145 | $195 | $265 |

So the booking page needs **one** price table, not eight repeating price blocks.
Pick modality first, length second.

**Five gift certificate values are exactly one session.** The store sells
$75 / $105 / $145 / $195 / $265 certificates — identical to the 30/45/60/90/120
session prices. That is the strongest line available on the gift page:
*a $145 certificate is a 60-minute session.* Say it next to each amount.

---

## 2. Page: Book a Session

Replaces the bare "Book an Appointment" link. Keep the existing nav label, or split
into "Book a Session" and keep "Gift Certificates" as its sibling.

**Eyebrow**
FARMINGTON & NEW HUDSON, MICHIGAN

**H1**
Choose your session. Keep it simple.

**Deck**
Every session is available at any length, at the same price. Pick the type of bodywork
you need, then pick how long you want to be on the table.

**Step 1 — What we work on** *(8 cards, one line each, no prices on the card)*

| Session | One-liner (from your own Acuity descriptions) |
|---|---|
| Clinical Therapeutic Massage | Chronic pain and mobility concerns that need a skilled, structured regimen. |
| Therapeutic Deep Tissue Massage | Slow, firm pressure into the deeper layers of muscle and fascia. |
| Therapeutic Traditional Thai Massage | Assisted compression and stretching, fully clothed. Also offered with oil. |
| Therapeutic Swedish Massage | Full-body relaxation work; the right first visit for most new clients. |
| Therapeutic Assisted Stretching | A therapist moves you through range of motion to build flexibility and function. |
| Therapeutic Craniosacral / Migraine | Gentle release around the fascia; headaches, migraines and neck pain. |
| Therapeutic Foot Massage | Pressure-work on the feet, standalone or added to a session. |
| Therapeutic Prenatal Massage | Pregnancy-safe positioning and pressure. Trimester questions asked at intake. |

**Step 2 — How long** *(the single price table above, then:)*
Not sure? 60 minutes is the standard first visit. 90 minutes if you have a specific
area that needs attention.

**Step 3 — Who you'd like to see**
Wina, Chira and Nan, across both locations. Farmington is 23623 Farmington Road,
New Hudson is 56711 Grand River Avenue.

**How booking works** *(the six steps customers meet inside Acuity, in brand voice.
Kept here on purpose: the custom CSS hides Acuity's description block, so the site
copy carries the instructions instead.)*

1. Choose the type of session and how long.
2. Add any add-on you want folded in.
3. Choose your therapist.
4. Pick a date and time; bolded dates are available.
5. Complete the required information.
6. Pay at booking or at your session.

A paste-ready, brand-styled HTML version of this whole block (steps, couple's
session, code redemption) for an Airo code block is in `booking-instructions.html`.

**Add-ons block** *(your 21 add-ons collapse into 3 prices — say so once)*
Add any of these to a session: Craniosacral/Migraine Therapy, Assisted Stretching,
Face Massage, Foot Reflexology, Hot Stone Therapy, Lymphatic Drainage Therapy,
Myofascial Release Therapy.
**$30** folded into your session · **$40** as an extra 15 minutes · **$75** as an extra
30 minutes.

**Couples note** *(lifted from your booking instructions — it belongs on the page, not
buried in the scheduler)*
Booking a couple's session: schedule two separate appointments at the same time, at the
same location, with two different therapists. Each person needs their own appointment.

**Already have a code?**
Redeem a gift certificate or package code when you book. If you can't find your code,
book as normal and tell us at check-in — we'll apply it for you.
Link: the Acuity catalog/code entry URL, `catalog.php?owner=<account id>`.
The account id is redacted here, ask Eleanor for it. Verified from account data.

**Primary CTA** Book a session
**Secondary** Talk to us first: [phone]

**Also worth a card**
Practitioner & caregiver instruction with Wina — Traditional Thai Massage,
Craniosacral/Migraine Therapy, Myofascial Release, or Self-Care and Body Mechanics.
60 min $250 · 90 min $375, one learner.

---

## 3. Page: Gift Certificates

**Eyebrow**
FARMINGTON & NEW HUDSON, MICHIGAN

**H1**
Give the hour that fixes it.

**Deck**
Certificates are emailed the moment you buy, stay valid for three years, and can be spent
across as many visits as it takes to reach zero.

**Block 1 — Match it to a session** *(lead with these five; each maps to a real length)*

| Certificate | Reads as |
|---|---|
| $75 | a 30-minute session |
| $105 | a 45-minute session |
| $145 | a 60-minute session |
| $195 | a 90-minute session |
| $265 | a 2-hour session |

**Block 2 — Or give an amount**
$300, $400 and $500 certificates, for anyone who should decide for themselves.

**Block 3 — Buy in bulk and save** *(your discounted deal tier, 5%–6%)*
$550 for $525 · $750 for $725 · $1,000 for $950 · $1,500 for $1,425 · $2,000 for $1,900 ·
$2,500 for $2,375 · $3,000 for $2,850 · $4,000 for $3,750 · $5,000 for $4,700.
Worth it for anyone who visits a few times a year, or for a family, or as a corporate gift.

**Block 4 — The terms, in plain language** *(from your catalogCheckoutTerms, nothing added)*
Valid three years from purchase. Usable on more than one visit until the balance runs out.
Regular-priced sessions only. Non-refundable, not exchangeable for cash or credit, not
usable on other offers, not usable to buy more certificates, and not toward gratuity.
Any difference above the balance is due at your visit.

**Primary CTA** Buy a gift certificate

---

## 4. Separating the two pages — solved, no Acuity objects to create

**The gift page already exists as its own app.** Acuity serves the store on a separate
route with a separate bundle:

| Page | URL |
|---|---|
| Booking (services) | `https://app.squarespacescheduling.com/schedule/6b24f1f3` |
| Gift certificates (store) | `https://app.squarespacescheduling.com/catalog/6b24f1f3` |

Verified 2026-11-13 by fetching both. `/catalog/6b24f1f3` returns a different document
(17,482 bytes vs 86,732) and loads `catalog.en-US.bcc0f38388da67e4218f.js` instead of
`main.en-US.da7c8ee09c14d357c8be.js`. Its embedded payload contains all three store
categories and **`appointmentTypes: {}` — zero services**. It is a store-only surface.

**Why query params never worked.** The scheduler's own bundle reads
`new URLSearchParams(window.location.search)` against a hard allow-list of four names:
`calendarIds`, `locations`, `calendarID`, `location`. Anything else is dropped. That is
why `?category=`, `?step=store`, `?skipServices=1`, `?visibleAppointmentType_ids=` and
`?appointmentType=` all returned byte-identical pages. Filtering is path-based, not
query-based. The route table in the bundle contains `/schedule/:ownerKey/category/:category/appointments`,
`/schedule/:ownerKey/embed-scheduler`, `/schedule/:ownerKey/waitlist` and `/catalog/*`.

Do **not** mark the gift categories private — `/catalog/` already separates them, and
privating them would only change what the booking link shows.

**Still unverified — check in a browser, I cannot render JS:**
- Whether the custom CSS reaches `/catalog/`. The branding payload (`#dafac0`, `#c9eaaf`,
  `#f08300`, Oswald, the Google Fonts import) is present on both pages, so it should,
  but the catalog bundle is separate code.
- Whether `/catalog/` renders the redeem-a-code entry point.
- Per-product deep links: `/catalog/6b24f1f3/1886102` and friends all return the same
  17,482-byte shell, so routing below the ownerKey is client-side and unobservable here.

Advanced CSS is global, so it will not differentiate the two pages — it styles both the
same, which is what cohesion wants.

---

## 5. Store problems — status as of 2026-12-04

- **Fixed:** the expired `Back-to-School Special` is retired. It is replaced by
  `CURRENT SPECIAL: Holiday Special (Offer ends 01/10/2027)`, still the first store
  category visitors see, holding `$1260 Holiday Special (Save $70)`,
  `$1575 Holiday Special (Save $100)` and `$2500 Holiday Special (Save $140)`.
- **Still open:** `$550 Discount Deal (Save $25)` sits inside
  `PURCHASE GIFT CERTIFICATE DEALS` and calls itself a discount deal while its siblings
  call themselves gift certificates. Rename it for consistency, or it reads as a
  different product type.

---

## 6. Order to apply this in (updated 2026-12-04)

1. Acuity > Branding (optional tidy only): scheduler background `#BB91D9` to `#F7F3FB`;
   leave the accent at `#6C1F9D`. The CSS sheet is built around what Branding emits now,
   so this step is taste, not necessity.
2. Acuity > Account Settings > Advanced > Custom CSS: paste `acuity-advanced-css.css`,
   Preview Changes, Save. As of 2026-12-04 nothing is pasted yet.
3. Airo: tighten the nav (section 8), add the per-massage links to Services and
   Rates (section 7), and embed the scheduler on the Book page (section 9).
4. Verify one deep link from section 7 in a real browser. It is the only unverified
   step in this document.
5. Acuity > Services and Acuity > Calendars: set every service and calendar colour to
   `#17103a` (they are still per-item rainbows, e.g. `#1972EB` on services, `#04863B` on
   a calendar, which tints the day pills and the date grid inside the embed), then
   delete the rule marked "Neutralises the per-service rainbow colours" from the CSS
   sheet.
6. Acuity > Store: rename the `$550 Discount Deal` (section 5).

---

## 7. Services and Rates page — a link per massage type (added 2026-12-04)

Each of the eight sessions is its own Acuity booking category, and the scheduler's
client-side router serves `/schedule/<owner>/category/<category>/appointments` with the
category name URL-encoded. The live bundle builds exactly those URLs itself
(`encodeURIComponent` of the category name), so the links below use Acuity's own
encoding: spaces as `%20`, and the slash in CRANIOSACRAL/MIGRAINE as `%2F`.

Base: `https://app.squarespacescheduling.com/schedule/6b24f1f3/category/` … `/appointments`

| Massage type | Category segment |
|---|---|
| Clinical Therapeutic Massage | `BOOK%20CLINICAL%20THERAPEUTIC%20MASSAGE%20SESSION` |
| Therapeutic Deep Tissue Massage | `BOOK%20THERAPEUTIC%20DEEP%20TISSUE%20MASSAGE%20SESSION` |
| Therapeutic Traditional Thai Massage | `BOOK%20THERAPEUTIC%20TRADITIONAL%20THAI%20MASSAGE%20SESSION` |
| Therapeutic Swedish Massage | `BOOK%20THERAPEUTIC%20SWEDISH%20MASSAGE%20SESSION` |
| Therapeutic Assisted Stretching | `BOOK%20THERAPEUTIC%20ASSISTED%20STRETCHING%20SESSION` |
| Therapeutic Craniosacral / Migraine | `BOOK%20THERAPEUTIC%20CRANIOSACRAL%2FMIGRAINE%20SESSION` |
| Therapeutic Foot Massage | `BOOK%20THERAPEUTIC%20FOOT%20MASSAGE%20SESSION` |
| Therapeutic Prenatal Massage | `BOOK%20THERAPEUTIC%20PRENATAL%20MASSAGE%20SESSION` |

Expected behaviour on click: the visitor lands on that session's date and time step,
skipping the category and service pickers. This is verified against the live bundle's
route table on 2026-12-04 but has not been clicked in a browser; check one link before
publishing. Fallback if it lands somewhere unexpected: point every link at
`https://app.squarespacescheduling.com/schedule/6b24f1f3`.

On the page itself: eight one-line cards (the one-liners are in section 2, step 1), each
card carrying its own link labelled "Book this session"; then the single price ladder
(section 2, step 2), the add-ons and couples notes, and the gift certificates CTA as the
secondary action.

---

## 8. Site navigation — shorter menu (added 2026-12-04)

The Airo share link renders client-side, so the menu currently live there could not be
read from outside a browser. This is the target shape, not a description of what is
there now.

Menu, three items plus one button:

1. Services and Rates
2. Gift Certificates
3. Contact
4. Button, right side: **Book a session** pointing at
   `https://app.squarespacescheduling.com/schedule/6b24f1f3`

Why this shape: every page has exactly one obvious next action. Services and Rates
carries the eight deep links (section 7), so a visitor who already knows what they want
never passes the category or service pickers; everyone else uses the button. Keep the
existing hero type and pill styles; do not add a page per massage type.

---

## 9. Book page embed — the scheduler inside Airo (added 2026-12-04)

Airo chat confirmed on 2026-12-04 that it can add any embed or custom HTML to any page,
so the scheduler can live inside the site instead of linking out.

1. Get the official embed snippet from Acuity: Account Settings > Website Integration,
   `https://secure.acuityscheduling.com/preferences.php?tab=website-integration`. Use
   its iframe or HTML as-is: the official code carries the sizing attributes and the
   behavior that forwards params from the parent page into the scheduler.
2. In Airo, add it to the Book page (or a new page named Book a Session) as a
   full-width block, roughly 950 px tall, with no extra padding around the iframe and
   the section background set to `#f7f3fb` or left transparent.
3. Why it will look native: inside an iframe the scheduler adds `.is-embedded` to its
   body and the custom CSS makes that background transparent, so the Airo page color
   shows through. The CSS sheet's embedded section already covers this; paste the
   stylesheet into Acuity before judging the embed.
4. Fallback iframe only if the official snippet cannot be found:

```html
<iframe src="https://app.squarespacescheduling.com/schedule/6b24f1f3"
        title="Book a session at Wina's Therapeutic Thai Massage & Spa"
        width="100%" height="950" style="border:0;background:transparent;"
        loading="lazy"></iframe>
```

   A plain iframe does not forward parent-page params, so if param forwarding matters,
   use the official snippet.
5. Optional: embed the gift store the same way on the Gift Certificates page with
   `src="https://app.squarespacescheduling.com/catalog/6b24f1f3"` so certificate
   purchases stay in-site too.
6. The per-massage links (section 7) stay on Services and Rates. Test both forms in a
   browser: the category path, and
   `https://app.squarespacescheduling.com/schedule/6b24f1f3?appointmentType=category:BOOK%20CLINICAL%20THERAPEUTIC%20MASSAGE%20SESSION`.
   If the param form works and the embed forwards parent params, the per-massage links
   can point at the Airo Book page with the param appended and visitors never leave the
   site.