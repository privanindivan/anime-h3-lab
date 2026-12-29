[← Experiment index](../../README.md)　 /　 77 of 81

# The grip after impact

**worked**　 ·　 2026-11-06　 ·　 Blender · fight3d validation

## Goal

Does the catch survive the camera change after the collision on [card 06](../06-blender-contact/)?

## Method

Read the validator over frames 62–126. It checks shoulder against ribs and both palms against the upper arm on separate tracks.

## Result

The report passes both tracks with no failures. Maximum distances are 0.021 for the shoulder and 0.012 for the palms in scene units.

## Evidence

| Contact | Held grip |
|:--|:--|
| ![Contact](frame0.png) | ![Held grip](frame1.png) |

Frames 62 and 91, counting from one. The wider view reveals how far the bodies lean.

## Why it worked or failed

A shoulder can stay planted while a hand slips. Separate measurements cover the grip even when the closer camera hides the arms.

## Lesson

**Measure both contacts throughout the hold.**

---

*fan-made, non-commercial. One-Punch Man (c) Shueisha.*
