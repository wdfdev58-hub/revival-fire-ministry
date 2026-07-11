# Revival Fire Ministry — build notes

**Church:** Revival Fire Ministry · Kuruman, Northern Cape · Pastor Thandeka Anthia Gogotjie
**On file at WDF:** name + pastor only (no logo / colours / vision captured yet).

## Design decisions
- **Concept:** "Sacred fire in the Kalahari night."
- **Palette:** Ink #0B0A09 · Ash #16110E · Ember #FF5A1F · Blaze #E4340B · Gold #F5B841 · Bone #F5EDE3.
- **Type:** Anton (display), Inter (body), Playfair Display italic (scripture).
- **Signature:** live canvas **ember field** rising through the dark, reactive to pointer on the hero.
- **Motion (GSAP):** ignite intro → hero line reveal → scroll reveals → **pinned scripture** (Luke 12:49)
  with scrubbed scale → parallax on the big gradient statements. `prefers-reduced-motion` fully respected
  (embers paint one calm static frame, intro skipped, everything visible).
- **Stack:** static HTML + Tailwind (Play CDN) + GSAP/ScrollTrigger (CDN). No build step.

## ⚠️ Invented / placeholder — confirm with the church before it's "official"
- **Service times** (Sun 09:00, Wed 18:00, Fri 18:30) — invented, plausible. Replace with real times.
- **Scripture** choice (Luke 12:49) — chosen for the fire theme; swap if the church prefers another.
- **Phone** (`tel:+27000000000`) — placeholder. Add the real church number.
- **Copy** — written to feel warm and on-brand; have the pastor read/approve.
- **No photography yet:** the design is intentionally atmosphere-led (embers, gradients, type) so it looks
  premium with zero stock photos. When a **Pexels key** is added, drop real congregation/worship photos into
  `assets/` and a "life at the church" gallery section.
- **Logo:** none on file — currently a wordmark + ember dot. Swap in the real logo when available.

## Deploy
- GitHub: `wdfdev58-hub/revival-fire-ministry` (public).
- Vercel: pending `VERCEL_TOKEN` in `/home/wdf-websites/.env`.
- Preview URL: see the conversation / tracker.
