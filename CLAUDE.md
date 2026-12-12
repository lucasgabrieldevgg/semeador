# Semeador — agent notes

Offline-first Bible reader PWA (Next.js Pages Router, React 18). The UI is
pt-BR on purpose (local audience); README.md is English-first and
README.pt-BR.md mirrors it. Do not touch the `texto/` corpus (17 MB of
public-domain translations, versioned on purpose; build copies it to
`public/texto/`).

## Design rules
1. Identity: seed/alvor — deep green `#14532d`, sprout logo in
   `public/logo.svg` (no emoji as logo), Fraunces for display, IBM Plex Sans
   for UI. Solid colors only: no purple/indigo gradients, no glassmorphism.
2. Themes in `lib/core.js` (TEMAS) are purchasable covers; each keeps real
   contrast for text and white-on-accent buttons.
3. Motion is whispered: short fade-up on view change, 150ms transitions,
   `:active` press feedback, all under `prefers-reduced-motion`.
4. Reading comfort first: verse text size/serif settings and tap-to-mark
   behavior are core, not decoration.

## Verify before calling it done
- `npm test` (28 core checks; harness exits non-zero on failure) and
  `npm run build` must pass, as in CI.
