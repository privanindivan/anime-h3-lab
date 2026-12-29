[← Experiment index](../../README.md)　 /　 63 of 81

# How much guide detail is useful?

**partly**　 ·　 2026-11-05　 ·　 Blurred vs raw V2V

## Goal

Does a simplified motion guide change the cost of the same charge?

## Method

Repeat the charge, pounce and lance with seed 593. Compare a grey blurred guide at half contrast, the raw guide and a direct render. The loop shows the first two charge outputs in sequence.

## Result

The blurred guide cost more than the raw guide for the charge. They tied on the pounce. All nine outputs passed the basic image checks.

| Versions | Difference |
|:--|:--|
| Blurred guide | Most expensive charge, tied with raw on the pounce |
| Raw guide | Mid-range charge, tied with blurred on the pounce |
| Direct | Cheapest for both moves |

## Evidence

![How much guide detail is useful? - render excerpt](evidence.gif)

Watch the front wheel disappear and return at the start of the second take.

*Source offset 0 s · 6.01 s loop · 480 px wide*

## Why it worked or failed

A lighter-looking guide still uses video conditioning. The charge ran first, so its timing alone cannot establish a general speed advantage.

## Lesson

**Compare costs across several beats before choosing a guide.**

---

*fan-made, non-commercial. One-Punch Man (c) Shueisha.*
