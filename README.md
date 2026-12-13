<div align="center">

# PixelForge

**Solo studio for web platforms, AI tools and automation.**

`Code that ships. Design that lands.`

[Live site](https://ansh-2007-hub.github.io/PixelForge/) · [GitHub](https://github.com/Ansh-2007-hub) · [LinkedIn](https://www.linkedin.com/in/ansh-garg-tech) · PixelForge2207@gmail.com

</div>

---

## What this is

A one-page portfolio for PixelForge, a one-person studio. It shows six services, a five-step process, five real projects, and the contact routes. No framework, no build step, no package manager — one HTML file, one stylesheet, one script.

The page is built to feel like a studio site, not a template: a loading screen that writes itself as code, a custom cursor, a 3D particle background, scroll reveals, a scramble-text intro, an orbit diagram, a marquee of tools, and a stack of work cards.

## Sections

| Section | What a visitor sees |
|---|---|
| Hero | Name, tagline, location and timezone, four counters |
| Services | Six cards: web development, e-commerce, AI apps, automation, CRM and business systems, interactive sites |
| Process | Discover → Define → Build → Automate → Deliver |
| Work | Autoweb, Anveshi, MediAlert, CircularX, Finance Checker, each with tags |
| Studio | Orbit diagram around the studio name |
| About | Scramble text about Ansh |
| Contact | Email, GitHub, LinkedIn, phone |

## Stack

- Plain HTML, CSS and JavaScript (ES6)
- [three.js r128](https://threejs.org/) from a CDN for the particle background
- Google Fonts: Inter and Playfair Display
- No tracking, no analytics, no cookies

## Run locally

Open `index.html` in a browser. That is enough — all paths are relative.

If you want a local server (better for the video background on some browsers):

```bash
python -m http.server 8000
# then open http://localhost:8000
```

## Deploy to GitHub Pages

This is a fully static site, so Pages serves it straight from the repo.

1. Repo → **Settings → Pages**
2. **Source**: `Deploy from a branch`
3. **Branch**: `main` / `(root)` → **Save**
4. Wait about a minute, then open `https://Ansh-2007-hub.github.io/PixelForge/`

A repo named `Ansh-2007-hub.github.io` would serve at the root domain instead. For a custom domain, add a `CNAME` file with your domain and point DNS at GitHub.

## Files

| File | Lines | Role |
|---|---:|---|
| `index.html` | ~600 | All markup and copy |
| `style.css` | — | Layout, theme, animation |
| `main.js` | — | Loader, cursor, particles, scroll reveals, counters, scramble text |
| `background.mp4` | ~1 MB | Looping video behind the 3D scene |

## Accessibility notes

- A skip link jumps to the main content.
- The scramble paragraph has an `sr-only` twin with the real text, so screen readers get the sentence without the animation.
- Reduced-motion users get static states for the reveal animations.
- All icons are inline SVG and every link has a visible label.

## Contact

PixelForge2207@gmail.com · +91 83779 72216 · Delhi, India (IST)

© 2026 PixelForge. All rights reserved.
