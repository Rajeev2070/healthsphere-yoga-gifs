# HealthSphere Yoga Abhyaas: Yoga Asana Animated GIF Collection

Stylised, code-generated illustrations. **Not real human video footage.** Not medical advice.

## Contents
- `gifs/<category folder>/<asana_id>_<slug>.gif`: 480x360 looping GIFs (no text inside the images)
- `metadata/asanas.json`: names (IAST + Devanagari + ASCII), English name, ID, category, difficulty, phases, cautions, validation results, review status
- `metadata/manifest.json`: asana ID to GIF path (null where an asana is held for review)
- `metadata/validation_report.json`: per-asana validation outcome
- `preview_gallery.html`: open in a browser (uses relative paths to `gifs/`)

## How poses were checked
Every pose is a planar skeleton with fixed bone lengths. Each key pose and every animation frame was tested for floor penetration, declared contact points, limb reach, joint ranges and planted-limb slip. Poses that need depth, rotation or limb interlocking are listed as `needs_review` instead of being drawn.

## Figure conventions
Same character and proportions in every file. Side view: figure faces right, limb A = far, limb B = near. Front view: A = screen-left, B = screen-right.

## Loop modes
`ping-pong` (start to final pose and back) for single asanas; `cycle` for the Sun Salutation (ends where it starts).
