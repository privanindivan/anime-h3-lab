[← Experiment index](../../README.md)　 /　 65 of 81

# A stillness score near zero

**partly**　 ·　 2026-10-31　 ·　 12 fps equivalent

## Goal

Does a low frame-difference score mean the pointing shot is steadier?

## Method

Compare the 24 fps D13 against the stretched half-rate test over their shared five seconds. The lower strip enlarges the same region in each view.

## Result

Median frame difference falls from 1.000 to 0.017. The right side starts on a much wider view, and its full-frame sharpness score falls from 188.6 to 150.6.

| Versions | Difference |
|:--|:--|
| 24 fps | 125 source frames |
| Stretched version | 120 frames at playback rate |

## Evidence

![A stillness score near zero - render excerpt](evidence.gif)

Compare when the glove first fills the frame.

*Source offset 0 s · 6.01 s loop · 480 px wide*

## Why it worked or failed

Repeated frames can depress the median. The different framing also changes what the measurement covers.

## Lesson

**Check unique frames and framing before interpreting stillness.**

---

Related film · [Saitama meets Flashy Flash](https://youtu.be/aiTF0XPBsDA)

*fan-made, non-commercial. One-Punch Man (c) Shueisha.*
