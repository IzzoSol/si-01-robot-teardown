# SI-01 Robot Teardown

Interactive 3D exploded-view teardown viewer for SI-01's robot form — in the style of the Asimov-1 teardown (explode slider, click-a-part inspection, part list, dimensions), but with SI-01's own design only.

Open `index.html` in a browser. Built with Three.js.

## Spec — design values, not physical measurements

From the SI-01 design spec sheet v2 (CAD reference sheet, turnaround render as base):

- **Overall height: 1750 mm** (floor to cap top)
- **240 parts total, 18 optional** (eyes brown OPTIONAL, microphone prop OPTIONAL)
- Units mm, scale 2.655 mm/px, +X = her left, +Y = forward, +Z = up, origin = floor between feet
- "Dimensions are design values scaled from reference render, NOT measurements of a physical object. Arm interior: design extrapolation."

Joint pivots (xyz mm, left side, mirror x for right): neck (0,0,1423), shoulder (187,0,1392), elbow (282,0,1138), wrist (318,0,885), waist (0,0,1094), hip (78,0,745), knee (78,0,520), ankle (78,0,143).

## Recreate it in robotics

This repo is a real build resource, not just a viewer. Open `index.html` and use the **Build it** section: the full joints table (pivot, type, DOF, ranges), the explode order as an assembly order (build in reverse of the explode), and per-part dimensions wherever the sheet gives them.

What the sheet does NOT give — actuator sizing, materials, power, mass — is listed in the viewer as open decisions for the builder. Nothing there is invented: if a value isn't on the sheet, it stays labelled PROPOSAL or open until it's sourced.

Mass, halo and a few small trim pieces are still estimates and are labelled PROPOSAL in the viewer until sourced.

## Credits

SI-01 — also known as AgenC, the Super Intelligent Beauty — is a character by [tetsuo](https://x.com/tetsuoai) ([@tetsuoai on X](https://x.com/tetsuoai)). AgenC: [@a_g_e_n_c on X](https://x.com/a_g_e_n_c), [tetsuo.ai](https://tetsuo.ai). Fan-made teardown viewer; no partnership or endorsement claimed.
