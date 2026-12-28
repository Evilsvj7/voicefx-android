# VoiceFX · User Manual

I built this thing myself. The idea was simple: your phone already has a microphone, a decoder and plenty of horsepower — so why does changing your voice still require uploading it to somebody's server and paying for a subscription? So this app never touches the network. Your recordings, the videos you import, the files it writes — all of it stays on your phone.

The code is hand-written, no third-party audio framework, no cloud service. If you don't believe me, the source is in this repository.

- Version: v3.1 (versionCode 22)
- Package: `com.gaisound.voicefx`
- Requires: Android 7.0+
- Language: follows the system, Chinese / English only (hard-coded strings, no translation API)

---

## 1. What this actually is

Most "voice changers" hand you a handful of fixed switches — chipmunk, monster, robot — one tap and done. That's not what I wanted.

I wanted to take the sound apart, lay it out flat, and let you decide which part to bend:

```
Record / Import (audio or video) → Processor (112 parameters, 23 presets) → export 6 formats → Byte Workshop (edit raw bytes) → Key lock
```

The processor shapes something that still sounds like a voice. The byte workshop rips the physical structure apart and doesn't care whether it sounds human at all. The two feed each other: bytes decoded in the workshop go back to the processor, WAVs exported there get torn apart again.

---

## 2. First run

1. Tap Record, grant microphone access, start talking (up to 5 minutes, tap again to stop).
2. The take opens in the processor; Reset is in the top bar whenever you want it.
3. To keep a file, tap Save → pick format / sample rate / channels → name it → save.
4. Everything the app creates lands in the work folder (default `/Internal storage/修改声音`), visible and re-editable from "Work folder ›".

Don't feel like recording? Skip ahead — the next section is for people who already have a file.

---

## 3. The tutorial (v3.1)

The first time you open the app, a nine-screen tutorial plays by itself:

1. What this thing does
2. Getting sound in (record / import / Open with / Share)
3. The processor's 18 pages and the jump chips
4. **Hands-on**: drag a slider
5. **Hands-on**: drag the preview seek bar, and play a synthesized beat
6. **Hands-on**: push Volume from 0 to 200 and watch the waveform flatten into a brick
7. Saving, and the work folder
8. The byte workshop and the key lock
9. Done

Skip is in the top right; skipping counts as seen, and it won't auto-play again. To replay, tap "Tutorial › (replay anytime)" on the main screen — as often as you like.

---

## 4. Bringing things in: audio, and now video (new in v2.8)

The "Import audio / video" button on the main screen opens the system file picker. It used to accept audio only; now video comes in too.

**Why was video blocked before?** Honestly, because of a safety lock I set too tight: imports only matched the audio family of extensions, everything else got turned away so nothing could break. But the truth is, half the sounds worth playing with sit inside videos — a concert clip, a line from a film, something you shot yourself. Those common extensions (`.mp4` `.mov` `.mkv` `.avi` `.3gp` `.webm` `.flv` and friends) simply couldn't get in. That's what changed.

**Three ways to get a file in, pick whichever is closest:**

1. "Import audio / video" on the main screen — the system picker, and it **no longer filters by type**, so every file shows up. MT Manager, any file manager and the stock Files app can now actually find your videos. The old MIME filter meant each app did its own thing and videos silently vanished from the list.
2. In **MT Manager** (or any file manager): long-press a file → Open with → VoiceFX. Unknown extensions (MT reports them as `application/octet-stream`) are accepted too — it's not picky.
3. From the **gallery / album / WeChat**: Share → VoiceFX. A shared video goes straight through the audio-track path.

**What happens to a video?** No transcoding, no copying the whole thing around. The system extractor skips the video track, finds the audio track, and hands it to the system decoder as plain PCM — the video gets stripped down to sound, and the picture is thrown away.

- **5 minutes at most**: anything longer, only the first 5 minutes are read. That's deliberate — decoding a two-hour video makes you think the phone has died.
- **Not copied first**: even a huge original is read straight through the file handle, so nothing has to be duplicated before decoding.
- **Straight into the processor**: no second tap needed. When decoding finishes it opens the processor and tells you the audio track was pulled out, or that only the first 5 minutes were taken.
- **The original is untouched**: import copies it into the cache to read, and the output is saved as `name_edited`.
- A video with no audio track (a silent screen recording, say) tells you "this file has no audio" instead of handing you an empty file.

Audio and video files in the work folder open straight into editing, and `.vfxlock` files open straight into the workshop.

---

## 5. Processor: using 112 parameters

Parameters sit on 18 pages — swipe or tap a tab, no endless scrolling:

Basic / Destroy / Electronic / Frequency / Timbre / Space / Chorus / Flanger / Harmony / Rhythm / Vocal / Noise / Tear / Extreme / Spectral / Time / Dynamics / Weird

**Each page is grouped by purpose (v3.1)**

A dozen sliders in one run is tiring, so every page is cut into groups — Tear is "block cutting / freeze·grains / jitter·smear", Extreme is "clip·fold / scream·subharmonic / bias·square". A row of jump chips at the top of the page takes you straight to a group.

**Volume: silence to a brick wall (v3.1)**

Volume is now the first slider on the first page, 0–200%:

- **0%**: everything zeroed out — total silence, flat waveform;
- **100%**: as-is;
- **above 100%**: hard clipping. At 200% it's roughly +24 dB then clipped to ±1, so the waveform flattens into one solid square wave — the "purple wall", which sounds like mush.

Volume is the last stage of the chain, so exports are clipped too, not just the preview.

- **Torture level** on top scales every parameter up or down at once. Can't be bothered to tune? Drag that.
- **23 presets**, from "Destroy This Audio" (the whole clip becomes noise) to "Double Voice". Apply one, then tweak.
- **🎲 Random one**: roll a random set of parameters and hope for the best.
- **▶ Preview**: listen while adjusting.
- **Script**: my own sound-instruction interpreter (not Python, cannot run arbitrary code). One instruction per line, it only changes sound parameters — no file access, no network.

**Preview: drag anywhere, listen from there (v3.0)**

- There's a **seek bar** under the waveform now. Drag it to 00:29 and playback starts at 29 seconds — no more tapping Preview and waiting for it to start over.
- Dragging **while it's playing** jumps straight to the new spot, no stop-and-retap.
- The processed result is **cached**: change nothing and scrubbing/replaying is instant; change a parameter and it recomputes once (shows "处理中…").
- The label on the right shows `current / total`, and a white playhead line rides along the waveform.
- Preview now plays the **whole clip** (it used to play only the first few dozen seconds), so you can actually judge the damage.

**Why the waveform used to look like a brick wall (also fixed in v3.0)**

Bar heights were "peak × 1.6, clamped to 1", so any loud, already-clipped track pinned every peak at full scale and the whole thing turned into one purple block — no beats, no gaps. It now uses **RMS (perceived loudness)** per column, mapped relatively so the loudest column is 0 dB and the scale reaches 45 dB down. Beats, gaps and fades are visible again.

Six export formats: WAV 16bit / 24bit / 32bit float / 8bit, raw PCM, M4A. Seven sample rates, mono or stereo.

---

## 6. Byte Workshop (since v2.3)

Open it from the "Bytes" button in the processor. Here you edit bytes, not parameters — the processor is makeup, this is surgery on the bones.

- **Container detection**: WAV / MP3 / M4A / OGG / FLAC / raw, each with a note about what breaks if you touch it.
- **7 views**: hex, decimal, binary, octal, characters, int16 samples, structure map (every WAV field with its offset, length and current value).
- **8 / 16 / 32 bytes per row**, and offsets accept `0x2C`, `44` or `2C`.
- **18 byte tricks**: total destruction, destroy header, zero the data, fill FF, invert bits, reverse data, shuffle samples, drop samples, duplicate samples, dither, fake sample rate, fake channels, fake bit depth, erase the second half, swap halves, collapse amplitude, overstate / understate the data length. One strength slider controls how far it goes.
- **Hand edit**: enter an offset plus hex bytes, e.g. `FF 7F` for the positive peak.
- **The original is never overwritten**: every change is saved as `name_binary.ext`.

---

## 7. Key lock (v2.5–v2.7)

The lock area sits at the bottom of the workshop, with two protection levels you switch in one tap:

**Normal**: the old standard container — the key stream or AES covers the whole file. Fast, opens on any phone.

**Advanced**: no more pretending, it goes straight at the bytes —
- a key-derived **permutation** scrambles every single byte, so the sample order is gone and the rhythm goes with it;
- then a stream cipher or AES-256-CTR layers on top, and it reads as pure noise;
- **8 key slots with only 1 real and 7 random decoys**, plus fake `VFXLOCK1` / `VFXLOCK2` / `RIFF` / `vfxL` headers and fake `key: / hint: / pin: / pass:` strings to bait anyone guessing keys or unpacking by hand;
- the original name, hint and length are sealed in the innermost layer, so only this app's decoder can reapply the same permutation and give the rhythm back;
- **no corruption, guaranteed**: fully reversible at the byte level and byte-identical after unlocking. It self-checks right after locking; if the result isn't identical it aborts and writes nothing.

Two more you'll probably use:

- **Whole-file lock**: file name, extension, key, hint and cipher are all yours to set. Any extension works (`.vfxlock` `.bin` `.dat` `.png`), the original name is stored inside and restored on unlock. No plaintext key is kept, only an 8-byte tag — a wrong key is reported as wrong without damaging anything.
- **Lock in place, WAV only** (normal level): the header stays valid and only the `data` chunk is encrypted, so other players still play it — as pure static. A `vfxL` chunk at the end holds the lock and only the right key reopens it. Want to verify? Play it in any system player.

---

## 8. Work folder and safety

- Default `/Internal storage/修改声音`, changeable (sub/folders allowed).
- **Only files it created are modified**: photos, documents and other apps' audio are listed as read-only and never deleted, overwritten or rewritten.
- The storage root, `/Android` and shared system folders (DCIM, Downloads, Ringtones…) are rejected as work folders — those are full of other people's files.
- No network permission is needed at all; audio never leaves the phone.

---

## 9. Language

The UI follows the system language: Chinese for Chinese systems, English for everything else. There's no language switch and no need for one — two hard-coded sets of strings, no network, no translation API. Which also means the UI never turns English because someone's translation service went down.

---

## 10. FAQ

**Why can't I see exported files in the gallery?**
Audio doesn't go to the gallery. Check "Work folder" or browse `/Internal storage/修改声音`.

**Why only 5 minutes from a video?**
Decoding a whole long video is slow and memory-hungry; five minutes is plenty for a round of effects. If you need a longer chunk, trim it first and import that.

**Where did the picture go?**
Thrown away. This app only cares about sound — it reads the audio track and nothing else, and the video frame data is never stored.

**I forgot the key.**
Then it's gone for good. Only a verification tag is kept, never the key — otherwise the lock would be pointless.

**Why did editing an MP3 break the whole file?**
MP3 is a chain of frames with no single header. For stability, export a 16-bit WAV from the processor first, then play in the workshop.

**I destroyed it too hard.**
Tap Reset in the top bar, or apply a gentler preset. The original file was never modified.

---

## 11. Changelog

| Version | Highlights |
| --- | --- |
| v1.0–1.3 | Recording, processor, 22 presets / 50 parameters, import, early script console |
| v2.1 | 6 export formats and 7 sample rates, a round of dead UI entry points cleared out |
| v2.2 | Parameters 50 → 112, new "Destroy This Audio" preset, many more script instructions |
| v2.3 | Byte Workshop: container detection, 18 byte tricks, hand editing |
| v2.4 | 7 views, 8/16/32 bytes per row, structure map, key lock |
| v2.5 | Lock any format with any extension, custom file names, AES-256, hints |
| v2.6 | Chinese/English following the system; `.vfxlock` unlocks from the work folder |
| v2.7 | Two lock levels: normal / **advanced (decoy slots + byte permutation + post-lock self-check)**, fully lossless |
| v2.8 | **Video files can be imported directly** — audio track only, 5 minutes max, opens in the processor when done; the importer now accepts common video extensions |
| v2.9 | Import is wide open: the picker no longer filters by type, and MT Manager / the gallery / any app can send files in via Open with or Share; decoding now reads the Uri directly, so big videos are never copied first |
| v3.0 | **Preview seek bar**: drag anywhere and listen from there, jumping live while playing; preview covers the whole clip and is cached; waveform switched to RMS + relative dB so loud tracks no longer look like a brick wall |
| v3.1 | **Volume 0–200%** (0 = silence, 200 = brick wall); each of the 18 pages is sub-grouped with jump chips; a **nine-screen tutorial** that auto-plays on first run, can be skipped, replayed anytime, with three hands-on steps |

---

## 12. What's in this version, and what the app does overall

**v2.8 does one thing: it lets video in.** Imports used to match audio extensions only, so `.mp4` `.mov` `.mkv` `.avi` `.3gp` `.webm` `.flv` — the videos everyone actually has — were all turned away. That lock was too tight. Now it's open: drop a video in, the system decoder pulls the audio track out as plain sound, the picture is discarded, at most 5 minutes are read, and the processor opens by itself once it's done, telling you how much was taken. The original video is never touched.

**The whole app, one line each:**

- **Record**: up to 5 minutes, straight into the processor when you stop.
- **Import**: audio and video (v2.8); video yields its audio track only, 5-minute cap; no type filter in the picker, and MT Manager / the gallery can push files in via Open with / Share (v2.9).
- **Processor**: 112 parameters across 18 pages, sub-grouped with jump chips, 23 presets, a "torture level" master slider, random roll, live preview with a seek bar (drag anywhere, v3.0); volume 0–200%, silence to brick wall (v3.1).
- **Tutorial**: nine screens, auto-plays on first launch, skippable, replayable, with three hands-on steps (v3.1).
- **Script console**: my own instruction interpreter — one line per instruction, changes sound only, no network, no file access.
- **Export**: 6 formats, 7 sample rates, mono/stereo, custom file name and extension.
- **Byte Workshop**: container detection, 7 views, 18 byte tricks, hand editing, original never overwritten.
- **Key lock**: normal / advanced; advanced does byte permutation + decoy slots + post-lock self-check, locks hard and still unlocks losslessly.
- **Work folder**: only touches files it created; fully offline, no network permission.
- **Bilingual**: follows the system language, two hand-written string sets.

---

## 13. License

The source is public: change it, build it, share it with friends.
**One rule: the package name `com.gaisound.voicefx` must not be changed.** Details in `说明.md`.
