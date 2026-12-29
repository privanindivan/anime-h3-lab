[← Experiment index](../../README.md)　 /　 67 of 81

# Sharper dust and a softer face

**partly**　 ·　 2026-10-31　 ·　 Six vs eight steps

## Goal

Does adding steps sharpen the part of the frame that matters?

## Method

Play three seconds of the six-step dust blast followed by three seconds at eight steps. The report averages Laplacian variance over five sampled frames per take.

## Result

The full image rose from 217.2 to 227.3. The automatically selected face region fell from 692.3 to 540.2.

| Versions | Difference |
|:--|:--|
| Six steps | 76 source frames |
| Eight steps | 73 source frames |

## Evidence

![Sharper dust and a softer face - render excerpt](evidence.gif)

Watch the cape and the dust as the shot restarts halfway through.

*Source offset 0 s · 6 s loop · 480 px wide*

## Why it worked or failed

Edges in the dust can raise the overall score while the selected region loses detail. The skin detector’s box also needs a visual check.

## Lesson

**Measure the subject and the whole frame separately.**

---

Related film · [Saitama meets Flashy Flash](https://youtu.be/aiTF0XPBsDA)

*fan-made, non-commercial. One-Punch Man (c) Shueisha.*
