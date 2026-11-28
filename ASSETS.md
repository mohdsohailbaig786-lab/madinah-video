# Madinah video — asset and rights register
Checked 28 November 2026. No background music, percussion or ambient SFX are bundled.

## Background
- Bundled file: assets/madinah-night.jpg, 900 × 1600 portrait.
- Copied from the owner's public image-library: https://mohdsohailbaig786-lab.github.io/image-library/assets/purani/photo-19a80ef0.jpg
- Original library label: Purani image 19 — Raat ka sabz gumbad.
- Source repository: https://github.com/mohdsohailbaig786-lab/image-library
- Rights basis: owner expressly supplied this curated image as copyright-free and instructed reuse. **No independent CC/public-domain license document was available in the library. This is owner-provided permission/assertion, not a verified CC or PD grant.** The library itself warns that supplied-image licenses have not been independently verified. No external Madinah image was substituted.
- Treatment: canvas dark green cinematic grade, modest crop/slow zoom, subtle light particles. Original scene has no prominent faces. No figures of the Prophet or Sahaba are depicted. The image is a stylized illustration, not verified documentary photography.
- Alternative viewed: Purani image 16 — Gumbad par sunehri roshni, 900 × 1600, sunset lighting. Night image chosen for dignified framing and open caption space.

## Audio — SILENT PLACEHOLDER, no recording bundled
The reference labels its sound Atif Aslam — Main Sadqay Ya Rasool Allah. A free commercial reuse license for that recording was not established, so it was NOT copied.
No suitable freely licensed, instrument-free Sunni Madinah naat was verified in the inspected sources. This does not mean none exists. No copyrighted substitute, hamd or adhan has been silently used.
Checked routes:
- https://archive.org/search?query=naat+AND+licenseurl%3A%22creativecommons.org%22 (zero metadata results for this particular query)
- https://commons.wikimedia.org/wiki/Category:Naat (one vocal nasheed audio candidate, not established as the requested Madinah naat)
- https://commons.wikimedia.org/wiki/File:Jawad_Syed_-_Alhamdulilah_(Vocal_Only_Nasheed).flac (not selected; relevant licensing/content not settled)
- https://nasheed.lomeyo.com/ (three candidates shown: Dua Mango, The Adhan, HAMD; did not establish the requested naat, and content checks were software-only)

Supply a recording with explicit reuse permission, vocals only and no instruments, as **naat.mp3 in the repository root**. Auto-detection also tries naat.ogg, naat.opus and naat.m4a. Or choose an audio file locally in the page (audio/* including .opus). Local files stay in the browser and are not uploaded.
Add the recording's title, reciter, rights holder, source URL, exact license/version, attribution and modifications here before distribution. A recording and its underlying poem may have separate rights. Do not assume a free-download label means free reuse.

## Captions and timing
All captions live in the single marked CONFIG block at the top of the script in index.html. Fields: start, end (seconds), text, style (ur/ar/roman), roman; duration and captionDelay in the same config.
The 28-second timeline uses standard placeholder pacing. Text is original short devotional phrases plus traditional salawat, not a transcription of the reference or any supplied performance. **Adding audio does not transcribe or synchronize lyrics: replace the captions AND retune every timing to the actual recording.** Positive sync nudge delays captions.
The name of the Prophet is paired visibly with the full honorific Sallallahu Alaihi Wasallam. No Sahaba names appear. Shaped Arabic/Urdu phrases are kept intact; no letter-by-letter fragmentation.

## Fonts — requested Google Fonts CDN exception
Only fonts load from a CDN; image and any future auto-detected audio are local. System fallbacks remain available offline. All three upstream OFL files were checked and state SIL Open Font License 1.1:
- Noto Nastaliq Urdu — Copyright 2022 The Noto Project Authors: https://github.com/google/fonts/blob/main/ofl/notonastaliqurdu/OFL.txt
- Amiri — Copyright 2010–2022 The Amiri Project Authors: https://github.com/google/fonts/blob/main/ofl/amiri/OFL.txt
- Inter — Copyright 2020 The Inter Project Authors: https://github.com/google/fonts/blob/main/ofl/inter/OFL.txt
CDN CSS: https://fonts.googleapis.com/css2?family=Amiri:wght@400;700&family=Inter:wght@400;600;700&family=Noto+Nastaliq+Urdu:wght@400;600;700&display=swap
The fonts are not modified or resold. This register preserves author credits and links to complete licenses; CDN supplies the font files. Font licenses do not license unrelated visual/audio assets.

## Reference and implementation
- Exact reel: https://www.instagram.com/reel/De1IjkvR6wH/?hvrq=MTAzNnpsd2t4MTR6eg==
- Canonical/embed were also checked logged out. Dismissible signup overlay, not a hard login wall. Metadata identifies the audio; video element reports 1080 × 1920 and 35.066666 seconds. Playback advanced but the browser rendered the video black. Actual background, font choices, timing, transitions and instrumentation remain unverified. This is an original green/gold cinematic interpretation, not an exact reconstruction.
- Read-only technical reference: https://github.com/mohdsohailbaig786-lab/arabia-video/blob/main/index.html
- No build step, APIs, keys or server uploads. canvas.captureStream + MediaRecorder; chosen audio passes through MediaStreamAudioDestinationNode. MP4 preferred, WebM fallback. Exports take real time; tab must remain visible. 720 × 1280 or 540 × 960, 24 fps target. Redmi 8 performance is untested.
- Synthetic audio may be used ONLY during export verification. It is not a naat, not bundled, not a default soundtrack.
