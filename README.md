<p align="center">
  <img src="assets/aero_icon_256.png" alt="Aero logo" width="140">
</p>

<h1 align="center">Aero</h1>

<p align="center">
  <b>A professional photo editor for Instagram &amp; Facebook album carousels.</b><br>
  Seamless multi-slide design, film-look editing and high-quality export, built for Windows.
</p>

<p align="center">
  <img alt="Status" src="https://img.shields.io/badge/status-stable-brightgreen">
  <img alt="Version" src="https://img.shields.io/badge/version-1.0.0-blue">
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%2011-0078D4">
  <img alt="Language" src="https://img.shields.io/badge/language-Python-3776AB">
  <img alt="UI" src="https://img.shields.io/badge/UI-PySide6%20(Qt)-41CD52">
</p>

> **Aero 1.0.0 is the first public release.** See [what's new](RELEASE_NOTES.md), and keep a copy of your original photos as with any editor.

<p align="center">
  <img src="docs/screenshots/editor.png" alt="Aero editor: a panorama running across four slides" width="900">
</p>

---

## Table of contents

1. [About](#about)
2. [Purpose](#purpose)
3. [Platform and compatibility](#platform-and-compatibility)
4. [Built with](#built-with)
5. [System requirements](#system-requirements)
6. [What's new](#whats-new-in-this-version)
7. [Screenshots](#screenshots)
8. [How Aero helps photographers and creators](#how-aero-helps-photographers-and-creators)
9. [Features](#features)
10. [Getting started](#getting-started)
11. [Documentation](#documentation)
12. [Known limitations](#known-limitations)
13. [Feedback and bug reports](#feedback-and-bug-reports)
14. [Project status and roadmap](#project-status-and-roadmap)
15. [Credits and license](#credits-and-license)

---

## About

**Aero** is a desktop photo editor made for building **seamless carousel albums**: the swipeable multi-photo posts on Instagram, Facebook and Threads where one picture, one design or one story flows across several slides.

You work on one wide canvas that is cut into slides. A photo, a line of text or a shape can sit across the cut between two slides, and when the post is swiped it lines up perfectly. Aero adds a full photo-editing toolkit on top: film emulation, colour grading, cropping, background tools, collage grids and templates.

## Purpose

Designing a carousel usually means juggling a photo editor, a design tool and a lot of manual measuring to make slides line up. Aero puts that work in one place:

- **Design** the whole carousel as a single canvas, with the slide cuts always visible.
- **Edit** every photo with real photographic tools, not just filters.
- **Export** each slide at full quality, ready to upload.

## Platform and compatibility

| Platform | Status |
| --- | --- |
| **Windows 11 (64-bit)** | Supported. Installer on the Releases page. |
| Windows 10 | Not officially tested. |
| macOS / Linux | Not available yet. |
| Mobile (iOS / Android) | Not available. |

Aero is built and tested for Windows 11 desktop. It does not need a GPU or an internet connection.

## Built with

- **Language:** [Python](https://www.python.org/) 3.10 or newer
- **Interface:** [PySide6](https://doc.qt.io/qtforpython/) (Qt for Python), with a custom dark and light theme
- **Image processing:** [NumPy](https://numpy.org/) and [Pillow](https://python-pillow.org/), with `pillow-heif` for HEIC/HEIF
- **Distribution:** packaged as a standalone Windows installer

---

## System requirements

| | Minimum | Recommended |
| --- | --- | --- |
| **OS** | Windows 11, 64-bit | Windows 11, 64-bit (latest updates) |
| **Processor** | 4 cores, 3.0 GHz (Intel Core i5-8400 / AMD Ryzen 5 2600 or better) | 8+ cores (Intel Core i7-12700 / AMD Ryzen 7 5800X or better) |
| **Memory** | 8 GB RAM | 16 GB RAM (32 GB for 4x image exports) |
| **Graphics** | Any GPU with OpenGL 3.3 / DirectX 11 (for example Intel UHD 620) and up-to-date drivers | Dedicated GPU with 4 GB+ VRAM (NVIDIA GTX 1650 / RTX 3050, AMD RX 6600 or better) |
| **Storage** | 1 GB for the app, plus 2 GB free for exports (HDD works) | SSD, with 20 GB+ free for video exports |
| **Sound card** | Not required | Any Windows audio device (only needed to listen to exported videos) |
| **Display** | 1920 x 1080 | 1920 x 1080 or higher |

**Additional notes**

- These figures are estimates from the app's design, not formal benchmarks. Real speed depends on photo size, number of layers and filters.
- **GPU drawing** is on by default and can be switched off in **File > Settings > General**. If a graphics problem is detected at startup, Aero turns it off automatically.
- Photo filters, video filters and exporting use the **processor** (several cores). The GPU makes panning, zooming and dragging smoother.
- Video export defaults to iPhone-ready H.264 with a bitrate ceiling, so files stay small enough to transfer; the Maximum option is near-lossless and produces very large files. Rendering takes time, so plan free disk space accordingly. Video slides are exported at the slide's own size by default (for example 1080 x 1350 px, the size Instagram, Facebook and Threads actually show); the export window's **Video size** option can raise this to double (2160 x 2700 px), which makes bigger files and takes about four times the work.
- Some videos (HEVC / H.265) may need the Microsoft "HEVC Video Extensions" from the Microsoft Store.
- No internet connection is needed to use Aero.

---

## What's new in this version

<p align="center">
  <img src="docs/screenshots/showcase.png" alt="Curved text, glow, neon and extrude effects with arrow brushes across slides" width="820">
</p>

### Text effects, curve and advanced styles

Every text layer now has four tabs: **Font**, **Effects**, **Shape** and **Advanced**. Effects, Shape and Advanced each have an **on/off switch**, so you can compare against the plain text or go back to an earlier idea without redoing anything.

<p align="center">
  <img src="docs/screenshots/text_panels.png" alt="Font, Effects, Shape and Advanced tabs of the text panel" width="900">
</p>

| Tab | What it does |
| --- | --- |
| **Effects** | Shadow, lift, hollow, outline, glow, neon, echo, glitch, extrude and more, with colour, amount and angle controls. |
| **Shape (Curve)** | Bend text along an arc. The **Curve** slider goes from -100 to 100; at ±100 the text forms a full circle. Letters keep their shape and are not stretched. |
| **Advanced** | Ready-made text styles in uniform preview tiles. Effects follow the curve. |

<p align="center">
  <img src="docs/screenshots/text_effects.png" alt="Effects tab" width="280">
  <img src="docs/screenshots/text_shape.png" alt="Shape tab with curve slider" width="280">
  <img src="docs/screenshots/text_advanced.png" alt="Advanced tab" width="280">
</p>

### Arrow brushes

Draw arrows straight onto the canvas with the mouse. Choose from 12 styles (classic, solid, sketch, brush, dashed, dotted, double, block, outline, chalk, wavy, dot), then set colour, thickness and head size. Arrows stay editable layers.

<p align="center">
  <img src="docs/screenshots/brushes.png" alt="Arrow brush panel" width="420">
</p>

### iPhone-ready export

A new **Export for** preset (iPhone, Instagram, Facebook, Threads, Maximum quality or Custom) sets everything for you. Videos are capped in bitrate and frame rate so they import on iPhone, and the default photo format is JPEG. Options include photo format (JPEG, PNG, HEIC, HEIF) and resolution, video format (H.264 MP4, HEVC H.265 MP4, Maximum near-lossless), quality, size and frame rate cap.

<p align="center">
  <img src="docs/screenshots/export.png" alt="Export window with the iPhone preset" width="420">
  <img src="docs/screenshots/export_custom.png" alt="Custom export with HEVC and AMD Radeon encoder" width="420">
</p>

### GPU video encoding: NVIDIA and AMD Radeon

The **Video encoder** option supports NVIDIA (NVENC), AMD Radeon (AMF) and automatic detection. If a GPU encoder is not available, Aero tests it first and falls back to the processor automatically.

> AMD Radeon encoding is new and has been tested for command setup and fallback only. Please report your results if you have a Radeon card.

See the full list in [RELEASE_NOTES.md](RELEASE_NOTES.md).

---

## Screenshots

| | |
| --- | --- |
| **Start screen**<br><img src="docs/screenshots/start.png" width="440"> | **New project**<br><img src="docs/screenshots/new_project.png" width="440"> |
| **Templates**<br><img src="docs/screenshots/templates.png" width="440"> | **Collage grids**<br><img src="docs/screenshots/grids.png" width="440"> |
| **Text effects**<br><img src="docs/screenshots/text_effects.png" width="300"> | **Settings**<br><img src="docs/screenshots/settings.png" width="440"> |
| **Trim video**<br><img src="docs/screenshots/trim.png" width="440"> | **Export (iPhone preset)**<br><img src="docs/screenshots/export.png" width="440"> |

---

## How Aero helps photographers and creators

- **Tell a story across slides.** Run a panorama, a skyline or a long product shot across several slides so it only comes together as the viewer swipes.
- **Give photos a consistent look.** Apply one of 200+ film emulations or your own colour grade, and use the same settings on every photo in a series.
- **Keep your quality.** Export slides at full or higher resolution in lossless formats, with no compression just to save space.
- **Stay non-destructive.** Photo edits, crops and background removal are stored as settings on the layer, so your original image is never overwritten and every change can be adjusted or reset.
- **Move fast.** Start from a ready-made template or collage grid, drop in photos and export.
- **Work with iPhone photos.** HEIC and HEIF files are supported for import and export.
- **Design without a design degree.** Snapping, guides and slide-cut markers keep text and photos aligned and centred.

---

## Features

### Canvas and slides

- Seamless multi-slide canvas with **pink dashed lines marking the slide cuts**.
- Slide size presets: **1080 × 1350 (4:5)**, **1080 × 1080 (1:1)**, **1080 × 1920 (9:16)**, **1080 × 1440 (3:4)** and **1920 × 1080 (16:9)**, plus **Custom Slide Size**.
- Choose the number of slides when you create a project.
- **Canvas background:** solid colour, gradient (with adjustable angle), or **texture** (Paper, Crumpled, Cardboard, Linen, Kraft, Charcoal, Brown Paper, Peach, Wood, Cotton, Black, Black Crumple, Sand, Mocha, Stone and Marble).
- **Full-screen preview** of two neighbouring slides, to check how the swipe will look.
- **Overlay layer:** a tinted layer that covers every slide.
- Smooth, **cursor-aware zoom** (zoom in or out at the mouse position), fit-to-window, and a pasteboard around the canvas.

### Photo editing: Edit Image

Open **Edit Image** (`Ctrl+E`, or right-click a photo) for a full adjustment panel with live preview, number boxes and a Reset button:

- **Light:** Exposure, Brightness, Contrast, Highlights, Shadows.
- **Colour:** Temperature, Tint, Vibrance, Saturation.
- **Detail and texture:** Blur, Sharpen, Grain.
- **Filter strength** and **effect direction** controls for filters that have one.
- **Duotone** with your own shadow and highlight colours.

### Filters and film emulation

More than **230 looks**, searchable and grouped by category:

- **203 film emulations** inspired by real stocks: Negative films (77), Slide films (24), Instant films (23), Vintage films (39), Black &amp; White films (22) and Infrared films (18).
- **Creative filters:**
  - *Color &amp; Tone:* Sepia, Monochrome, Black &amp; White, Duotone, High Contrast, Saturation Boost, Vibrance Boost, Cross Process.
  - *Vintage &amp; Film:* Film Grain, Light Leaks, Vignette, Polaroid, Chromatic Aberration, Daguerreotype.
  - *Blur &amp; Focus:* Bokeh, Tilt-Shift, Motion Blur, Radial Blur (Zoom), Radial Blur (Spin), Glow (Orton).
  - *Artistic:* Glitch / VHS, Halftone, Solarize, Pixelate, Posterize, Infrared.
  - *Classic:* Noir, Warm, Cool, Fade, Vivid.

### Cropping

- **Inline crop** directly on the canvas, with a crop panel.
- **Snapping** to slide edges, centres and sizes, and to other layers.
- **Crop to Frame (keep size)** for exact framing.
- **Fit options:** Fill Height, Fill Width and Fill Width 2× (stretch a photo across two slides).
- Crop is non-destructive and can be reopened and adjusted.

### Background tools

- **Remove Background** (automatic or click-based).
- **Cut Out** with a lasso or polygon selection.
- **Erase / Restore** with an adjustable brush.
- **Reset Background Edits** to bring the original back.

### Text

- Add, move, resize and rotate text anywhere, including across slide cuts.
- Choose **font** and **colour**.
- **Bold, Italic, Underline, Strikethrough.**
- **Alignment:** Left, Center, Right, Justify.
- **Line spacing, indent and outline** controls.
- **Text box modes:** Auto Width or Manual Width.
- **Effects** (Text menu > Text Options > *Effects* tab): Drop, Glow, Echo, Outline, Background, Splice, Hollow, Neon and Glitch, each with its own colour, intensity and direction.
- **Shape** tab: bend text with a **Curve** slider (-100 to 100; positive arches the text, negative makes a bowl, 100 closes a full circle).
- **Advanced** tab: ready-made looks (Neon Lights, TV Static, 70s, Sci-fi, Screenprint, Western, Graffiti, Bubble, Aerobics, Arcade, Cosmic, Pixel) that set font, colours and effect in one click. Effects and curves are drawn as sharp outlines, so they stay crisp at any export size. Letters keep their exact shape when curved. Each tab has an **on / off** switch per text, so you can compare with the plain text and switch back without redoing anything.

### Shapes

- **Rectangle, Ellipse and Line.**
- Fill colour, border colour and width, **opacity**, **corner rounding** and **drop shadow**.

### Arrow brushes

- **Insert > Arrow Brushes...** (or **Brushes** in the tool rail) opens a panel of 12 arrow styles: Classic, Solid head, Sketch, Brush, Dashed, Dotted, Double, Block, Outline, Chalk, Wavy and Dot start.
- Turn **Draw** on and drag on the canvas: the arrow follows your mouse and is smoothed automatically. Hold **Shift** (or tick *Straight arrows*) for a straight arrow.
- Colour, thickness and arrow-head size can be changed any time, also for an arrow you already drew (select it, or double-click it). Arrows are normal layers: move, rotate, scale, lock, hide, shadow and opacity all work, and they export crisp at any resolution.

### Collage grids

- **26 grid layouts** in a visual picker, from simple 2-up to complex mosaics.
- Defaults are clean: **gap 5, square corners**. Rows, columns, gap and corner radius can be changed per grid (Grid Settings).
- **Fill Grid Cells with Images** to drop in many photos at once.
- **Edit each photo inside a grid** (right-click a cell):
  - **Crop Photo**: the same inline crop as on a slide, with snapping.
  - **Edit Photo**: the full Edit Image options for that photo only.
  - **Replace Photo / Remove Photo / Add Photo Here.**
  - **Add Text in This Cell**: text follows the cell's guides.
  - **Cell Color**, **Make Cell Transparent** and **Reset Cell Color** per cell.
- Hold and drag a photo to **swap or move photos between cells**.
- **Empty cell colour** for the whole grid, with a **Transparent** option and an alpha slider.

### Templates

- **22 ready-made carousel templates** in categories: Photo, Lifestyle, Text, Grid, Business and Product.
- Pick a template, then replace the placeholder photos with your own.

### Layers and arrangement

- Every image, text, shape, grid and video is a layer.
- **Scale, Rotation and Opacity** sliders in the layer panel.
- **Send to Front / Send to Back**, one step at a time.
- **Align to Slide:** Left, Center, Right, Top, Middle, Bottom. **Center in Slide**.
- **Flip** horizontally or vertically. **Duplicate**, **Copy / Paste**, **Delete**.
- **Lock / Unlock** layers to prevent accidental changes (`Ctrl+L`).
- **Smart guides and snapping** that can be turned on or off, plus a toggle for guides.
- **Undo / Redo** (up to 100 steps).

### Video

- **Add Video** (next to **Add Image**, in the toolbar and the Insert menu) puts a video layer on the canvas. It shows its first frame and stays paused while you edit (no extra processor load or heat); use **Play / Pause** in the right-click menu or the options bar to watch it. Videos also pause by themselves when another program is in front, and play in the full-screen preview.
- Right-click a video for **Crop Video**, **Trim Video Length**, **Edit Video (Filters)**, **Play / Pause**, **Mute this video** and **Sound only from this video**.
- **Crop Video:** crop on the spot with the same box, snapping and panel as photos.
- **Trim Video Length:** keep only the part of the clip you want, with start and end sliders.
- **Mute:** every video has a **Sound on / Muted** button in the options bar (also in the right-click menu). A muted video adds no sound to the exported slide, and Layers shows "Muted" next to it. When a slide has several videos, use **Sound only from this video** to keep one sound and mute the others on that slide. Videos play silently inside the editor, so the setting only affects exported files. The setting is saved with the project.
- **Edit Video (Filters):** every Edit Image option works on video: all 230+ filters and film looks, plus exposure, contrast, colour, grain and more.
- **Export:** one Export command saves everything. Slides that contain video are exported as MP4 (full quality, original frame rate and sound; a video can run across several slides), and the other slides as images. All files are numbered in slide order.

### Export: quality first

The **Export** dialog is built around keeping every detail:

- **Export for:** one-click presets. **iPhone, Instagram, Facebook & Threads** (default: JPEG at 2×, H.264 video) makes files that import into iPhone Photos; **Maximum quality** is for archive or editing; **Custom** keeps your own choices (the dialog remembers them).
- **Photo formats:** JPEG (maximum quality, iPhone ready), PNG (lossless), HEIC (maximum quality, 4:2:0 so iPhone opens it), JFIF, TIFF (lossless), WebP (lossless), HEIF (true lossless, huge, may not open on iPhone) and BMP (uncompressed).
- **Video format:** *H.264 MP4* (plays everywhere, bitrate capped), *HEVC / H.265 MP4* (iPhone ready, about half the size) or *Maximum* (near-lossless H.264, huge files, may not import to iPhone). Also: **Video quality** (High / Maximum / Smaller files), **Video size** (Small 2/3, slide size, double), **Frame rate** (same as source, or at most 60 / 30 / 24 fps). For a very large picture at 60 fps Aero lowers the rate to what iPhones can decode and says so at the end.
- **Resolution:** **Best detail** (automatic 2× to 4×; HEIC / HEIF stop at 2× because they are very memory-hungry) or a fixed 1× to 4×. Slides with video are always limited to 2× (larger video needs many GB of memory and plays on almost no device).
- **Video encoder:** *Processor* (default), *Graphics card - automatic*, *NVIDIA GeForce / RTX* (NVENC) or *AMD Radeon* (AMF). Both card encoders do H.264 and HEVC with hardly any processor use. If the chosen card cannot do it (older card or driver), Aero switches to the processor automatically and says so when the export finishes.
- **Speed:** video filters are computed on several threads at once (a few frames ahead), the colour maths of the filters is much faster, film grain and vignette are calculated once instead of for every frame, and a clip with fewer real pixels than the export size (for example 1080p saved at 2x) is filtered at its real size and enlarged afterwards. Filtered videos export several times faster than before.
- **Progress bar:** one progress window for the whole export, with the current slide, overall percentage and time left. You can cancel at any time.
- **Computer load:** *Balanced* (default) keeps about a third of your processor busy, one thread on each of a few separate physical cores, at lower priority so the PC stays usable and cool; *Gentle* uses 2 cores; *Fast* uses everything. On Windows, Balanced and Gentle also put a hard ceiling on total CPU use. The export window shows which limits are in force while it runs, and the message at the end repeats them. Aero also checks free memory first and offers a lower resolution if the export would not fit.
- Text, shapes and grid photos are rendered at the export resolution, so fonts stay crisp.
- Each slide is saved as its own numbered file (`slide_01`, `slide_02`, ...) in the folder you choose. Slides with video become `.mp4` files in the same folder.
- Transparent areas are kept in PNG, TIFF and WebP.

### Projects and files

- Start screen with **New Project**, **Open** and **Open Recent**.
- **New Project** dialog: name, location, slide size and number of slides.
- Projects are saved as **`.carousel`** files that keep layers, edits, crops, grids and backgrounds, so you can reopen and keep editing.
- **Save, Save As, Close Project.** Aero asks to save or discard unsaved changes before closing.

### Interface and settings

- Modern **dark and light themes** with an adjustable **accent colour**.
- **Studio layout:** a slim tool rail on the left, a tool options bar under the menu, the canvas in the middle, and **Properties** and **Layers** docked on the right. Panels sit flush against each other so the canvas stays the focus.
- **Floating view bar** at the bottom of the canvas: go to the previous or next slide, zoom in and out, and fit the whole project.
- **Properties** names what is selected (Image, Text, Shape, Video, Grid or Canvas) and groups its settings in collapsible sections.
- **Layers** can be filtered (All, Photos, Video, Text, Shapes) or searched, and its footer has Bring to front, Send to back, Duplicate and Delete.
- The **start screen** follows the same design: a full-height sidebar, a highlighted New project card, a four-step guide, recent projects and templates.
- **Settings** with General (language), Appearance, Version and About (system information) tabs.
- Language list: English, Filipino, Español, Français, Deutsch, Português, Italiano, 日本語, 한국어 and 中文 (简体). *(The language option is present; full translation of the interface is still in progress.)*
- Right-click context menus on every layer type.
- Custom Aero icon.

### Keyboard shortcuts

| Action | Shortcut |
| --- | --- |
| New / Open / Save / Save As | `Ctrl+N` / `Ctrl+O` / `Ctrl+S` / `Ctrl+Shift+S` |
| Close project | `Ctrl+W` |
| Edit Image | `Ctrl+E` |
| Duplicate | `Ctrl+D` |
| Lock / Unlock | `Ctrl+L` |
| Zoom in / out | `Ctrl++` / `Ctrl+-` |
| Fit view | `Ctrl+0` |
| Full-screen preview | `F11` |
| Rotate in 15° steps | Hold `Shift` while rotating |

---

## Getting started

### Install on Windows

1. Download **`Aero-Setup-1.0.0.exe`** from the [Releases](../../releases) page.
2. Run the installer and follow the steps.
3. Windows may show a *"Windows protected your PC"* message because the installer is not code-signed. Click **More info**, then **Run anyway**.
4. Launch **Aero** from the Start menu or the desktop shortcut.

Aero runs as a normal Windows app: you do not need to install Python or anything else. Requires Windows 11 (64-bit).

---

## Documentation

### Quick start: your first carousel

1. Open Aero and choose **New Project**.
2. Name it, pick a slide size (for example 1080 × 1350) and the number of slides.
3. Click **Add Image** and choose your photos. Drag them into place; drag a photo across a pink dashed line to make it span two slides.
4. Select a photo and press `Ctrl+E` to open **Edit Image**. Choose a film look and adjust exposure, contrast and colour.
5. Add text with **Add Text**, or use **Grids** for a collage layout.
6. Check the result with **Full Screen** (`F11`).
7. Choose **File > Export Slides**, pick a format and **Best detail**, and select a folder.

### Working with the canvas

- **Select** a layer by clicking it. **Move** by dragging. **Resize** with the corner squares. **Rotate** with the round handle (hold `Shift` for 15° steps).
- **Right-click** any layer for its menu: edit, crop, replace, arrange, lock, delete and more.
- **Pink dashed lines** show where slides are cut. Keep important content away from them unless you want it to span two slides.
- **Zoom** with the mouse wheel or the zoom commands (`Ctrl++` / `Ctrl+-`); the zoom centres on your cursor.

### Using grids

1. **Insert > Grid Layouts** (or the **Grids** toolbar button) and pick a layout.
2. **Right-click a cell > Add Photo Here**, or **Fill Grid Cells** to add several photos.
3. Right-click a photo in a cell to **Crop**, **Edit**, **Replace** or **Remove** it.
4. Use **Grid Settings** to change rows, columns, gap, corner radius and the empty-cell colour.

### Using templates

Open **Templates**, filter by category, select one and click **Use Template**. Replace the placeholder photos and text with your own.

### Saving, reopening and exporting

- Save projects as `.carousel` files; reopen from the start screen or **File > Open Recent**.
- **Export Slides** produces one image per slide. The exported size is the slide size multiplied by your resolution choice (for example, 1080 × 1350 at 2× is 2160 × 2700).
- Export folders contain numbered files (`slide_01`, `slide_02`, ...), so slides stay in order when uploading.

---

## Known limitations

- Windows 11 only for now.
- The installer is unsigned, so SmartScreen shows a warning.
- Interface translation for the non-English languages is still in progress.
- Very large photos with many heavy filters can be slow to preview on older computers.
- Videos play without sound inside the editor; sound is added when you export.

## Feedback and bug reports

Bug reports are very welcome. Please [open an issue](../../issues) and include:

- What you did right before the problem happened.
- What you expected, and what happened instead.
- A screenshot, if possible.
- Your Windows version (**File > Settings > About** shows it).

Feature ideas are welcome too.

## Project status and roadmap

Aero is at **version 1.0.0**. Current focus:

- Fixing bugs reported by users.
- Improving performance and the editing workflow.
- Adding more creator features based on feedback.

## Credits and license

Created by **Winserendipity**.

© 2026 Winserendipity. **All rights reserved.** Aero is distributed as a compiled Windows application. Any source code in this repository is provided for viewing only and may not be copied, redistributed or modified without the author's permission. See [LICENSE](LICENSE). Aero is built with open-source components, listed with their licenses in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
