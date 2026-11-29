# AquImage

[Français](README.md) · **English**

Automatic correction of underwater photos and videos, for personal use. No licence and no connection needed: everything runs on your computer.

![Eight Red Sea photos: original and AquImage 1.9](docs/avant-apres.jpg)

**What AquImage does**
- **Automatic correction:** it restores the red absorbed by the water, removes the haze, keeps distant water blue, and preserves highlights and black backgrounds.
- **Batch:** a whole dive is corrected in one go, with settings estimated for each photo and each video.
- **Workshop:** before / after comparison and fine adjustments on a single photo or video.
- **Editing:** rotation, cropping, video trimming and stabilisation.
- **Interface:** in French, English, Spanish and German.

**Contents:**
[Install and update](#install-and-update) ·
[Batch](#batch-a-whole-dive-in-one-go) ·
[Workshop](#workshop-one-photo-at-a-time) ·
[Editing](#editing) ·
[Videos](#videos) ·
[Shortcuts](#keyboard-shortcuts) ·
[Formats](#formats) ·
[Command line](#command-line) ·
[How it works](#how-it-works) ·
[History](#history)

## Install and update

Double-click **`AquImage.bat`**.

- On first launch, it creates a Python environment in `%LOCALAPPDATA%\AquImage\venv` and installs the dependencies. This folder is deliberately outside OneDrive, so that thousands of files are not synchronised. Allow a few minutes.
- The interface then opens in your browser, at `http://127.0.0.1:8765`. It only works on this computer.
- The version number is shown next to the name, top left.
- Close the black window to quit.

Python 3.9 or later is required. The launcher looks for `C:\Python\Python39`, then `py` or `python`. **If there is no Python**, it downloads Python 3.12 from python.org, checks its integrity and installs it without any prompt or administrator rights, for your account only, in `%LOCALAPPDATA%\AquImage\python`. This Python is not added to the PATH and does not interfere with any other program; it can be uninstalled from Settings > Apps.

**Update:** close AquImage, then, in the program folder:

```bat
git pull
AquImage.bat
```

If an update needs a new module, `AquImage.bat` installs it by itself on the next launch ("Mise a jour des dependances"). Then reload the browser page with Ctrl+F5.

If `git pull` reports local changes, usually just line endings, overwrite them with `git reset --hard origin/main`. Your photos are not affected.

If `git pull` says the branch is not tracking anything, link it once and for all with `git branch --set-upstream-to=origin/main main`.

**Language:** choose it at the top right; the choice is remembered. The CSV report and the command line stay in French.

**Without the interface:** drag a folder onto **`Corriger un dossier.bat`**. The corrected files go into an `AquImage` subfolder of that folder.

## Batch: a whole dive in one go

![The batch view: originals folder, options, and each photo before and after with the detected image type](docs/interface-lot.jpg)

1. Choose the originals folder and the folder for corrected files.
2. Click **Correct the folder**.

Each photo and each video gets **its own settings**, estimated from its colour cast, its haze, its noise and the colour of the water. Originals are never modified.

- **Subfolders:** they are recreated as they are in the destination.
- **Resume:** files already corrected are skipped, so an interrupted batch can be restarted. Tick "Redo files already corrected" to recompute them.
- **Duplicates:** identical copies ("X 2.JPG", "X 2.MOV") are skipped and noted in the report.
- **Adjustments for the whole batch:** they are added to each file's automatic settings, for example a little warmer for a whole dive.
- **Workshop settings respected:** a photo or video adjusted by hand in the workshop (sliders, rotation, crop, trim, stabilisation) is processed with those settings. Untick the option to redo everything automatically.
- **Harmonised series:** photos of the same scene taken a few seconds apart get similar settings, so that a burst does not change look from one frame to the next.
- **Same settings for all:** this option takes the settings made in the workshop on one photo. Crop and rotation remain specific to each photo.
- **Report:** `aquimage_rapport.csv`, written as processing goes, holds for each file the detected image type, the settings, the duration and any errors. It opens in Excel.
- **Filters:** the list can be filtered by state (to do, corrected, skipped, errors) and by type (photos or videos).
- **Open output folder:** this button opens the destination in Windows Explorer.
- **Output folders:** a folder named `AquImage`, or one containing a report, is never processed again.

## Workshop: one photo at a time

![The workshop: the folder's photos on the left, before / after comparison in the centre, settings on the right](docs/interface-atelier.jpg)

- **Left column:** the photos and videos of the folder. The menu filters by type. "Hide those already saved" hides files that already have a version in the "Save to" folder; those carry a ✓ tick.
- **Comparison:** drag the orange divider between the original and the corrected photo. Hold **Space** to see the whole original.
- **Navigation:** the mouse wheel zooms, dragging moves the image, double-click fits it to the window.
- **Sliders:** they start from the automatic values. Double-clicking a slider's name resets it to its automatic value.
- **Settings kept:** what you change is saved immediately for that file, in `aquimage_reglages.json`, next to the originals (which are not touched). You get it back when you reopen the photo, and the batch takes it into account. These files carry a ✎ pencil. "Back to auto settings" clears them.
- **Undo, redo:** ↶ ↷ buttons or **Ctrl+Z** and **Ctrl+Y**, for the sliders as well as rotation, crop and trim.
- **Copy, paste settings:** buttons or **Ctrl+C** and **Ctrl+V**, to carry one photo's colour settings over to another.
- **Faithful preview:** settings do not depend on resolution; the preview and the full-resolution export differ by about 1 level out of 255.
- **Save** produces the full-resolution file; **Export video** processes the whole clip. **Show in folder** then shows the file in Explorer.

| Slider | Effect |
| --- | --- |
| Red compensation | Rebuilds the red absorbed by the water, where green carries signal |
| Colour cast correction | Neutralises the overall blue or green tint |
| Blue kept in distant water | 0 turns background water grey; higher, it stays blue while nearby subjects are corrected |
| Temperature, Tint | Creative settings, from cool to warm and from green to magenta |
| Haze removal | Removes the water's haze and restores contrast to distant subjects |
| Noise protection in the distance | Limits noise amplification in very hazy areas |
| Noise reduction | Smooths grain and colour noise in the water, smooth areas and shadows, without touching edges |
| Brightness | Lighter or darker (mid-tones) |
| Lift shadows | Opens up dark subjects, useful against the light |
| Local contrast | Detail clarity, applied to mid-tones only |
| Vibrance | Revives dull colours without pushing those already vivid |
| Saturation | Intensity of all colours |

## Editing

The tools of the **Editing** section, at the top of the right-hand panel:

- **Quarter-turn rotation:** ↺ ↻ buttons under the image, or the **R** and **Shift+R** keys. The saved file is really rotated, with a neutral EXIF orientation.
- **Crop:** **Crop** button or the **C** key.
  - Draw a frame on the image, move it, or adjust it with its handles. A rule-of-thirds grid helps composition.
  - Ratios: free, the original's, 3:2, 4:3, 16:9, 1:1 or 4:5.
  - **Enter** finishes, and the panel shows the final size in pixels.
  - "No crop" cancels the frame. A rotation cancels it too.
- **Video, trim:** the **Start** and **End** sliders choose the exported excerpt, sound included. Moving them shows the corresponding frame.
- **Video, stabilisation:** tick **Stabilise the video** and set the strength.
  - Shake is analysed on export, then compensated.
  - The image is slightly enlarged to hide the edges (15 % at most).
  - The preview does not show stabilisation.

Rotation, crop, trim and stabilisation are remembered for the open photo or video. They are applied when saving; originals are never modified.

## Videos

- **Stable settings:** they are estimated once per video, on 8 key frames taken from the kept part, so that colour does not flicker. Only haze is tracked frame by frame, with smoothing over time.
- **Order of operations on export:** trim, rotation, stabilisation, crop, then colour correction.
- **Stabilisation:**
  - points are tracked from one frame to the next (Lucas-Kanade), then the motion is estimated (translation and rotation);
  - the trajectory is smoothed over 0.5 to 2 seconds, depending on the chosen strength;
  - on a shaken test video, the jitter drops from 10.5 pixels to 0.06 pixel per frame.
- **Encoding:** H.264 (CRF 21, bitrate capped at the source's), with the original sound converted to AAC and the capture date. The output is always `.mp4`.
- **Speed:** on the test machine (2 cores), a 1080p clip at 30 fps is processed at about 4 frames per second (2 before 1.10). Stabilisation adds about a quarter of the time. An 8-core computer will be much faster.

## Keyboard shortcuts

In the workshop:

| Key | Action |
| --- | --- |
| ← → | Previous or next photo (among the files shown) |
| Space (held) | See the original |
| R / Shift+R | Rotate right / left |
| C | Crop (show or hide the frame) |
| Enter, Esc | Finish cropping |
| Wheel, double-click | Zoom, fit to window |
| Ctrl+Z / Ctrl+Y | Undo / redo the last change |
| Ctrl+C / Ctrl+V | Copy / paste colour settings |

## Formats

| Input | Output |
| --- | --- |
| JPEG, PNG, TIFF, WebP, BMP | Same format, or JPEG / TIFF / PNG as chosen |
| 16-bit PNG and TIFF | 16 bits kept |
| RAW: DNG, CR2, CR3, NEF, ARW, RW2, ORF, RAF, PEF… | JPEG, or 16-bit TIFF / PNG as chosen |
| MP4, MOV, AVI, MKV, M4V, MTS | MP4 H.264 + AAC |

- **Metadata:** EXIF is kept (camera, date, shooting settings), as is the ICC colour profile.
- **Orientation:** a photo taken in portrait is straightened.
- **Paths:** names with accents, such as "Plongée été", are handled.
- **JPEG:** quality 92 with 4:2:0 by default. An output is roughly the size of the original.
- **RAW:** developed in 16 bits by the free LibRaw library (`rawpy` module), with the camera's white balance, then corrected like other photos. The very weak red of photos taken at depth keeps more nuance than in JPEG, hence less noise and fewer blotches after correction. To keep those 16 bits all the way, choose TIFF as the output format.
- **RAW + JPEG:** when the camera records both, only the RAW is corrected; the JPEG with the same name is skipped in the batch.
- **RAW dates:** the capture date is carried over to the saved file (photo sorting, series). The RAW's other EXIF data (camera, settings) is not.

HEIC is not read yet: convert it to JPEG first.

## Command line

```bat
AquImage.bat lot "D:\Dives\Raw" "D:\Dives\Corrected"
AquImage.bat lot SOURCE DEST --format jpg --qualite 92 --ajuste temperature=0.2
AquImage.bat image input.jpg output.jpg
AquImage.bat ui --port 8800
```

Commands and options are in French (`lot` = batch, `qualite` = quality, `ajuste` = adjust). `AquImage.bat lot --help` lists all options. Rotation, crop and stabilisation are only available in the workshop.

## How it works

AquImage estimates everything on a reduced copy of about 0.3 Mpx. It then applies the result to the full resolution, in bands of rows, which bounds the memory used.

1. **Compensation of weakened channels.** Method of Ancuti et al. (2018): R' = R + (Ḡ − R̄)(1 − R)·G. Blue is compensated the same way in green water.
2. **White balance.** Gray-world method in linear light, computed mostly on nearby subjects so that the water, often the majority, does not impose its colour.
3. **Haze removal.** Dark channel prior (He et al. 2011). The water light is searched by quadtree, in a hazy and uniform area. Transmission is refined by a guided filter, and the subtraction is bounded pixel by pixel.
4. **Water and subjects treated differently.**
   - **A "water or subject" map is drawn up.** Water is the large smooth areas of its colour. Subjects are the textured areas: reef, wreck, sand, recognised by its grain. Isolated fish and bubbles are ignored.
   - **Subjects are fully corrected, even in the distance.**
   - **Water keeps its tint**, steered towards an azure blue when the camera recorded it too cyan. Only luminance is restored there, so as not to amplify plankton and noise.
5. **Colour safeguards.**
   - **Rebuilt red capped.** Where the original has none left, it does not exceed that of beige sand: no orange blotches.
   - **No red amplified without light.** Blacks stay black, without a burgundy tint.
   - **No purple.** Magenta and lavender are removed from shadows, neutral tones and smooth areas. Real purple subjects, which are textured, are preserved.
6. **Tone, without clipping anything.**
   - **Levels:** limited stretch (×2.5 at most), softened black point, lower in milky water.
   - **Exposure:** set on the unclipped highlights.
   - **Mid-tones:** moderate brightening, mostly on luminance, to keep colours. A photo that already has real blacks and real highlights (flash, black background) is hardly brightened.
   - **Finishing:** vibrance, then clarity on the mid-tones. Finally, a soft shoulder compresses highlights towards white without clipping them.

What the auto-tuning detects, image by image:

| Detected case | Settings applied |
| --- | --- |
| Real underwater cast | Full correction |
| Slight cast | Moderate correction |
| Photo already balanced (flash, camera's underwater mode) | Gentle correction |
| Red filter | Correction without red compensation |
| Backlit, towards the surface | Less haze removed, shadows lifted, sky preserved |
| Open water without a subject, even with a light gradient | No stretch or vibrance, the water stays azure |
| Shadows turning purple | White balance automatically reduced |
| Photo already well exposed | No marked brightening, no lifted shadows |
| Sky, or red clearly present despite a blue average | Treated as already balanced: gentle correction |
| Warm photo with neutral whites (indoors, boat in the evening) | Left almost untouched ("out of the water") |
| Sand or rock turned pink or yellow by the camera's underwater mode | Cast removed, area by area |

The noise level also sets the haze removal, and the resulting contrast sets the clarity. Since 1.10, these decisions are gradual: two almost identical photos no longer flip from one look to another.

**Validation:** these rules were calibrated on 35 real photos and on 24 simulated scenes whose true colour is known. They were then checked on 1,045 photos from a Red Sea trip (SeaLife DC2000) and on a selection of 131 favourites. The figures for each version are in the history.

**Known limitations:**
- **Casts already pushed:** pink and yellow are removed from sand and rock, but a reef entirely turned pink by the camera's underwater mode keeps part of its cast. The Tint and Temperature sliders correct it.
- **Wrecks in very hazy green water:** they may keep a green or purple blotch (DSCI1731, 1803).
- **Photos out of the water:** a landscape with sky gets a gentle correction, not always none. A sunset looks like a photo taken with a red filter and is corrected like one: better not to put these photos through the batch.
- **Noise:** noise reduction remains modest; it does not erase the grain of a very hazy photo.

## History

### 1.11.0

- **RAW photos:** reading of camera RAW files (DNG, CR2, CR3, NEF, ARW, RW2, ORF, RAF, PEF…), developed in 16 bits. In a batch, a JPEG accompanied by its RAW is skipped in favour of the RAW.
- **Dependency updates:** after a `git pull`, `AquImage.bat` installs any newly required modules by itself (here `rawpy`).

### 1.10.1

- **Installation without Python:** if no Python 3.9+ is present, `AquImage.bat` downloads Python 3.12 from python.org, checks the file and installs it silently for the user, without administrator rights.
- **Fake Microsoft Store Python:** it is no longer mistaken for a real Python; the launcher checks that the interpreter responds and that its version is sufficient.

### 1.10.0

**Workshop**
- **Settings kept per photo:** sliders, rotation, crop, trim and stabilisation are saved for each file (`aquimage_reglages.json`, next to the originals) and found again on reopening. The batch respects them.
- **Undo and redo** (Ctrl+Z, Ctrl+Y), **copy and paste settings** (Ctrl+C, Ctrl+V).
- **New slider:** Noise reduction.

**Speed**
- **Photos:** a 20 Mpx photo is corrected in 1.8 s instead of 9.1 s on the test machine (2 cores): bands processed in parallel, computations per colour plane, nothing computed twice. The result is the same, to within 1 level out of 255 on less than 0.01 % of pixels.
- **Videos:** about 4 frames per second instead of 2 at 1080p.

**Correction**
- **Gradual decisions:** the hard thresholds (open water, backlight, type of cast, free water) have become transitions.
- **Harmonised series:** photos of the same scene taken less than 8 seconds apart get similar settings. On the test trip, 402 of the 1,045 photos are in a series.
- **Sand and rock turned pink or yellow:** the cast left by the camera's underwater mode is removed area by area.
- **Photos out of the water:** a sky, or clearly present red, makes the photo be treated as already balanced; a warm photo with neutral whites is left almost untouched.
- **Noise reduction:** grain and colour noise smoothed in the water, smooth areas and shadows, according to what the correction amplified. The effect remains modest.

Measurement on the 1,045 photos of the test trip, reduced copies:

| Number of photos | 1.9.1 | 1.10 | Original |
| --- | --- | --- | --- |
| Pink highlights over more than 10 % of the image | 7 | 2 | 18 |
| Purple over more than 2 % of the image | 31 | 26 | 78 |
| Brightened by more than 10 points | 82 | 67 | — |
| Darkened by more than 10 points | 7 | 8 | — |
| Pairs from the same series with a different colour rendering | 36 | 25 | — |
| Yellow highlights over more than 10 % of the image | 47 | 53 | 28 |
| Noise doubled or more (at this scale, noise reduction is not visible) | 100 | 109 | — |
| Clipped whites (more than 1 %) | 0 | 0 | 208 |

No improvement on yellow tones or on wrecks in green water (DSCI1731, 1803), which remain among the known limitations.

**Development**
- **Real-photo bench:** 32 reduced photos in `tests/photos`, with their reference measurements. `pytest` flags any drift; `python tests/photo_bench.py` shows the differences and `--update` records the new reference.

### 1.9.1

- **Video fix:** export failed with "OSError: [Errno 22] Invalid argument" when the sound track was shorter than the picture, which is common. Since 1.8, the `-shortest` option made ffmpeg stop at the end of the sound while AquImage was still sending frames. The option is removed, and if ffmpeg stops anyway, its own error message is shown.

### 1.9.0

Follow-up on DSCI2004 and other photos judged too light and flat.

- **Photos already well exposed:** a photo that already has real blacks and real highlights (flash, deliberate black background) is hardly brightened any more, and its shadows are no longer lifted. DSCI2004 keeps its black background.
- **Richer colours:** mid-tone brightening is largely applied to luminance alone, instead of to each channel separately; the latter washed colours out. This does not apply where the red is entirely rebuilt, so as not to create false colours.
- **On the 131 selected photos:** 18 photos are brightened by more than 8 points instead of 29. Vivid colours gain saturation (90th-percentile chroma: 25.5 → 26.7), with no more purple.

### 1.8.0

- **Editing in the workshop:** frame cropping, for photos and videos, with a choice of ratio.
- **Video trimming:** start and end of the exported excerpt.
- **Video stabilisation:** on a shaken test video, unwanted motion drops from 10.5 pixels to 0.06 pixel per frame, with 6 % cropping.
- **Order of operations on video export:** trim, rotation, stabilisation, crop, then colour correction. Automatic settings are estimated on the kept part.

### 1.7.1

- The version number is shown in the application header and in the browser tab.

### 1.7.0

Improvements drawn from the selection of 131 favourite photos (`PHOTOS\MER ROUGE OCT 2026\RAW`).

- **Orange and red-purple blotches:** where the original has almost no red left (very blue sand, water), all the red is rebuilt. It is now capped at that of beige sand. The orange halos around rays (DSCI0909, 0915) and the red-purple clouds in the water (DSCI2026, 1390) disappear.
- **Hazy water:** water is recognised as the large smooth areas of its colour, even when the distance estimate thinks it is close. The water in DSCI2026 and DSCI1403 is finally blue and even.
- **Fish and bubbles:** they no longer count as subjects, and no longer cause the water around them to be corrected.
- **No lavender or magenta in smooth areas** (water, haze, sand): DSCI1807, 1589. Real purple subjects (soft corals, sponges), which are textured, are preserved.

### 1.6.3

Follow-up on DSCI0898, 0900, 0940 and 0943: the water tended towards cyan, and light sand stayed cyan or turned mauve.

- **Blue water:** distant free water is steered towards a deep azure blue (less green, more blue) when the camera recorded it too cyan. Water that is already blue is not touched.
- **Water's edge:** water running along a reef or a diver, smooth and without red in the original, also keeps its tint. The mauve that appeared there (DSCI0943) disappears.
- **Sand:** it is recognised by its grain, and no longer mistaken for water. On DSCI0900, it turns beige again instead of staying cyan.
- **Neutral tones:** the slight lavender or pink tint of sand and rock is removed.

On the 1,045 photos, compared with 1.6.2:
- water left cyan: 52 photos instead of 61 (103 in the originals);
- purple shadows: 6 instead of 11;
- noise doubled: 117 instead of 153.

The water is more colourful, with a median saturation of 123 instead of 109 (140 in the originals). This is why the oversaturation indicator rises, from 31 to 51 photos.

### 1.6.2

- **Workshop:** the column filter is simplified: a menu for the type, and a "Hide those already saved" box. There are no longer two buttons "All" and "Everything", and the counts no longer change with the other filter.
- **Batch:** the filter counts are fixed. The type button is called "Photos & videos".

### 1.6.1

Corrections after examining DSCI1795 (inside a wreck) and DSCI2065 (wreck in green water), badly rendered by 1.6.0.

- **Burgundy blacks:** 1.6.0 made them worse. The safeguard only targeted the magenta of near-blacks, whereas the red came from amplified noise. Now, the gains that amplify a channel (red especially) and the compensation fade out where the original has almost no light; channel reductions are still applied.
- **Distant wrecks and reefs:** they are fully corrected again. Only smooth water keeps its tint. An isolated edge (silhouette against the water) does not count as texture, which avoids a halo.
- **Milky water:** the black point is lower, and mid-tones can rise further, to avoid a washed-out look.

On the 1,045 photos of the trip:

| Defect (number of photos) | 1.4 | 1.6.0 | 1.6.1 | Original |
| --- | --- | --- | --- | --- |
| Purple or magenta shadows | 73 | 12 | 11 | 9 |
| Red or brick shadows | 45 | 51 | 43 | 45 |
| Milky blacks | 42 | 69 | 34 | 226 |
| Darkened by more than 10 points | 43 | 3 | 8 | — |
| Darkened by more than 5 points | 150 | 48 | 92 | — |
| Noise doubled or more | 151 | 120 | 153 | — |

![Original, 1.4, 1.6.0 and 1.6.1](docs/mer-rouge-v1.6.jpg)

### 1.6.0

Continuation of the analysis of the 1,045 photos from the Red Sea 2026 trip corrected with 1.4. Same photos, same measurements, before and after:

| Defect (number of photos out of 1,045) | 1.4 | 1.6 | Original |
| --- | --- | --- | --- |
| Purple or magenta shadows | 73 | 12 | 9 |
| Darkened by more than 10 points | 43 | 3 | — |
| Darkened by more than 5 points | 150 | 48 | — |
| Noise doubled or more | 151 | 120 | — |
| Clipped whites (more than 1 %) | 0 | 0 | — |

On a sample of 40 photos, the share of purple pixels drops from 1.9 % to 0.2 % (0.06 % in the originals), and colour blotches in smooth water recede by about 20 %.

- **Purple shadows:** magenta is removed from dark tones, and near-blacks lose their burgundy tint.
- **Blue water:** distant water keeps its colour. Gains and compensation follow a smoothed distance map, instead of the mottling of the fine map.
- **Blotches in the water:** in the distance, only luminance is restored, so as not to amplify plankton, bubbles and noise.
- **Darkening:**
  - exposure is set on the unclipped highlights;
  - auto-gamma no longer clearly darkens a light photo.
- **Open water:** it is also detected when the water has a gradient. It no longer turns indigo.

### 1.5.0

- **Show in folder:** a button opens the batch destination in Windows Explorer. In the workshop, it directly selects the file you have just saved or exported.

### 1.4.0

- **Filters in the batch:** by state (all, to do, corrected, skipped, errors) and by type (photos, videos), with the number of files on each button.
- **Filters in the workshop column:** "To correct" (not yet saved in the destination folder; the others carry a ✓ tick), photos or videos. The arrow keys only go through the files shown.

### 1.3.0

- **Workshop:** rotation in 90° steps, with the ↺ ↻ buttons or the R and Shift+R keys. It is applied on full-resolution save and on video export, with a neutral EXIF orientation to avoid a double rotation in viewers.
- **Languages:** the interface is available in French, English, Spanish and German.
  - The choice is made at the top right. It is remembered in `~/.aquimage.json`; by default, the interface follows the browser's language.
  - Analysis diagnostics ("underwater", "backlit"…) and batch messages are translated.
  - The CSV report and the command line stay in French.

### 1.2.0

Continuation of the full analysis of the Red Sea 2026 trip (1,061 unique photos and videos).

- **Duplicates skipped:** identical copies ("X 2.JPG", "X 2.MOV") are detected by size and fingerprint, then skipped and noted in the report ("doublon de …"). On this trip, that represents 595 files, 6.3 GB and a third of the computing time. Option "Skip duplicates" in the interface, `--garder-doublons` on the command line.
- **Old outputs skipped:** the `…_enhanced` files left in the source by AquaCol are no longer reprocessed.
- **Report as it goes:** `aquimage_rapport.csv` is created at the start and filled in file by file; an interrupted batch keeps its record.
- **Open water:** without stretch or vibrance, blue water without a subject no longer turns electric blue.
- **Softened black point:** only half of the black haze is removed (new expert setting `black_level`). The 1st percentile of luminance goes from 29 to 23 instead of 12 in 1.1; shadows are less harsh.
- **Lighter videos:** CRF 21 and bitrate capped at the source's. DSCI0967: 19.3 MB instead of 33.5 MB (source 31.9 MB).

| Measure (median, 40 Red Sea photos) | Original | 1.1 | 1.2 |
| --- | --- | --- | --- |
| Clipped pixels | 0.1 % | 0.0 % | 0.0 % |
| Black point (1st percentile) | 29 | 12 | 23 |
| Contrast (luminance standard deviation) | 46 | 55 | 53 |
| Local contrast | 7.4 | 9.8 | 9.3 |
| Remaining cast | 18.5 | 5.3 | 5.5 |

### 1.1.0

Fixes the "harsh" renderings seen on a series of 1,576 Red Sea photos.

- **Highlights:** soft shoulder instead of clipping, and limited levels stretch.
- **Softer default settings:** haze removal 0.6, saturation 1.0, maximum colour gain ×4.
- **New settings:** shadow lifting and vibrance.
- **Auto-tuning:** detection of backlight and open water, safeguard against purple shadows.
- **JPEG:** saved with 4:2:0 and quality 92 by default. On a 7.6 MB test photo, the output goes from 25 MB in 1.0 to 5.5 MB.
- **Fix:** Pillow's "broken data stream" error is worked around (retry, then save without EXIF rather than lose the photo).
- **Speed:** cross-channel reductions are 2 to 3 times faster.

### 1.0.0

First version: correction engine, batch, workshop, videos, local interface.

## Development

Tests run automatically on GitHub (**Actions** tab) on every push: on Windows with Python 3.9 and 3.12, on Linux with Python 3.12, plus a full first launch of `AquImage.bat` on a fresh Windows.

```bat
%LOCALAPPDATA%\AquImage\venv\Scripts\python -m pip install -r requirements-dev.txt
%LOCALAPPDATA%\AquImage\venv\Scripts\python -m pytest tests
%LOCALAPPDATA%\AquImage\venv\Scripts\python -m bench.evaluate
```

```
aquimage/
  core.py       correction engine (estimate small, apply large)
  autotune.py   automatic settings per image and per video
  fileio.py     reading and writing (EXIF, ICC, 16 bits, Unicode paths, RAW)
  video.py      videos (settings per clip, trim, stabilisation, crop, ffmpeg + sound)
  batch.py      batch processing and CSV report
  series.py     series consistency (photos taken a few seconds apart)
  sidecar.py    settings kept per file (aquimage_reglages.json)
  server.py     local server and API (standard library only)
  web/          interface (HTML, CSS, dependency-free JavaScript; i18n.js: 4 languages)
bench/          ground-truth test bench
tests/          automatic tests (pytest)
```

The code comments and the internal names are in French.

References: Ancuti et al., *Color Balance and Fusion for Underwater Image Enhancement*, IEEE TIP 2018. He, Sun and Tang, *Single Image Haze Removal Using Dark Channel Prior*, TPAMI 2011. He and Sun, *Fast Guided Filter*, 2015. Kim et al., *Optimized contrast enhancement for real-time image and video dehazing*, JVCIR 2013. Lucas and Kanade, *An Iterative Image Registration Technique*, IJCAI 1981 (stabilisation).
