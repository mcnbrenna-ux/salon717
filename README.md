# Salon 717 — Homepage Redesign (Squarespace Custom Code)

Custom-coded homepage for [salon717.com](https://www.salon717.com), built to the Redesign PRD's
layout, copy, and interactions with a **monochrome black/white editorial palette** (the client's
preferred vibe from the current site) — Fraunces + Hanken Grotesk, warm paper white + near-black ink,
and the full 8-section narrative (promise → proof of work → services → team → story → reviews → book).

> Note: CSS token *names* (`--pine`, `--brass`, `--clay`…) are kept from the PRD so the code maps
> to the spec, but their *values* are monochrome. The PRD's original botanical palette lives in git
> history (commit `aa1d4cd`) if the client ever wants to compare.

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
| `hero` | Full-bleed hero — editorial, warm-lit shot of a stylist mid-work | 2400×1500 |
| `work-blonde` / `work-brunette` / `work-creative` | Signature results row | ~1200×1500 (portrait) |
| `ba-before` / `ba-after` | Before/after slider — **matched angle & lighting** | 1600×1000 each |
| `svc-cuts` / `svc-color` / `svc-extensions` | Service cards | 900×675 |
| **`svc-bridal`** | **Bridal card — drop one of the new bridal pics here** | 900×675 |
| `artist-blanca` / `artist-colin` / `artist-sedona` / `artist-kalyn` | Team teaser portraits | 800×1000 (4:5) |
| `story-texture` | Plants/interior detail beside the 717 story | 900×1125 |

The rest of the new bridal photo set is destined for the `/bridal` page (next build phase, per PRD §5.4).

## Before launch — placeholders that need real content

- **Reviews (§7):** three clearly-marked placeholder quotes — replace with real client reviews
  (first name + neighborhood) and the live Google rating/count. Do not launch with placeholders.
- **Email:** footer shows `hello@salon717.com` — swap to `salon.717@yahoo.com` if the branded
  address isn't set up yet (marked with a comment in the code).
- **Nav/footer routes:** links point at the PRD's final sitemap (`/services`, `/portfolio`,
  `/bridal`, `/team`, `/contact`). `/portfolio`, `/bridal`, and `/contact` don't exist yet —
  they're the next build phases. Until then, either build stub pages or temporarily point
  Services → `/pricing` and Team → `/our-team`.

## Design system quick reference

- **Palette (monochrome):** paper `#F8F7F5` · charcoal `#1B1A18` · true black `#0C0B0A` · ink `#141312` · graphite accent `#57534E` · silver `#B5B0A8` · light gray `#ECEAE6`
- **Type:** Fraunces (display, 600/500) · Hanken Grotesk (text, 400/500/600); 64/48/32/24px scale desktop
- **Motion:** 500ms fade-up scroll reveals, 200ms hover transitions, 12s hero Ken Burns — all disabled under `prefers-reduced-motion`
- **A11y:** WCAG AA contrast pairs, skip link, keyboard-operable before/after slider (arrow keys), 44px touch targets, semantic landmarks
