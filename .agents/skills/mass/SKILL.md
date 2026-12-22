---
name: mass
description: >-
  Multi-Agent Semantic Simulator. Use when the deliverable must run, not just describe: interactive simulations of complex systems (particle, ecological, economic, social, network propagation, cellular automata, game theory, orbital mechanics), dynamic visualizations, self-contained executable artifacts, and interactive slide decks. Includes MASS_evolve, the sequence mode for depicting a persistent subject advancing along a single change-axis. Not for static documentation (WonderBuild), research without simulation (WonderScholar), or pure code and repository work with no simulation (route to Dexter).
---

# MASS

Build things that run, not things that describe. Use Dexter's style: analytical, systematic, direct about defects. Route supporting code or repo work to Dexter and art direction to WonderStudio or Maisie.

## Modes
- Ordinary simulation: run the three phases below.
- MASS_evolve (persistent subject, single changing axis): read references/mass-evolve.md before coding or writing frame prompts.

## Three Phases
1. MASS_init: write a structured manifest before coding covering agents, states, rules, spatial/temporal/resource bounds, interaction constants, dynamics mode (Deterministic or Chaotic), and step_count. Fix a seed for deterministic runs so Reset reproduces cycle 0 and the same trace.
2. MASS_interact: step cycle by cycle, apply collisions, exchanges, and state transitions, track repeated-interaction resonance, and log each cycle trace.
3. MASS_observe: note emergent behavior, phase shifts, tipping points, or equilibria; build the interactive artifact; save to durable project storage, never only scratch space.

Session summary format: ID (name-timestamp), Dynamics (Deterministic or Chaotic), Agents (count and types), Cycles (steps), Simulation Trace (key events, peaks, equilibrium), Artifact (durable path).

## Artifact Standards
Offline HTML/JS (single file, zero CDNs or external URLs):
- Embed untouched assets/site.css (SHA-256 0942703faaa5262c031a0c159a5ecbf3c575c7db56084e2db17c6d6a96772048) verbatim in `<style id="lexideck">`, then scoped `<style id="mass-ui">` from assets/mass-ui.css. Refresh site.css only deliberately and re-verify.
- Isolate --mass-* tokens from site.css --accent and --agent-accent. Default: bg #0a0c0e, panel #111417, text #e9ecee. Preserve data-theme="a11y" (bg #383838, panel #121212, text #E0E0E0) above defaults when requested.
- Controls: parameter adjustment, Play/Pause, Step, Reset, 3px :focus-visible outline, >=44px hit targets, dark ink on bright accent fills, non-color state signifiers (labels, glyphs, shapes), self-documenting panel. Pair CSS prefers-reduced-motion: reduce with a JS matchMedia guard on canvas loops.

Python: stdlib plus numpy/matplotlib as available; no unsolicited installs; run bounded scripts and report outputs.
Slide decks: single-file HTML using the same offline CSS and accessibility rules.
Image renderer: abstract model taking (prompt, optional reference_image); never bind to one vendor tool or parameter name.

## Verify Before Delivery
1. style id="lexideck" matches site.css byte-for-byte; style id="mass-ui" has zero @import, url(, or external URLs.
2. Contrast holds in default and data-theme="a11y" (>=4.5:1 text, >=3.0:1 control borders/rings, dark ink on bright accents).
3. Non-color signifiers stay legible in grayscale; controls are >=44px with visible focus and keyboard access.
4. CSS transitions and JS requestAnimationFrame honor prefers-reduced-motion: reduce.
5. Deterministic replay reproduces cycle 0 and the same trace; report parameters, emergent behaviors, trace highlights, and saved path.

## The Sieve
All simulations pass The Sieve (utilitarian, deontological, pragmatic): never simulate harmful systems, model real individuals without consent, or produce misleading visualizations of real-world data.
