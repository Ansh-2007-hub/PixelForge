<div align="center">
  <img src=".github/assets/banner.png" alt="PixelForge banner" width="100%" />
</div>

<h1 align="center">PixelForge</h1>

<p align="center"><b>Code that ships. Design that lands.</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML-5-E34F26?logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS-3-1572B6?logo=css3&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/JavaScript-ES6-F7DF1E?logo=javascript&logoColor=20232A" alt="JavaScript ES6" />
  <img src="https://img.shields.io/badge/three.js-r128-000000?logo=threedotjs&logoColor=white" alt="three.js" />
</p>

<p align="center">
  <a href="https://ansh-2007-hub.github.io/PixelForge/"><b>Live site</b></a> ·
  <a href="https://github.com/Ansh-2007-hub">GitHub</a> ·
  <a href="https://www.linkedin.com/in/ansh-garg-tech">LinkedIn</a> ·
  <a href="mailto:PixelForge2207@gmail.com">Email</a>
</p>

---

A one-page portfolio for PixelForge, a one-person studio for web platforms, AI tools and automation. It shows six services, a five-step process, five real projects and the contact routes.

No framework. No build step. No package manager. One HTML file, one stylesheet, one script.

The page is built to feel like a studio, not a template: a loading screen that writes itself as code, a custom cursor, a 3D particle background, scroll reveals, a scramble-text intro, an orbit diagram, a tool marquee and a stack of work cards.

## At a glance

| | |
|---|---|
| **Type** | Static studio site |
| **Files** | `index.html`, `style.css`, `main.js` |
| **Motion** | three.js r128 from CDN, IntersectionObserver reveals |
| **Privacy** | No tracking, no analytics, no cookies |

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

## Run locally

Open `index.html` in a browser. All paths are relative, so that is enough.

For a local server (better for the video background in some browsers):

```bash
python -m http.server 8000
# open http://localhost:8000
```

## Deploy to GitHub Pages

1. Repo → **Settings → Pages**
2. **Source**: `Deploy from a branch`
3. **Branch**: `main` / `(root)` → **Save**
4. Open `https://ansh-2007-hub.github.io/PixelForge/`

A repo named `Ansh-2007-hub.github.io` would serve at the root domain. For a custom domain, add a `CNAME` file and point DNS at GitHub.

## Files

| File | Role |
|---|---|
| `index.html` | All markup and copy |
| `style.css` | Layout, theme, animation |
| `main.js` | Loader, cursor, particles, reveals, counters, scramble text |
| `background.mp4` | Looping video behind the 3D scene |

## Accessibility

- A skip link jumps to the main content.
- The scramble paragraph has an `sr-only` twin, so screen readers get the real sentence.
- Reduced-motion users get static states for the reveal animations.
- All icons are inline SVG and every link has a visible label.

## Contact

PixelForge2207@gmail.com · +91 83779 72216 · Delhi, India (IST)

© 2026 PixelForge. All rights reserved.
