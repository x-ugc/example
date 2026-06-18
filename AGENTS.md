# AGENTS.md

## Project overview
This repository is an OWN3D Scene Builder extension built with Vite, Vue 3, TypeScript, Pinia, Tailwind CSS, and the OWN3D SDK. It is intended to render browser-source overlays for OBS Studio, not dashboard-style admin UIs.

## Structure
- `src/main.ts`: app bootstrap and extension setup
- `src/App.vue`: root widget renderer
- `src/components/`: reusable widget components
- `src/stores/extension.ts`: shared OWN3D extension store and SDK wiring
- `src/style.css`: global styles only when needed
- `vite.config.ts`: build configuration

## Working conventions
- Keep changes minimal and focused.
- Prefer TypeScript-first Vue Composition API patterns.
- Use `inject('extension')` and the OWN3D SDK composables for extension access.
- Render overlays as browser-source content suitable for OBS.
- For widget settings, use declarative form schema patterns when adding configurable options.
- Avoid introducing unnecessary interactivity; these are visual stream overlays.

## Build and verification
- Use the existing Vite build script: `npm run build`.
- Verify after edits when practical.
- If dependencies are missing, install them before building.

## Notes for future agents
- Check for any deeper AGENTS.md files before editing within subdirectories.
- Do not rename or move core entry files unless explicitly requested.
- Keep styling aligned with Tailwind utilities and existing project patterns.
