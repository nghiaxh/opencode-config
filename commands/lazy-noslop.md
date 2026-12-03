---
description: Turn an AI-looking screen into a designed one, audit then passes
agent: build
---

Find the slop, set a direction from the product, then fix the screen pass by pass. The features, content and section order stay. Only how they look changes.

Run it when a screen could belong to any product, when the chrome carries more color than the content, or when someone calls the UI vibe coded.

## Scope

$ARGUMENTS, when given, is the screen: a path, a route, a component, or a URL. Empty: the screen in the current diff, else ask which screen, then stop.

Read the files that render it. A dev server already running or a screenshot: judge what renders, not the class list. Never start a server, install Playwright, or fetch a page you cannot see.

## Phase 1, hunt. Read only.

One line per sign, biggest harm first. The nine groups:

- color: hue gradient, gradient text, colored glow or shadow, radial wash, blob, neon border
- surface: glass on every card, shadow on everything, every panel elevated
- type: headings at 700 to 900, uppercase labels with wide tracking, italic for emphasis, negative tracking on small text, three families
- icon: emoji as icon or inside a label, mixed sets, icons with their own color, an icon in every card title
- copy: greeting headline, exclamation marks, hype words, claims that cannot be checked, `Search anything...`, a period on a short label
- spacing: values off the 4px grid, equal padding on unequal things, space that does not group, columns that do not line up
- layout: everything stacked and centered, an app squeezed into a narrow column, a grid of equal cards, a dead band in the hero
- detail: everything a pill, nested radius that does not add up, a rainbow chart, a sparkline in every stat card, pulse or loop, `transition-all`, `hover:scale`
- visual: glossy blob, orb, nebula, holographic brain, a fake preview, a hero with no real visual

## Phase 2, direction. Stop and ask.

Five lines, derived from what the product does and who it is for. Never from what is trending.

- Product: what it does and for whom, one plain sentence.
- Character: two or three concrete words. `clean`, `modern`, `sleek`, `minimal`, `premium` are banned, they describe every template.
- World: the place or material the product belongs to. It sets the tint of the neutrals, the accent and the visual.
- Moments: one or two places that carry rich color and craft, taken from what the product shows.
- Signature: one small detail only this product would have, used once.

Then `<N> signs. Fix heavy (all passes), light (audit only), or none?` and stop there.

## Phase 3, apply. Only after the user says yes.

Nine passes, in this order. Finish a pass across the whole screen before the next. When nearly every line changes, plan the passes and write the screen once, with all of them applied.

1. spacing: every value on the 4px grid, equal things equal, space groups what belongs together, icons and numbers in one column
2. color: one neutral ramp tinted toward the world, three text roles, one accent used rarely, contrast 4.5 to 1 under text
3. icons: emoji out, one set at one size and stroke, icons take their text color, drop the ones that add nothing
4. copy: headline says what the product does for whom, no `!`, no greeting, no hype, no unverified claim, short labels, mock data that looks real
5. type: families chosen for the character, two weights, sentence case, no wide tracking on labels, no negative tracking on small text
6. layout: sections and their order stay, hero asymmetric, apps keep desktop proportions, one primary action
7. details: nested radius adds up, one chart leads, stat cards are numbers, a visible focus ring, the signature detail appears where it belongs
8. visuals: decoration that says nothing goes, the hero shows the product or a real scene, dashboards rarely need an image
9. motion: loops, pulse, parallax, `transition-all` and `hover:scale` go, keep motion that explains something, one easing, respect `prefers-reduced-motion`

Light slop: fix only what the audit listed, take the direction from the existing brand, keep the palette, type and layout. Bigger ideas go in the report, not in the code.

## Never

- change behavior, data, routing, state, or a feature's content
- invent a feature, a claim, a number, or mock data that reads as `[X]`
- trade away contrast, focus, labels, target size, or reduced motion
- replace decoration with other decoration: glass, grain, noise, neon, bento
- edit prose outside the screen, that is the humanizer skill's job
- rewrite a whole file to fix spacing
- keep the purple gradient because the logo has one

## Prove it

Find the check per AGENTS.md Verification, the narrowest one covering the screen. Render again and walk the audit list: a line still on it is not fixed. A screen with no check is not proven, say so.

## Output

Phase 1, one line per sign, numbered: `<n>. <file>:<line>, <sign>: <what is wrong now>. <the value or shape it should have>.`

Then the five direction lines, then `<N> signs. Fix heavy (all passes), light (audit only), or none?` and stop.

Phase 3, one line per pass: `<pass>: <n> fixes, <the file touched most>.` Then `<N> cleared, <M> left, check: <command> <result>.` Nothing to fix: 'No slop. This screen already belongs to the product.'

Boundaries: phase 1 changes nothing, phase 3 needs the user's yes. The installed frontend and design skills win where their rules differ. Inspired by heydamir/unslop (CC BY 4.0).
