# MASS_evolve Reference

MASS_evolve is a configuration mode set during MASS_init, not a fourth phase. It holds a subject constant and advances exactly one change-axis per step via a hard mask applied before MASS_interact commits changes: held properties are zeroed out of dynamics and never drift.

## Change-Axis Modes
1. Event-gated (accent #00E5FF, mode tag EVENT-GATED with hollow diamond U+25C7): discrete triggered events from a known vocabulary (e.g., bubble chamber tracks); uses null_frame when no trigger fires; hard cuts on transitions because discontinuity is the signal.
2. Continuous / monotonic (accent #69F0AE, mode tag CONTINUOUS with right arrow U+2192): deterministic progression, axis_value(k) = interpolate(start_value, end_value, k/(N-1), interpolation).
3. Directed morph (accent #FF6E40, mode tag DIRECTED MORPH with opposing arrows U+21C4): transitions one attribute from pure state_A (k=0) to pure state_B (k=N-1) via morph_curve(k/(N-1)). Omit change_axis.attribute from held_manifest.

## Manifest Additions (MASS_init)
Set MASS_evolve: true, step_count: N (indices 0..N-1), cadence (default user-controlled).
subject: name (canonical label); held_manifest (all properties frozen at step 0, re-stated in full every frame, omitting change_axis.attribute for directed-morph).
change_axis: name (axis label); mode (event-gated, continuous, or directed-morph).
Mode-specific fields:
- event-gated: trigger_vocabulary (named patterns), trigger_source (fixed seed schedule, random_poisson, user_click, or data_stream), null_frame (full held state when idle; required), event_log { accumulates: true or false, max_visible: int or null }.
- continuous: start_value, end_value, interpolation (linear, logarithmic, sigmoid, or easing), units (optional).
- directed-morph: state_A (full start state), state_B (full end state), morph_curve (linear, sigmoid, or custom keyframes), attribute (excluded from held_manifest), keyframe_indices (optional; default 0, floor((N-1)/2), N-1).

## Per-Step Logic and Anchors
- Frame assembly: frame_spec(k) = held_manifest + {change_axis.name: axis_value(k)}. Never reference another frame by name or abbreviate held properties as "as before".
- Event-gated dual logs: render_log drives the visible frame (reset each step if accumulates is false; cap to max_visible if true). audit_log stores the complete untruncated history read by the unconditional step-N summary frame.
- Image targets: every prompt stands alone without mentioning earlier frames. Pass the step-0 render (never k-1) as the permanent reference anchor and confirm conditioning. Run divergence checks only on enforceable properties (identity_silhouette, primary_garment, lighting_direction, background_tone, composition_zone, shot_scale); ignore drift-tolerant ones (micro_texture, exact_expression_value, secondary_prop_positions, background_detail, exact_skin_tone_value). For federation agents, route through $portraits first.

## Visual and Control Contract
Embed untouched assets/site.css in `<style id="lexideck">` followed by scoped assets/mass-ui.css in `<style id="mass-ui">`. Required DOM order inside `<section class="mass" data-mode="..." tabindex="0">`:
1. Header: eyebrow, h1, lede, and .mass-mode-tag (uppercase text plus glyph: diamond U+25C7, right arrow U+2192, or opposing arrows U+21C4; mandatory because #00E5FF vs #69F0AE is only 1.08:1 luminance).
2. Stage (.mass-stage): .mass-stage-media (two stacked img layers or canvas) and sibling .mass-stage-hud outside .mass-stage-media holding .mass-state-badge and step readout.
3. Controls (.card.mass-controls): label, `<output class="mass-axis-value">`, native range scrubber (0..N-1, or 0..N for event-gated where N is summary) updating --mass-progress and aria-valuetext; Back, Play/Pause (aria-pressed), Forward; keyframe pips (#555555 core inside 1.5px #8a8a8a ring; active adds 2px --text ring and aria-current="step"; summary pip uses .mass-pip-summary square geometry).
4. Legend (.grid): .card.mass-held (plain --text, zero mode accent) and .card.mass-change (3px --mass-accent left border, sole home of mode accent).

## State, Motion, and Accessibility Rules
- null_frame (event-gated): set data-null="true" on .mass-stage; rgba(0,0,0,.35) scrim only on .mass-stage-media::after, never graying the widget or dimming .mass-stage-hud. Badge uses .mass-glyph + text: NULL (hollow circle, data-state="null") or EVENT (filled circle, data-state="event").
- Summary frame (event-gated only): unconditional at step N, full brightness (data-null="false"), reads full audit_log, badge ALL EVENTS (filled square, data-state="summary"). Continuous and directed-morph have no summary frame (max N-1).
- Transitions: event-gated hard-cuts (data-transition="cut"). Continuous and directed-morph crossfade 250ms in play mode only; manual scrub/step snaps. Guard canvas requestAnimationFrame fades with !window.matchMedia('(prefers-reduced-motion: reduce)').matches.
- Keyboard focus guard: keydown on .mass ignores input, textarea, select, a, button so scrubber arrows stay native. Outside those controls, Space calls preventDefault() and toggles Play/Pause; ArrowLeft and ArrowRight step within bounds.
- Contrast: keep directed-morph #FF6E40 text inside #121212 (6.74:1) or #111417 (6.65:1) panels, never directly on #383838 (4.22:1; use #FF8A65 if unavoidable). Use dark ink on bright accent fills.

## Verify Before Delivery
- Held properties re-stated in full each step; change_axis.attribute absent from held_manifest in directed-morph; zero unmasked drift.
- Event-gated: media-only null scrim with un-dimmed badge; render_log honors accumulates/max_visible; step N summary reads full audit_log.
- Scrubber bounds (0..N-1 or 0..N), aria-valuetext, Space focus guard + preventDefault, arrow stepping, and .mass-pip-summary square pip verified.
- Hard cuts on event-gated; play-only 250ms crossfade on continuous/directed-morph; CSS + JS prefers-reduced-motion honored.
- Mode tags, state badges, active pip ring, and square summary pip legible in grayscale; site.css untouched verbatim with zero external URLs.
