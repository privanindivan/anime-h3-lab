[← Experiment index](../../README.md)　 /　 57 of 81

# Finding a road for the skid

**partly**　 ·　 2026-11-05　 ·　 Masked plate matching

## Goal

Can a shot choose its own background from a bank of empty streets?

## Method

Mask the fighters in the N1 framing and match the remainder to the [empty street views](../33-empty-street/) with CLIP. Compare the original above the revision below.

## Result

The upper street opens to the horizon. The lower view puts a block of buildings behind the machine. Both keep the wheel near the road as it passes Nyan.

| Versions | Difference |
|:--|:--|
| N1 | Four shared plates |
| Full V2 | Per-shot selection with crop variants |

## Evidence

![Finding a road for the skid - render excerpt](evidence.gif)

Compare the skyline just above the rider.

*Source offset 0 s · 6 s loop · 480 px wide*

## Why it worked or failed

The matcher can choose a compatible horizon while changing the visible buildings. The revision also changed the depth wording.

## Lesson

**Check neighbouring street views after matching individual frames.**

---

*fan-made, non-commercial. One-Punch Man (c) Shueisha.*
