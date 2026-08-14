# Salon 717 — Homepage Redesign (Squarespace Custom Code)

Custom-coded homepage for [salon717.com](https://www.salon717.com) that finally **matches the
interior pages** (Our Team / Services / Bridal & Event): black + cream editorial with terracotta,
letterspaced caps serif section headers with terracotta rules, numbered cards, the green/gold
7·1·7 panel, the Instagram band, and the Get in Touch form — while keeping the homepage's own
signature moves the client loves (highlight-marker text, the hand-drawn circle around "you belong
here," the curved divider, the plants-forward hero).

Sections: hero → promise → the work (+ before/after slider) → what we do (numbered cards) →
team quote + portraits → 7·1·7 → Instagram → reviews → get in touch → final CTA → footer.

## What's in this repo

| File | What it is |
|---|---|
| `index.html` | **Standalone preview.** Open it in any browser to see the full redesigned homepage. Show this to the client. |
| `squarespace/header-injection.html` | Fonts + homepage-only CSS overrides. Paste into **Settings → Advanced → Code Injection → Header**. |
| `squarespace/homepage-code-block.html` | The entire homepage (styles + markup + JS, self-contained). Paste into **one Code Block** on the Home page. |

## Installing on Squarespace

> Requires a **Business plan or higher** (Code Blocks with JavaScript + Code Injection).
> Tested against Squarespace 7.1.

1. **Header injection** — copy all of `squarespace/header-injection.html` into
   *Settings → Advanced → Code Injection → Header*. This loads the two brand fonts and, on the
   homepage only, hides the default Squarespace header/footer so the custom nav and footer take over.
2. **Homepage code block** — edit the Home page, delete its existing sections down to one blank
   section, add a **Code Block**, and paste all of `squarespace/homepage-code-block.html` into it.
   Set the section to full-width / no padding if the editor offers it.
3. **Preview on mobile too** — the sticky bottom Book bar, overlay menu, and stacked layouts all
   kick in below 768px.

⚠️ The homepage-only overrides in the header injection target Squarespace 7.1's `body.homepage`
class and common section selectors. Template customizations can change these — if the default
header still shows after installing, grab the header's actual `id`/class from the browser inspector
and add it to that CSS block.

## Swapping in real photos (including the new bridal pics)

Every image is a labeled, palette-toned placeholder. Each placeholder `<img>` has a
`data-swap` name. To swap one in:

1. Upload the photo in Squarespace (*Design → Custom CSS → Manage Custom Files* works, or any
   uploaded asset URL).
2. In the code block, find the `<img data-swap="…">` you want, set `src="…your image URL…"`,
   and delete the `data-ph` attribute. Done — sizing, cropping, hover, and lazy-loading are handled.

| `data-swap` | Slot | Ideal size |
|---|---|---|
| `hero` | Full-bleed hero — the current plant-filled interior photo works great | 2400×1500 |
| `work-blonde` / `work-brunette` | Signature results (current balayage/brunette shots work) | ~1200×1500 |
| **`work-bridal`** | **Staggered collage slot — drop one of the new bridal pics here** | 1200×1600 |
| `ba-before` / `ba-after` | Before/after slider — **matched angle & lighting** | 1600×1000 each |
| `team-photo` | Team feature — the "Team Bride" shot from the current homepage | 1000×1250 |
| `artist-kellie` / `artist-blanca` / `artist-colin` / `artist-sedona` | Team teaser portraits (reuse the team-page headshots) | 800×1000 (4:5) |

The rest of the new bridal photo set is destined for the `/bridal` page (next build phase, per PRD §5.4).

## Before launch — placeholders that need real content

- **Reviews (§7):** three clearly-marked placeholder quotes — replace with real client reviews
  (first name + neighborhood) and the live Google rating/count. Do not launch with placeholders.
- **Email:** footer shows `hello@salon717.com` — swap to `salon.717@yahoo.com` if the branded
  address isn't set up yet (marked with a comment in the code).
- **Get in Touch form (§9):** the form is a styled demo — it shows a confirmation locally but
  submits nowhere. Before launch, either swap the section for the site's existing Squarespace
  "Get in Touch" form block, or wire the `<form>` to a form service. Do not launch it unwired.
- **Nav/footer routes:** links point at `/services`, `/portfolio`, `/bridal`, `/team`, `/contact`.
  Adjust to the site's actual page slugs (e.g. `/pricing`, `/our-team`, the existing Bridal & Event
  page) if they differ — they're plain hrefs at the top and bottom of the code block.

## Design system quick reference

- **Palette (matched to live site):** black `#100F0E` · cream `#F2ECDD` · warm white `#FBF9F4` · terracotta `#C2683F` (deep `#A9552F`, soft `#D08A62`) · pine green `#2E4737` · gold `#C2A14A`
- **Type:** Fraunces (display, 600/500) · Hanken Grotesk (text, 400/500/600); 64/48/32/24px scale desktop
- **Motion:** 500ms fade-up scroll reveals, 200ms hover transitions, 12s hero Ken Burns — all disabled under `prefers-reduced-motion`
- **A11y:** WCAG AA contrast pairs, skip link, keyboard-operable before/after slider (arrow keys), 44px touch targets, semantic landmarks
