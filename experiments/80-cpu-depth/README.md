[← Experiment index](../../README.md)　 /　 80 of 81

# Which surface wins?

**worked**　 ·　 2026-11-06　 ·　 NumPy · CPU rasterizer

## Goal

Can the cavern hide the far side of a box figure correctly when the camera reverses?

## Method

The CPU renderer projects polygons into a depth buffer. Each pixel starts at zero and stores reciprocal depth, so a nearer surface has a larger value.

## Result

Camera D shows a narrow side against the floor. From G the broad torso hides the stone behind it and the arm projects left.

## Evidence

| Camera D | Camera G |
|:--|:--|
| ![Camera D](D_beat_2.png) | ![Camera G](G_beat_2.png) |

Phase A, beat two, cameras D and G. Follow the slab seams up to the figure.

## Why it worked or failed

The renderer resolves overlap at each pixel. The same geometry works from either camera without a hand-painted mask.

## Lesson

**Check occlusion from opposite sides of the set.**

---

*fan-made, non-commercial. One-Punch Man (c) Shueisha.*
