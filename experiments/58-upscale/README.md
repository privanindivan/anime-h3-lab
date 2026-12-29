[← Experiment index](../../README.md)　 /　 58 of 81

# What changed in the shadows?

**partly**　 ·　 2026-10-31　 ·　 ESRGAN upscale

## Goal

How different are two 1080p exports of the same tunnel?

## Method

Sample the standard and enlarged exports twice a second for six seconds. Compare 8-bit greyscale pixels in the upper three quarters to avoid captions.

## Result

The mean absolute difference was 2.13 levels across 12 pairs. The chain edges and bright eyes remain easy to find in the enlarged version shown here.

| Versions | Difference |
|:--|:--|
| Standard | 1080p baseline |
| ESRGAN | 1080p comparison |

## Evidence

![What changed in the shadows? - render excerpt](evidence.gif)

Look at the dark chain against the stone before the eye close-up.

*Source offset 27 s · 6 s loop · 480 px wide*

## Why it worked or failed

Most pixels belong to a dark wall. A small whole-frame difference can hide a larger change along a thin edge. The reduced loop cannot establish a sharpness winner.

## Lesson

**Evaluate fine lines at full resolution before choosing an upscale.**

---

Related film · [Puri-Puri Prisoner vs Garou](https://youtu.be/enAqiNLW7Ho)

*fan-made, non-commercial. One-Punch Man (c) Shueisha.*
