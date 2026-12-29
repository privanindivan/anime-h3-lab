[← Experiment index](../../README.md)　 /　 68 of 81

# Moving a cut between words

**worked**　 ·　 2026-11-07　 ·　 Audio-guided joins

## Goal

Can an editor move an internal boundary without changing the total scene length?

## Method

Search for the quietest 200 milliseconds within 0.8 seconds of each planned split. Recut both halves from the same group. The P016 wide view appears here.

## Result

The P016 boundary moved from frame 70 to 87, or 3.625 seconds into the group. Its total stayed at 6.58 seconds. Speech clarity is unknown.

| Versions | Difference |
|:--|:--|
| P015 | Frame 42 to 33 |
| P016 | Frame 70 to 87 |
| P019 | Frame 59 unchanged |

## Evidence

![Moving a cut between words - render excerpt](evidence.gif)

Look for a jump during the hovering pose. The split sits inside the wide view.

*Source offset 47 s · 6 s loop · 480 px wide*

## Why it worked or failed

The two halves share a source. Shifting their boundary redistributes frames without adding time to the sequence.

## Lesson

**Move both sides of an audio edit together.**

---

*fan-made, non-commercial. One-Punch Man (c) Shueisha.*
