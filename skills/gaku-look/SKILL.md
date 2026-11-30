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

- **iPhone Apple Log or Apple Log 2:** use everything below as written. The grade files are set up for this and nothing else: node 06's Color Space Transform expects Apple Wide Gamut and Apple Log. That is correct for Apple Log 2 clips too (the grade was built on Apple Log 2 footage), so leave node 06 alone. By script, `mediaPoolItem:GetClipProperty("Input Color Space")` shows the clip's tag.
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

The two files are the same tree. They differ only in node 01's starting values and the radial blur strength (0.20 in land, 0.31 in water). Pick per clip:

- **`gaku-water.drx`:** clean open ocean or water fills about half the frame or more. This holds even when land, grass or a building sits in front of it as the subject. Example: a lighthouse on a grassy rock with open ocean behind it is a water clip.
- **`gaku-land.drx`:** everything else: land, roads, trees, beaches with surf, and shots where the water is mostly sun glare instead of clean blue.
- **Not sure:** apply both and compare stills. Pick by the color of the water, not by brightness: the right file gives clean teal-blue water with no green cast. The water file will look darker, and that is correct for it. Since only node 01 differs, either can be adjusted afterwards.

Using the land file on an open ocean shot comes out far too bright and warm (27/255 off in testing).

**By script (fastest, exact):**

```lua
local ok = item:GetNodeGraph():ApplyGradeFromDRX("/full/path/to/grades/gaku-land.drx", 0)
local count = item:GetNodeGraph():GetNumNodes()   -- fetch the graph again, expect 10
```

**Crash warning (tested):** never keep the node graph in a variable across the apply. `local g = item:GetNodeGraph(); g:ApplyGradeFromDRX(...); g:GetNumNodes()` crashes Resolve, because the apply replaces the graph and `g` is left pointing at the old one. Call `item:GetNodeGraph()` fresh every time, as above. Save the project before applying.

Resolve's log shows "Failed to read image file ...drx" on each apply. That is harmless: the file has no thumbnail picture.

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

**What each file ships with on node 01**, in the values `SetCDL` takes:

| File | Slope | Offset (R G B) | Power | Saturation |
|---|---|---|---|---|
| `gaku-land.drx` | 1.06 | 0.0652 0.0622 0.0452 | 0.95 | 1.22 |
| `gaku-water.drx` | 1.00 | 0.0513 0.0513 0.0513 | 1.00 | 1.15 |

**How to adjust:**
- **Exposure:** add or subtract the same amount on all three Offset channels. **0.0855 of Offset is one stop.** Across the 12 original clips, Offset ended between 0.02 and 0.10.
- **Contrast and depth:** Slope. 1.00 on water, 1.03 to 1.10 on land.
- **Color cast:** change Offset per channel. The land file leans warm-green (R a little above G, B lowest) to remove cyan. The water file keeps all three equal.
- **Saturation:** 1.15 on water, 1.20 to 1.22 on land.
- **Power:** 0.95 on land, 1.00 on water. One dark, tree-covered clip used 0.88.

**Targets, measured on the 12 finished clips** (luma on a 0 to 1 scale, from an exported still):
- Highlights (90th percentile): **0.70 to 0.83** on most clips. As low as 0.60 when the frame is mostly deep water.
- Midpoint (median): **0.35 to 0.55** in daylight. Darker only when the scene itself is dark (shade, trees).
- Luma means Rec.709 weights (0.2126 R + 0.7152 G + 0.0722 B) on the still's display values, over the whole frame.
- **Highlights decide.** Get the 90th percentile into range first. Do not chase the median: when the two conflict, leave the median where it lands.
- Sun glare on water clips to white under this grade (3 to 6% of the frame). That is expected. Do not darken a clip to rescue it.
- If a clip is inside the highlight range, or within 0.02 of it, leave node 01 as shipped. Do not adjust for the sake of adjusting.
- Slope pivots at zero, so raising it brightens the whole picture. When you add Slope for depth, lower Offset by about half the Slope increase to hold the exposure.

**By script:**

```lua
item:SetCDL({NodeIndex="1", Slope="1.06 1.06 1.06", Offset="0.0652 0.0622 0.0452", Power="0.95 0.95 0.95", Saturation="1.22"})
```

`SetCDL` replaces all four values at once and there is no way to read them back, so always pass all four, starting from the table above. Values are strings.

To check a clip, move the playhead to its middle, wait a moment, then call `project:ExportCurrentFrameAsStill(path)` twice and use the second file. The first export after a change can be stale.

In the Primaries panel these appear differently: Resolve shows Gain = Slope / (1 - Offset), its own Offset = Offset / (Slope + Offset), and Gamma = 1 / Power - 1. So the land file reads as Gain about 1.13, Gamma +0.05.

The two allowed exceptions:
- **Radial blur (node 09):** 0.20 in the land file, 0.31 in the water file. Lower it if the edges look smeared. This and node 04 can only be changed in the UI, not by script. A script-only agent leaves them as shipped and tells the user.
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
