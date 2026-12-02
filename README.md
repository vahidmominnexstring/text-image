# Name Portrait

Upload a photo or video, type a name, and it is redrawn using only the letters of
that name. Everything runs in the browser. Nothing is uploaded.

## Features

| Feature | Photo | Video |
|---|---|---|
| **Input** | JPG, PNG or WebP, up to 10 MB | MP4, WebM or MOV, up to 100 MB and 10 minutes |
| **Letter size** | 4 to 20px | 6 to 20px (4px is too slow for live frames) |
| **Color mode, background, brightness effect, contrast** | Yes | Yes, on every frame |
| **Loops: Ripple, Shimmer, Breathing text, Candle flicker, Heartbeat pulse** | Loop over the portrait | Loop over the playing video |
| **Assemble, Typewriter, Name reveal, Rain, Burst, Spiral, Slide in, Sparkle, Ink bloom, Petal drift, Shadow emerge, Ember burn-in, VHS rewind, Decode cascade, Hologram flicker, Pixel sort melt, Name orbit, Magnetic snap, Mirror shatter** | Play once | Intro on the first frame, then the video continues |
| **Hover: Push away, Pull in, Swirl, Wave, Magnify, Glow** | Yes | Yes, in the preview |
| **Playback** | Play/Pause, Replay, speed | Play/Pause, Replay, seek bar, Mute, animation speed |
| **Trim** | No | Start and end, up to 60 seconds at a time |
| **Export time** | No | Estimated before, remaining during |
| **Download PNG** | `<name>-portrait.png` | `nameportrait-<name>.png`, the frame on screen |
| **Download video** | `<name>-portrait.mp4` or `.webm`, one animation cycle | `nameportrait-<name>.mp4` or `.webm`, the trimmed part with sound |

## Run it

```bash
npm install
npm run dev     # http://localhost:3000
npm run build   # production build
```

## How it works

1. The photo is decoded, scaled so its longest side is 1200px, and the original
   is released.
2. `app/lib/renderPortrait.ts` reads the pixels once and splits them into cells.
   Each cell is `letterSize` tall and `letterSize * 0.65` wide.
3. Each cell averages its pixels, applies contrast and takes the next letter of
   the name. The cells are kept in an array, and the still image is drawn from
   it in short slices so the page does not freeze.
4. `app/lib/animatePortrait.ts` draws every letter into a sprite sheet once,
   then animates by copying sprites. No pixels are read during animation.
   `app/lib/spriteBatch.ts` does the copying with WebGL2, or 2D canvas without it.
5. Above 15,000 letters, Fly-in animations use a coarser grid and blend
   into full detail at the end. Ripple and Shimmer light a share of the letters
   over the full-detail image.
6. `app/lib/effects.ts` holds the cinematic animations (Ink bloom onward).
   Reveals place each letter; loops light or scale the finished picture.
7. `app/components/NamePortrait.tsx` holds the controls, and
   `app/lib/savedSettings.ts` remembers them in this browser (not the name or file).

### Video

1. `app/lib/loadMedia.ts` tells photos from videos and checks their limits.
2. `app/lib/videoPortrait.ts` shrinks each frame to the letter grid. In the
   preview, `app/lib/gpuLetters.ts` colors and draws the letters on the graphics
   card without reading pixels back. Export, and browsers without WebGL2, read
   the colors and draw tinted sprites through `spriteBatch.ts`. Both look the same.
3. `app/lib/videoPlayer.ts` runs the preview with `requestVideoFrameCallback`,
   or `requestAnimationFrame` where that is missing.
4. `app/lib/exportVideo.ts` reads every frame in order, going back for any the
   browser skips, and encodes it with WebCodecs. It gets frame times from the
   file through `app/lib/readTimes.ts` and checks that each frame drawn is the
   right one. Photo animations are encoded here too.
5. `app/lib/muxVideo.ts` packs the result as MP4, or WebM when the browser's
   MediaRecorder does not offer MP4.

## Good to know

- The preview and PNG are 1200px on the longest side, multiplied by the screen's
  pixel ratio (up to 2x). Video is recorded at 1200px.
- In Single color mode, letter opacity carries the shading.
- Brightness effect makes dark areas larger and bolder. It reads best on the
  light background.
- Photo animations are exported frame by frame at 30 fps, so their length never
  varies. MP4 needs an H.264 encoder, otherwise they are WebM. Browsers without
  WebCodecs still record WebM in real time.
- Video export needs WebCodecs. Sound is re-encoded (AAC or Opus, stereo, 48 kHz),
  and an intro adds silence at the start. Surround sound is mixed to stereo, and
  turned down if it would clip.
- Uneven frame rates are kept. Where a picture holds still for long, it is
  repeated so that animations stay smooth.
- Export continues in a hidden tab, slower. If the browser stops updating video
  there, it pauses and says so until the tab is visible.
- Rotated clips work. HEVC works where the browser can decode it.
- Video preview and export are 1200px on the longest side.
- With "reduce motion" on in the system settings, the animation starts at None.
