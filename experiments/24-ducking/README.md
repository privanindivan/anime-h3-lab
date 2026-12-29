[← Experiment index](../../README.md)　 /　 24 of 81

# One picture and two mixes

**worked**　 ·　 2026-11-02　 ·　 Music ducking

## Goal

Can a change in music level leave picture and subtitles untouched?

## Method

Compare chapter 121 V3 with ducking on and off. Both post logs set the bed to −16 dB and list 49 cues. Check the encoded video and audio streams separately.

## Result

The video streams match byte for byte and the audio streams differ. Both exports run 223.88 seconds. The listening preference is unknown.

| Versions | Difference |
|:--|:--|
| Ducking on | Music responds to the mix |
| Ducking off | Same bed setting without ducking |

## Evidence

![One picture and two mixes - render excerpt](evidence.gif)

Use the subtitle under the raised hands as a sync marker. This loop is silent.

*Source offset 20 s · 6 s loop · 480 px wide*

## Why it worked or failed

A checksum of the whole file would change in either case. Checking the streams separately isolates the remix.

## Lesson

**Verify the picture independently after a remix.**

---

Related film · [Heroes vs Nyan](https://youtu.be/M2BkGEodz7E)

*fan-made, non-commercial. One-Punch Man (c) Shueisha.*
