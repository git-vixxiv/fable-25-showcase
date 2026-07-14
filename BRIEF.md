# fable-25-showcase — Shared Build Brief

25 radically distinct, immersive interactive websites, each a concept redesign of **vixxiv.com**, destined for GitHub Pages. Read this whole file before building.

## The brand (content source for every site)

**vixxiv** is an AI strategy & digital transformation agency that also acts as a branding & marketing agency. Its soul is a **Done-With-You community** — for businesses not yet ready to hire an agency, run by people who *do* the work, not gurus.

Content pillars every site can draw from (use the ones that fit your concept — don't force all in):

- **Community**: active blog + forum
- **Podcast**: the vixxiv podcast
- **DOru.tv**: embedded video content — "like guru, but made by people who actually DO the things they teach"
- **17 digital events / year**:
  - **Tuesday 2** — monthly meetup (12/yr), every second Tuesday at 2pm
  - **DOruBash** — three annual conferences: **Primavera** (spring), **Verano** (summer), **Invierno** (winter)
  - **The vixxies** — annual digital awards livestream
  - **vixx24** — 24-hour fundraising telethon livestream
- **Sponsors**: SaaS & AI companies who teach and participate in the community
- **Services**: AI strategy, digital transformation, branding, marketing

Voice: confident, warm, anti-guru. Doers, not talkers. "Done with you, not for you."

Wordmark: render "vixxiv" lowercase. Note the palindrome and the Roman-numeral wink (VI XX IV). You may exploit either visually.

## Hard requirements per site

Each site lives in its own folder `site-NN-slug/` and must contain:

1. **`index.html`** — the immersive experience. Self-contained single file (inline CSS/JS). This is the star.
2. **1–2 additional content pages** (e.g. `events.html`, `community.html`, `services.html` — whatever fits the concept) that carry the aesthetic forward. These can be lighter but must NOT feel like afterthoughts — carry the motion language through.
3. **`guide.html`** — a beautifully designed (in the same aesthetic) build-methodology page: the concept narrative, techniques used (name the actual APIs/algorithms), design decisions, palette with swatches, and performance notes.

All internal links relative (`./events.html`, `../index.html` back to hub). Every page links back to the hub with `../index.html` labelled "← Showcase".

## Technical rules

- **No build step. No frameworks.** Vanilla HTML/CSS/JS. Three.js r128 via `https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js` is the ONLY permitted external script, and only when the concept needs true 3D. Prefer raw WebGL shaders or 2D canvas when possible.
- **Google Fonts allowed** via `fonts.googleapis.com` — pick 1–2 distinctive faces per site; variable fonts encouraged for weight/width animation.
- **No external images.** All assets procedural: SVG (inline), canvas-generated textures, CSS gradients, shaders, data-URI only if tiny.
- **Performance**: cap `devicePixelRatio` at 2; use `requestAnimationFrame`; pause loops when `document.hidden`; respect `prefers-reduced-motion` (provide a static or gently-animated fallback); target 60fps with graceful degradation.
- **Responsive**: must not clip or overlap at 1280×800 and 375×812. Interactive scenes need touch fallbacks (pointer events).
- **WebGL fallback**: if `getContext('webgl')` fails, show a styled static fallback, never a blank page.
- **Accessibility floor**: real `<title>`, landmarks, focus-visible styles, readable contrast for body text, `aria-label` on icon-only controls.

## Quality bar (this is the point of the project)

- Every site must feel like a **different studio designed it**. Distinct palette, type system, motion language, layout logic. If two sites could be mistaken for each other, one has failed.
- No generic "hero + 3 cards + footer" scroll pages. Think: navigable spaces, scenes, instruments, machines, documents-come-alive.
- Cursor/touch must DO something meaningful on every site.
- Typography is a first-class material: variable-font weight/width animation, kinetic type, type as texture.
- Atmosphere over decoration: palette, grain, glow, and easing should all serve the concept's mood.
- Microcopy matters — write real vixxiv copy in the site's voice, never lorem ipsum.
- Easing: prefer expressive cubic-beziers (e.g. `cubic-bezier(0.16, 1, 0.3, 1)`) and spring-like JS interpolation (lerp ~0.05–0.12) over linear.

## Baseline taste references

Two techniques set the floor (do not copy them — exceed them):
1. Three.js additive-blended particle systems with canvas-generated soft-sprite textures, spherical distributions, lerped mouse parallax.
2. Full-screen raw WebGL fragment shaders (iterative trig fields, domain warping, fbm noise) driven by `u_time`, `u_resolution`, `u_mouse`.

Also in your toolkit: flow fields, Voronoi, L-systems, metaballs, marching squares, Web Audio API (synthesize sound — no audio files; require a user gesture to start, always provide mute), scroll-driven timelines, `IntersectionObserver` reveals, SVG filter turbulence, CSS `@property` animated gradients, clip-path scene transitions.
