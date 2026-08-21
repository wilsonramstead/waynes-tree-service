# Wayne's Tree Service — demo site

Single-page demo built for **Wayne's Tree Service**, a tree trimming and removal business in
Lake Wales, Florida (owner: **Wayne**). Built by Wilson Innovations as an unsolicited outreach demo.

- **Live demo:** https://wilsoninnovations.net/waynes-tree-service/
- **Wave:** 73 (manifest index 9)
- **Built:** 2026-08-22
- **Slug:** `waynes-tree-service`
- **Tier:** 1 — Clean Slate
- **Status:** DEMO — `<meta name="robots" content="noindex">` is set and must be removed if the
  business adopts the site.

## Provenance

Every business fact on the page comes from the wave 73 manifest entry
(`wave73_manifest.json`, index 9), which was sourced from the business's Google Business Profile,
re-confirmed at build time against the **Google Places API** (`places:searchText`). The API result
matched the manifest exactly on **name, phone, address, rating and review count**:

| Field | Value |
|---|---|
| Category | Tree trimming & removal |
| Owner | Wayne (the business carries his name; named in four of the five reviews) |
| Phone | (706) 351-0786 |
| Rating | **4.7** across **35** Google reviews |
| Hours | Monday–Saturday 9:00 AM – 5:00 PM; Sunday closed |
| Existing website | None (`website_status: none`) |

The 4.7 rating is used freely but **always shown beside its review count** — never presented as an
all-five-star record.

### Address handling

The GBP address (`239 D St, Lake Wales, FL 33853`) is a **residential** address, so it is
**deliberately never published**:

- No street address appears anywhere in the markup.
- The JSON-LD `PostalAddress` carries **locality only** — `Lake Wales`, `FL`, `33853`, `US` — with
  no `streetAddress` property and no `geo` coordinates.
- **No map embed.**
- The page is framed throughout as a **service-area business**: Lake Wales / Frostproof /
  Babson Park / Polk County.

The phone is a **Georgia (706) area code on a Florida business** — Wayne is a transplant. The number
is used exactly as listed and is **not** localised or altered.

## Claims — what is and is not on the page

No facts were invented. In particular the site makes **no** claim of storm or emergency response, no
24/7 availability, no acreage or land-volume claims, no prices, no founding year, no crew size, and
**no licensing, insurance or certification claims**.

The service list is taken from **Wayne's own printed business card and yard sign**, both photographed
on his own Google Business Profile: tree trimming, tree removal, land clearing, mulching, landscaping,
pressure washing and gutter cleaning, plus **free estimates**. His card also carries a
"Liscensed & Insured" line and a personal Gmail address; **neither is reproduced on this site** —
the licensing claim is unverifiable and the email is a personal address that should not be published
without asking him first. (Both are worth raising with Wayne on the call.)

## The sub-5 context, and how the page answers it

The single non-five-star review (3★) describes a ~$2,300 driveway-root job that was completed well,
but the customer wished additional roots had been spotted and flagged proactively. Notably, the same
review records that **Wayne left his saw and showed the husband how to cut the remaining roots out**.

The page answers this **without making any diagnostic guarantee**. There is no "we catch everything"
claim anywhere. Instead the estimate is framed as a **walk-the-job-together** process — Wayne comes
to the property, you go through it with him, and he talks through what he is seeing as he goes. That
framing is directly evidenced by Dennis M.'s review ("we walked thru and discussed the project — with
Wayne offering some helpful advice") and it is exactly what the 3★ customer wanted.

The saw-lending moment is carried on the page as the humanity touch.

## Build angles (all evidenced by the surfaced reviews)

1. **Fast quotes** — one customer had Wayne out *within the hour*; another had him out the same day he called.
2. **Saturday work** — "showed up early in the morning and before noon the job was done and they did it on a Saturday."
3. **A price that holds** — "when he tells you a price that's it, he won't raise the price later."
4. **Big / difficult trees** — large sand pines threatening a driveway, an oak overhanging a house,
   and "they're not scared of big trees, they climb and cut whatever needs to be cut."
5. **Clean-up** — "They cleaned up afterwards and you would never know they had been there."

The Monday–Saturday 9–5 hours are presented plainly as listed. The only softening is a factual note
that Saturday is a normal working day and that a call is the quickest way to reach Wayne — no
storm-chaser urgency banner, per the standing tree-trade ethic.

## Reviews

Four five-star reviews are quoted **fully verbatim** from the Google Business Profile — original
spelling, punctuation, double spaces and paragraph breaks preserved (apostrophes normalised to
straight quotes consistently across the whole page). They are attributed by **first name + last
initial** only, with **no dates**.

One additional line is quoted from the 3★ review — *"He did leave his saw and showed us how to cut
those roots out …"* — verbatim, with the elision explicitly marked by an ellipsis.

The aggregate figures (4.7 / 35) appear only in a plain stat plate and in section copy; they are
**never styled as a quote card**.

**Layout:** review cards are a **2-column grid on desktop and 1-column on mobile** — never
3-column skinny towers.

## Images

**All seven images are Wayne's own photographs, pulled from his Google Business Profile via the
Places API. There is no stock photography on this site.**

Of the 10 photos on the profile, 9 are attributed to the business itself; the single
customer-contributed photo was **not** used, so every image on the page is the business's own.

| File | Subject |
|---|---|
| `img/hero-oak-trimmed.jpg` | Live oak freshly trimmed above a single-story home (hero + gallery feature) |
| `img/limb-over-roof.jpg` | Heavy oak limb cut back off a shingled roofline |
| `img/palm-trimmed.jpg` | Palm trimmed and skinned, ladder against the trunk |
| `img/oak-thinned-curbside.jpg` | Mature front-yard oak with the canopy thinned |
| `img/palms-cleaned-up.jpg` | Two queen palms cut back beside a pool cage |
| `img/waynes-sign.png` | Wayne's own yard sign / vehicle graphic |
| `img/og-waynes-tree-service.jpg` | Open Graph / social card (1200×630) |

Verification performed at build time:

- Every file is **≤ 350 KB**; `width`/`height` attributes match real pixel dimensions; a base
  `img { height: auto }` guard prevents those attributes locking image heights.
- Each image was **visually inspected** against its `alt` text.
- **House numbers blurred:** two photographs showed a legible street number beside a front door.
  Both were pixelated and Gaussian-blurred to illegibility before use, and the result was
  re-inspected at full resolution.
- **No legible license plates.** The vehicles that appear are distant and angled; no plate is readable.
- **Painted-phone check:** Wayne's sign and business card both display **706-351-0786**, which
  matches the phone used across the site — no conflicting number appears in any photograph. His
  business card is *not* shipped on the site (it exposes the personal email above).
- **Image overlap: zero.** This site uses **no Unsplash photography at all**, so there are no stock
  IDs to collide with. The portfolio-wide dedup grep across `websites/*/index.html`,
  `websites/*/README.md` and `templates/*/index.html` was run both before image selection and again
  immediately before commit, confirming this page contributes and reuses **no** stock IDs.

## Design

- **Palette:** pale sage (`#F5F7F0` / `#EAEFDE`) + dark bark brown (`#241C14` / `#33271B`) +
  citrus orange accent (`#E4670F`). Deliberately distinct from the other tree/stump siblings —
  `medlock-tree-services` (cream/moss), `easy-stump-grinding` (white/forest/amber),
  `clear-cut-tree-masters` (slate/spring-green), `stump-grinders-of-florida` (sand/bark/safety-orange),
  `hulk-tree-service`, `jessys-trees`, `nicks-tree-service`, `vetter-services`.
- **Type:** **Besley** (display slab) + **Cabin** (body), per the manifest assignment. No sibling
  tree site uses this display face.
- **Motion:** one-shot scroll reveals (translate + scale + blur settle, IntersectionObserver with a
  +12% bottom `rootMargin` pre-trigger and a momentum-scroll safety sweep), plus a slow Ken Burns
  settle on the hero photograph. All motion is gated behind `prefers-reduced-motion`.
- Reveals are **JS-gated**: the hidden state is only applied once JavaScript adds `js-reveal` to the
  root element, so with JavaScript disabled the entire page renders complete.

## Verification

Rendered headless with puppeteer-core + Edge at 390 / 768 / 1440 / 1600 px, plus no-scroll fold
shots at 1440×900 and 1366×768:

- **Zero horizontal scroll at every width** (`scrollWidth == clientWidth`). The only element whose
  box exceeds the viewport is the hero's Ken Burns photograph, which is clipped by
  `overflow: hidden` on the hero.
- **H1 holds to 2 lines at every width**, including a true 390 px viewport.
- Full hero stack — eyebrow, headline, sub, CTA pair and glass trust chip — is visible with **no
  scroll** at 1440×900, 1366×768 and 390×844.
- **All interactive tap targets ≥ 44 px.**
- **JavaScript disabled:** all 46 reveal elements visible, all images load, page complete.
- All 46 reveals confirmed firing at both 390 px and 1440 px with a realistic scroll.

## Conventions

- Exactly **one** footer credit, linking to https://wilsoninnovations.net.
- Phone is `tel:`-linked everywhere it appears; the text CTA uses `sms:`.
- Header call CTA is flush right and collapses to icon-only at ≤600 px.
- **No fixed bottom mobile call bar.**
- No contact form, no owner-personality section, no invented facts.
- Static single file — no build step, no dependencies. Open `index.html` directly.
