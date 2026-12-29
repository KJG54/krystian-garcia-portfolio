# Krystian Garcia — Portfolio

**Live:** https://krystian-garcia-portfolio.vercel.app

Hello Everyone! This is my personal portfolio that highlights some of my projects and helps me showcase my skills. 

**Stack:** [Astro](https://astro.build) · [Tailwind CSS v4](https://tailwindcss.com) · [GSAP](https://gsap.com) (ScrollTrigger, MotionPath) · [Lenis](https://lenis.darkroom.engineering) smooth scrolling

## Highlights

- **Physics-driven drone flight (desktop ≥1280px).** A scroll-scrubbed GSAP timeline moves an invisible *target* along curved MotionPath arcs; every frame a damped spring pulls the drone toward it. On top of that: a non-repeating hover wander, an airflow nudge from scroll velocity, banking from real horizontal speed, soft screen-edge walls, and an over-damped spring on final approach so it settles onto the landing spot without overshooting.
- **Altitude gauge navigation.** Section marks are placed at each section's true scroll position, so the mini drone reaches a mark exactly when that section arrives. Labels adapt to the available gutter width so they never cover content.
- **Responsive by design.** Full flight + gauge on wide screens; a top bar with a drone riding the progress line on phones, tablets and narrow windows.
- **Accessible motion.** `prefers-reduced-motion` disables smooth scrolling, parallax and flight; static drones are shown instead.
- **Layered scenery.** Clouds and balloons, birds, a mountain horizon, rolling hills and a landing clearing, each faded into the page and moving at its own parallax depth. Responsive `srcset` serves 1600px or 3200px hills depending on screen size and pixel density.

## Art pipeline

The low-poly art is rendered in ComfyUI with one shared prompt template and palette (sand `#EFEAE0`, ember `#D97F06`, tide `#3E7C8F`, ink `#212A38`) on a plain white background with no ground shadow. Renders are cut out (rembg `isnet-general-use`, enclosed holes filled, stray fragments removed), cropped, and exported as transparent WebP. Full-frame landscapes (mountains, hills) are keyed against the sky colour and faded at the edges instead of being cut out.

