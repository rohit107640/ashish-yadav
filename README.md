# Ashish Yadav — Portfolio

Static site (HTML + CSS + JS, no build step). Works on GitHub Pages, Netlify, Vercel or any host.

```
index.html                      content (edit text here)
styles.css                      design, light/dark theme, responsive rules
script.js                       theme toggle, mobile menu, animations
assets/Ashish_Yadav_Resume.pdf  "Download résumé" button file
assets/profile.jpg              ← add your photo here (see below)
```

## Run locally
```bash
python3 -m http.server 5173
```
Open http://localhost:5173

## Images
- [x] **Your photo:** save a square headshot (800×800 or larger) as `assets/profile.jpg`.
  It replaces the "AY" initials automatically, with no code change needed.
- **App screenshots:** each project shows a phone mockup built in CSS. To use real
  screenshots, put an image in `assets/` (e.g. `gtu-hero.png`) and replace that
  project's `<div class="device">…</div>` block with:
  ```html
  <img class="shot" src="assets/gtu-hero.png" alt="GTU Hero app screens">
  ```
  A transparent PNG of 2–3 phone screens side by side looks best on the gradient.
- **Tech logos** load from the Devicon CDN (jsDelivr).

## Still to fill in (search `TODO` in index.html)
- [x] GitHub profile URL
- [x] Google Play links for GTU Hero and QuantaFi
- [x] App Store links for CureWise and QuantaFi (GTU Hero iOS: "coming soon")
- [x] CureWise public link
- [ ] 2–3 bullets per job in Experience
- [ ] After deploying: `og:url` + `og:image` (1200×630) for link previews

## Responsive breakpoints
Tested at 320, 375, 390, 768, 1024 and 1440px with no horizontal scroll.
- ≤920px: hamburger drawer menu, stacked hero, project image on top
- ≤600px: single-column cards, full-width buttons
- ≤360px: hides floating badges, compact logo

## Deploy (Vercel)
Repo: https://github.com/rohit107640/ashish-yadav. Vercel is connected to it,
so every push to `main` redeploys the site automatically.
After editing `styles.css` or `script.js`, bump `?v=` in index.html so visitors get the new files.
