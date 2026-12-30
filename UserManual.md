# VoiceFX · User Manual

> **Update note (from 2026-12-29)**: this app stops at its major versions - it is **not fully retired**.
> No more big versions after **v3.22**: no new features get piled on. **Small bugs still get fixed** though - tell me what broke or what feels awkward and I will fix it, and a build goes out as usual.
> v3.22 closed out the three subtitle bugs (text flicking between white and grey, lines vanishing after a few seconds, old lines being reused after a parameter change), so this build is usable and complete: record / import audio or video / the full processing bench / clip bench / vocal separation / subtitles following playback / export.
> If you want to keep tinkering, the source zip is in the repository, and the model list plus rebuild steps are in the last section of this manual - the toolchain is just JDK 17, Android SDK 34 and the two model files.

I built this thing myself. The idea was simple: your phone already has a microphone, a decoder and plenty of horsepower — so why does changing your voice still require uploading it to somebody's server and paying for a subscription? So this app never touches the network. Your recordings, the videos you import, the files it writes — all of it stays on your phone.

The code is hand-written, no third-party audio framework, no cloud service. If you don't believe me, the source is in this repository.

- Version: v3.22 (versionCode 43)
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

## 3. The tutorial: nineteen screens, one idea each (rewritten in v3.8, clip screen added in v3.14)

It plays once on first launch. Instead of walking the UI, this version is ordered by what you are trying to do, with real numbers wherever a number helps:

| Screen | Topic | What you can use immediately |
|---|---|---|
| 1 | The whole path is four steps | record/import, pick a preset and adjust, preview, export |
| 2 | Get sound in | the three entries and what each costs |
| 3 | Record | 15 to 20 cm from your mouth, out of the wind, five minutes max |
| 4 | Import | per-row preview, first frame, length; Try it now button |
| 5 | Hands-on: slider | lights up after you drag; parameters recompute, else instant |
| 6 | Hands-on: preview bar | drag two seconds before a line to hear just that line |
| 7 | Hands-on: volume to a wall | what 0, 100, 150 and 200 do |
| 8 | Start from a preset | pick a close one of 23, then nudge two or three |
| 9 | Blast Zone | the real range of all 14 parameters; Try it now button |
| 10 | The 12 presets | key values behind each |
| 11 | Three checks before export | preview, format, name |
| 12 | The export dialog | six formats, seven rates, mono/stereo, your own name |
| 13 | Work folder | the name_edited convention; Try it now button |
| 14 | Byte workshop | 7 views, 18 byte tricks |
| 15 | Key lock | 8 slots, 1 real, 7 decoys, self-check |
| 16 | Algorithm console | reads RMS, peak, dominant frequency, brightness |
| 17 | From outside | Open with, Share, .vfxlock |
| 18 | When something breaks | five common messages and what they mean |

Skip is top right and counts as seen. Replay any time from Tutorial on the main screen.

Screens 4, 9 and 13 carry a Try it now button that jumps straight to that screen.

---

## 4. Picking files: something is visible immediately (v3.6)

Import audio / video no longer drops you into a video-only screen that may be empty. You get:

- A search box on top, if you know the name.
- Recent: videos and audio together, newest first — the clip you just recorded is at the top, usually the first row.
- Folder: walk down from internal storage, `Android/data` included, any corner reachable.
- System picker (top right): the familiar screen with Pictures / Audio / Video tabs and Gallery / Files / Huawei Music / MT, opened with `*/*` so none of those entries disappear.

**When the names all look alike**

Phone clips are all named `SVID_20261228_114106_1.mp4`, so the name alone tells you nothing. Each row gives you three things:

| Where | What | How to use |
|---|---|---|
| Picture on the left | First frame of the video (embedded cover for audio, 🎵 if none) | Recognise the shot at a glance |
| ▶ on the right | Preview | Plays that clip's sound; tap ■ to stop; one at a time |
| First item in the subtitle | Length `0:12`, then folder, time, size | Filter by length first |

Names are no longer cut in the middle — long ones wrap, so `114106` and `112814` stay readable.

**The chip row above the list (v3.13)**

Videos and audio are always both listed now; a scrollable row of chips sorts them by length:

| Chip | What it holds |
|---|---|
| All | everything, video and audio |
| Video / Audio | that type only, any length |
| Long video ≤5 min / Long audio ≤5 min | one minute to five (longer clips stay out of this bucket — the processor only takes the first five minutes anyway) |
| Short video / Short audio | ten seconds to one minute |
| Few-second video / Few-second audio | ten seconds or less |

Tap a chip and only that bucket stays; tap All and the whole pile comes back. Long video first, then few-second video, and your two-second scraps surface at once instead of hunting through hundreds of `SVID_*` names.

**Twenty rows at a time (v3.13)**

However many files are found, the list only hands out twenty rows at first — not stinginess: dumping hundreds of thumbnails at once really does choke a phone. Scroll to the bottom, the last row's small circle turns once, and twenty more follow on after the ones you already have. Nothing is shown twice.

The small line under the chips keeps saying "total 87, showing 40", so you can tell at a glance how much is left.

**Video handling**: audio track only, first 5 minutes (it tells you when it cuts), then the processor opens by itself.

**Three other entries still work**: Open with from MT Manager or any file manager; Share from the gallery, WeChat or QQ; opening a `.vfxlock` lands in the byte workshop.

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

**Subtitles: read along while it plays (v3.21)**

Under the Algorithm card there is a **Subtitles** block now. It is not an effect and it never gets exported; it just gives your ears a pair of eyes: the stretch is listened to once and turned into Chinese, then the lines follow playback.

- **Speech to text**, top right of that block, is the switch. Nothing happens until you tap it; until then you see an empty box with a hint in it.
- The first tap unpacks the **listening model**: a 44 MB Chinese model (Vosk's vosk-model-small-cn-0.22, trained by other people). Like the vocal model it ships inside the APK and unpacks to `work folder/model/listening` in under a minute, **no network**. It is small on purpose: a bigger model would not fit the repo upload and would eat your storage.
- Then it listens. The overlay shows how far along it is and a tap cancels; the box shows the sentence the model is still chewing on, so it never looks frozen.
- When it finishes the box holds the lines themselves: whichever line is being spoken is the one on screen, with `Line 3 of 28 · 00:12 - 00:15` underneath. In the gaps the previous line stays, dimmed, instead of blanking out.
- What it listens to is **the take your current settings produce**, not the raw source. Tap Speech to text after changing settings and it first renders this take with those settings, then listens to that. Destroyed-to-death settings, reverse, speed, slicing: it hears that version, and if nothing is left to hear it says so instead of recycling the old lines.
- Change a parameter and the old lines are dropped on the spot: the box switches to "The parameters changed, so those lines no longer match this sound - tap Speech to text to listen again". No leftover text pretending to be current.
- The text stays one colour: no more turning white mid-sentence and grey between sentences, and the gaps keep the previous line instead of blinking to nothing.
- It only listens. It does not change the audio and never enters an export, and this version cannot write a subtitle file.

## 6. The Blast page: the processor's last page, not another app (fixed in v3.11)

It used to be a separate screen with its own entry, which was a mistake. It is now page 19 of the processor, after all eighteen pages, the final stage of the chain. No separate entry, no separate screen.

It never shows on the main screen: with no clip loaded there is nothing to break.

**Off by default**

All eighteen items start at neutral: gain 0 dB, drive 1x, bit depth 16, downsample 1x, comb feedback 0, the rest 0. If you never touch this page, the result is exactly what pages 1 to 18 produced — it does not quietly rewrite your sound the moment you open the processor.

To drop the whole stage, tap All off at the front of the preset row; it resets all eighteen at once instead of dragging each slider back.

**How to use it**

1. Record or import, open the processor.
2. Shape the sound on pages 1 to 18, or pick a preset.
3. Swipe to the last page, Blast, and tap a preset or push two or three sliders.
4. Preview: same button as everywhere, the whole chain including this stage.
5. Save, as usual.

**Eighteen parameters (0 means that stage is off)**

| Parameter | Range | What it does |
|---|---|---|
| Gain | -24 to +48 dB | push the level so later stages have something to smash |
| Drive | 1 to 80x | tanh saturation, higher sounds like a blown amp |
| Bit depth | 1 to 16 | 16 is clean, lower adds quantisation grit |
| Downsample | 1 to 64x | sample and hold, a coarse staircase |
| Ring mod | 0 to 3000 Hz | metal and robot tones |
| Ring mix | 0 to 1 | dry/wet |
| Comb delay | 0 to 50 ms | pipes and concrete rooms |
| Comb feedback | 0 to 0.95 | longer tails, self-oscillates near the top |
| White noise | 0 to 0.5 | 0.1 dirty signal, 0.3 tape |
| Gate shred | 0 to 1 | quiet parts crushed, output stutters |
| Tremolo rate / depth | 0 to 30 Hz / 0 to 1 | 6 Hz is a heartbeat |
| Sub bass | 0 or 30 to 90 Hz | a sine underneath |
| Sub amount | 0 to 1 | 34 to 45 Hz is the chest hit |
| Scream | 0 to 1 | lifts everything above 4 kHz |
| Stutter | 0 to 1 | repeats 85 ms blocks |
| Reverse | 0 or 1 | plays backwards |
| Brickwall clip | 0 to 1 | final hard limiter |

**The twelve presets (they swap the whole set, sliders follow)**

| Preset | Key values | Sound |
|---|---|---|
| Street blast | gain 18, drive 22, sub 45 | thick and dirty |
| Thunder | gain 24, drive 40, sub 40 at 0.55 | low-end slam |
| Glass shred | 5-bit, 900 Hz ring, scream 0.6 | brittle |
| Garage | 32 ms comb at 0.86 | shouting in concrete |
| Radio blowout | gain 34, drive 55, noise 0.12 | overloaded transmitter |
| Machine heart | 6 Hz tremolo, 120 Hz ring | a machine breathing |
| Digital collapse | 2-bit, 24x downsample | data mush |
| Reverse slam | reversed, 18 ms comb | tails rushing forward |
| Sub bomb | 34 Hz at 0.95 | low end only |
| Ear scream | 2200 Hz ring, scream 1.0 | piercing |
| Hard clip wall | gain 40, clipping 0.95 | one solid wall |
| Total destruction | 3-bit, 48x, feedback 0.94 | everything maxed |

**Torture level**

These parameters also obey that master slider: at 0 the stage is off, at 100 you get exactly the values you set.

---

## 7. Clip editor: cut a span, edit it, splice it back (v3.14)

Clip sits in the processor's top bar, right next to Bytes. It changes no parameters; it cuts the sound into pieces, sends one piece off to be edited, and puts it back. The screen is a single timeline:

- **The two small knobs are handles**: drag the left one for the start, the right one for the end. The span between them lights up and the rest goes grey.
- **Dragging the empty area** scrubs the playhead (the white line), it does not change the selection; the line follows while playing.
- Play selection plays only that span; tap again to stop. Select all returns to the whole clip.
- The line underneath always reads `Start 0:12   End 0:31   Selection 0:19 / 3:20`.

**Editing it**

Tap Edit this selection. That span is cut out on its own into a temporary clip and handed to the processor: 112 parameters, 23 presets, the Blast page, all of it, exactly as usual.

**The last step is the point**

The bottom-right button is labelled **Splice back**, not Download:

- no separate file, no format or name or folder prompt;
- it returns straight to the timeline: the old span is deleted and the edited piece is dropped in;
- a different length is fine: everything after it shifts along and the total changes.

So "cut the swear word out of the middle", "swap a line for the mangled version", "remove three seconds of coughing" are all the same move: select, edit, splice back.

Inside the clip processor the bottom row holds three keys: **preview / Download / Splice back**. Download writes a normal file (format, sample rate, channels, folder all selectable); Splice back is the one that swaps the span into the timeline with no file at all.

**Want the whole clip through the processor too?**

No file needed first: tap Select all, then Edit this selection. The entire timeline — including anything already spliced back — goes to the processor with all 112 parameters, 23 presets and the Blast page; tap Splice back and the whole timeline is the processed version, still no file and no format or name prompt.

The Save whole dialog also offers Back to the processor, so tapping it by accident does not force a save.

**Vocals only (strip the background)**

The Vocals only button under the timeline does not touch the parameters: it runs the selected span through a **vocal separation model** — the voice stays, music, drums, bass and room noise get pushed down.

- The model ships inside the APK: about 64 MB, UVR's MDX-Net vocal model, trained by other people, not something we assembled. The first tap unpacks it to `work folder/model/uvr_vocals.onnx` (a dozen seconds, **no network**), and it is reused afterwards; delete it to reclaim space and the next tap unpacks it again.
- While unpacking or separating, tapping the overlay cancels and leaves the timeline alone.
- It only eats the **selected span** (at least one second) and the result drops into the timeline like Splice back does, no extra file; undo with Undo last splice.
- It is slow. No GPU on a phone: tens of seconds for a ten-second span, minutes for a minute. Cut shorter pieces when in a hurry.
- While it works, a **status line** sits right there (small text under the button, and again inside the overlay) saying what is happening and which step it is on:
  - "Loading the whole model into memory first (spinning up an onnxruntime session)"
  - "Dropping this stretch to 44.1k - the model only takes 44.1k"
  - "Cutting the spectrogram: 6144-point window, hop 1024 - part 2/9"
  - "The model is computing part 2/9: [1,4,3072,256] float32 in, same shape out"
  - "Turning the spectrogram back into a waveform (iSTFT 6144, conjugate half restored) - part 2/9"
  - "Stitching the whole thing back: blocks overlap by 1.5 s and get weight-blended - block 2/3"

  So it is not a black box spinning: the 4x3072x256 input, how many parts it was cut into and which part is being computed are all on screen. Raw bytes are not shown (they would be noise), but those steps are reported in the order the code actually takes them. When it finishes the last line becomes "Done: vocals kept, background pushed down, spliced back into the timeline".

**Spliced the wrong thing?**

Undo last splice sits under the timeline and puts back exactly what was replaced (most recent one only).

**Killed mid-edit?**

Before every trip to the processor the current timeline is quietly written to cache. If the system reopens the app while you are away, the timeline picks that copy back up (splices included) and says so. Saving to a file, or choosing Leave without saving, clears it.

**What about the source file**

It is never touched. The edit lives in memory and is gone when the app closes, deliberately, so you can try things without risk.

Save whole in the top right writes it out: WAV at the original sample rate, into the work folder, a number appended if the name exists, source never overwritten.

**No re-import after saving.** The moment it is written, the timeline switches to the file you just saved — name, edits and waveform all move over, and the edit counter resets because those edits are now the file itself. Keep dragging to carry on with the new file; the older one stays in the work folder if you want it back.

Leave with unsaved edits and it asks first (save / leave without saving / back to editing).

---

## 8. Byte Workshop (since v2.3)

Open it from the "Bytes" button in the processor. Here you edit bytes, not parameters — the processor is makeup, this is surgery on the bones.

- **Container detection**: WAV / MP3 / M4A / OGG / FLAC / raw, each with a note about what breaks if you touch it.
- **7 views**: hex, decimal, binary, octal, characters, int16 samples, structure map (every WAV field with its offset, length and current value).
- **8 / 16 / 32 bytes per row**, and offsets accept `0x2C`, `44` or `2C`.
- **18 byte tricks**: total destruction, destroy header, zero the data, fill FF, invert bits, reverse data, shuffle samples, drop samples, duplicate samples, dither, fake sample rate, fake channels, fake bit depth, erase the second half, swap halves, collapse amplitude, overstate / understate the data length. One strength slider controls how far it goes.
- **Hand edit**: enter an offset plus hex bytes, e.g. `FF 7F` for the positive peak.
- **The original is never overwritten**: every change is saved as `name_binary.ext`.

---

## 9. Key lock (v2.5–v2.7)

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

## 10. Work folder and safety

- Default `/Internal storage/修改声音`, changeable (sub/folders allowed).
- **Only files it created are modified**: photos, documents and other apps' audio are listed as read-only and never deleted, overwritten or rewritten.
- The storage root, `/Android` and shared system folders (DCIM, Downloads, Ringtones…) are rejected as work folders — those are full of other people's files.
- No network permission is needed at all; audio never leaves the phone.

---

## 11. Language

The UI follows the system language: Chinese for Chinese systems, English for everything else. There's no language switch and no need for one — two hard-coded sets of strings, no network, no translation API. Which also means the UI never turns English because someone's translation service went down.

---

## 12. FAQ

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

## 13. Changelog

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
| v3.2 | **Two import lines**: the audio button lists audio only, the video button lists video only (photos excluded); the **tutorial grew to sixteen screens**, walking through every screen |
| v3.3 | **Built-in file browser**: Recent (camera/movies/downloads/WeChat/QQ/Kuaishou), Folder (from the root down, `Android/data` included), search, and the system picker as fallback — no longer dependent on that two-item list |
| v3.22 | Three subtitle fixes from v3.21: (1) text flicked between white and grey - one colour now, gaps keep the previous line; (2) lines vanished after a few seconds - nothing clears on a gap any more; (3) the real one: it used to listen to the raw source, so after heavy destruction, reverse or speed it kept showing the previous take's lines. It now listens to the take the current settings produce, and any parameter change drops the old lines and asks for a re-listen |
| v3.21 | A Subtitles block under the Algorithm card on the processor: tap Speech to text, the stretch is turned into Chinese and the lines follow playback, speed changes shift them proportionally, nothing goes into an export. The first tap unpacks a 44 MB Chinese listening model (Vosk small, inside the APK, no network). Vocal separation and model unpacking now also show a live status line: what it is doing, which step, which slice it is on |
| v3.20 | The model now ships inside the APK (a 78 MB package carrying that 64 MB model); the first tap unpacks it into the work folder, no network, no download. The old GitHub download simply could not connect on many phones, so it is gone |
| v3.19 | Clip editor gains Vocals only (strip the background): first use downloads a 63 MB UVR vocal model into the work folder, then it is reused; only the selected span is processed, the result lands back in the timeline and can be undone, tapping the overlay cancels. onnxruntime (arm64 / armv7) now ships inside the APK, which is why it grew from 0.3 MB to 11 MB |
| v3.18 | Download is back in clip mode (preview / Download / Splice back side by side): Download writes a normal file with the usual format, sample rate, channels and folder; Splice back is the one that swaps the span in without a file |
| v3.17 | After Save whole the timeline switches to the file just saved, so you keep cutting the new one instead of re-importing; the default name no longer stacks a second _cut |
| v3.16 | Real bug fixed: the temporary file was deleted before it was decoded, so Splice back came home and changed nothing (now decoded first, deleted after); added Undo last splice; the timeline is cached before each trip to the processor so a kill no longer loses edits |
| v3.15 | Clip editor gains Send the whole clip to the processor: no cut needed, the entire timeline (already-spliced edits included) goes to the processor and Splice back replaces the whole thing, still no file; the Save whole dialog also offers Processor first |
| v3.14 | Clip added in the processor's top bar next to Bytes: a timeline with handles at both ends, the selected span handed to the processor on its own; the processor's button reads Splice back instead of Download — no separate file, the old span is deleted and the edited piece dropped in, later material shifting along; the source file is untouched and Save whole writes the WAV |
| v3.13 | The import list now lists videos and audio together with a chip row above it: All / Video / Long video ≤5 min / Short video / Few-second video / Audio / Long audio ≤5 min / Short audio / Few-second audio; the list hands out 20 rows at a time and the next 20 follow as you scroll, never repeating |
| v3.12 | The Blast page now starts completely off (gain 0 dB, drive 1x, 16-bit, comb feedback 0, all others 0), so it cannot alter a sound you never touched, plus an All off button that resets the whole stage in one tap |
| v3.11 | The Blast section moved into the processor as page 19, sitting after the other eighteen as the final stage; its 18 parameters and 12 presets now run through the same preview and export chain, and the separate entry is gone |
| v3.10 | Removed the red Blast Zone line from the main screen: with no recording or import there is no audio, so the entry only led nowhere. It lives in the processor now |
| v3.9 | Removed the duplicate Work folder link in the top-right corner (the button row already had Work folder, so there were two identical entries), and the grey hint under the buttons now describes the actual flow (import shows your own clips first, each row has a preview) |
| v3.8 | New Blast Zone: a separate chain with 14 damage parameters (gain, drive, bit depth, downsample, ring mod, comb, noise, gate, tremolo, sub, scream, stutter, reverse, brickwall) plus 12 presets, a 3-second preview and WAV export; the tutorial was rewritten from sixteen to eighteen screens, ordered by task, with real ranges and Try it now buttons |
| v3.7 | Every row has a ▶ preview (one at a time, ■ stops), videos show their first frame, the length comes first, and long names wrap instead of being cut in the middle — so SVID_xxx clips can be told apart by ear |
| v3.6 | Import opens a mixed list first — videos and audio together by time, the newest clip on top — with Folder and the system picker on the same screen, so nobody gets stuck in an empty video list |
| v3.5 | Import goes back to the system picker (`*/*`, no MIME filter), so Gallery / Files / Huawei Music / MT all reappear; the built-in list became the "video only / audio only" filter entry |
| v3.4 | Fix: a video showed up twice in Recent (overlapping roots like DCIM and DCIM/Camera were scanned twice); every row now shows its folder, so same-name files are distinguishable |

---

## 14. What's in this version, and what the app does overall

**v3.22 fixes last version's subtitles and keeps the two features.** One is **Subtitles**: a block under the Algorithm card on the processor, where Speech to text turns the stretch into Chinese using a 44 MB model that ships inside the APK (first tap unpacks it into the work folder, no network); the lines follow playback and never enter an export (v3.22 fixes three things: text flicking between white and grey, lines vanishing after a few seconds, and old lines being reused after destroyed-to-death or reversed settings - it now listens to the take the current settings produce and drops old lines the moment a parameter changes). Two is the **status line**: while vocal separation or model unpacking runs, small text above and inside the overlay says what is happening, which step it is on and which slice is being computed (6144-point window, 3072 bins x 256 frames, part N into the model) instead of an anonymous spinner.

The package therefore grew to about 128 MB: 64 MB vocal model + 44 MB listening model + the inference and Vosk libraries for both ABIs. It is not code bloat; the models are simply that size. The source zip is still a few hundred KB.

**Before that, v2.8** let video in. Imports used to match audio extensions only, so `.mp4` `.mov` `.mkv` `.avi` `.3gp` `.webm` `.flv` — the videos everyone actually has — were all turned away. That lock was too tight. Now it's open: drop a video in, the system decoder pulls the audio track out as plain sound, the picture is discarded, at most 5 minutes are read, and the processor opens by itself once it's done, telling you how much was taken. The original video is never touched.

**The whole app, one line each:**

- **Record**: up to 5 minutes, straight into the processor when you stop.
- **Import**: audio and video (v2.8); video yields its audio track only, 5-minute cap; no type filter in the picker, and MT Manager / the gallery can push files in via Open with / Share (v2.9).
- **Vocals only**: pick a span in the clip editor and run it through UVR's MDX-Net vocal model - voice kept, background pushed down, result spliced back into the timeline (since v3.19); the model ships inside the APK and unpacks on first use (v3.20).
- **Subtitles**: the processor listens to the stretch and shows Chinese lines that follow playback; for watching only, never exported (v3.21).
- **Processor**: 112 parameters across 18 pages, sub-grouped with jump chips, 23 presets, a "torture level" master slider, random roll, live preview with a seek bar (drag anywhere, v3.0); volume 0–200%, silence to brick wall (v3.1).
- **Tutorial**: sixteen screens, auto-plays on first launch, skippable, replayable, with three hands-on steps (v3.2).
- **Split import**: separate audio and video buttons, each listing only its own type (v3.2).
- **Blast page**: page 19 of the processor, 18 damage-level parameters and 12 presets, at the end of the chain (v3.11).
- **File picking**: import shows your own videos and audio first (by time), each row with a ▶ preview, a first-frame thumbnail and its length, with Folder and the system picker one tap away; "video only / audio only" filters by type (v3.6). (Pictures/Audio/Video tabs plus Gallery/Files/MT), with a "video only / audio only" list for filtering (v3.5).
- **Script console**: my own instruction interpreter — one line per instruction, changes sound only, no network, no file access.
- **Export**: 6 formats, 7 sample rates, mono/stereo, custom file name and extension.
- **Byte Workshop**: container detection, 7 views, 18 byte tricks, hand editing, original never overwritten.
- **Key lock**: normal / advanced; advanced does byte permutation + decoy slots + post-lock self-check, locks hard and still unlocks losslessly.
- **Work folder**: only touches files it created; fully offline, no network permission.
- **Bilingual**: follows the system language, two hand-written string sets.

---

## Appendix: the two models, and rebuilding

For anyone rebuilding this; ordinary use does not need it.

**Why the APK is 128 MB while the source is a few hundred KB**: the zip holds code only (31 java files, ~17k lines); the bulk of the APK is two sets of models plus the libraries that run them, and neither the models nor the libraries are in the zip.

| Item | Size | What it is | Where from |
| --- | --- | --- | --- |
| `assets/uvr_vocals.onnx` | 66,762,490 B | UVR MDX-Net vocal separation model | `https://github.com/TRvlvr/model_repo/releases/download/all_public_uvr_models/UVR-MDX-NET-Voc_FT.onnx`, SHA-256 `534b2070fcc7df514b13ef660dc8cbb328679c2374d04354a5c42bb14ecce111` |
| `assets/stt_cn.zip` | 43,853,965 B (66 MB unpacked) | Chinese speech model `vosk-model-small-cn-0.22`, repacked without `__MACOSX` / `.DS_Store` | official `https://alphacephei.com/vosk/models/vosk-model-small-cn-0.22.zip` |
| `lib/*/libonnxruntime.so` | 16,033,728 / 10,736,812 B | inference engine for the vocal model (arm64 / armv7) | onnxruntime-android 1.17.0 (MIT) |
| `lib/*/libvosk.so` | 10,042,800 / 8,985,628 B | recognition library for the speech model | vosk-android 0.3.75 (Apache-2.0) |
| `lib/*/libjnidispatch.so` | 168,176 / 122,296 B | Vosk's JNI bridge (JNA) | jna 5.13.0 (Apache-2.0 / LGPL) |
| `classes.dex` | 761,984 B | our own code plus the vosk / jna Java layer | source zip |

How the vocal model is used (as UVR's mdx_separator does): n_fft 6144, hop 1024, 3072 bins, 256 frames per block, 25% overlap between blocks, 3072 samples trimmed at both ends, input and output `[1, 4, 3072, 256]`, 44.1 kHz only. Speech model: unpacked to `work folder/模型/听写/` (checks `conf/model.conf` and `am/final.mdl`), 16 kHz, split by 0.45 s pauses / 6.5 s per line / 26 characters.

**Rebuilding** (no Android Studio, no gradle dependency chain - javac + d8 + zipalign + apksigner by hand):

1. Install JDK 17 and `android-sdk` (build-tools 34.0.0, platforms/android-34).
2. Put the two models anywhere and point at them: `export VOICEFX_MODEL=/path/to/UVR-MDX-NET-Voc_FT.onnx`, `export VOICEFX_STT=/path/to/stt_cn.zip` (`build.sh` exits if either is missing).
3. Libraries: onnxruntime `classes.jar` and `jni/<abi>/*.so`; vosk `classes.jar` plus `jni/<abi>/libvosk.so`; JNA `classes.jar` plus `libjnidispatch.so`. JNA **must be 5.13.0** - 5.18.1's jar makes d8 8.2.2 throw an NPE, and the API is identical.
4. `bash build.sh` produces `修改声音.apk`.
5. `--version-code` / `--version-name` in the `aapt2 link` line must match `versionCode` / `versionName` in `app/build.gradle`.

Two traps: no Java lambdas in the source (`->` - d8 complains about metafactory, use anonymous inner classes); `./gradlew` compile checks do not work on this hand-rolled chain, treat `build.sh` as the source of truth.

---

## 15. License

The source is public: change it, build it, share it with friends.

Third-party pieces: UVR's MDX-Net vocal model (published by the Ultimate Vocal Remover project), onnxruntime (MIT), Vosk and vosk-model-small-cn-0.22 (Apache-2.0), JNA (Apache-2.0 / LGPL). Versions and download links are in the "Two models and rebuilding" section above.
**One rule: the package name `com.gaisound.voicefx` must not be changed.** Details in `说明.md`.
