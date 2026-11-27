# DIRECTION — Eco Nest Design Studio (showcase homepage)

Flagship/portfolio build. Real photos, real reviews, full showcase animation set.
Based on the copied Living Space index.html; 3D scene remodelled from a sofa to a
**modular kitchen** (their flagship work — their hero image is a rendered modular kitchen).

---

## 1. Four things CLAUDE.md requires before any UI code

### a) Three reference URLs — one borrowed thing each
1. **livspace.com** — the "approve the 3D design, then we build it" render-to-reality spine
   (Eco Nest literally works this way: they post renders, then the finished room).
2. **studiomcgee.com** — generous, photo-led editorial rhythm: big calm images with air
   around them, headlines in sentence case rather than shouting.
3. **lenis.darkroom.engineering** — the buttery smooth-scroll + pinned-scrub feel on one
   object (what carries the 3D kitchen build).

### b) One feeling sentence (no adjective that could describe another company)
> Eco Nest feels like the plywood-scented afternoon when the cove lights first come on and
> the empty flat you measured starts to look like somewhere you live.

(Deliberately avoids premium / modern / clean / sleek. The copied Living Space feels
*industrial showroom*; Eco Nest feels *calm handover-day*. That is the pivot.)

### c) Typography + five hex values
- **Display typeface: Newsreader** (700/800, optical sizing; italic for the hero `<em>`).
  Calm, crafted editorial serif. Headlines in **title/sentence case**, NOT uppercase —
  this is the clearest break from Living Space's Big Shoulders uppercase.
- **Body typeface: Readex Pro** (400/500/600) — warm humanist grotesque, tabular numerals
  for the count-ups.
- **No second-script font** (the listing has no Kannada/Devanagari name — see gaps).
- **Five hex values** (all new; differ from every sibling + Living Space):

  | token | hex | role |
  |---|---|---|
  | `--plaster` | `#E9ECE2` | cool pale sage-grey page ground (not the warm creams siblings use) |
  | `--pine` | `#17251C` | deep green-black — ink + dark sections (not Living Space's blue-slate #141A1E) |
  | `--olive` | `#57661E` | primary accent / CTA (white text passes AA, ~6:1) |
  | `--honey` | `#E7C680` | warm light accent — on-dark highlights, stars, the cove-glow |
  | `--timber` | `#B58150` | woodgrain / motif tan |

  No purple/blue/pink gradients, none of the banned accent hexes. Olive is unused across
  all siblings (they run teal/petrol/emerald/sage/navy, never olive), so the palette reads
  as Eco Nest and nobody else.

### d) One signature move
The **scroll-scrubbed 3D modular kitchen build** (pinned, progress rail), with the finish
picker re-skinning the shutters live — plus the **before/after drag slider** as the first
"wow" piece. A visitor would describe "you scroll and the kitchen assembles itself, and you
can swap the cabinet finish while it does."

### Motif (replaces Living Space's twin-needle stitch)
**Cove-glow line** — a thin `--pine` rule with a soft `--honey` gradient bleed beneath it,
echoing the under-cabinet / false-ceiling cove lighting that appears in nearly every Eco
Nest photo. Pure static CSS gradient (no animated filter/box-shadow). Distinct from
plywood-edge (Bhumi), LED-strip (Mangesh), chevron-seam (Harsiddhi), stitch (Living Space).

### Headline (differs from every sibling + copied site)
> **The home you approve in 3D** — *is the one you move into.*

Ties directly to their render-first workflow and to the scroll 3D build.

---

## 2. Facts found on the Google listing (2026-11-28)

| Field | Value |
|---|---|
| Name | **Eco Nest Design Studio** |
| Second-script name | **none on the listing** (English only) |
| Category | Interior designer |
| Rating | **4.9** from **123** reviews (5★ 117, 4★ 4, 3★ 0, 2★ 0, 1★ ~2) |
| Phone | 076760 70363 → **+91 76760 70363** → `tel:+917676070363` |
| WhatsApp | **wa.link/e6sypj** (confirmed on listing) → use `wa.me/917676070363` for prefill text |
| Instagram | **instagram.com/econestdesignstudio** (listed as their "website") |
| Website | none (Instagram is the only web link) |
| Address | Jai Hanuman Layout, Rajiv Gandhi Nagar, Kodigehalli, Bengaluru, Karnataka **560097** |
| Coordinates | **13.0675472, 77.5753777** |
| Plus code | **3H9G+25** Bengaluru |
| Hours | **9 AM – 7 PM, every day** (Sat–Fri identical) |
| Attribute | LGBTQ+ friendly |
| Designer / lead | **Nireeksh** (named in multiple reviews + owner replies) |
| Service area | **Mangalore and Bangalore** (stated by a reviewer; this listing is the Bangalore/Kodigehalli studio) |
| Photos | 77; owner contributor id `114702972602820050956` |
| Map ids | `0x3bae134b8a18d9d1:0xd155a7bc9d6536df`, `/g/11r_pwlvcq` |

### Reviews (exact short quotes, first name + initial, kept spelling)
1. **Supritha T.N** · Local Guide · 8 months ago —
   "one of the finest and most affordable interior design firms in Mangalore and Banglore."
   (credits Nireeksh's "creative vision"; owner replied)
2. **Vishal Mishra** · Local Guide · 11 months ago —
   "makes sure the work is done on time (very rare amongst interior folks) along with
   transparent pricing."
3. **chethan cv** · 6 months ago —
   "Quick, Reliable, Efficient. What else!… They will listen to our requirements very calmly
   and then recommend the best fit."

Google review-summary snippets (unattributed — use only as topic flavour, not as quotes):
"Overall the work was done nicely with good craftsmanship and great value." ·
"The delivery was on time with quality work."

### Review topics (Google's own counts — for the "what reviews mention" list)
timely completion **5** · affordability **3** · neat work **3** · partial renovation **2** ·
craftsmanship **2** · planning **2** (+4 more not shown in the limited view)

### Real numbers for count-ups (no invented metrics)
4.9 average · 123 reviews · 10 hours open daily (9–7) · 2 cities (Mangalore & Bangalore).
No project count / years / prices are published → none will be shown.

---

## 3. Photos table (owner-uploaded only; aim 5–8)

All confirmed from contributor `114702972602820050956` (the business). Export to `img/*.webp`
with explicit width/height. Honest captions; renders labelled as renders.

| file | source photo | render? | use | caption note |
|---|---|---|---|---|
| `kitchen-render.webp` | L-shaped modular kitchen, woodgrain + dark marble, chimney, mosaic splash | **YES (watermarked "Rendered Image")** | hero / clip-path reveal | label "3D design render" honestly |
| `kitchen-blue.webp` | installed blue high-gloss modular kitchen, window, marble floor | no (built) | before/after RIGHT, gallery | a delivered Eco Nest kitchen |
| `ceiling-pop.webp` | empty room, POP false ceiling + cove light + fan, bare marble floor | no (site/handover) | before/after LEFT (the "shell") | empty flat at handover stage |
| `ceiling-jaali.webp` | wooden jaali false ceiling, blue cove light, wooden floor, orange wall | no (built) | gallery / parallax frame | signature cove-lit ceiling |
| `wardrobe-navy.webp` | navy 2-door sliding wardrobe | no (built) | gallery | sliding wardrobe |
| `tv-unit-orange.webp` | orange accent wall, white floating TV console + open shelves | no (built) | gallery | living-room TV unit |
| `pooja-jali.webp` | pooja mandir, white CNC jali side panels + wooden back | no (built) | gallery / parallax | pooja unit |
| `og-image.jpg` | derived 1200×630 crop from `kitchen-render.webp` | — | OG/social | — |

Skipped: two video items (2:17 utility, 0:48 kitchen — the 0:48 shows a person). No cropping
of identifiable people needed if videos excluded. Watermarks: the render carries Eco Nest's
own "Rendered Image" + logo watermark — keep or crop (crop is a client question).

### Before/after honesty
Left = bare flat with ceiling done (handover shell); right = a finished Eco Nest room. These
are **two different rooms**, not one room before/after — caption will say so plainly, exactly
as the Living Space site did.

---

## 4. Animation set — each effect → section, named as a mechanism

**Spine (all five):**
- **S1 Lenis smooth scroll** — desktop on, phone off/light; does not touch the call-bar
  visualViewport script. Whole page.
- **S2 Scroll-scrubbed 3D modular kitchen build** (signature) — pinned in `#build`, progress
  rail fills, 5 steps advance from one ScrollTrigger value. Steps: 01 measure & base frame →
  02 carcasses + tall unit → 03 countertop + backsplash → 04 shutters (the finish picker
  repaints these) → 05 chimney, hob, handles + under-cabinet cove light. Three.js lazy-inits
  via IntersectionObserver.
- **S3 Staged heading clip-up** — three `.cu` headings only, lines clip up on enter
  (transform+opacity).
- **S4 Section sequence labels** — "Measure · Kodigehalli", "Workshop", "Handover", etc.
  No durations (none published).
- **S5 Number count-ups** — 4.9 / 123 / 10 hrs, count when scrolled into view (real numbers).

**Wow (all four — build the slider FIRST):**
- **W1 Before/after drag slider** — `ceiling-pop` (shell) vs `kitchen-blue`/finished room.
  Mouse + touch + arrow keys; visible handle. (`#compare`)
- **W2 Clip-path curtain reveal** — the `kitchen-render` (or jaali ceiling) wipes in as its
  section enters. (`#rack`-equivalent → rename to the "render" section)
- **W3 Pinned horizontal gallery** — "Our rooms": kitchen, wardrobe, TV unit, jaali ceiling,
  pooja unit slide sideways on pin; vertical list fallback for phone/reduced-motion. (`#floor`)
- **W4 Parallax inside a framed photo** — the pooja-jali or jaali-ceiling portrait frame,
  foreground/background ≤6%, text never moved. (`#visit`)

**Polish (desktop, transform/opacity only):**
- **P1** thin top scroll-progress bar · **P2** header condense on scroll-down ·
  **P3** magnetic call button · underline-wipe nav links.

**Budget / rules:** transform+opacity only; prefers-reduced-motion = final state, no
scrub/reveal; one stack (GSAP + ScrollTrigger + Lenis, one Three.js scene); phone reduced
set (smooth scroll off/light, fewer parallax layers, 3D at lower pixel ratio, no cursor
effects). Keep header `.top{position:sticky}` and the call-bar fixed + visualViewport script
exactly as-is.

---

## 5. Labelled gaps — to ask the client
1. **Brand sub-line / second name** — listing has no Kannada/Devanagari name. Header sub-line
   will carry a short English tagline + location instead; confirm wording.
2. **Designer name & title** — "Nireeksh" (and full name / role) — confirm spelling + how to
   credit on the site.
3. **Service areas** — reviewer says Mangalore + Bangalore; confirm areas served and whether
   to list both branches.
4. **Kitchen finish options** — the picker will show plausible shutter finishes (woodgrain,
   charcoal matte, etc.) drawn from their photos; confirm the real finish range they offer.
5. **WhatsApp number** — wa.link/e6sypj is confirmed; confirm 76760 70363 is the WhatsApp line
   for the `wa.me` prefill.
6. **Renders vs built** — confirm which gallery photos are 3D renders vs delivered projects so
   captions are exact; OK to keep the "Rendered Image" watermark or crop it?
7. **Prices / timelines / warranty** — none published; nothing will be claimed. Supply if you
   want them shown.
8. **Email** — none on the listing; leads go via form → (client's) email + WhatsApp + call.
9. **Instagram** — econestdesignstudio confirmed; link in footer/contact.

---

## Differs-from checklist
- Fonts: Newsreader + Readex Pro — neither used by any sibling or Living Space.
- Palette: plaster/pine/olive/honey/timber — olive accent + green-black ink are unused across
  all siblings.
- Motif: cove-glow line (new). Headline: "The home you approve in 3D…" (new).
- Headlines in title case + calm editorial pacing — opposite of Living Space's industrial
  uppercase. Feeling: handover-day calm, not showroom.
