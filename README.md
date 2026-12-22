<p align="center">
  <img src="screenshots/01-lantern-room.png" alt="Shadow Lantern Studio – a Christmas lantern casting fir trees and snowflakes on the walls" width="100%">
</p>

<h1 align="center">Shadow Lantern Studio</h1>

<p align="center">
  <b>Turn any image into a 3D-printable shadow lantern, lamp or flashlight projector – and see the shadows before you print.</b><br>
  A native macOS app for FDM printers. Apple silicon and Intel.
</p>

<p align="center">
  <a href="https://github.com/mikaelmoran/ShadowLanternStudioII/releases/latest"><b>⬇︎ Download the free demo</b></a> &nbsp;·&nbsp;
  <a href="https://buy.polar.sh/polar_cl_jmzrLGFpj4pYRuCh83IInMX3XygJ1VfLUH00u0ccQG5"><b>🔑 Buy a license key</b></a>
</p>

---

## What it does

Drop in a photo, a drawing, a logo or a piece of text. Shadow Lantern Studio cuts it into the wall of a lantern,
builds a watertight 3D model that prints **without supports**, and shows you – in a dark 3D room – exactly how
the light from an LED tealight will throw your motif onto the walls, the ceiling or the table.

Before you spend hours printing, the **light simulation** traces the light through the finished model and tells you
how close the shadows come to your image. The **autopilot** tries hundreds of variants and finds the design that is
sharpest, fastest to print or uses the least filament.

## Three kinds of products

| | |
|---|---|
| <img src="screenshots/03-text-lantern.png" width="420"> | **Shadow lanterns** for LED tealights. 14 shapes, 6 profiles, light or shadow motifs, background patterns (starry sky, snowfall, hearts …), a glowing thin wall, a lid and hanging holes or a snap-on bail. Text can be cut so it reads correctly on the wall. |
| <img src="screenshots/05-shadow-lamp.png" width="420"> | **Shadow lamps**: an LED hangs in the roof and paints your image as light on the table around the lamp. Every hole is aimed along the light rays. Use a push light, or a printed LED cup with a 5 mm LED, a coin cell and a switch – no visible wires. |
| <img src="screenshots/07-flashlight-projector.png" width="420"> | **Flashlight projectors**: a sleeve for your flashlight with an image disc that projects the motif onto a wall or ceiling. Grip ribs, swappable discs, and 50 × 50 mm slides for an ordinary slide projector. |

## See the light before you print

<img src="screenshots/02-light-simulation.png" width="100%">

- **Light simulation** (⌘J) through the real 3D model – wall thickness, arches, pillars and the soft edges from the LED's size included.
  Compare with your image, see the difference, and get a **match** and **sharpness** score. Runs on the GPU in well under a second.
- **Details view** marks in red the edges that blur and the small details that disappear, and points out the motif that loses most –
  with a one-click *Thicker lines* fix.
- **Glow and filament**: how much light passes through the wall is computed from your filament (white, ivory, wood, silk …).

<img src="screenshots/04-details.png" width="100%">

## The autopilot

<img src="screenshots/08-autopilot.png" width="100%">

Pick a goal – **Balanced**, **Sharpest light**, **Fastest** or **Least material** – and optional limits (max print time, max grams,
keep the size). The autopilot evolves hundreds of real 3D variants: size and shape, every technical setting, a glowing wall,
and – if you allow it – the motifs' size, placement and line thickness. Each one is built, its light simulated and its print
time estimated (fitted to OrcaSlicer, usually within ±5 %). The best are sliced for an exact time.

Drag a slider across the light images to compare *now* and the proposal, and zoom in to see the difference.
While you design, a quick background autopilot suggests clear wins, like *“Same sharpness, 25 % faster print”*.

## Built for printing

<img src="screenshots/09-slicer.png" width="100%">

- **No supports**: loose parts get bridges automatically, wide holes get pointed arches, tiny holes are removed and thin parts reinforced.
- **Built-in slicer** using OrcaSlicer's engine with Bambu Lab profiles (A1, A1 mini, P1S/X1C): layer preview colored by type,
  real time and weight, and a `.gcode.3mf` ready for the SD card or Bambu Handy. Or export **3MF/STL** for any slicer.
- **Print guide (PDF)**: parts, slicer settings, filament advice, an assembly list (including a shopping and soldering list for the LED cup)
  and the simulated light – on one page.
- **Fit test**: small test pieces that print in minutes and tell you whether the sleeve, the disc seat, the LED hole or the lid fit.
- **Plate**: put several designs on one bed – four image discs, two lanterns – and print them in one go.

## Templates and motifs

<img src="screenshots/10-templates.png" width="100%">

Twelve finished designs to start from, a library of 40+ symbols, text in any font (closed letters get stencil bridges
automatically) and your own images. Automatic motif extraction (Apple Vision, on your Mac) and photo clean-up:
even out lighting, remove specks, fill holes, thicker or thinner lines.

## Demo and full version

The demo is the whole app. Everything is there to try – designing, the 3D room, the light simulation, the autopilot,
templates and the slicer preview. A license key unlocks what you need to actually print:

| | Demo | With a key |
|---|:---:|:---:|
| Design lanterns, lamps and projectors | ✓ | ✓ |
| 3D room, light simulation, details view | ✓ | ✓ |
| Autopilot and live tips | ✓ | ✓ |
| Slicer preview and exact print time | ✓ | ✓ |
| Your work is kept between launches | ✓ | ✓ |
| Save `.lantern` projects | | ✓ |
| Export 3MF / STL, *Open in slicer* | | ✓ |
| Save print file (`.gcode.3mf`) and G-code | | ✓ |
| Print guide (PDF), fit test, plate export | | ✓ |

**Buy a key** in the app (*Shadow Lantern Studio → Buy a key …*) or [here](https://buy.polar.sh/polar_cl_jmzrLGFpj4pYRuCh83IInMX3XygJ1VfLUH00u0ccQG5). The key arrives by e-mail right away.
Paste it under *Shadow Lantern Studio → Enter license key …* and you're done.

- One key works on **one Mac** at a time. Changing computers? Choose *Deactivate on this Mac* in the license window,
  or remove the old Mac in the customer portal linked from your receipt.
- The app checks the key now and then and works offline for up to 30 days.
- Payments, receipts and VAT are handled by [Polar](https://polar.sh).

## Requirements

- macOS 14 Sonoma or later, on Apple silicon (M1, M2, M3, M4 …) or Intel.
- An FDM 3D printer. PLA works great – white or natural for a glowing lantern, dark for crisp projections.
- English and Swedish. The app follows your Mac's language; switch under *View → Language*.

**Everything works out of the box** – designing, the light simulation, the autopilot, templates, motif extraction,
3MF/STL export for any slicer (Bambu Studio, OrcaSlicer, PrusaSlicer, Cura …), the print guide and fit tests.
Nothing else to install.

**For the built-in slicer** (layer preview, exact time and weight, and a `.gcode.3mf` straight to your Bambu Lab printer),
the app uses the free [OrcaSlicer](https://orcaslicer.com) in the background. Click **Install OrcaSlicer …** in the app's
*Slicer & preview* card: it downloads the latest official release from OrcaSlicer's own GitHub page and opens it – drag it
to Applications and the app finds it by itself. OrcaSlicer is a separate, open-source program (AGPL-3.0) and is not bundled.

## Install

1. Download `Shadow-Lantern-Studio.dmg` from the [latest release](https://github.com/mikaelmoran/ShadowLanternStudioII/releases/latest).
2. Open it and drag **Shadow Lantern Studio** to **Applications**.
3. Start it. If macOS says the developer can't be verified, open **System Settings → Privacy & Security** and click **Open Anyway** (once).

## Privacy

Your images and designs never leave your Mac – motif extraction, the light simulation and the autopilot all run locally.
The only network traffic is the license check with Polar: the key, an anonymous ID for your Mac and its model name.
No accounts, no tracking.

## Support

Found a bug or have an idea? [Open an issue](https://github.com/mikaelmoran/ShadowLanternStudioII/issues). Please include your macOS version and, if you can, the `.lantern` file.

---

<sub>Shadow Lantern Studio is meant for battery-powered LED lights only – never use real candles in a printed lantern.
© 2026 JMR Development. The app is proprietary software; the demo may be used and shared freely, the full version requires a license key.</sub>
