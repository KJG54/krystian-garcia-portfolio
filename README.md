# Krystian Garcia — Portfolio

**Live:** https://krystian-garcia-portfolio.vercel.app

Personal portfolio site: a single page that tells the story as a descent from sky to ground. A low-poly scout drone flies down the page with the reader and lands at the contact section, while an altitude gauge tracks where you are.

**Stack:** [Astro](https://astro.build) · [Tailwind CSS v4](https://tailwindcss.com) · [GSAP](https://gsap.com) (ScrollTrigger, MotionPath) · [Lenis](https://lenis.darkroom.engineering) smooth scrolling

## Highlights

- **Physics-driven drone flight (desktop ≥1280px).** A scroll-scrubbed GSAP timeline moves an invisible *target* along curved MotionPath arcs; every frame a damped spring pulls the drone toward it. On top of that: a non-repeating hover wander, an airflow nudge from scroll velocity, banking from real horizontal speed, soft screen-edge walls, and an over-damped spring on final approach so it settles onto the landing spot without overshooting.
- **Altitude gauge navigation.** Section marks are placed at each section's true scroll position, so the mini drone reaches a mark exactly when that section arrives. Labels adapt to the available gutter width so they never cover content.
- **Responsive by design.** Full flight + gauge on wide screens; a top bar with a drone riding the progress line on phones, tablets and narrow windows.
- **Accessible motion.** `prefers-reduced-motion` disables smooth scrolling, parallax and flight; static drones are shown instead.
- **Layered scenery.** Clouds and balloons, birds, a mountain horizon, rolling hills and a landing clearing, each faded into the page and moving at its own parallax depth. Responsive `srcset` serves 1600px or 3200px hills depending on screen size and pixel density.

## Project structure

```
src/
  pages/index.astro         Page content, layout and all scroll/flight animation
  components/JourneyMap.astro  Altitude gauge (desktop) + top bar with drone progress (mobile)
  components/LowPoly.astro  Decorative floating image with parallax + idle motion
  components/EmberField.astro  Rising ember particles in the hero (pure CSS)
  layouts/Base.astro        HTML shell, fonts, SEO and link-preview tags
  styles/global.css         Theme colours, gauge, tiles, scenery and animation styles
public/
  lowpoly/                  Transparent WebP art used on the page
  og-image.jpg              Link-preview image (1200×630)
```

## Run locally

```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # production build into dist/
npm run preview  # serve the production build
```

## Editing content

All text lives at the top of `src/pages/index.astro`: `experience`, `education`, `skillGroups` and `projects`. To show the résumé button, put a PDF in `public/` and set `resumeUrl` (also at the top of that file).

## Art pipeline

The low-poly art is rendered in ComfyUI with one shared prompt template and palette (sand `#EFEAE0`, ember `#D97F06`, tide `#3E7C8F`, ink `#212A38`) on a plain white background with no ground shadow. Renders are cut out (rembg `isnet-general-use`, enclosed holes filled, stray fragments removed), cropped, and exported as transparent WebP. Full-frame landscapes (mountains, hills) are keyed against the sky colour and faded at the edges instead of being cut out.

## Deploying

It's a static site: `npm run build` produces `dist/`, which any static host can serve (Netlify, Vercel, Cloudflare Pages, GitHub Pages). Set `site` in `astro.config.mjs` to the final URL so canonical and link-preview tags point to the right place.
