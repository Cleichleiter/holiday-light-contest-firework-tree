Firework Tree Animation

This animation simulates vertically launched fireworks that bloom outward across the tree structure, designed specifically for readability and impact on a real, physical light tree.

Each firework follows a two-phase lifecycle:

Firework Lifecycle

1. Launch Phase

A bright “rocket” rises from the lower portion of the tree

Includes a visible glowing trail to clearly indicate upward motion

Brightness peaks mid-flight to avoid a flat or static appearance

2. Explosion Phase

The rocket detonates near the upper portion of the tree

Produces an expanding spherical shell of light

Includes subtle twinkling to simulate sparkling embers

Gradually fades to black before the next burst dominates

The animation is intentionally tuned to avoid harsh clipping and oversaturation, ensuring colors remain vivid and distinct on a real tree rather than washing out to white.

Visual Design Goals

High visibility on a physical 3D tree

Clear directional motion (upward launch → outward bloom)

Controlled brightness with smooth decay

Rich color without rapid or distracting color cycling

Immediate visual impact (no empty startup frames)

Configuration Parameters

The animation supports several optional parameters to adjust behavior:

fps — Frames per second (default: 30)

burst_rate — Fireworks per second

launch_seconds — Duration of the rocket launch phase

explode_seconds — Duration of the explosion phase

brightness — Overall light intensity after tonemapping

shell_thickness — Thickness of the explosion shell

twinkle_strength — Amount of sparkle during explosion

twinkle_rate — Speed of sparkle modulation

Example usage:

python run_animation.py --background black --show-tree \
  --args '{"burst_rate": 1.2, "brightness": 1.8}'

Notes for Real Tree Deployment

Designed to read clearly from a distance

Avoids dense noise patterns that blur on physical LEDs

Motion and timing favor spectacle over randomness

Suitable for looping continuously without visual fatigue