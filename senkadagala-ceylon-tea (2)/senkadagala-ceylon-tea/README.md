# Senkadagala Ceylon Tea — Website (v4)

A warm, bright, animation-rich one-page website built with plain HTML, CSS, and vanilla
JavaScript (plus GSAP ScrollTrigger from a CDN for a couple of scroll effects).

**v4 changes — full-site video backgrounds:**
- The whole site now has a fixed, muted, looping video background: your **promo video**
  plays behind every section except the contact area.
- The **contact section** (and the tea-estate section right before it) crossfades to the
  **teapot pour animation video** instead — smooth fade, not a hard cut.
- Both videos are color-adjusted (desaturated + darkened) and sit behind a soft warm
  overlay so the moving footage reads as ambient atmosphere rather than fighting with
  the text on top. Section backgrounds were made translucent so the video shows through.
- Videos are provided in both WebM (smaller, plays in more browsers without licensing
  issues) and MP4 (broadest compatibility) — the browser picks whichever it supports.

**Note on mobile data:** background video adds some load — total video weight is about
4.4MB combined (WebM) which is reasonable, but if you'd prefer an even lighter page,
just ask and I can make the video background optional / desktop-only.

## How to use

1. Unzip this folder.
2. Double-click `index.html` to open it in any browser — no build step, no install needed.
3. To edit content: open `index.html` in any text editor. All text is plain HTML.
4. To edit colors/fonts: everything is controlled from the `:root { ... }` CSS variables
   near the top of the `<style>` block — change a value there and it updates site-wide.
5. Images live in `assets/` — replace a file with a same-named file to swap it.

## Before you publish — please edit these placeholders

- **Our Story section**: the dashed box marked "Placeholder" — replace with your real
  brand story (when it started, who's behind it, what makes your process distinct).
- **Footer contact info**: phone, email, and address are placeholders.
- **Social links**: Facebook / Instagram / WhatsApp icons in the footer currently link to `#`.
- **Brand name spelling**: I romanized the Sinhala logo text as "Senkadagala"
  (the historic name for the Kandy hills). Please correct the spelling/romanization
  if this isn't exactly right — search and replace "Senkadagala" throughout `index.html`.

## Structure

```
senkadagala-ceylon-tea/
├── index.html          ← everything: HTML, CSS, and JS in one file
├── assets/
│   ├── logo.png          (background removed, transparent)
│   ├── product.jpg        (hero + product image — your clean packet shot)
│   ├── packet-pile.jpg     (product + brand experience image)
│   └── shelf-scene.jpg     (story + cinematic section image)
└── README.md            ← this file
```

## About the decorative visuals

Real photos are used everywhere real photos exist (your logo, your product, and the two
styled tea-ware photos). For ambient background motion — the floating leaf outlines, the
kettle/cup/roti animation, the soft organic blobs — I used simple original line-art/illustration
rather than stock photography, since I don't have real photos of a tea plantation, tea
pluckers, or a roti from you. If you can supply real photos for those, I can swap them in
for an even more authentic feel — just ask.

**About the tea-plucking scene specifically:** I built this as a simple illustrated/pictogram
scene (flat shapes, no faces or photorealistic detail) rather than a photorealistic image of
people, since generating realistic images of specific real-looking individuals isn't something
I do. If you have real photos or a short video clip of your pickers or gardens, send them and
I'll rebuild that section around the real footage — it'll look far better than the illustration.

## Notes on the design

- Colors, fonts, and mood were derived directly from your real logo and packaging —
  the deep red/gold from the logo medallion, the green from the pack.
- Animations respect `prefers-reduced-motion` (reduced-motion users get a calmer version).
- The custom cursor and heavy parallax are desktop-only; mobile gets a clean, tap-friendly layout.
- No frameworks, no build tools — just open and go, or upload the whole folder to any
  static host (Netlify, Vercel, GitHub Pages, or your own server).
