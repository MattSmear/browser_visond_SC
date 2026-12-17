# browser_visond, Niell lab: superior colliculus

152 units of one superior colliculus recording from Cris Niell's lab (session 072926_J801LT, 14.5 minutes),
drawn as a raster and played as music in the browser: every spike plays one note. The top camera's video plays above them (654 x 480, 59.9698 frames a second, 14 MB; its time is the recording's time). It is the ViSoND
midimatrix (https://github.com/Smear-Lab/ViSoND) played note for note by a SoundFont player.

**Open it:** https://mattsmear.github.io/browser_visond_SC/ in Chrome or Firefox, and press **Play**. The first Play downloads the instrument file (148 MB),
then plays.

## What is on the page

The top camera's video is at the top. The units, one row each, in two groups by depth: **sSC**, the superficial layers of the superior colliculus
(82 units, on top), and **dSC**, the deep layers (70 units), with a line between the groups. A unit is in sSC if its
depth in the lab's ephys file is 400 micrometers or less, and in dSC if it is 425 or more. Within a group,
units that fire alike sit together. Each unit's colors run from its own 5th percentile firing rate (lightest) to its
95th (darkest).

## What you see and hear

- The page opens with both groups shown and sounding: sSC on the Yamaha Grand Piano and dSC on the Dulcimer, 15 notes each,
  from octave 3. **Areas** (the viewer's word for a group of units) shows or hides either group, turns its
  sound on or off, and sets its instrument, the octave its notes start from and how many notes its units share
  (up to 36). **Max mean firing rate** leaves out the units above it, from the picture and the sound.
- **Play**, or the space bar: the picture scrolls under a line. **Speed** sets how fast, compared with real time.
  **Sound settings** changes volume, scale, key and how long the notes ring.
- Mouse wheel: zoom in time. Drag: move. Point at the picture to read it. Shift + drag chooses a loop, and **Save menu**
  saves it as video, sound or MIDI. **Help** tells the rest.
- The address holds your settings: copy it to send someone the same view.

## The data

152 units. The lab's file has 243; 77 that the lab labeled noise were left out, then 2 that fire under
0.1 spikes per second and 12 that have more than 5% of their intervals between spikes under
2 ms (the defaults of ViSoND's Kilosort builder). 800,434 spikes; the 182 that fall before time 0 are left out.
Each spike is drawn and played; nothing else is filtered.

## What is here

- `index.html` and the `.js` files: the viewer from SteinmetzLab/rasterViewer
  (https://github.com/SteinmetzLab/rasterViewer, forked at https://github.com/MattSmear/rasterViewer
  with its author's blessing), changed to draw and play ViSoND data (`visond_mode.js`, `visond_player.js`, edits to
  `viewer.js` and `traces.js`). That repository has no license file.
- `data/`: the session, in the viewer's file format (spike times, one row per unit), and `player.json` (the groups,
  instruments and pitches).
- `video/`: the top camera's video, shown above the units; its frame times are the lab's timestamp file's, and it starts at time 0 of the spikes.
- `soundfont/`: **FluidR3_GM** by Frank Wen, MIT license (`soundfont/FluidR3_GM-copyright.txt`).
  The file is stored in 4 parts because GitHub refuses files over 100 MB. The page joins
  them and checks the length and the SHA-256 (`74594e8f4250680adf590507a306655a299935343583256f3b722c48a1bc1cb0`) before using it.
- `vendor/`: the player, copied unchanged from npm: spessasynth_lib and spessasynth_core
  (Apache-2.0), stb-vorbis (Apache-2.0), fflate (MIT). The Save menu writes video with mediabunny (MPL-2.0), unchanged too.
  Versions and checksums: `vendor/SOURCES.txt`.

No license has been chosen yet for the changes made in this repository.

## Drum sounds

The drum sounds are samples of a real Roland TR-808 Rhythm Composer: *Roland TR-808 Rhythm Composer Sound Sample Set 1.0.0* (1994) by
Michael Fischer (Technopolis), 116 sounds recorded from the machine, 16 bits, 44.1 kHz. They are in the TidalCycles repository
https://github.com/tidalcycles/sounds-tr808-fischer, whose LICENSE file is CC0 1.0. `data/drum_samples.sf2` holds them; the page's **Sound settings** offers them under Drums.
