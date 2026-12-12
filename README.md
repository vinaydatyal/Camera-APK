# VlogCam

A personal Android camera app for photos, videos, and **dual-camera / vlog recording**:
the front and rear cameras record at the same time into a single video.

## Features

**Dual / Vlog mode**
- Both cameras recorded at once into one MP4, with sound
- Layouts: **Picture-in-picture**, **Side by side**, **Top / bottom**, **Split card** and **Cutout**
  - **Split card**: both cameras shown whole, side by side, over a smooth blurred background
  - **Rear camera only**: one camera with all the ride features (overlay, mic choice, wind filter, ride mode);
    Swap switches to the front camera. Also works on phones that can't run two cameras at once.
  - **Cutout**: you, cut out of the selfie camera (on-device ML Kit segmentation), placed over the rear view.
    Move the person left/centre/right and choose small/medium/large
- Frame shape: Auto (9:16 portrait / 16:9 landscape), 9:16, 4:5, 1:1 or 16:9
- **Fill** (crop each camera to its area) or **Fit** (whole picture, no crop, over a blurred background)
- Starts on the widest lens (e.g. 0.5x ultra-wide) for travel and bike vlogs
- Tip: Side by side + 1:1 or 4:5 frame keeps almost all of both cameras with Fill
- Picture-in-picture: move the inset to any corner, 3 sizes, swap which camera is the main one
- Change layout, move the inset or swap cameras live, even while recording
- Zoom each camera separately (the "Zoom: Rear/Front" button picks which one)
- Stabilization (when the phone supports it), 720p / 1080p
- Long recordings are split seamlessly into ~10-minute files (no gap), so nothing is lost if the phone dies
- Dual snapshot button for still photos of the combined view (also works while recording)
- The preview shows exactly what gets recorded

**Photo & Video modes**
- Pinch to zoom, zoom slider and quick zoom buttons (0.5x ultra-wide if your phone has one, 1x, 2x, 5x…)
- Tap to focus and meter, double-tap to switch cameras
- Flash (off/auto/on) for photos, torch for video
- Video and preview stabilization
- 4K / 1080p / 720p video (whatever your phone supports), pause and resume recording
- Night / HDR / Portrait / Retouch photo modes when the phone's manufacturer provides them
- Exposure compensation, rule-of-thirds grid, 3s / 10s self-timer, mirrored selfies
- Volume buttons act as the shutter
- Works in portrait and landscape and follows the phone's auto-rotate setting

**On the bike**
- **Buttons:** the phone's volume buttons (or a cheap Bluetooth selfie shutter) work as the shutter.
  Headset/intercom buttons are deliberately not used, so they keep controlling your music.
- **Ride mode** (🏍 Ride button in the top bar — one tap on/off, yellow = on): 8 seconds after recording starts the screen goes black
  to save battery and heat, while recording continues. Tap once to wake.
- **Heat, battery and storage protection:** a red banner warns when the phone is getting hot, battery is
  15% or less, or storage is low (with warning beeps while recording). Dual recordings start at 720p
  if the phone is already very hot. If the phone overheats, battery drops to 4%, or storage is nearly
  full, recording stops and the video is saved safely.

**Sound & ride data**
- **🎙 Mic choice** (Dual/Vlog mode): phone mic, USB-C mic, wired mic or a **Bluetooth helmet/headset mic**.
  Bluetooth mics record at call quality (16 kHz), which is clear for speech.
- **🌬 Wind filter** (Video and Dual): Light or Strong. Right after a recording stops, the audio is cleaned
  in the background (low-frequency wind rumble removed) and the file is updated; the video isn't re-encoded.
  A foam/fur windscreen or helmet mic still helps the most.
- **📍 Speed overlay** (Dual/Vlog mode): live GPS speed (km/h), trip distance for the current recording,
  time and place name, burned into the video, preview and snapshots. Move it to any corner.

**Fast-forward (time-lapse) while riding**
- While recording, tap **⏩** at the start of a boring stretch, and again at the end
  (the phone vibrates: triple buzz = on, long buzz = off).
- When you stop, the app saves a second copy where those stretches play fast (4x/8x/16x/32x, set in
  ⚙ Settings → Ride) with quieter sound. The original recording is kept.

**Sharp motion (⚙ Settings → Camera)**
- Fights the smear from handlebar/road vibration: keeps the shutter at 1/250 s and locks 30 fps,
  raising ISO to keep brightness (night video gets grainier but sharper).
- Android 16+ phones with shutter-priority exposure use it natively; otherwise Vlog/Dual mode runs its
  own exposure control, and Video mode gets the 30 fps lock.
- A vibration-damping phone mount is still the biggest single improvement.

**Horizon levelling (⚙ Settings → Ride → Horizon, Dual/Vlog mode, road camera only)**
- **Level mount:** gently straightens a crooked mount and slow rolls (up to 8°).
- **Lock horizon:** faster correction for bumps and small tilts (up to 15°).
- The road image is rotated back using the phone's motion sensors and zoomed just enough to hide the
  corners (about 15% at 5°). Full corner leans (20–40°) aren't corrected.

**Motion blur (⚙ Settings → Ride)**
- **Fast-forward motion blur** (on by default): in the sped-up copy, frames inside fast parts are blended
  together so skipped moments become smooth motion streaks (a real hyperlapse look) instead of jumps.
  Output stays at 30 fps.
- **Speed blur effect** (Off / Subtle / Strong, Dual/Vlog mode): a live radial "speed lines" blur at the
  edges of the road camera that grows with GPS speed (none below 15 km/h, full at 90 km/h). The centre stays sharp.

**Floating window (⚙ Settings → Ride → Floating window when you leave)**
- When you leave VlogCam (Home button, swipe, or opening Maps), it shrinks into a small floating
  picture-in-picture window and **keeps recording**. Drag it anywhere; tap it to go back.
- The window has its own buttons: **Stop** and **⏩ fast-forward** while recording, **● Record** otherwise.
- Swiping the window away stops and saves the recording.
- Options: Off, While recording (default), Always (in Video and Dual/Vlog modes).

**Wider view (⚙ Settings → Dual / Vlog → Wide view, on by default)**
- Dual/Vlog uses the cameras' full 4:3 sensor instead of a 16:9 crop, so 1:1, 4:5 and Fit layouts
  show noticeably more of the scene (9:16 frames look the same). Falls back to 16:9 automatically if
  the phone can't do it with both cameras.
- On phones with more than one front or rear camera, the widest one is used.
- **⚙ Settings → 📷 Camera details** lists each camera's field of view, zoom range and dual support.

**Controls**
- Top bar: flash/torch, timer, stabilization, mic, **🏍 Ride mode**, and **⚙ Settings** (Camera, Dual/Vlog, Sound, Ride
  sections, plus a buttons & gestures cheat sheet).
- Dual/Vlog: **▦ Layout** opens a visual layout picker; the row shows only what applies to that layout.
- While recording, the left of the shutter shows **Pause** and **⏩ Fast-forward**.
- The zoom slider appears while zooming and hides itself after a few seconds.

**Edit & export (⇪ button)**
- **✂️ Trim:** preview the video, drag the two handles to choose the part to keep, preview the selection,
  and save a trimmed copy (fast: only the first moments are re-encoded; the original is kept).
- **🔗 Join ride parts:** pick the 10-minute parts of a ride; they're put in time order and joined into
  one video (copied without re-encoding when possible, so it's quick and lossless).
- After trimming or joining you can **Share** straight away or **Resize for…** a platform.

**Export for social media**
- Tap the **⇪** button next to the gallery thumbnail (or long-press the thumbnail)
- Pick the last capture or any photo/video from your gallery
- Choose a size: Instagram Reel/Story (9:16), Post 4:5 or 1:1; YouTube Video (16:9) or Shorts (9:16);
  Facebook Reel/Story (9:16), Feed 4:5 or landscape 16:9
- **Crop to fill** (no bars) or **Fit** (whole picture, black bars)
- The result is saved to `Movies/VlogCam/Exports` or `Pictures/VlogCam/Exports`, with a **Share** button to post it straight away

Photos are saved to `Pictures/VlogCam`, videos to `Movies/VlogCam`, so they show up in your gallery.

## Install on your phone

1. Open the repository's **Releases** page on your phone and find **VlogCam – latest build**.
2. Download `VlogCam.apk` and open it.
3. If Android asks, allow your browser or file manager to install unknown apps.

Each push to the repository rebuilds the APK automatically (see the **Actions** tab).

### Updates inside the app

When a newer build is published, a yellow **"New version available · Tap to update"** banner
appears on the camera screen. Tap it to download the update and confirm Android's install prompt.
The first time, Android asks you to allow VlogCam to install apps. The app checks when it opens
and again every 10 minutes while it's open.

## Requirements

- Android 8.0 or newer for photo and video.
- Dual mode needs **Android 11 or newer** and a phone whose maker lets apps use two cameras at once.
  Most recent Pixel and Samsung Galaxy phones support it, and many mid-range phones do too. On an unsupported phone the app says so and switches to normal video.

## Building yourself

You need JDK 17 and the Android SDK, then run:

```
./gradlew assembleRelease
```

Built with Kotlin and CameraX (Dual concurrent camera with composition).

Note: the signing keystore (`app/vlogcam.keystore`) is committed on purpose so every build can update the installed app. It's fine for a personal sideloaded app, but don't use it to publish to the Play Store.
