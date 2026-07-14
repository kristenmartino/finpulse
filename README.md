# FinPulse

A self-initiated concept design for a fictional real-time payments product. Two cohesive surfaces sharing one visual system — warm ink + cream + a voltage-lime accent, Space Grotesk / Instrument Serif, film-grain atmosphere, custom cursor, and GSAP-driven motion.

- **`index.html`** — marketing landing page. Viewport-filling display typography, GSAP load choreography, Lenis weighted smooth scroll, scroll-triggered reveals, pinned parallax, magnetic CTA.
- **`dashboard.html`** — product console. Live area chart, KPI tiles, channel bars, and a transactions table, in the same design language.

## Stack

- Hand-written HTML/CSS — no framework, no build step.
- [GSAP](https://gsap.com/) + ScrollTrigger (free license) for motion.
- [Lenis](https://github.com/darkroomengineering/lenis) (MIT) for smooth scroll.
- Fonts: [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk) & [Instrument Serif](https://fonts.google.com/specimen/Instrument+Serif) — SIL Open Font License.
- No images or stock assets; all graphics are inline SVG.

## Run locally

Any static server works, e.g.:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Notes

FinPulse is a **fictional product** built as a personal design/frontend exercise — not a real company or client project. Accessibility: respects `prefers-reduced-motion`, uses visible focus states and semantic markup.
