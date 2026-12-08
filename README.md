<div align="center">

# Ascending Software — Cinematic Edition

**A dark, cinematic marketing site built with Vite, React, Three.js and GSAP, with a fully catalogued motion system.**

![React](https://img.shields.io/badge/React_19-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)
![GSAP](https://img.shields.io/badge/GSAP-88CE02?style=flat-square&logo=greensock&logoColor=black)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-0055FF?style=flat-square&logo=framer&logoColor=white)

<img src=".github/assets/preview.jpg" alt="Ascending Software cinematic home page" width="900">

</div>

---

## Overview

The third design exploration for the **Ascending Software** marketing site. It uses a dark theme with warm gold accents, film grain and a 3D WebGL contact scene. Every animation is documented, so the motion design can be reviewed and maintained like any other part of the codebase.

## Highlights

- **3D and WebGL:** a Three.js contact hero scene and a hexagon background.
- **Motion system:** shared easing and duration tokens, scroll-reveal hooks, magnetic buttons, a custom cursor, a scroll-progress bar, marquees, rolling text and an infinite industries carousel.
- **Accessibility first:** a global `prefers-reduced-motion` kill switch, plus a `useReducedMotion` hook checked by every animated component.
- **Documented animations:** [`ANIMATIONS.md`](./ANIMATIONS.md), [`Animations-Named-List.md`](./Animations-Named-List.md) and [`Website-Animations-Overview.md`](./Website-Animations-Overview.md) catalogue every effect, component by component.
- **Scoped styling:** CSS Modules for each component, with design tokens in `src/styles/tokens.css`.
- **Client-side routing:** React Router (Home and Contact).

## Tech stack

React 19 · TypeScript · Vite · Three.js · GSAP · Framer Motion · React Router · CSS Modules · Oxlint

## Getting started

```bash
npm install
npm run dev       # http://localhost:5173
npm run build     # type-check and production build
npm run preview
npm run lint
```

## Related

[**ascending-software**](https://github.com/pradeeshAP/ascending-software) (Next.js, light glass theme) ·
[**AS1**](https://github.com/pradeeshAP/AS1) (Next.js, editorial theme) ·
[**as-new**](https://github.com/pradeeshAP/as-new) (this repo: dark cinematic theme).

## Author

Built by **[Pradeesh](https://github.com/pradeeshAP)**.
