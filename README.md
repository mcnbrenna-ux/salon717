# Salon 717 — Homepage (Squarespace custom code)

The homepage, rebuilt with the **same system as the interior pages** (Our Team, Services,
Bridal & Event). Those pages put cream paper sheets on a black page. They use letterspaced
Baskerville caps headings, small terracotta eyebrows with short rules, hairline price rows, and
square outline buttons. The homepage now follows the same rules.

**Flow:** cover → our promise → the menu (real prices) → our work → *(black gap: pull quote)* →
meet our team → why 717 → visit us. Squarespace's own header and footer stay on.

## Files

| File | What it is |
|---|---|
| `squarespace/header-injection.html` | Loads Libre Baskerville and clears Squarespace's section padding on the homepage. Paste into **Settings → Advanced → Code Injection → Header**. |
| `squarespace/homepage-code-block.html` | The whole homepage (styles + markup + a little JS). Paste into **one Code Block** on the Home page. |
| `index.html` | Standalone preview, **generated**. It wraps the code block in a stand-in header and footer. Don't edit it by hand. Run `python3 build-preview.py` after changing anything in `squarespace/`. |

## Installing

> Business plan or higher (JavaScript in Code Blocks + Code Injection). Squarespace 7.1.

1. Paste `squarespace/header-injection.html` into the site-wide **Header** injection.
   This replaces the old version, which hid the native header and footer. Delete that version.
2. Edit the Home page, delete the existing sections down to one blank section, add a **Code Block**,
   and paste in all of `squarespace/homepage-code-block.html`.
3. Check the page on a phone. Below 768px the sheet goes full-width, the team row becomes a swipe
   carousel, and a sticky Book bar appears.

## Photos

Every photo is already uploaded to the site. The `src` URLs are the same ones the live
homepage, Our Team, and Bridal pages use, so nothing needs swapping. To change a photo, replace its
`src`. A missing photo shows a quiet cream tone instead of a broken-image icon.

## Keep in sync

- **Menu prices** copy `/services` and `/bridal` (as of Dec 2026). Update both together.
- **Team** shows everyone (11), in Our Team page order: 6 per row on desktop, 4 on tablet, a swipe row on phones. Add or remove a `<figure>` when the team changes.
- **Reviews** are switched off (commented out in the code block). Turn them on once there are
  three real quotes. Never launch placeholder reviews.

## What was removed, and why

The old homepage used a separate design language: Fraunces/Hanken fonts, highlighter-marker text,
a hand-drawn circle, a curved divider, rounded buttons, a floating white card, a green Instagram
band, a custom nav and footer, and 10+ full-bleed color bands. It also had a before/after slider
with no matched photos and a contact form that didn't submit anywhere. That mix of components is
what made it read as a template. Instagram now lives in "Our Work". Contact details are in "Visit
Us" and the native footer.

## Tokens

black `#000` · sheet `#F8F7F5` / `#F1EEE8` · ink `#1A1816` · text `#4A4540` · terracotta `#C4603A` ·
cream `#ECE4CF` · pine `#2D493D` · gold `#C2A14A` · Libre Baskerville (display) · Helvetica Neue (text)
