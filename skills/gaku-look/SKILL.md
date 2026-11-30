---
name: gaku-look
description: Grade iPhone Apple Log footage in DaVinci Resolve with Gaku Lange's cinematic look. Ships the finished 10-node grade as files that apply in one step, plus every setting for building it by hand. Use when the user asks to grade clips "in the Gaku style", wants a cinematic iPhone look, or drops Apple Log clips to grade. No tutorial or scraping needed.
---

# Gaku look for iPhone Apple Log

Everything needed is in this folder. Do not research the tutorial and do not ask the user about style. Apply the grade file, adjust each clip, export.

Credit: the look is Gaku Lange's ([Instagram @gakuyen](https://www.instagram.com/gakuyen/), [YouTube @GakuLange](https://www.youtube.com/@GakuLange)), from his tutorial [How to Make Your iPhone Footage look CINEMATIC](https://www.youtube.com/watch?v=spDBQzc8-88). The values were read off his 4K frames and then tuned on real footage.

## What's in this folder

- `grades/gaku-land.drx`: the full 10-node grade, tuned for land, grass and mixed scenes.
- `grades/gaku-water.drx`: the same tree, tuned for ocean and water scenes.

These are DaVinci Resolve grade files. They hold every node, wheel, curve and effect exactly, so nothing has to be retyped. Tested: applied in a brand new project, they match the original render within 2/255.

## Before you start

- **Footage:** built for iPhone Apple Log (or Apple Log 2) from the Blackmagic Camera app, ProRes HQ, ideally shot +1.7 to +2 stops overexposed. Other cameras and formats: see section 0.
- **DaVinci Resolve:** the free version works. Resolve 20 or newer.
- **LUT (important):** node 07 uses the Daylight LUT from Gaku Lange's LUT pack. It is a paid product sold in Gaku's own store and is not included here. The final look depends on it. The grade files point to it at `LUT/Ultimate LUT Pack/Creative LUTs/Daylight.cube` inside Resolve's LUT folder. Before grading, check whether the user has it there. If they don't, tell them clearly that the result won't match without it and that they can buy it from Gaku, then continue: the grade still applies with all 10 nodes, and node 07 simply does nothing. Tested without the LUT: the picture comes out about 16/255 off, mainly less green and less rich. Never substitute another LUT and present it as this look.

## 0. Check the footage first

This look was built and tested on iPhone Apple Log. Before grading, inspect every clip (`ffprobe`, the clip's metadata, and Resolve's Clip Attributes) and adapt:

- **iPhone Apple Log or Apple Log 2:** use everything below as written. The grade files are set up for this and nothing else: node 06's Color Space Transform expects Apple Wide Gamut and Apple Log.
- **Another camera shooting log** (Sony S-Log3, Canon C-Log, Panasonic V-Log, DJI D-Log, Fujifilm F-Log, Blackmagic Film and others): set node 06's CST input to that camera's own color space and gamma. Never leave Apple Log on non-Apple footage. Then treat nodes 01 to 05 as starting points, because each log curve sits differently. Adjust node 01 until the exposure looks right, then check the rest by eye on an exported still.
- **Footage that isn't log** (normal iPhone video, HDR/HLG, Rec.709): tell the user this look is designed for log footage. For Rec.709, turn off the CST on node 06. For HDR/HLG, set the CST input to Rec.2100 HLG. Expect a weaker result, and recommend shooting in log next time.
- **Clips that import untagged:** Blackmagic Camera clips sometimes show up as plain Rec.709. Trust the real recording format from the metadata, not the label.
- **Vertical (9:16) or rotated clips:** resize node 09's radial blur window so the edge falloff follows the actual frame.
- **Mixed cameras in one project:** give each camera its own CST input. The rest of the tree stays shared.

If the user wants a grade fully tuned to another camera, they can bring a tutorial made for it (Gaku has one for Sony: [How to Shoot & Grade S-Log3 Properly](https://www.youtube.com/watch?v=0GBqqfMjPuQ)) and follow the [methodology](https://github.com/Rahuchpred/agentic-color-grading/blob/main/METHODOLOGY.md).

## 1. Project settings

These matter. With the wrong timeline color space the same grade came out 10/255 brighter in testing.

Gear icon (bottom right) > Color Management:
- Color science: **DaVinci YRGB**
- Timeline color space: **DaVinci WG/Intermediate**
- Output color space: **Rec.709-A**

By script: `SetSetting("colorScienceMode", "davinciYRGB")`, `SetSetting("colorSpaceTimeline", "DaVinci WG/Intermediate")`, `SetSetting("colorSpaceOutput", "Rec.709-A")`.

## 2. Apply the grade

Pick the file per clip: `gaku-water.drx` when most of the frame is ocean or water, `gaku-land.drx` for everything else. Using the land file on an ocean shot comes out far too bright and warm (27/255 off in testing), so choose per clip.

**By script (fastest, exact):**

```lua
item:GetNodeGraph():ApplyGradeFromDRX("/full/path/to/grades/gaku-land.drx", 0)
```

On free Resolve, run this from a script started in Workspace > Scripts (external scripting is Studio only).

**By hand (tested):** Color page > open the Gallery (top left) > right-click the empty stills area > **Import** > choose the `.drx` file > Import. A still appears with a black thumbnail, which is normal: the file holds the grade, not a picture. Then select the clips, right-click the still > **Apply Grade**.

After applying, every clip should show 10 nodes: Exposure, Color, HSV, ColorSlice, Curves, CST, LUT, Halation, Blur, DCTL.

## 3. Adjust each clip

The files carry one fixed exposure each. Every clip is shot a little differently, so adjust each one on **node 01 only**. Never change nodes 02 to 10 per clip, except the two noted below.

What the look should have:
- Bright, not dark. The brightest parts sit near the top without clipping, and mid tones stay open.
- Grass and land that are yellow-green and bright, not orange-brown.
- Water that is clean teal-blue, with no cyan cast over the whole image.
- Depth: rich shadows, not flat or milky.

How to adjust, on node 01's Primaries:
- **Exposure:** Offset, all three channels together. Across the 12 original clips it ranged from 0.02 to 0.09.
- **Contrast and depth:** Gain, ranged from 1.02 to 1.14.
- **Color cast:** nudge Offset per channel. The land file leans warm-green (R slightly above G, B lowest) to remove cyan. The water file keeps all three equal.
- **Saturation:** 1.15 for water, 1.20 to 1.22 for land.
- **Gamma:** about +0.05 on land, 0 on water.

By script, `item:SetCDL({NodeIndex="1", Slope=..., Offset=..., Power=..., Saturation=...})` sets these. Apple Log is about 0.0855 per stop.

The two allowed exceptions:
- **Radial blur (node 09):** 0.20 is the default. A few clips used 0.31. Lower it if the edges look smeared.
- **A clip that is neither land nor water** (city, night, indoor, people): start from the land file and adjust node 01. If a color looks wrong, fix it in node 04 (ColorSlice) for that clip only.

What to avoid (each was tried and rejected):
- **Lifting mids with gamma alone.** It looks flat and plain. Pair any lift with more Gain.
- **Removing the shadow pull on node 01's HDR wheels.** Brighter, but it loses depth.
- **The Vintage LUT, or the Tint control.** They make everything pink.

After every change, export a still and show the user before and after. If it isn't clearly better, undo it.

## 4. Export

Deliver page:
- Render: **Individual clips**
- Format **QuickTime**, codec **Apple ProRes 422 HQ**
- Add to Render Queue > Render All.

Upload copies (smaller, 10-bit, correctly tagged):

```bash
ffmpeg -i in.mov -c:v hevc_videotoolbox -profile:v main10 -pix_fmt p010le -b:v 100M -tag:v hvc1 -color_primaries bt709 -color_trc bt709 -colorspace bt709 -c:a aac -b:a 320k -movflags +faststart out.mp4
```

If you process frames with ffmpeg or Python, always set `in_color_matrix=bt709` and `out_color_matrix=bt709`. The default matrix shifts the greens.

## Reference: what's inside the grade

Read straight out of the working project. Use it to understand the look, to adapt a node, or to rebuild the tree by hand if the files can't be used. The files are the source of truth.

UI basics for building by hand: Option-S adds a serial node. Right-click a node for Node Label, Color Space, Channels and Composite Mode. Effects apply only by dragging them from the Effects library onto a node. For number fields: double-click, Cmd+A, type, Return, then zoom in to check.

| # | Label | Settings |
|---|---|---|
| 01 | Exposure | HDR wheels: Global **+0.65**, Light **-0.56**, Shadow **-0.44**. Per-clip Primaries live here too (section 3) |
| 02 | Color | Log wheels, Shadow R **0.20**, G **-0.05**, B **-0.17**. Temp **+20** |
| 03 | HSV | Node color space **HSV**, channels 1 and 3 off (only channel 2). Gain Y, R, G, B all **1.11** |
| 04 | ColorSlice | Skin: density **0.03**, sat **0.95**. Yellow: density **-0.20**, sat **1.08**. Green: density **-0.25**, sat **1.15**. Cyan: sat **1.19**. Blue: sat **1.19**, hue **-0.328**. Red and Magenta untouched |
| 05 | Curves | Custom curve, all channels linked, 8 points (below). Log wheels: Shadow **-0.03**, Midtone **+0.08**, Highlight **-0.10**, all channels |
| 06 | CST | Color Space Transform effect. Input color space **Apple Wide Gamut**, input gamma **Apple Log**. Output color space **Rec.709**, output gamma **Rec.709-A**. iPhone only: on any other camera, change the input to that camera's color space and gamma |
| 07 | LUT | **Daylight** from Gaku's pack |
| 08 | Halation | Blur palette with the radius unlinked: red and blue higher than green (stored as 1.74 / 0.98 / 1.74). Composite mode **Screen**. Custom curve that keeps only the highlights (below) |
| 09 | Blur | Radial Blur effect, strength **0.20**. Circle window, inverted, soft edge, centered |
| 10 | DCTL | Free Resolve stand-in for the Split Tone DCTL: Log wheels Shadow R **+0.02**, B **-0.02** |

**Node 05 curve points** (input, output), on a 0 to 1 scale:

`(0.026, 0.255) (0.117, 0.237) (0.241, 0.201) (0.352, 0.335) (0.531, 0.511) (0.762, 0.760) (0.875, 0.915) (0.935, 1.000)`

The black point is lifted to about 0.25 (this is in log, before the CST, so it is the matte floor, not gray blacks). There is a dip around 0.24, then a near-straight middle and a shoulder that reaches white early.

**Node 08 curve points** (input, output): `(0.27, 0.00) (0.52, 0.06) (0.68, 0.07) (0.76, 0.27) (0.87, 0.22) (0.93, 0.41) (0.98, 0.84) (1.00, 1.00)`. Almost nothing passes below 0.7, so only the brightest part of the image goes into the glow.

**Gaku's original ColorSlice** (from the tutorial, before tuning): Yellow density 0, sat 0.90. Blue density 0.19, sat 0.85, same hue. Use it if the tuned version is too vivid for a scene.

Why each node is there:
- **Exposure first, in log**, before anything else.
- **Color** pulls the shadows from blue toward warm. Lifelike, not teal and orange.
- **HSV gain** adds density without fake saturation.
- **ColorSlice** keeps skin calm and makes greens and blues rich.
- **Curves** give a soft film toe and shoulder.
- **The CST comes after the fine tuning.** The look sits on top of it.
- **Halation** is a red glow only in the highlights.
- **Radial blur** softens the edges like a lens.

## Free vs Studio

- **Works on free:** CST, LUTs, HSV, ColorSlice, Curves, HDR wheels, Blur palette, Radial Blur, importing and applying grade files.
- **Studio only:** DCTL (Split Tone), Noise Reduction, external scripting.
