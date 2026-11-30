---
name: gaku-look
description: Grade iPhone Apple Log footage in DaVinci Resolve with Gaku Lange's cinematic look, using exact, already-worked-out node settings. Use when the user asks to grade clips "in the Gaku style", wants a cinematic iPhone look, or drops Apple Log clips to grade. No tutorial or scraping needed.
---

# Gaku look for iPhone Apple Log

Everything needed is in this file. Do not research the tutorial and do not ask the user about style. Build the tree once, apply it to every clip, adjust each clip, export.

Credit: the look is Gaku Lange's ([Instagram @gakuyen](https://www.instagram.com/gakuyen/), [YouTube @GakuLange](https://www.youtube.com/@GakuLange)), from his tutorial [How to Make Your iPhone Footage look CINEMATIC](https://www.youtube.com/watch?v=spDBQzc8-88). The values below were read off his 4K frames and then tuned on real footage.

## Before you start

- **Footage:** built for iPhone Apple Log (or Apple Log 2) from the Blackmagic Camera app, ProRes HQ, ideally shot +1.7 to +2 stops overexposed. Other cameras and formats: see section 0.
- **DaVinci Resolve:** the free version works. Resolve 19 or newer (ColorSlice is needed).
- **LUT (important):** node 07 uses the Daylight LUT from Gaku Lange's LUT pack. It is a paid product sold in Gaku's own store and is not included here. The final look depends on it. Before building anything, check whether the user has the pack installed. If they don't, tell them clearly that the result won't match without it and that they can buy it from Gaku. Then build every other node and leave node 07 empty. Never substitute another LUT and present it as this look.
- **Control:** use computer use for the clicks below. Batch several actions per call and zoom on every number field to confirm it took.

## 0. Check the footage first

This look was built and tested on iPhone Apple Log. Before building anything, inspect every clip (`ffprobe`, the clip's metadata, and Resolve's Clip Attributes) and adapt:

- **iPhone Apple Log or Apple Log 2:** use everything below as written.
- **Another camera shooting log** (Sony S-Log3, Canon C-Log, Panasonic V-Log, DJI D-Log, Fujifilm F-Log, Blackmagic Film and others): set node 06's CST input to that camera's own color space and gamma. Choose the right pair for the camera, and never leave Apple Log on non-Apple footage. Then treat the numbers in nodes 01 to 05 as starting points, not final values, because each log curve sits differently. Adjust node 01 until the exposure looks right, then check nodes 02 to 05 by eye on an exported still.
- **Footage that isn't log** (normal iPhone video, HDR/HLG, Rec.709): tell the user this look is designed for log footage. For Rec.709, remove the CST on node 06, because the footage is already in display space. For HDR/HLG, set the CST input to Rec.2100 HLG. Expect a weaker result, and recommend shooting in log next time.
- **Clips that import untagged:** Blackmagic Camera clips sometimes show up as plain Rec.709. Trust the real recording format from the metadata, not the label.
- **Vertical (9:16) or rotated clips:** check the framing, and resize node 09's radial blur window so the edge falloff follows the actual frame.
- **Mixed cameras in one project:** give each camera its own CST input. The rest of the tree stays shared.

The per-clip math in section 4 (0.0855 per stop, pivot 0.40) is specific to Apple Log. On other cameras, adjust by eye and measurement instead.

If the user has a different camera and wants the result fully tuned to it, they can bring a tutorial made for their camera (Gaku has one for Sony: [How to Shoot & Grade S-Log3 Properly](https://www.youtube.com/watch?v=0GBqqfMjPuQ)) and follow the [methodology](https://github.com/Rahuchpred/agentic-color-grading/blob/main/METHODOLOGY.md) to adapt the look the same way.

## 1. Project settings

Gear icon (bottom right) > Color Management:
- Color science: **DaVinci YRGB**
- Timeline color space: **DaVinci Wide Gamut**
- Output color space: **Rec.709-A**

Save.

## 2. Build the node tree on one clip

Go to the Color page and pick the best-looking clip (the "hero" clip). Build 10 serial nodes.

How to work the UI:
- **Add a serial node:** Option-S.
- **Label a node:** right-click it > Node Label, type the name, Return.
- **Number fields:** double-click the field, Cmd+A, type the value, Return. Zoom in to check.
- **Effects:** open Effects (top right), search the name, and drag it onto the node. Double-clicking does not apply it.
- **Dropdowns** accept typing to search.

| # | Label | What to set |
|---|---|---|
| 01 | Exposure | HDR palette. Global wheel Exp **+0.65**, Light wheel Exp **-0.56**, Shadow wheel Exp **-0.44** |
| 02 | Color | Primaries palette in Log mode. Shadow wheel R **0.20**, G **-0.05**, B **-0.17**. Temp **+20** |
| 03 | HSV | Right-click node > Color Space > **HSV**. Right-click node > turn off **Channel 1** and **Channel 3** (only channel 2 stays on). Primaries Gain: Y, R, G, B all **1.11** |
| 04 | ColorSlice | ColorSlice palette. Skin: density **0.03**, sat **0.95**. Yellow: density **0**, sat **0.90**. Blue: hue **0.328**, density **0.19**, sat **0.85** |
| 05 | Curves | Custom curve with 8 points: raise the black point slightly (matte floor) and roll off the top (soft shoulder). Primaries Log mode wheels: **-0.03 / +0.08 / -0.10** |
| 06 | CST | Drag the **Color Space Transform** effect on. Input color space **Apple Log 2** (Rec.2020 for older Apple Log), input gamma **Apple Log**. Output color space **Rec.709**, output gamma **Rec.709-A**. Tone mapping: **DaVinci** |
| 07 | LUT | Right-click node > LUTs > **Daylight** (Gaku's pack). Key palette output gain **1.0**. Lower it if the look is too strong |
| 08 | Halation | Blur palette. Unlink the radius and set R **1.37**, G **0.99**, B **1.37**. Right-click node > Composite Mode > **Screen**. In this node's Curves, pull everything down so only the brightest ~15% of the image passes |
| 09 | Blur | Drag the **Radial Blur** effect on, strength **0.20**. Window palette: circle window, click **invert**, size **69.48**, softness **15.96** |
| 10 | Split tone | Free Resolve: Primaries Log mode, Shadow wheel R **+0.02**, B **-0.02**. (Studio users can use the Split Tone DCTL instead.) |

Ocean and water clips only, on node 04: Blue density **0**, sat **1.20**. Cyan sat **1.20**.

Why each node is there:
- **Exposure first, in log**, before anything else.
- **Color** pulls the shadows from blue toward warm. Lifelike, not teal and orange.
- **HSV gain** adds density without fake saturation.
- **ColorSlice** keeps skin and yellows calm and makes blues rich.
- **Curves** give a soft film toe and shoulder.
- **The CST comes after the fine tuning.** The look sits on top of it.
- **Halation** is a red glow only in the highlights.
- **Radial blur** softens the edges like a lens.

## 3. Save it and apply it to every clip

1. Open the Gallery (top left), right-click in the album list > **Add PowerGrade Album**, name it "Gaku iPhone Look".
2. Right-click the viewer > **Grab Still**.
3. Select all the other clips in the clip strip, then right-click the still > **Apply Grade**.

## 4. Adjust each clip

Every clip is shot a little differently, so adjust each one on node 01 only. Never change nodes 02 to 10 per clip.

What the look should have:
- Bright, not dark. The brightest parts sit near the top without clipping, and mid tones stay open.
- Grass and land that are yellow-green and bright, not orange-brown.
- Water that is clean blue, with no cyan cast over the whole image.
- Depth: rich shadows, not flat or milky.

Starting point for ocean and landscape shots (applied on node 01):
- About **+0.9 stops** brighter.
- Contrast **1.06**, pivot **0.400**.
- Saturation **1.22** (61 on Resolve's 0 to 100 scale).
- A tiny warm-green shift to remove cyan: R **+0.008**, G **+0.005**, B **-0.012** on Offset.

If you can run scripts in Resolve, set these exactly as a CDL on node 01:
- slope **1.06**, power **0.95**, saturation **1.22**
- `offset = stops * 0.0855 + 0.40 * (1 - 1.06)`, plus the R/G/B shift above
- Apple Log is about **0.0855 per stop**.

What to avoid (each of these was tried and rejected):
- **Lifting mids with gamma or power alone.** It looks flat and plain. Pair any lift with contrast above 1.
- **Removing the shadow pull on node 01.** It gets brighter but loses depth.
- **Radial blur above 0.20.** It looks too strong.
- **The Vintage LUT, or the Tint control.** They make everything pink.

After every change, show the user the clip before and after. If it isn't clearly better, undo it.

## 5. Export

Deliver page:
- Render: **Individual clips**
- Format **QuickTime**, codec **Apple ProRes 422 HQ**
- Add to Render Queue > Render All.

Upload copies (smaller, 10-bit, correctly tagged):

```bash
ffmpeg -i in.mov -c:v hevc_videotoolbox -profile:v main10 -pix_fmt p010le -b:v 100M -tag:v hvc1 -color_primaries bt709 -color_trc bt709 -colorspace bt709 -c:a aac -b:a 320k -movflags +faststart out.mp4
```

If you process frames with ffmpeg or Python, always set `in_color_matrix=bt709` and `out_color_matrix=bt709`. The default matrix shifts the greens.

## Free vs Studio

- **Works on free:** CST, LUTs, HSV, ColorSlice, Curves, HDR wheels, Blur palette, Radial Blur.
- **Studio only:** DCTL (Split Tone), Noise Reduction, external scripting.
