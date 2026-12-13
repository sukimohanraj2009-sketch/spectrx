# Project memory

## Product intent & audience

- Interactive electronics learning labs ("Analog" series: Analog_1A, 1B, 1C, next 1D) with diagrams, interactive circuits, quizzes, and study panels.
- Built as standalone HTML lab files with embedded styling and logic; Vite/React framework context noted but current labs are self-contained HTML.

## Brand personality & voice

- "SPECTRIX" skin defines the project's visual identity; shared across all labs (1A/1B/1C pattern).
- Technical/educational tone; lab content (quiz, study panels) preserved verbatim when theming.

## Visual design & UX direction

- Theme system: skin injected as `<style id="sx-skin">` before `</head>` (~2.4 KB, mindful of size limits); body tagged `sx-lab` so a global theme toggle drives dark/light modes.
- Theming via CSS variable remap: lab's own variables (`--bg`, `--panel`, `--line`, `--cyan`, …) mapped to SPECTRIX tokens — lab rules untouched, components (hero, tabs, buttons, sliders, tables, quiz, study panels) inherit theme automatically.
- SVG circuits drawn in light strokes keep their own backgrounds so they remain legible in both themes.
- Fonts and colours consistent across both themes via tokens.

## Decisions, constraints & rationale

- Work proceeds lab-by-lab in steps (currently "Step B" involving Analog_1C; Analog_1D is next candidate).
- Skins are injected non-invasively (stylesheet-level remap, no edits to original lab logic/diagrams/quiz content) to avoid regressions.
- Keep injected skin size small (well under a size limit, ~2.4 KB observed).
- Assistant pauses between labs and awaits user confirmation before proceeding.

## Open questions & assumptions

- Assume remaining labs (e.g., Analog_1D) follow the same structure and can reuse the same skin-injection pattern.
- Whether the Vite/React framework context should eventually absorb these standalone HTML labs is unclear.