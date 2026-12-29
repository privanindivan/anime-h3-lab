# Anime H3 Lab

Josh Li’s public notebook follows the [anime-h3 tools](https://github.com/privanindivan/anime-h3) from rough 3D blocking to edited H3 scenes. Cards pair a question with a silent loop, render stills or a documented check. Dates come from local exports or, for the two written checks, the guide and runner. Results describe the specific test.

## Experiment index

There are 81 cards. The first 69 are ordered by export date, followed by [closed-model work](#closed-model-work-not-part-of-the-pipeline) (70–76) and [3D and code staging](#3d-and-code-staging) (77–81). Card numbers stay fixed so earlier links still work.

| Experiment | Date | Method | Result | One-line lesson | Link |
|:--|:--|:--|:--|:--|:--|
| 22 · A blink in three frames | 2026-10-12 | Scene D key poses | partly | Check short acting beats at delivery speed. | [Open](experiments/22-blink/) |
| 21 · One drawing for a long hold | 2026-10-16 | One-frame splice | worked | Keep the slot length when replacing a hold. | [Open](experiments/21-one-frame/) |
| 23 · Two cuts on the same clock | 2026-10-18 | Automated editing | worked | Compare the chosen frames as well as the cut times. | [Open](experiments/23-auto-edit/) |
| 26 · Catching the blade | 2026-10-25 | Direct H3 Ref2VA | worked | Give a fast weapon move a clear stopping point. | [Open](experiments/26-direct-strike/) |
| 28 · The white gap in the tunnel | 2026-10-25 | V2V reference mix | partly | Review background changes across the assembled cut. | [Open](experiments/28-mixed-backgrounds/) |
| 64 · The fighter behind the flash | 2026-10-25 | N11 variant comparison | failed | Check the first clear face after a flash. | [Open](experiments/64-recast/) |
| 08 · A chain across the frame | 2026-10-26 | H3 V2V and control inputs | partly | Trace the smallest moving prop through the flash. | [Open](experiments/08-chain-restyle/) |
| 29 · Chains under tension | 2026-10-30 | Three-scene context loop | partly | Show the release before cutting away from a restraint. | [Open](experiments/29-chain-release/) |
| 69 · When the reaction arrives | 2026-10-30 | Ten-scene chain edits | partly | Synchronize comparison cuts on the reaction itself. | [Open](experiments/69-reaction-length/) |
| 01 · The corridor dodge | 2026-10-31 | H3 Ref2V | worked | Give each reference one job. | [Open](experiments/01-reference-sheets/) |
| 03 · The tunnel reveal | 2026-10-31 | H3 chain mode | partly | Keep alternate takes at scene boundaries. | [Open](experiments/03-continuous-mode/) |
| 09 · Who speaks in the corridor? | 2026-10-31 | TTS auditions and native H3 | partly | Review the speaker as well as the words. | [Open](experiments/09-voice-casting/) |
| 13 · 102 cues in one corridor | 2026-10-31 | SRT timing audit | partly | Check reading time after checking for overlaps. | [Open](experiments/13-subtitle-timing/) |
| 14 · A quarter more time | 2026-10-31 | 0.8× playback | worked | Scale cue times by 1.25 with the picture. | [Open](experiments/14-pacing/) |
| 18 · When the walls move | 2026-10-31 | H3 background stability | failed | Check the borders during talking shots. | [Open](experiments/18-background-motion/) |
| 27 · Room for a thought | 2026-10-31 | Section C timing | partly | Read the actual scene boundaries after grouping. | [Open](experiments/27-thought-cut/) |
| 51 · One dodge and two heads | 2026-10-31 | Targeted prompt repair | failed | Inspect the fastest frame of a corrected move. | [Open](experiments/51-double-image/) |
| 58 · What changed in the shadows? | 2026-10-31 | ESRGAN upscale | partly | Evaluate fine lines at full resolution before choosing an upscale. | [Open](experiments/58-upscale/) |
| 65 · A stillness score near zero | 2026-10-31 | 12 fps equivalent | partly | Check unique frames and framing before interpreting stillness. | [Open](experiments/65-half-rate/) |
| 66 · A louder line ends sooner | 2026-10-31 | Speech tag A/B | partly | Measure the spoken interval separately from the whole take. | [Open](experiments/66-speech-tags/) |
| 67 · Sharper dust and a softer face | 2026-10-31 | Six vs eight steps | partly | Measure the subject and the whole frame separately. | [Open](experiments/67-step-count/) |
| 02 · The rifle and the road | 2026-11-01 | Per-shot comic panels | partly | Check the handoff from one angle to the next. | [Open](experiments/02-panel-layout/) |
| 25 · Where did the overpass come from? | 2026-11-01 | Shared vs shot-specific plates | partly | Choose a background from the camera’s position. | [Open](experiments/25-street-plates/) |
| 52 · A reaction across town | 2026-11-01 | Unplated cutaway | worked | Use a shared event to connect distant locations. | [Open](experiments/52-offsite/) |
| 04 · One bullet, two precisions | 2026-11-02 | FP4 vs INT8 | partly | Compare the same action landmark on both sides. | [Open](experiments/04-precision/) |
| 24 · One picture and two mixes | 2026-11-02 | Music ducking | worked | Verify the picture independently after a remix. | [Open](experiments/24-ducking/) |
| 61 · An empty street behind the rescue | 2026-11-02 | Selective chapter recut | worked | Keep a shot-by-shot source list for partial rerenders. | [Open](experiments/61-splice/) |
| 53 · The street inside a phone frame | 2026-11-03 | Vertical adaptation | partly | Check the smallest subject at actual phone size. | [Open](experiments/53-vertical/) |
| 30 · The rider moves into view | 2026-11-05 | Chapter 122 action A/B | partly | Check whether the opening frame shows both threats. | [Open](experiments/30-storyboard-removal/) |
| 31 · The cheapest take missed the target | 2026-11-05 | Cost and quality gates | failed | Set the acceptance threshold before comparing costs. | [Open](experiments/31-cost-gates/) |
| 32 · A street in four squares | 2026-11-05 | Background input A/B | partly | Check the direction of the street before judging detail. | [Open](experiments/32-location-sheet/) |
| 33 · Photographing an empty set | 2026-11-05 | H3 environment pass | worked | Collect clean views for each stage of destruction. | [Open](experiments/33-empty-street/) |
| 34 · Which setting moved the wheel? | 2026-11-05 | Four render settings | partly | Separate speed settings before attributing a framing change. | [Open](experiments/34-render-settings/) |
| 55 · A second effect changes the arc | 2026-11-05 | Motion settings A/B | partly | Test a new motion setting at the original step count first. | [Open](experiments/55-motion-stack/) |
| 57 · Finding a road for the skid | 2026-11-05 | Masked plate matching | partly | Check neighbouring street views after matching individual frames. | [Open](experiments/57-matched-plates/) |
| 63 · How much guide detail is useful? | 2026-11-05 | Blurred vs raw V2V | partly | Compare costs across several beats before choosing a guide. | [Open](experiments/63-proxy/) |
| 06 · Catching a charge | 2026-11-06 | Blender skeleton guide | worked | Review contact in flat colour and line art. | [Open](experiments/06-blender-contact/) |
| 07 · Who caught whom? | 2026-11-06 | Blender → H3 V2V | partly | Check identity on both sides of impact. | [Open](experiments/07-guide-transfer/) |
| 42 · A wall becomes a doorway | 2026-11-06 | 3D line pass to H3 | partly | Test the camera path separately from the shading. | [Open](experiments/42-line-transfer/) |
| 35 · Crossing the shaft | 2026-11-07 | Generated bridge shots | worked | Write a connecting shot with a specific end pose. | [Open](experiments/35-bridge-shots/) |
| 36 · Three profiles in the dark | 2026-11-07 | FP4, FP6 and FP8 | partly | Keep the model build fixed in a precision test. | [Open](experiments/36-precision-portrait/) |
| 37 · Copying a cut without copying its frames | 2026-11-07 | Class A guide timing | partly | Budget transition frames against the guide clock. | [Open](experiments/37-guide-clock/) |
| 50 · How large is one face? | 2026-11-07 | Automatic key-frame crop | partly | Measure the face again in the rendered shot. | [Open](experiments/50-face-crop/) |
| 56 · Buying time with a whip cut | 2026-11-07 | Post-production joins | worked | Recheck the soundtrack against the shortened timeline. | [Open](experiments/56-whip/) |
| 68 · Moving a cut between words | 2026-11-07 | Audio-guided joins | worked | Move both sides of an audio edit together. | [Open](experiments/68-quiet-join/) |
| 43 · The space after a missed punch | 2026-11-09 | Continuous fight sequence | worked | Show empty space after a miss. | [Open](experiments/43-counterpunch/) |
| 05 · The blue hall | 2026-11-13 | Code-driven 3D guide | worked | Block the distance before adding effects. | [Open](experiments/05-street-guide/) |
| 17 · Rooftop crossing | 2026-11-13 | Three.js blocking | worked | Keep a wide view long enough to see both feet. | [Open](experiments/17-rooftop/) |
| 44 · A dash past a striped post | 2026-11-13 | Procedural 2D animation | worked | Put a marker on the same plane as the runner. | [Open](experiments/44-pixel-dash/) |
| 59 · Smoke behind the twins | 2026-12-04 | Trese pilot V2 | worked | Carry a short-lived effect into the next shot. | [Open](experiments/59-twin-smoke/) |
| 20 · A cliffhanger in eleven parts | 2026-12-08 | Neverland pilot validation | failed | Set the review boundary before testing an ending. | [Open](experiments/20-first-pilot/) |
| 11 · A pilot that lost the story | 2026-12-09 | Neverland V5 | failed | Review the whole escape in sequence. | [Open](experiments/11-pilot-v5/) |
| 12 · Starting at floor level | 2026-12-09 | Neverland V5C | partly | Start each part from the last visible pose. | [Open](experiments/12-pilot-v5c/) |
| 15 · Two entrances at the breach | 2026-12-09 | Pika vs no-turbo | partly | Compare when the threat becomes visible. | [Open](experiments/15-pika-comparison/) |
| 19 · A tackle at the shutter | 2026-12-09 | Tokyo pilot P10–11 | failed | Show the turn that connects two actions. | [Open](experiments/19-shutter-impact/) |
| 38 · Turning a charge into a skid | 2026-12-13 | Chapter 122 fight assembly | worked | Use a dust trail to explain a turn. | [Open](experiments/38-wheel-turn/) |
| 39 · Getting up at the crossing | 2026-12-15 | Chapter 124 assembly | partly | Track the passenger’s weight across a rescue cut. | [Open](experiments/39-crossing/) |
| 40 · Two holes in the same wall | 2026-12-15 | Chapter 125 background revision | partly | Record damage before and after each impact. | [Open](experiments/40-wall-break/) |
| 41 · Counting floors in the dark | 2026-12-15 | Chapter 126 TV cut | worked | Give a giant opponent a familiar unit of scale. | [Open](experiments/41-shaft-scale/) |
| 48 · Following the red trail | 2026-12-17 | Kling comparison baseline (closed model, not part of the pipeline) | partly | Compare the order of visual cues across different takes. | [Open](experiments/48-stairs-baseline/) |
| 49 · A throw across two clips | 2026-12-22 | Two-part stair fight | partly | Carry a visible motion cue across an airborne cut. | [Open](experiments/49-stairs-handoff/) |
| 60 · Between two rooftop poses | 2026-12-22 | First and last frame I2V | partly | Review the midpoint of a guided move. | [Open](experiments/60-endpoints/) |
| 10 · The corridor in depth | 2026-12-23 | H3 low-angle staging | worked | Put a foreground landmark in the path of the camera. | [Open](experiments/10-corridor-depth/) |
| 16 · The stairwell rush | 2026-12-23 | H3 fight pacing | worked | Show the landing before the rush. | [Open](experiments/16-stair-fight/) |
| 45 · Fitting speech into a faster episode | 2026-12-23 | Tokyo episode edit | partly | Spot-check low-coverage lines after shortening a scene. | [Open](experiments/45-fast-cut/) |
| 46 · A foot above the lens | 2026-12-23 | E11X depth pass | worked | Use footfalls to establish pursuit before cutting to faces. | [Open](experiments/46-footfall/) |
| 47 · The missing kick | 2026-12-23 | N02 pickup | worked | Replace only the missing action when the lead-in works. | [Open](experiments/47-kick-pickup/) |
| 54 · Holding a kick against the window | 2026-12-23 | Prompt-only timing rewrite | worked | Give the contact pose its own screen time. | [Open](experiments/54-hit-stop/) |
| 62 · A doorway in silhouette | 2026-12-23 | E12G rooftop staging | worked | Let the approaching figure cover a fixed light source. | [Open](experiments/62-doorway/) |

## Closed-model work (not part of the pipeline)

The three Kling edits and two Google Flow tests are separate from the H3 workflow. Card 75 documents a runner. Card 76 checks a Pika label against the local H3 recipe. View counts come from the project brief.

| Experiment | Date | Method | Result | One-line lesson | Link |
|:--|:--|:--|:--|:--|:--|
| 70 · Tatsumaki vs Psykos · The first six cuts | 2026-12-17 | Kling 4.5 | worked | Put the fight on screen before the first line. | [Open](experiments/70-kling-hook/) |
| 71 · Kaneki vs Ayato · One caption layer | 2026-12-17 | Kling 4.5 | worked | Check each part for existing captions before adding a track. | [Open](experiments/71-kling-captions/) |
| 72 · Garou vs Darkshine · The repeated punch | 2026-12-16 | Kling | partly | Compare the last release with the next contact pose. | [Open](experiments/72-kling-handoff/) |
| 73 · The wheelie at the cut | 2026-10-24 | Google Flow · Gemini Omni Flash 1.1 and Veo 3.1 | partly | Check the final approach at the same elapsed time. | [Open](experiments/73-flow-veo/) |
| 74 · Keeping the street still | 2026-11-04 | Google Flow · Nano Banana Pro | worked | Give the second pose the approved first frame. | [Open](experiments/74-flow-keyframes/) |
| 75 · Five references in order | 2026-10-18 | Seedance 2.0 Mini | partly | Read back the numbered inputs before submitting a shot. | [Open](experiments/75-seedance-runner/) |
| 76 · Two views of the alley | 2026-12-09 | MiniMax H3 Ref2VA · Pika-labeled turbo | partly | Check where the bystander sits in both versions. | [Open](experiments/76-pika-recipe/) |

## 3D and code staging

These studies extend [the blue hall](experiments/05-street-guide/), [the catch](experiments/06-blender-contact/) and [the rooftop](experiments/17-rooftop/) with contact measurements, rendering passes and camera tests.

| Experiment | Date | Method | Result | One-line lesson | Link |
|:--|:--|:--|:--|:--|:--|
| 77 · The grip after impact | 2026-11-06 | Blender · fight3d validation | worked | Measure both contacts throughout the hold. | [Open](experiments/77-contact-audit/) |
| 78 · The eyes vanish in outline | 2026-11-13 | three.js · line and colour passes | partly | Compare interior features at the same frame. | [Open](experiments/78-ink-pass/) |
| 79 · A moving figure against the ridge | 2026-11-13 | Python · OpenCV cel animation | worked | Use a distant landmark to check the camera move. | [Open](experiments/79-code-cels/) |
| 80 · Which surface wins? | 2026-11-06 | NumPy · CPU rasterizer | worked | Check occlusion from opposite sides of the set. | [Open](experiments/80-cpu-depth/) |
| 81 · Two figures in the cavern | 2026-11-06 | Blockout · camera plates | worked | Check the empty view, then verify spacing from above. | [Open](experiments/81-cavern-plates/) |

## Published films

- [Saitama meets Flashy Flash](https://youtu.be/aiTF0XPBsDA) · 56K views at the time of the project brief
- [Heroes vs Nyan](https://youtu.be/M2BkGEodz7E)
- [Puri-Puri Prisoner vs Garou](https://youtu.be/enAqiNLW7Ho)
- [Tokyo Ghoul S2E1 remake](https://youtu.be/vqU9eyoLPBA)
- [The Promised Neverland S2E1 PV](https://youtu.be/l3YbZuSljyM)
- [One-Punch Man S3 Ep2 H3 test](https://youtu.be/xTApRjsdSpU)

The [channel](https://www.youtube.com/@anene001) hosts the finished edits. Related films give context for the tests. They may use different takes.

## Credits

The notebook text is [MIT licensed](LICENSE). The fan-made, non-commercial excerpts carry separate character credits.

- One-Punch Man (c) Shueisha
- Tokyo Ghoul (c) Shueisha
- The Promised Neverland (c) Shueisha
- Trese (c) Budjette Tan / Kajo Baldisimo

[Build report and source notes](BUILD_REPORT.md)
