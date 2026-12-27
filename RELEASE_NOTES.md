[RELEASE_NOTES.md](https://github.com/user-attachments/files/36896461/RELEASE_NOTES.md)
# Aero 1.0.0 — first public release

Aero is a Windows 11 desktop editor for seamless photo and video carousels on Instagram, Facebook and Threads. 1.0.0 is the first public release. It follows the 0.0.1 beta and brings a redesigned interface, much faster and lighter exporting, per-video sound control and a number of fixes.

**Download:** `Aero-Setup-1.0.0.exe` (Windows 11, 64-bit). Windows SmartScreen may warn about an unsigned installer: click *More info*, then *Run anyway*.

## What's new since the 0.0.1 beta

### New interface
- Redesigned studio-style workspace: slim tool rail on the left, tool options bar under the menu, canvas in the middle, **Properties** and **Layers** docked flush on the right.
- **Properties** names what is selected (Image, Text, Shape, Video, Grid or Canvas) and groups settings into collapsible sections.
- **Layers** panel with search, filter chips (All, Photos, Video, Text, Shapes), thumbnails, lock/visibility icons and a footer with Bring to front, Send to back, Duplicate and Delete.
- Floating view bar for previous/next slide, zoom and fit-to-window.
- New start screen: sidebar, highlighted *New project* card, four-step guide, recent projects and template shortcuts.
- Refreshed dark and light themes with an adjustable accent colour.

### New features
- **Text effects, curve and styles.** Effects (Drop, Glow, Echo, Outline, Background, Splice, Hollow, Neon, Glitch), a **Curve** slider that bends text up to a full circle, and 12 one-click Advanced styles (Neon Lights, TV Static, 70s, Sci-fi, Screenprint, Western, Graffiti, Bubble, Aerobics, Arcade, Cosmic, Pixel).
- **Arrow brushes.** 12 hand-drawn-style arrow brushes you draw directly on the canvas, with colour, thickness and head-size controls.
- **Mute per video.** Each video has a *Sound on / Muted* button and right-click entries *Mute this video* and *Sound only from this video*. A muted video adds no sound to the exported slide; Layers shows "Muted". Saved with the project.
- **iPhone-ready export.** New *Export for* presets, a *Video format* choice (H.264 MP4, HEVC / H.265 MP4 or Maximum near-lossless), *Video quality*, *Video size* (small / slide / double) and *Frame rate* options, a JPEG / HEIC photo format that opens on iPhone, and bitrate-capped video so files no longer grow to ~3 GB that Photos, Files, Drive and Telegram refuse.
- **Video encoder choice on export.** *Processor*, *Graphics card - automatic*, *NVIDIA GeForce / RTX* (NVENC) or *AMD Radeon* (AMF), each with H.264 or HEVC. Aero falls back to the processor if the graphics card cannot be used.
- **Computer load control.** *Balanced* (about a third of the processor, one thread on each of a few physical cores), *Gentle* (2 cores) and *Fast* modes. On Windows, Balanced and Gentle apply a hard CPU ceiling and lower priority, so CPU use and temperatures stay down. The export window shows the limits in force; the final message repeats them.

### Pixel-accurate snapping
- Photos now snap **exactly** onto slide edges, slide cuts and neighbouring layers. Qt padded every selectable photo by half a pixel per side, so edges (and Fill Height / Fill Width / Fill Width 2x, crop and the X / Y / Width / Height boxes) could be up to 1 px off when zoomed in. Photo sizes shown in Properties are now the true pixel size.
- Large or adjusted photos (drawn from a screen-sized copy) now keep their exact height as well as width; before, the height could be a pixel or more short, leaving a gap at the slide cut, and it changed after adding a slide, undo or reopening. Positions and scale are also saved at full precision.
- Cropped photos are now cropped exactly, not rounded to whole source pixels, so a crop snapped to the slide edges (for example after Fill Width 2x) ends exactly on the slide cut at any zoom, and stays there after adding a slide.
- "Slide N" labels stay sharp and readable at any zoom.
- The pink slide-cut guide and the snap guide are now 1 px slim, so you can judge an edge exactly.
- Advanced text styles use uniform white tiles, matching Effects.

### Faster, lighter exporting
- Video slides export at up to 2× and use far less memory. A HEIC Maximum Quality 4× export with video no longer pushes RAM to the limit.
- Filtered video exports several times faster: filters run on several threads, the colour maths is faster, grain and vignette are calculated once, and clips smaller than the export size are filtered at their real size and enlarged afterwards.
- Photo export no longer pins the CPU at 100%.
- **Video size option on export:** video slides now default to the slide's own size (1080 × 1350 px, what Instagram, Facebook and Threads show) instead of double size. That is about three times faster, uses about a third of the encoder memory and runs much cooler. *Double size* is still available in the export window.
- **Projects with many filtered photos, videos and text stay responsive.** Filtered photos are now shown from a screen-sized copy (full quality is still used for export), and finished filter results are remembered. Undo, redo, duplicate and reopening a project no longer re-filter every photo: undo with 12 filtered 12 MP photos went from about 20 s to 0.1 s, and memory use dropped by roughly 40%.
- **Videos start paused** and show their first frame, so editing with many (high-quality, filtered) videos no longer keeps the processor busy and hot. Press Play to watch one. Playing videos pause automatically when another program is in front, play in the full-screen preview, and keep their state around export and trim.
- Filtered videos share one pool of filter threads, and a filtered video that is scrolled out of view stops doing filter work until it is back in view. The decoder of a paused video is released after a few seconds.
- **No more slowdown over time:** undo, redo and deleting no longer leave video threads running behind (they piled up and used more memory with every undo). Layers are reused instead.
- **No more "Not Responding" on import:** adding several photos (including large iPhone HEIC / 48 MP) or opening a project now decodes on background threads with a progress window, and stopping a busy video no longer freezes the window.
- Very large photos (over about 3500 px) are drawn from a screen-sized copy, also when they have no filter; export always uses the original.

### Fixes
- **Trim Video Length:** the up/down arrows on the start and end boxes are now clearly visible, always shown and easier to hit, with a tooltip explaining they change the time by 0.1 s.
- **Readability:** hint text, version and credits lines and other secondary text in Settings and dialogs were too dark on the dark theme. They now follow the theme's muted colour and are readable in both themes.
- Start screen cards no longer collapse after the interface redesign.
- **Clicks always register on photos:** a photo drawn from a screen-sized copy is clickable over its whole area, not only its top-left part.
- **Opening a recent project** from the opening menu or at start-up no longer closes the application.
- **Error log:** if something goes wrong, Aero writes the details to `aero-log.txt` in its data folder (the path is shown in Settings > About).
- Export memory estimate and guard now account for video slides.

### Version
- The "Beta in testing, not for general deployment" notice is gone. Aero now reads **Aero version 1.0.0** in Settings > Version, on the start screen and in the installer.

## Known limitations
- Windows 11 only.
- Installer is not code-signed.
- Interface translation for non-English languages is still in progress.
- Videos play silently in the editor; sound is added on export.
