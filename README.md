# PakSaleFinder — Redesign Concept

A cinematic redesign of [paksalefinder.com](https://paksalefinder.com), Pakistan's designer
dress sale aggregator. Single self-contained `index.html` — no build step, no dependencies.

**Live:** https://wishshery.github.io/paksalefinder-redesign/

## What it is

Full-bleed crossfading hero photography, a floating glass navbar, and an index of all
nineteen tracked houses. Built on live data scraped from the production site: 59 real
products across 15 brands, with genuine prices, discounts, imagery and links straight
through to each brand's own storefront.

Four of the nineteen houses — Kayseria, Malook, Sania Maskatiya and Sapphire — currently
have no items on sale. They are listed and clearly marked rather than hidden, which is why
the production site's own counter reads "15 brands" while its filter lists 19.

## Design system

| | |
|---|---|
| Palette | Cinematic dark — `#07070A` ground, `#E0B15C` gold accent |
| Type | Cormorant Garamond (display) + Inter (UI) |
| Motion | 150–300 ms micro-interactions, 400–600 ms scroll reveals, transform/opacity only |

## Accessibility

Verified in-browser rather than assumed:

- Every text pair ≥ 4.5:1 against its ground (lowest measured 7.33:1)
- No interactive target under 44×44 px at any breakpoint
- No horizontal scroll at 375 px
- All product imagery carries descriptive `alt` text
- Mobile menu moves focus in, restores it on `Escape`, and locks body scroll
- `prefers-reduced-motion` disables the Ken Burns drift, marquee, preloader cycling and magnetic button

## Mobile

The product card's shop link is revealed on hover on pointer devices, but is always
visible under `(hover: none)` so touch users never need a tap-to-hover. `MediaQueryList`
listeners are feature-detected, since `addEventListener` on a media query throws below
Safari 14 and would otherwise abort the script. `100vh` precedes `100svh` for Safari
below 15.4. Shopify imagery is requested at a bounded width instead of shipping
1600×2400 originals to a phone.

## Local development

```bash
node server.js
```

Serves on http://localhost:4321 with caching disabled.

## Attribution

Product imagery, names and pricing belong to their respective houses. PakSaleFinder is an
independent aggregator and is not affiliated with the brands it tracks. This repository is
a design concept.
