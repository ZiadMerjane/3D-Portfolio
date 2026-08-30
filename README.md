![Portfolio hero screenshot](docs/screenshot-hero.jpg)

# 3D Portfolio

**[Live demo →](https://3-d-portfolio-neon-two.vercel.app)**

An interactive 3D personal portfolio built with Three.js, React, and Framer Motion, using
voxel-style visuals (MagicaVoxel assets). Sections cover an intro, project showcase, experience
timeline, and a contact form.

## Tech stack

- Vite — build tooling
- React — UI
- Tailwind CSS — styling
- Three.js / @react-three/drei — 3D rendering
- Framer Motion / GSAP — animation
- Deployed on Vercel

## Running locally

```bash
npm install
npm run dev
```

`npm run build` produces a production build in `dist/` (gitignored, not committed).

## Contact form

The contact form posts to a [getform.io](https://getform.io) endpoint via `fetch`, with real
loading/success/error state.

## Known limitations

- No automated tests or CI configured.
- The main JS bundle is ~1.1MB (314KB gzipped) with no code-splitting — a future improvement
  would be lazy-loading the Three.js scene.
- `npm audit` currently reports 5 remaining moderate/high advisories, all requiring a major
  version bump of `vite` or `react-router-dom` (breaking changes) to fully resolve — deferred
  rather than force-upgraded without testing.
- On some viewport widths the hero 3D model can visually overlap the intro text.
