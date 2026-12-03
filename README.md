# Blooming Tulip & Butterfly Animation

An interactive, self-contained HTML5 Canvas animation featuring a blooming tulip flower, smooth **White** and **Baby Pink** color switching, and an animated butterfly that trails behind your cursor.

## Overview

Built with vanilla JavaScript and the HTML5 2D Canvas API, the scene opens with a full botanical growth sequence—from rising stem and unfurling leaves to layered chalice petals opening to reveal glowing stamens and dewdrops. Moving your pointer guides a 3D-flapping butterfly behind your cursor with a shimmering sparkle trail.

## Features

- **Automatic Bloom Sequence**: Plays on load with eased timing for stem growth, leaf unfurling, bud swelling, and multi-layered petal opening. Click **Bloom Again** at any time to replay the animation.
- **White & Baby Pink Color Modes**: Starts in **White Tulip** mode and smoothly interpolates petal gradients, ambient halo lighting, background tones, and butterfly wing colors when switched to **Baby Pink**.
- **Cursor-Trailing Butterfly**: Follows pointer movement with smooth lag behind your cursor's direction, velocity-reactive wing flapping (`3D` foreshortening), and a pixie-dust particle trail. When idle, the butterfly gently orbits the tulip in a figure-8 path.
- **Responsive & Theme-Aware**: High-DPI (`devicePixelRatio`) canvas scaling via `ResizeObserver` and adaptive light/dark palettes.
- **Zero Build Setup**: Runs directly in any modern browser from a single HTML file (`tulip_animation.html`).

## Getting Started

1. Open `tulip_animation.html` in any modern web browser (Chrome, Edge, Firefox, or Safari).
2. Watch the tulip grow and bloom automatically on launch.
3. Use the top control bar to:
   - Switch between **White Tulip** and **Baby Pink**.
   - Click **Bloom Again** to restart the bloom sequence.
4. Move your mouse or touch-drag across the canvas to guide the butterfly.

## Project Structure

```text
.
├── tulip_animation.html   # Complete self-contained HTML, Tailwind styling, and Canvas JS
└── README.md              # Project documentation
```

## Customization

Inside the `<script>` block of `tulip_animation.html`, you can easily tweak:

- **Petal & Wing Colors**: Edit the `PALETTE.white` and `PALETTE.pink` hex color stops.
- **Bloom Timing**: Adjust durations in `drawTulip()` (`stemGrowth`, `leafGrowthL`, `leafGrowthR`, `budScale`, and `bloomOpen`).
- **Butterfly Behavior**: Modify `followSpeed`, `lagDist`, and `flapFreq` inside `drawButterfly()`.
- **Canvas Height**: Update the `h-[380px]` class on `#stage` (or change it to full-screen styling for standalone use).
