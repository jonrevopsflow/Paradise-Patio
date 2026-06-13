# Paradise Patio Solutions — Website

A high-end, fully responsive marketing website for **Paradise Patio Solutions**, Central
Florida's studio for luxury hot tubs, swim spas, cold plunges, pergolas and premium patio
furniture. Built as a fast, dependency-free static site.

## Highlights

- **Luxury aesthetic** — deep forest/teal + warm sand + brushed-gold palette, elegant
  Cormorant Garamond / Jost typography, generous spacing and subtle motion.
- **Easy navigation** — sticky header that solidifies on scroll, clear product menu,
  full-screen mobile menu, and consistent footer across every page.
- **Performance & resilience** — no build step or frameworks; photos degrade gracefully
  to on-brand gradients if an image fails to load.
- **Accessible & responsive** — semantic markup, keyboard-friendly controls, reduced-motion
  support, and layouts tuned from large desktop down to mobile.

## Pages

| File | Purpose |
| --- | --- |
| `index.html` | Home — hero, collections, wellness & Bottlewood features, process, testimonials |
| `hot-tubs.html` | Hot Tubs & Spas (Wellis®) |
| `swim-spas.html` | Swim Spas |
| `cold-plunges.html` | Cold Plunges |
| `furniture.html` | Patio & Garden Furniture (Bottlewood®) |
| `pergolas.html` | Pergolas |
| `about.html` | About / company story & values |
| `contact.html` | Contact form, details and consultation CTA |
| `terms.html` | Terms of Use & Privacy Policy (template) |

## Structure

```
.
├── index.html, hot-tubs.html, swim-spas.html, ...
├── css/styles.css   # design system + all components
└── js/main.js       # nav, scroll reveal, FAQ, form, image fallback
```

## Run locally

It's a static site — open `index.html` directly, or serve the folder:

```bash
python3 -m http.server 8000
# visit http://localhost:8000
```

## Customize before launch

These placeholders should be replaced with the business's real details:

- **Contact info** in `contact.html` — phone number, email, hours (and any physical address).
- **Social links** — currently point to generic Facebook / Instagram / TikTok homepages.
- **Imagery** — hero/collection photos are custom AI-generated visuals stored in
  `assets/img/` (optimized WebP, ~1.7MB total). Swap in real product/project photography
  for the final brand experience.
- **Contact form** — currently a front-end demo. Wire it to an email service or form
  endpoint (e.g. Formspree, Netlify Forms, or a backend) to receive submissions.
- **Legal copy** in `terms.html` — replace the template language with finalized terms.

## Deploy

Any static host works (Vercel, Netlify, GitHub Pages, Cloudflare Pages). No configuration
required — point it at the repository root.
