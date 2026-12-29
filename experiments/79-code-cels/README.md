[← Experiment index](../../README.md)　 /　 79 of 81

# A moving figure against the ridge

**worked**　 ·　 2026-11-13　 ·　 Python · OpenCV cel animation

## Goal

Can a small running pose stay readable against a painted horizon?

## Method

The second code pilot draws a puppet over layered scenery at 24 fps. The scarf follows a chain of points that carry their motion into the next drawing. Wind and gravity act on those points.

## Result

The upright figure folds into a low run. The scarf stretches behind the head while the foreground passes underfoot.

## Evidence

| Ready | Running |
|:--|:--|
| ![Ready](frame0.png) | ![Running](frame1.png) |

| Past the post |
|:--|
| ![Past the post](frame2.png) |

At 1, 4 and 7 seconds, compare the pale scarf with the mountain ridge and the posts along the path.

## Why it worked or failed

The scarf lags behind the head as the runner drops into a crouch. Its trailing edge gives the direction of travel even in a single frame.

## Lesson

**Use a distant landmark to check the camera move.**

---

*Original code animation by Josh Li.*
