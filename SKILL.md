---
name: magic-island-3d-map-v1
description: Build or adapt a standalone interactive 3D learning map with one fixed land scene, day/dusk/night themes, evidence-linked landmarks, and keyboard driving. Use when the user wants a single-scene learning map.
---

# Magic Island 3D Learning Map ? V1

Create a single, fixed land environment for exploring supplied course material. Preserve the reference version's core interaction model: selectable learning landmarks, a side information panel, evidence-backed directed relationships, day/dusk/night scene themes, and a player-driven car. Scene names and educational content are inputs, not fixed requirements.

## Reusable inputs

Ask for or infer from supplied learning material: topic/title, audience, landmark names, short explanations, evidence excerpts, and directed relationships. Treat names, icons, descriptions, relationship verbs, and routes as replaceable content. Do not invent source evidence; mark missing evidence as unavailable. Keep the supplied learning content separate from decorative scene choices.

## Output requirements

Produce a complete single-file `index.html` that works offline without external libraries, CDN requests, build tools, or network access. Keep all CSS and JavaScript inline. Use readable Chinese UI when the input is Chinese. Make landmarks selectable; show their explanation, evidence, and connected directed relationships. Ensure controls have accessible labels and visible focus states.

## Interaction and visual requirements

- Provide day, dusk, and night controls. Each selection must visibly change the sky/background, scene lighting or ground palette, and relevant day/night decorative elements, not only the activity text.
- Provide keyboard driving with Arrow keys and WASD: up accelerates forward, down reverses, left turns left, and right turns right. The car's drawn nose must align with its forward vector. Prevent browser scrolling while driving and clear held keys on blur. Provide pointer/touch driving buttons as a fallback.
- Support pointer dragging to rotate and wheel/buttons to zoom without stealing clicks from controls.
- Keep the 3D illusion legible through layered terrain, cast shadows, elevation, perspective, lighting, and scale variation. Preserve usability at narrow viewport sizes.

## Workflow

1. Read the input and summarize the concepts and evidenced relationships before building.
2. Map each concept to a landmark and each supported relationship to a directed arrow or explicit relation entry with a concrete verb and source evidence.
3. Build the scene and interactions while keeping the content data-driven so another lesson can replace it.
4. Validate the finished page in a browser: all three themes visibly differ; every landmark selects and updates the information panel; arrows and evidence match the input; keyboard driving moves in the intended screen directions; zoom and drag work; and no external request is required.
5. Report the output path and list any content or interaction that remains unverified.

## V1 scene boundary

Use one continuous land scene with connected roads or paths. Do not add island/land/building scene switching or floors; those belong to the V2 skill. Keep the composition open enough to see the terrain and all learning stops.
