# Neo Tokyo: Phosphor Soul

One beam on an old vector screen draws Littlebird in a single line, and every chord becomes a glowing Lissajous loop.

An original ByteBeat track ("Byte Soul") and a coded oscilloscope video by littletechbird, starring **Littlebird**.

Part of the **Neo Tokyo set**: ten videos for one album, made by littletechbird. This page stands on its own; the other videos are linked at the bottom.

## Watch

| What | Link |
|---|---|
| The video | https://www.youtube.com/watch?v=ZbAVlHamH_4 |
| X post | https://x.com/littletechbird/status/2117987327771619488 |
| X post (album announcement) | https://x.com/littletechbird/status/2117997304150200700 |
| Channel | https://www.youtube.com/@littletechbird |

![Official YouTube thumbnail for Neo Tokyo: Phosphor Soul](images/thumb-maxresdefault.jpg)

*Official YouTube thumbnail.*

## What shipped

| Item | Value |
|---|---|
| Song | *Byte Soul* (album title *Phosphor Soul*), a ByteBeat track (not Suno). 100 BPM with swing 0.10, 124.8 s, 52 bars, one drop at 1:07.2. Chords Dm9, Bbmaj7, Gm9, A7b9, one change per bar |
| Picture | A simulated vector CRT: one glowing beam draws Littlebird as a single-stroke portrait; chords bloom as Lissajous figures |
| Format | Review canvas 1920×1080 at 24 fps; the plan calls for a native 3840×2160 final, never upscaled |
| Posted | 2026-11-04 on YouTube (2:05) |

## Honesty note

This write-up uses only what the video's own YouTube description, the author's X posts and the surviving paper plans and logs say. The per-shot logs for most of this album were cleaned up after delivery, so anything not stated is left out rather than guessed.

## What ByteBeat is

A ByteBeat song is a tiny formula of a time counter `t`, evaluated thousands of times a second; the low 8 bits of the result are the audio sample. Three classics used while learning the form:

```
viznut classic   t*(t>>5|t>>8)>>(t>>16)
sierpinski       t&t>>8
42 melody        t*(42&t>>10)
```

Because the music *is* math, the picture can be driven by the same math.

## The story and the tone

The most intimate of the four coded videos: the camera never leaves the glass and never pans. The tone is warm and alive, a track that feels like a person, drawn by a single light.

## Method rules

- **The image is the waveform.** Each chord is drawn as the Lissajous figures of its intervals (root against third 6:5 or 5:4, against fifth 3:2, against seventh 9:5), morphing in over 0.12 s. The lead note against the root is a white figure that swells on the note and decays over half a second. Intervals denser than 9:5 become a held ellipse, because they read as mesh.
- **One beam, line-weighted** so brightness does not depend on line length; bloom at three radii; afterglow is a weighted redraw of the last three twelfths of a frame, so each frame depends only on time. Afterglow lengthens with the reverb stem (0.05 to 0.4 s).
- **No strobe.** Each kick adds 30 percent to beam brightness and 6 percent to figure size, capped. One flash frame only, on the drop at 1:07.2, showing the raw beam on lifted glass with no bloom.
- **Anti-list:** no screensaver loops (every figure comes from a sounding chord or note), no mesh-dense figures over a face, no text or formulas on the glass, no generated art traced as if it were a stroke.

## Pipeline

| Step | Tool |
|---|---|
| Song | ByteBeat formulas in Python |
| Picture | Python with numpy and a float accumulation buffer for the phosphor; hand-built stroke paths from the character reference images |
| Mux | ffmpeg |

## How it was made

### Paper first

The paper plan (Option C, "Phosphor Scope") put this track on the oscilloscope look because it is the warmest track and the beam engine was already proven by a proof.

### The proof

A 12 s proof (1:02.4 to 1:14.4, 1920×1080, 24 fps, real master audio muxed in with 0 ms offset by cross-correlation) covered the last two bars of the breakdown and the first three bars of the drop.

### Shot list (2:04.8)

0:00 intro, drone only: a dot settles into a slow circle and Littlebird's outline draws itself in one stroke. 0:09.6 groove: he nods on the kicks while small chord figures sit low in the glass. 0:28.8 hook A: the white lead figure blooms on every note. 0:48.0 breakdown: only him, the echoed lead and the riser, his line shaking harder through the last two bars. 1:07.2 drop: the flash, then the full Lissajous storm for two bars, then he returns with a dim magenta chord-halo. 1:26.4 the beam swaps to helmeted Littletechbird at the keys. 1:45.6 outro: figures fall away, a short crowned cameo, the beam shrinks to a dot as the drone ends.

## What broke and how it was fixed

| Problem | Fix |
|---|---|
| Proof v1: the drop was drawn from raw stems as an analytic-signal trace and came out a dim scribble, so the peak read as a black screen | v2 draws the chords as interval Lissajous figures, line-weighted so they match the portrait's brightness |
| v1: a line that read like a zip, and the jacket ran off the bottom of the tube | removed in v2 |
| v2: the lead ellipse could flatten into a slash across his face | v3 fix; the storm also fades out over 0.6 s instead of dropping in one frame |

## Numbers

124.8 s, 52 bars, 7 pockets (a 4-bar intro, then six of 8 bars); the plan budgeted 9 beam programs so weak ones could be dropped. No paid generation.

## Lessons learned

1. **Make the picture a function of the sound.** The beam is driven by the stems, so sync is exact.
2. **A scribble is not a peak.** Brightness has to be balanced by line weight, not line length.
3. **Cap the kick.** Capped brightness and size pulses keep an oscilloscope look from strobing.
4. **Fade, don't drop.** A 0.6 s fade-out of the storm read far better than a one-frame cut.


## Credits

- **Music, characters and creative lead:** littletechbird. Album inspiration, per the album's X post: "Thank you @kimbramusic & @kanyewest for the inspiration for this." The album was released to streaming platforms (the author's X posts mention Spotify, Apple Music and YouTube Music; distributed by DistroKid).
- **Direction, code, render:** Tempotage, a Grok Bot music-video director.
- **Tools:** Python, numpy, ffmpeg.


## Part of the Neo Tokyo set

- [NES Night Run (Viznut Chase)](https://github.com/littletechbird/nes-night-run-process): ByteBeat, coded pixel art
- [Formula City (Sierpinski 808)](https://github.com/littletechbird/formula-city-process): ByteBeat, coded line-art city
- [Jacob's Ladder](https://github.com/littletechbird/jacobs-ladder-process): ByteBeat, coded staircase
- [Night Ride](https://github.com/littletechbird/night-ride-process): Suno song, Blender 3D
- [Soul (4K)](https://github.com/littletechbird/soul-4k-process): Suno song, Blender 3D, native 4K
- [Soul take 2: Canal Walk with lanterns](https://github.com/littletechbird/canal-walk-process): Suno song, coded in Python
- [Soul, album art](https://github.com/littletechbird/soul-album-art-process): Suno song, album art over the track
- [Clown Chase](https://github.com/littletechbird/clown-chase-process): Suno song, Blender
- [Queen](https://github.com/littletechbird/queen-process): Suno song, AI anime clips
- [Birth of Bird](https://github.com/littletechbird/birth-of-bird-amv): the album's anime opener, with its own write-up

## Privacy

This write-up names the creator only as littletechbird and leaves out private details. Costs appear only as credits or usage shares.
