# VoiceFX · User Manual

> **Where this stands (as of 2026-12-29):** the app stops here at its major versions — it is **not abandoned**.
> Nothing new gets added after **v3.22**, with one exception worth knowing about: **v3.23** is the same app with the two models pulled out of the package. The APK dropped from 128 MB to 17.9 MB, which is small enough to sit in the repository instead of behind a link that expires. The price is that Vocals only and Subtitles need you to drop the model files in yourself once - see "2b" below. **Small bugs do still get fixed**: tell me what broke or what feels wrong and I will patch it and ship a build the usual way.
> v3.22 was the last feature build, and it cleared out the three subtitle problems (text flashing between white and grey, lines disappearing after a few seconds, stale lines surviving a parameter change), so what you get is a finished, working app: record or import audio and video, the full processing bench, the clip bench, vocal isolation, subtitles that follow playback, export.
> If you want to keep poking at it, the source zip is in the repository, and the models and rebuild steps are written up in the last section of this manual. The toolchain is nothing exotic: JDK 17, Android SDK 34, and the two model files.

I wrote this by hand. The whole premise was a bit of a grumble: your phone already has a microphone, a decoder and plenty of CPU, so why should changing your voice mean uploading a file to somebody's server and paying monthly for it? So this app never asks for network permission. Your recordings, the videos you import, everything it writes — it all stays on the phone.

No third-party audio framework, no cloud back end. If that sounds like a claim, the source is right there in the repository.

- Version: v3.23 (versionCode 44, 17.9 MB APK)
- The two models no longer travel inside the package: drop them into the model folder once, per "2b"
- Package: `com.gaisound.voicefx`
- Runs on: Android 7.0 and up
- Language: follows the system — Chinese or English (strings are hard-coded, there is no translation service involved)

---

## 1. What this thing actually is

Most "voice changers" give you a row of fixed switches — chipmunk, monster, robot — one tap and that's the whole app. I didn't want that.

I wanted to pull the sound apart, lay the pieces out, and let you decide which one to bend:

```
Record / import (audio or video) → processor (112 parameters, 23 presets) → export in 6 formats → byte workshop (edit the raw bytes) → key lock
```

The processor reshapes something that still sounds like a voice. The byte workshop goes at the physical structure instead and couldn't care less whether the result sounds human. The two hand work back and forth: bytes you decode in the workshop go back into the processor, and WAVs you export there get torn apart again.

---

## 2. First time in

1. Hit Record, allow the microphone, start talking. Five minutes maximum; tap again to stop.
2. The take opens in the processor by itself. The Reset button is in the top bar whenever you want to start over.
3. To keep something, tap Save, choose format / sample rate / channels, give it a name, save.
4. Everything the app produces lands in the work folder (default `/Internal storage/修改声音`), and you can see and re-open all of it from "Work folder ›".

Not in the mood to record? Skip ahead — the next section is for people who already have a file on the phone.

---

## 2b. The two models are yours to drop in (since v3.23)

From this version the two models stay out of the APK. That is what took the package from 128 MB down to 17.9 MB, which is what makes it small enough to live in the repository. The trade: Vocals only and Subtitles each need a model file in place the first time you use them. Put it there once and it keeps working.

Both go into a `model` folder inside the work folder (default `/Internal storage/修改声音/模型` on a Chinese system, `/Internal storage/VoiceFX/model` on an English one - the app's dialog prints the exact path for you):

| What it is for | What to drop in | Size | Where it comes from |
| --- | --- | --- | --- |
| Vocals only (strip the background) | `uvr_vocals.onnx`, or the name it arrives with, `UVR-MDX-NET-Voc_FT.onnx` | 63.7 MB | `UVR-MDX-NET-Voc_FT.onnx` from UVR's model repository |
| Subtitles (speech to text) | `stt_cn.zip`, or the official `vosk-model-small-cn-0.22.zip`, or that zip's unzipped `vosk-model-small-cn-0.22` folder | 41.8 MB (66 MB unzipped) | Vosk's official `vosk-model-small-cn-0.22.zip` |

- No renaming needed. Tap Vocals only or Speech to text and it looks for it, renaming whatever it finds if the name is off.
- If it can't find it, it says so plainly: the dialog prints the folder it wants, full path included. Drop the file in, tap "I've put it there", and it works on the spot - no restart, no reinstall.
- The file has to be complete: under 40 MB for the vocal model and under 30 MB for the speech zip both count as missing.
- To check a download: the vocal model's SHA-256 is `534b2070fcc7df514b13ef660dc8cbb328679c2374d04354a5c42bb14ecce111`.
- With both in place, the app still never touches the network.

## 3. The tutorial: nineteen screens, one idea each (rewritten in v3.8, clip screen added in v3.14)

It plays once, on first launch. It is not a tour of the buttons; it is ordered by what you're trying to get done, and where a number helps, it gives you the real number:

| Screen | Subject | What you can use straight away |
|---|---|---|
| 1 | The whole trip is four steps | record or import, pick a preset and adjust, preview, export |
| 2 | Getting sound in | the three ways in, and what each one costs you |
| 3 | Recording | 15–20 cm from your mouth, out of the wind, five minutes max |
| 4 | Importing | per-row preview, first frame, length; Try it now button |
| 5 | Hands-on: sliders | they light up after you drag; new settings are recomputed, otherwise instant |
| 6 | Hands-on: the preview bar | drag two seconds back from a line to hear just that line |
| 7 | Hands-on: volume into a wall | what 0, 100, 150 and 200 actually do |
| 8 | Starting from a preset | pick the nearest of 23, then nudge two or three things |
| 9 | The Blast page | the real range of all 14 parameters; Try it now button |
| 10 | The 12 presets | the key values behind each one |
| 11 | Three checks before export | preview, format, name |
| 12 | The export dialog | six formats, seven rates, mono or stereo, your own name |
| 13 | The work folder | the `name_edited` convention; Try it now button |
| 14 | The byte workshop | 7 views, 18 byte tricks |
| 15 | The key lock | 8 slots, 1 real, 7 decoys, self-check |
| 16 | The algorithm console | reads RMS, peak, dominant frequency, brightness |
| 17 | Coming in from outside | Open with, Share, `.vfxlock` |
| 18 | When something goes wrong | five common messages and what they mean |

Skip is in the top right corner and counts as watched. Replay it any time from Tutorial on the main screen.

Screens 4, 9 and 13 have a Try it now button that jumps you straight to the screen being talked about.

---

## 4. Choosing a file: something is on screen immediately (v3.6)

Import audio / video no longer drops you into a video-only list that might be empty. What you get:

- A search box at the top, for when you know the name.
- Recent: video and audio mixed together, newest first, so the clip you recorded ten minutes ago is at the top — usually the very first row.
- Folder: walk down from internal storage, `Android/data` included, every corner reachable.
- System picker (top right): the familiar screen with Pictures / Audio / Video tabs and Gallery / Files / Huawei Music / MT on it. It opens with `*/*`, so none of those entries vanish.

**When every name looks the same**

Phone clips are all called something like `SVID_20261228_114106_1.mp4`, so the filename tells you nothing at all. Every row therefore gives you three things:

| Where | What | How you use it |
|---|---|---|
| Picture on the left | first frame of the video (embedded cover for audio; 🎵 if there is none) | recognise the shot at a glance |
| ▶ on the right | preview | plays that clip's sound; ■ stops it; one at a time |
| Start of the subtitle line | length `0:12`, then folder, time, size | filter by length first |

Names are no longer chopped in the middle any more — long ones wrap, so `114106` and `112814` stay readable.

**The chip row above the list (v3.13)**

Video and audio are always listed together now, and a scrollable row of chips sorts them by length:

| Chip | What it holds |
|---|---|
| All | everything, video and audio |
| Video / Audio | that type only, any length |
| Long video ≤5 min / Long audio ≤5 min | one to five minutes (longer clips stay out of this bucket — the processor only takes the first five minutes anyway) |
| Short video / Short audio | ten seconds to one minute |
| Few-second video / Few-second audio | ten seconds or less |

Tap a chip and only that bucket remains; tap All and the whole pile comes back. Long video first, then few-second video — your two-second scraps show up immediately instead of you scrolling through hundreds of `SVID_*` names.

**Twenty rows at a time (v3.13)**

No matter how many files turn up, the list hands out twenty rows to begin with. That's not me being stingy: dumping several hundred thumbnails on a phone at once really does choke it. Scroll to the bottom, the little circle on the last row turns once, and twenty more follow on after the ones you already have. Nothing appears twice.

The small line under the chips keeps saying "87 in total, 40 shown", so you can see how much is left.

**What happens to a video**: the audio track only, first 5 minutes (it tells you when it cut), and then the processor opens on its own.

**Three other ways in still work**: Open with from MT Manager or any file manager; Share from the gallery, WeChat or QQ; and opening a `.vfxlock` lands you in the byte workshop.

---

## 5. The processor: living with 112 parameters

The parameters live on 18 pages. Swipe, or tap a tab — there is no endless scrolling:

Basic / Destroy / Electronic / Frequency / Timbre / Space / Chorus / Flanger / Harmony / Rhythm / Vocal / Noise / Tear / Extreme / Spectral / Time / Dynamics / Weird

**Every page is grouped by purpose (v3.1)**

A dozen sliders in a row is exhausting, so each page is cut into groups — Tear is "block cutting / freeze·grains / jitter·smear", Extreme is "clip·fold / scream·subharmonic / bias·square". A row of jump chips at the top of the page takes you straight to a group.

**Volume: from silence to a brick wall (v3.1)**

Volume is now the first slider on the first page, 0–200%:

- **0%**: everything zeroed — dead silence, a flat line;
- **100%**: unchanged;
- **above 100%**: hard clipping. At 200% that's roughly +24 dB, clipped at ±1, so the waveform flattens into one solid block — the "purple wall", and it sounds like mush.

Volume is the last stage in the chain, so exports come out clipped too, not just the preview.

- **Torture level**, up at the top, scales every parameter up or down at once. Can't be bothered tuning? Just drag that one.
- **23 presets**, from "Destroy This Audio" (the whole clip turns to noise) to "Double Voice". Apply one, then adjust.
- **🎲 Random one**: rolls a random set of parameters and hopes for the best.
- **▶ Preview**: listen while you work.
- **Script**: my own little interpreter for sound instructions (not Python — it cannot run arbitrary code). One instruction per line, and it only touches sound parameters: no file access, no network.

**Preview: drag anywhere, listen from there (v3.0)**

- There's a **seek bar** under the waveform now. Drag it to 00:29 and playback starts at 29 seconds — no more tapping Preview and waiting for it to start from the beginning.
- Dragging **while it's playing** jumps straight to the new spot; no stop-then-tap.
- The processed result is **cached**: change nothing and scrubbing or replaying is instant; change a parameter and it recomputes once (you'll see "处理中…").
- The label on the right reads `current / total`, and a white playhead rides along the waveform.
- Preview now plays the **whole clip** (it used to stop after the first few dozen seconds), so you can actually judge the damage.

**Why the waveform used to look like a brick wall (also fixed in v3.0)**

Bar height was computed as "peak × 1.6, clamped at 1", so any loud, already-clipped track pinned every single bar at full scale and the whole thing became one purple block — no beats, no gaps, nothing. It now uses **RMS (perceived loudness)** per column, mapped relatively: the loudest column is 0 dB and the scale reaches 45 dB down. Beats, gaps and fades are visible again.

Export comes in six formats: WAV 16-bit / 24-bit / 32-bit float / 8-bit, raw PCM, M4A. Seven sample rates, mono or stereo.

---

**Subtitles: something to read while it plays (v3.21)**

There's a **Subtitles** block under the Algorithm card. It is not an effect and it never ends up in an export — it just gives your ears a pair of eyes: the stretch gets listened to once and turned into Chinese, and then the lines follow playback.

- **Speech to text**, top right of that block, is the switch. Nothing happens until you tap it; before that you see an empty box with a hint in it.
- The first tap unpacks the **listening model**: a 41.8 MB Chinese model (Vosk's `vosk-model-small-cn-0.22`, trained by other people). Since v3.23 it no longer ships inside the APK - drop the zip into the model folder as described in "2b", and tapping Speech to text unpacks it to `work folder/model/listening` in under a minute, **with no network**. It is small deliberately — a bigger model wouldn't fit through the repository upload limit and would eat your storage.
- Then it listens. The overlay shows how far along it is, and tapping cancels. The box shows the sentence it is still chewing on, so it never looks frozen.
- When it finishes, the box holds the lines: the one currently being spoken is the one on screen, with `Line 3 of 28 · 00:12 - 00:15` underneath. In the gaps the previous line stays put, dimmed, rather than blanking out.
- What it listens to is **the take your current settings produce**, not the raw source. Tap Speech to text after changing settings and it first renders the take with those settings, then listens to that. Destroyed beyond recognition, reversed, sped up, sliced — it hears that version; and if there's nothing left to hear, it says so instead of recycling the old lines.
- Change a parameter and the old lines are dropped on the spot: the box switches to "The parameters changed, so those lines no longer match this sound — tap Speech to text to listen again". No leftover text pretending to be current.
- The text keeps one colour: no more white mid-sentence and grey between sentences, and the gaps hold the previous line instead of blinking to nothing.
- It only listens. It doesn't alter the audio, it never enters an export, and this version can't write a subtitle file.

## 6. The Blast page: the processor's last page, not a second app (moved in v3.11)

It used to be a separate screen with its own entry, which was a mistake. Now it is page 19 of the processor, sitting after the eighteen, the final stage of the chain. No separate entry, no separate screen.

It never appears on the main screen: with no clip loaded, there's nothing to break.

**Off by default**

All eighteen items start neutral: gain 0 dB, drive 1x, bit depth 16, downsample 1x, comb feedback 0, everything else 0. Leave this page alone and the result is exactly what pages 1 to 18 produced — it doesn't quietly rewrite your sound the moment you open the processor.

To kill the whole stage, tap All off at the front of the preset row; it resets all eighteen at once instead of you dragging every slider back.

**Using it**

1. Record or import, open the processor.
2. Shape the sound on pages 1 to 18, or take a preset.
3. Swipe to the last page, Blast, and either tap a preset or push two or three sliders.
4. Preview — same button as everywhere, the whole chain including this stage.
5. Save, as usual.

**Eighteen parameters (0 means that stage is off)**

| Parameter | Range | What it does |
|---|---|---|
| Gain | -24 to +48 dB | pushes the level so the later stages have something to smash |
| Drive | 1 to 80x | tanh saturation; higher sounds like a blown amp |
| Bit depth | 1 to 16 | 16 is clean, lower adds quantisation grit |
| Downsample | 1 to 64x | sample and hold, a coarse staircase |
| Ring mod | 0 to 3000 Hz | metal and robot tones |
| Ring mix | 0 to 1 | dry/wet |
| Comb delay | 0 to 50 ms | pipes and concrete rooms |
| Comb feedback | 0 to 0.95 | longer tails; it self-oscillates near the top |
| White noise | 0 to 0.5 | 0.1 is a dirty signal, 0.3 is tape |
| Gate shred | 0 to 1 | quiet parts crushed, output stutters |
| Tremolo rate / depth | 0 to 30 Hz / 0 to 1 | 6 Hz feels like a heartbeat |
| Sub bass | 0, or 30 to 90 Hz | a sine wave underneath everything |
| Sub amount | 0 to 1 | 34–45 Hz is the one you feel in your chest |
| Scream | 0 to 1 | lifts everything above 4 kHz |
| Stutter | 0 to 1 | repeats 85 ms blocks |
| Reverse | 0 or 1 | plays backwards |
| Brickwall clip | 0 to 1 | final hard limiter |

**The twelve presets (they swap the whole set, and the sliders follow)**

| Preset | Key values | Sound |
|---|---|---|
| Street blast | gain 18, drive 22, sub 45 | thick and dirty |
| Thunder | gain 24, drive 40, sub 40 at 0.55 | low-end slam |
| Glass shred | 5-bit, 900 Hz ring, scream 0.6 | brittle |
| Garage | 32 ms comb at 0.86 | shouting inside concrete |
| Radio blowout | gain 34, drive 55, noise 0.12 | overloaded transmitter |
| Machine heart | 6 Hz tremolo, 120 Hz ring | a machine breathing |
| Digital collapse | 2-bit, 24x downsample | data mush |
| Reverse slam | reversed, 18 ms comb | tails rushing forward |
| Sub bomb | 34 Hz at 0.95 | low end only |
| Ear scream | 2200 Hz ring, scream 1.0 | piercing |
| Hard clip wall | gain 40, clipping 0.95 | one solid wall |
| Total destruction | 3-bit, 48x, feedback 0.94 | everything maxed |

**The torture level applies here too**

These parameters obey that master slider as well: at 0 the stage is off, at 100 you get exactly the values you set.

---

## 7. Clip bench: cut a span, work on it, splice it back (v3.14)

Clip sits in the processor's top bar, right next to Bytes. It doesn't touch any parameters; it cuts the sound into pieces, sends one piece off to be worked on, and puts it back. The screen is a single timeline:

- **The two small knobs are handles**: drag the left one for the start, the right one for the end. The span between them lights up; the rest goes grey.
- **Dragging the empty area** scrubs the playhead (the white line) instead of changing the selection; the line follows along while playing.
- Play selection plays that span only; tap again to stop. Select all goes back to the whole clip.
- The line underneath always reads `Start 0:12   End 0:31   Selection 0:19 / 3:20`.

**Working on it**

Tap Edit this selection. That span gets cut out into a temporary clip of its own and handed to the processor: 112 parameters, 23 presets, the Blast page, the lot, exactly as usual.

**The last step is the whole point**

The bottom-right button says **Splice back**, not Download:

- no separate file, no format / name / folder prompt;
- it goes straight back to the timeline: the old span is deleted and the edited piece drops in;
- a different length is fine — everything after it shifts along and the total changes.

Which means "cut the swear word out of the middle", "swap one line for the mangled version" and "drop three seconds of coughing" are all the same move: select, edit, splice back.

Inside the clip processor the bottom row holds three keys: **preview / Download / Splice back**. Download writes an ordinary file (format, sample rate, channels and folder all selectable); Splice back is the one that swaps the span into the timeline and never writes a file at all.

**Want the entire clip through the processor?**

You don't need a file first: tap Select all, then Edit this selection. The whole timeline — including anything already spliced back — goes into the processor with all 112 parameters, 23 presets and the Blast page; tap Splice back and the whole timeline becomes the processed version, still no file and no prompts.

The Save whole dialog also offers Back to the processor, so hitting it by accident doesn't force you to save.

**Vocals only (strip the background)**

The Vocals only button under the timeline doesn't touch the parameters: it runs the selected span through a **vocal separation model**, so the voice stays and the music, drums, bass and room noise get pushed down.

- The model is no longer inside the APK (since v3.23): 63.7 MB, UVR's MDX-Net vocal model, trained by other people - not something I assembled. Drop it into the model folder as described in "2b" and Vocals only uses it straight away, **no network**; delete it to reclaim the space and put it back when you want it again.
- While it's unpacking or separating, tap the overlay to cancel, and the timeline is left alone.
- It only eats the **selected span** (at least one second), and the result drops into the timeline the same way Splice back does — no extra file. Undo with Undo last splice.
- It is slow. There's no GPU on a phone: tens of seconds for a ten-second span, minutes for a minute. Cut shorter pieces when you're in a hurry.
- While it runs, a **status line** sits right there (small text under the button, repeated inside the overlay) saying what's happening and which step it's on:
  - "Loading the whole model into memory first (spinning up an onnxruntime session)"
  - "Dropping this stretch to 44.1k — the model only takes 44.1k"
  - "Cutting the spectrogram: 6144-point window, hop 1024 — part 2/9"
  - "The model is computing part 2/9: [1,4,3072,256] float32 in, same shape out"
  - "Turning the spectrogram back into a waveform (iSTFT 6144, conjugate half restored) — part 2/9"
  - "Stitching the whole thing back: blocks overlap by 1.5 s and get weight-blended — block 2/3"

  So it isn't a black box spinning: the 4×3072×256 input, how many parts the stretch was cut into and which part is being computed are all on screen. Raw bytes aren't shown (that would just be noise), but the steps are reported in the order the code actually takes them. When it's done the last line becomes "Done: vocals kept, background pushed down, spliced back into the timeline".

**Spliced the wrong thing?**

Undo last splice sits under the timeline and puts back exactly what was replaced (the most recent one only).

**Got killed mid-edit?**

Before every trip to the processor the current timeline is quietly written to cache. If the system reopens the app while you're away, the timeline picks that copy back up (splices included) and says so. Saving to a file, or choosing Leave without saving, clears it.

**And the source file?**

Never touched. The edit lives in memory and dies with the app — deliberately, so you can experiment without any risk.

Save whole, top right, writes it out: WAV at the original sample rate, into the work folder, a number appended if the name is taken, source never overwritten.

**No re-importing after a save.** The moment the file is written, the timeline switches over to it — name, edits and waveform all move across, and the edit counter resets, because those edits are now the file. Keep dragging and you're working on the new file; the older one is still in the work folder if you want it back.

Leave with unsaved edits and it asks first (save / leave without saving / back to editing).

---

## 8. Byte workshop (since v2.3)

Open it from the Bytes button in the processor. Here you edit bytes, not parameters — the processor is makeup, this is surgery on the bones.

- **Container detection**: WAV / MP3 / M4A / OGG / FLAC / raw, each with a note on what breaks if you touch it.
- **7 views**: hex, decimal, binary, octal, characters, int16 samples, structure map (every WAV field with its offset, length and current value).
- **8 / 16 / 32 bytes per row**, and offsets accept `0x2C`, `44` or `2C`.
- **18 byte tricks**: total destruction, destroy the header, zero the data, fill with FF, invert bits, reverse the data, shuffle samples, drop samples, duplicate samples, dither, fake sample rate, fake channels, fake bit depth, erase the second half, swap halves, collapse amplitude, overstate / understate the data length. One strength slider sets how far each one goes.
- **Hand editing**: type an offset plus hex bytes, e.g. `FF 7F` for the positive peak.
- **The original is never overwritten**: every change is saved as `name_binary.ext`.

---

## 9. Key lock (v2.5–v2.7)

The lock area is at the bottom of the workshop, with two protection levels you switch between with one tap:

**Normal** — the old standard container: the keystream or AES wraps the whole file. Fast, and any phone can open it.

**Advanced** — no pretending any more, it goes straight at the bytes:
- a key-derived **permutation** scrambles every single byte, so the sample order is gone and the rhythm goes with it;
- then a stream cipher or AES-256-CTR goes on top, and what's left reads as pure noise;
- **8 key slots with exactly 1 real and 7 random decoys**, plus fake `VFXLOCK1` / `VFXLOCK2` / `RIFF` / `vfxL` headers and fake `key: / hint: / pin: / pass:` strings, to waste the time of anyone guessing at keys or unpacking by hand;
- the original name, hint and length are sealed in the innermost layer, so only this app's decoder can reapply the same permutation and give the rhythm back;
- **no corruption, guaranteed**: fully reversible at the byte level and byte-identical after unlocking. It self-checks right after locking; if the result isn't identical it aborts and writes nothing.

Two more you'll probably actually use:

- **Whole-file lock**: file name, extension, key, hint and cipher are all yours to set. Any extension works (`.vfxlock`, `.bin`, `.dat`, `.png`); the original name is stored inside and restored on unlock. No plaintext key is kept, only an 8-byte tag — a wrong key is reported as wrong without damaging anything.
- **Lock in place, WAV only** (normal level): the header stays valid and only the `data` chunk is encrypted, so other players still play the file — as pure static. A `vfxL` chunk at the end holds the lock, and only the right key opens it again. Want to check? Play it in any system player.

---

## 10. The work folder, and staying safe

- Default `/Internal storage/修改声音`, changeable (subfolders are fine).
- **It only modifies files it created itself**: photos, documents and other apps' audio are listed read-only and never deleted, overwritten or rewritten.
- The storage root, `/Android` and shared system folders (DCIM, Downloads, Ringtones…) are refused as a work folder — those are full of other people's files.
- No network permission at all. Audio never leaves the phone.

---

## 11. Language

The UI follows the system language: Chinese on Chinese systems, English everywhere else. There's no language switch, and no need for one — two hard-coded sets of strings, no network, no translation API. Which also means the UI never suddenly turns English because somebody's translation service fell over.

---

## 12. Common questions

**Why can't I find exported files in the gallery?**
Audio doesn't go into the gallery. Look in "Work folder", or browse `/Internal storage/修改声音`.

**Why only five minutes from a video?**
Decoding a whole long video is slow and memory-hungry, and five minutes is plenty for a round of effects. Need a longer stretch? Trim it first, then import that.

**Where did the picture go?**
Thrown away. This app only cares about sound: it reads the audio track and nothing else, and the video frames are never stored.

**I forgot the key.**
Then it's gone for good. Only a verification tag is kept, never the key — otherwise the lock would be pointless.

**Why did editing an MP3 wreck the whole file?**
MP3 is a chain of frames with no single header to fix. For stability, export a 16-bit WAV from the processor first, then play with it in the workshop.

**I destroyed it too hard.**
Tap Reset in the top bar, or apply a gentler preset. The original file was never modified.

**Vocals only says the model isn't in the package?**
That's v3.23 for you: the models no longer ride along with the APK. Put `uvr_vocals.onnx` into the model folder (see "2b") and tap again. Same story for Subtitles, which wants `stt_cn.zip`.

---

## 13. Changelog

| Version | Highlights |
| --- | --- |
| v1.0–1.3 | recording, processor, 22 presets / 50 parameters, import, early script console |
| v2.1 | 6 export formats and 7 sample rates; a round of dead UI entries cleared out |
| v2.2 | parameters 50 → 112, the "Destroy This Audio" preset, many more script instructions |
| v2.3 | byte workshop: container detection, 18 byte tricks, hand editing |
| v2.4 | 7 views, 8/16/32 bytes per row, structure map, key lock |
| v2.5 | lock any format with any extension, custom file names, AES-256, hints |
| v2.6 | Chinese/English following the system; `.vfxlock` unlocks straight from the work folder |
| v2.7 | two lock levels: normal / **advanced (decoy slots + byte permutation + post-lock self-check)**, fully lossless |
| v2.8 | **video files import directly** — audio track only, 5 minutes max, opens in the processor when done; the importer now accepts the usual video extensions |
| v2.9 | import wide open: the picker no longer filters by type, and MT Manager / the gallery / any app can push files in via Open with or Share; decoding reads the Uri directly, so big videos are never copied first |
| v3.0 | **preview seek bar**: drag anywhere and listen from there, jumping live while playing; preview covers the whole clip and is cached; waveform switched to RMS + relative dB so loud tracks stop looking like a brick wall |
| v3.1 | **volume 0–200%** (0 = silence, 200 = brick wall); each of the 18 pages sub-grouped with jump chips; a **nine-screen tutorial** that auto-plays on first run, skippable, replayable, with three hands-on steps |
| v3.2 | **two separate import lists**: the audio button lists audio only, the video button lists video only (no pictures); the **tutorial grows to sixteen screens**, walking through every screen |
| v3.3 | **built-in file browser**: Recent (camera / movies / downloads / WeChat / QQ / Kuaishou), Folder (from the root down, `Android/data` included), search, and the system picker as a fallback — no longer dependent on that two-item list |
| v3.23 | slim package: the two models moved out of the APK (128 MB → 17.9 MB) so it fits in the repository; drop the model files into the `model` folder per "2b" before using Vocals only or Subtitles, and the app picks them up and says where it wants them if it can't find them |
| v3.22 | three subtitle fixes on top of v3.21: (1) text flashed between white and grey — one colour now, gaps keep the previous line; (2) lines vanished after a few seconds — nothing clears on a gap any more; (3) the real one: it used to listen to the raw source, so after heavy destruction, reversing or speeding up it kept showing the previous take's lines. It now listens to the take the current settings produce, and any parameter change drops the old lines and asks for a re-listen |
| v3.21 | a Subtitles block under the Algorithm card: tap Speech to text, the stretch is turned into Chinese and the lines follow playback, speed changes shift them proportionally, nothing enters an export. The first tap unpacks a 44 MB Chinese listening model (Vosk small, inside the APK, no network). Vocal separation and model unpacking now also show a live status line: what it's doing, which step, which slice it's on |
| v3.20 | the model now ships inside the APK (a 78 MB package carrying that 64 MB model); the first tap unpacks it into the work folder, no network, no download. The old GitHub download simply couldn't connect on many phones, so it's gone |
| v3.19 | clip bench gains Vocals only (strip the background): first use downloads a 63 MB UVR vocal model into the work folder, then it's reused; only the selected span is processed, the result lands back in the timeline and can be undone, tap the overlay to cancel. onnxruntime (arm64 / armv7) now ships inside the APK, which is why it grew from 0.3 MB to 11 MB |
| v3.18 | Download is back in clip mode (preview / Download / Splice back side by side): Download writes a normal file with the usual format, sample rate, channels and folder; Splice back is the one that swaps the span in without a file |
| v3.17 | after Save whole the timeline switches to the file just saved, so you carry on cutting the new one instead of re-importing; the default name no longer stacks a second `_cut` |
| v3.16 | real bug fixed: the temp file was deleted before it was decoded, so Splice back came home and changed nothing (now decoded first, deleted after); added Undo last splice; the timeline is cached before each trip to the processor, so a kill no longer loses edits |
| v3.15 | clip bench gains Send the whole clip to the processor: no cut needed, the entire timeline (already-spliced edits included) goes to the processor, and Splice back replaces all of it, still no file; the Save whole dialog also offers Processor first |
| v3.14 | Clip added in the processor's top bar next to Bytes: a timeline with a handle at each end, the selected span handed to the processor on its own; the processor's button reads Splice back instead of Download — no separate file, the old span deleted, the edited piece dropped in, later material shifting along; the source file untouched, and Save whole writes the WAV |
| v3.13 | the import list now shows video and audio together with a chip row above it: All / Video / Long video ≤5 min / Short video / Few-second video / Audio / Long audio ≤5 min / Short audio / Few-second audio; 20 rows at a time, the next 20 following as you scroll, never repeated |
| v3.12 | the Blast page now starts completely off (gain 0 dB, drive 1x, 16-bit, comb feedback 0, everything else 0), so it can't alter a sound you never touched; plus an All off button that resets the whole stage in one tap |
| v3.11 | the Blast section moved into the processor as page 19, after the other eighteen, as the final stage; its 18 parameters and 12 presets now run through the same preview and export chain, and the separate entry is gone |
| v3.10 | removed the red Blast Zone line from the main screen: with nothing recorded or imported there's no audio, so the entry only led nowhere. It lives in the processor now |
| v3.9 | removed the duplicate Work folder link in the top right corner (the button row already had Work folder, so there were two identical entries); the grey hint under the buttons now describes what actually happens (import shows your own clips first, each row has a preview) |
| v3.8 | new Blast Zone: a separate chain with 14 damage parameters (gain, drive, bit depth, downsample, ring mod, comb, noise, gate, tremolo, sub, scream, stutter, reverse, brickwall) plus 12 presets, a 3-second preview and WAV export; the tutorial rewritten from sixteen to eighteen screens, ordered by task, with real ranges and Try it now buttons |
| v3.7 | every row has a ▶ preview (one at a time, ■ stops), videos show their first frame, the length comes first, and long names wrap instead of getting cut in the middle — so `SVID_xxx` clips can be told apart by ear |
| v3.6 | import opens a mixed list first — video and audio together by time, the newest clip on top — with Folder and the system picker on the same screen, so nobody gets stuck in an empty video list |
| v3.5 | import goes back to the system picker (`*/*`, no MIME filter), so Gallery / Files / Huawei Music / MT all reappear; the built-in list became the "video only / audio only" filter entry |
| v3.4 | fix: a video showed up twice in Recent (overlapping roots like DCIM and DCIM/Camera were scanned twice); every row now shows its folder, so same-name files can be told apart |

---

## 14. What's in this build, and what the app does as a whole

**v3.23 adds no features; it moves two models out of the package.** The APK went from 128 MB to 17.9 MB, which is finally small enough to live in the repository instead of behind a temporary link. The trade is that Vocals only and Subtitles need their model dropped into the `model` folder once (see "2b"); everything else is untouched.

**v3.22 fixed the subtitles and kept both of its new features.** One is **Subtitles**: a block under the Algorithm card, where Speech to text turns the stretch into Chinese using a 44 MB model that ships inside the APK (first tap unpacks it into the work folder, no network); the lines follow playback and never enter an export. v3.22 fixed three things there: text flashing between white and grey, lines vanishing after a few seconds, and old lines being reused after destroyed-to-death or reversed settings — it now listens to the take the current settings produce and drops the old lines the moment a parameter changes. Two is the **status line**: while vocal separation or model unpacking runs, small text above and inside the overlay says what's happening, which step it's on and which slice is being computed (6144-point window, 3072 bins × 256 frames, part N into the model), instead of an anonymous spinner.

The 128 MB figure above was when the models rode along: 64 MB vocal + 44 MB listening + the inference and Vosk libraries for both ABIs. Since v3.23 the package is 17.9 MB and the models are separate files; the source zip is still a few hundred KB.

**Before that, v2.8** let video in. Imports used to match audio extensions only, so `.mp4` `.mov` `.mkv` `.avi` `.3gp` `.webm` `.flv` — the videos everyone actually has — were all turned away. That lock was too tight. Now it's open: drop a video in, the system decoder pulls the audio track out as plain sound, the picture is discarded, at most five minutes are read, and the processor opens by itself when it's done, telling you how much was taken. The original video is never touched.

**The whole app, one line each:**

- **Record**: up to five minutes, straight into the processor when you stop.
- **Import**: audio and video (v2.8); video gives up its audio track only, five-minute cap; no type filter in the picker, and MT Manager or the gallery can push files in via Open with / Share (v2.9).
- **Vocals only**: pick a span in the clip bench and run it through UVR's MDX-Net vocal model — voice kept, background pushed down, result spliced back into the timeline (since v3.19); the model is a file you drop into the model folder yourself (v3.23).
- **Subtitles**: the processor listens to the stretch and shows Chinese lines that follow playback; for reading along only, never exported (v3.21).
- **Processor**: 112 parameters across 18 pages, sub-grouped with jump chips, 23 presets, a torture-level master slider, random roll, live preview with a seek bar (drag anywhere, v3.0); volume 0–200%, silence to brick wall (v3.1).
- **Tutorial**: nineteen screens, auto-plays on first launch, skippable, replayable, with three hands-on steps (v3.2, clip screen added in v3.14).
- **Split import**: separate audio and video buttons, each listing only its own type (v3.2).
- **Blast page**: page 19 of the processor, 18 damage parameters and 12 presets, at the end of the chain (v3.11).
- **File picking**: import shows your own video and audio first, by time, each row with a ▶ preview, a first-frame thumbnail and its length, with Folder and the system picker one tap away (v3.6); type and length chips above the list, twenty rows per page (v3.13).
- **Script console**: my own instruction interpreter — one line per instruction, changes sound only, no network, no file access.
- **Export**: 6 formats, 7 sample rates, mono/stereo, custom file name and extension.
- **Byte workshop**: container detection, 7 views, 18 byte tricks, hand editing, original never overwritten.
- **Key lock**: normal / advanced; advanced does byte permutation + decoy slots + a post-lock self-check, locks hard and still unlocks losslessly.
- **Work folder**: only touches files it created; fully offline, no network permission.
- **Bilingual**: follows the system language, two hand-written string sets.

---

## Appendix: the two models, and rebuilding

For anyone rebuilding this. Normal use doesn't need any of it.

**17.9 MB or 128 MB, two shapes of package**: since v3.23 the default build is the slim one (17.9 MB) - code plus the two sets of inference libraries, with the models left out for the user to drop into the work folder's model directory. The old shape still works: point `build.sh` at the models and it packs them into `assets/`, giving you the self-contained 128 MB build again (the code keeps both paths: if the asset is there it unpacks it, if not it uses whatever the user put in place).

The source zip holds code only (31 Java files, ~17k lines); neither the models nor the libraries are in it.

| Item | Size | What it is | Where from |
| --- | --- | --- | --- |
| `assets/uvr_vocals.onnx` (slim build: absent; full build: present) | 66,762,490 B | UVR MDX-Net vocal separation model | `https://github.com/TRvlvr/model_repo/releases/download/all_public_uvr_models/UVR-MDX-NET-Voc_FT.onnx`, SHA-256 `534b2070fcc7df514b13ef660dc8cbb328679c2374d04354a5c42bb14ecce111` |
| `assets/stt_cn.zip` (slim build: absent; full build: present) | 43,853,965 B (66 MB unpacked) | Chinese speech model `vosk-model-small-cn-0.22`, repacked without `__MACOSX` / `.DS_Store` | official `https://alphacephei.com/vosk/models/vosk-model-small-cn-0.22.zip` |
| `lib/*/libonnxruntime.so` | 16,033,728 / 10,736,812 B | inference engine for the vocal model (arm64 / armv7) | onnxruntime-android 1.17.0 (MIT) |
| `lib/*/libvosk.so` | 10,042,800 / 8,985,628 B | recognition library for the speech model | vosk-android 0.3.75 (Apache-2.0) |
| `lib/*/libjnidispatch.so` | 168,176 / 122,296 B | Vosk's JNI bridge (JNA) | jna 5.13.0 (Apache-2.0 / LGPL) |
| `classes.dex` | 761,984 B | our own code plus the vosk / jna Java layer | source zip |

How the vocal model is driven (the same way UVR's `mdx_separator` does it): n_fft 6144, hop 1024, 3072 frequency bins, 256 frames per block, 25% overlap between blocks, 3072 samples trimmed at both ends, input and output `[1, 4, 3072, 256]`, 44.1 kHz only. The speech model unpacks to `work folder/模型/听写/` (it checks for `conf/model.conf` and `am/final.mdl`), runs at 16 kHz, and splits on 0.45 s pauses / 6.5 s per line / 26 characters.

**Rebuilding** (no Android Studio and no gradle dependency chain — javac + d8 + zipalign + apksigner, by hand):

1. Install JDK 17 and `android-sdk` (build-tools 34.0.0, platforms/android-34).
2. For the full package, put the two models anywhere and point at them: `export VOICEFX_MODEL=/path/to/UVR-MDX-NET-Voc_FT.onnx`, `export VOICEFX_STT=/path/to/stt_cn.zip`. For the slim package (the default, 17.9 MB) run `VOICEFX_NO_MODELS=1 bash build.sh`, or just leave the variables unset - a missing model now means a slim build instead of an error.
3. Libraries: onnxruntime `classes.jar` and `jni/<abi>/*.so`; vosk `classes.jar` plus `jni/<abi>/libvosk.so`; JNA `classes.jar` plus `libjnidispatch.so`. JNA **has to be 5.13.0** — 5.18.1's jar makes d8 8.2.2 throw an NPE, and the API is identical.
4. `bash build.sh` produces `修改声音.apk`.
5. `--version-code` / `--version-name` on the `aapt2 link` line must match `versionCode` / `versionName` in `app/build.gradle`.

Two traps: no Java lambdas in the source (`->` makes d8 complain about metafactory — use anonymous inner classes); and `./gradlew` compile checks don't work on this hand-rolled chain, so treat `build.sh` as the source of truth.

---

## 15. License

The source is public: change it, build it, hand it to friends.

Third-party pieces: UVR's MDX-Net vocal model (published by the Ultimate Vocal Remover project), onnxruntime (MIT), Vosk and `vosk-model-small-cn-0.22` (Apache-2.0), JNA (Apache-2.0 / LGPL). Versions and download links are in "Appendix: the two models, and rebuilding" above.
**One rule: the package name `com.gaisound.voicefx` must not be changed.** Details in `说明.md`.
