# VoiceFX · User Manual

A fully offline Android voice mangler. Record, process, save — no network, no upload, no account.
This is a project I developed myself; the whole codebase is hand-written, with no third-party audio framework and no cloud service.

- Version: v2.7 (versionCode 18)
- Package: `com.gaisound.voicefx`
- Requires: Android 7.0+
- Language: follows the system, Chinese / English only (hard-coded strings, no translation API)

---

## 1. What it is

Not a one-tap voice changer, but a complete chain:

```
Record / Import → Processor (112 parameters, 23 presets) → export 6 formats → Byte Workshop → Key lock
```

The processor shapes legitimate sound; the byte workshop rips the physical structure apart. They feed each other: bytes decoded in the workshop can go back to the processor, and WAVs exported there can be torn apart again.

---

## 2. First run

1. Tap Record, grant microphone access, start talking (up to 5 minutes, tap again to stop).
2. The take opens in the processor; the top bar has Reset at any time.
3. To keep a file, tap Save → pick format / sample rate / channels → name it → save.
4. Everything this app creates lands in the work folder (default `/Internal storage/修改声音`), visible and re-editable from "Work folder ›".

Don't want to record? "Import audio" takes any audio file; the original is never touched and the output is named `name_edited`.

---

## 3. Processor: using 112 parameters

Parameters sit on 18 pages, switch by tapping the tabs — no endless scrolling:

Basic / Destroy / Electronic / Frequency / Timbre / Space / Chorus / Flanger / Harmony / Rhythm / Vocal / Noise / Tear / Extreme / Spectral / Time / Dynamics / Weird

- **Torture level** at the top scales everything up or down at once.
- **23 presets**, from "Destroy This Audio" (whole clip becomes noise) to "Double Voice": apply one, then tweak.
- **🎲 Random one**: roll a random set of parameters.
- **▶ Preview**: listen while adjusting.
- **Script**: my own sound-instruction interpreter (not Python, cannot run arbitrary code). One instruction per line, it only changes sound parameters — no file access, no network.

Six export formats: WAV 16bit / 24bit / 32bit float / 8bit, raw PCM, M4A. Seven sample rates, mono or stereo.

---

## 4. Byte Workshop (since v2.3)

Open it from the "Bytes" button in the processor. Here you edit bytes, not parameters.

- **Container detection**: WAV / MP3 / M4A / OGG / FLAC / raw, each with a note about what breaks if you edit it.
- **7 views**: hex, decimal, binary, octal, characters, int16 samples, structure map (every WAV field with offset, length and current value).
- **8 / 16 / 32 bytes per row**, and offsets accept `0x2C`, `44` or `2C`.
- **18 byte tricks**: total destruction, destroy header, zero data, fill FF, invert bits, reverse data, shuffle samples, drop samples, duplicate samples, dither, fake sample rate, fake channels, fake bit depth, erase second half, swap halves, collapse amplitude, overstate / understate data length. One strength slider controls how much.
- **Hand edit**: enter an offset plus hex bytes, e.g. `FF 7F` for the positive peak.
- **The original is never overwritten**: every change is saved as `name_binary.ext`.

---

## 5. Key lock (v2.5–v2.7)

Two modes at the bottom of the workshop:

**0. Two protection levels** (new in v2.7, one tap in the dialog)

- **Normal**: the standard container — the key stream or AES covers the whole file. Fast, opens on any phone.
- **Advanced**: no more pretending; it goes straight at the bytes —
  - a key-derived **permutation** scrambles every single byte, so the sample order is gone and the rhythm is gone with it;
  - then a stream cipher or AES-256-CTR layers on top, so it reads as pure noise;
  - **8 key slots with only 1 real and 7 random decoys**, plus fake `VFXLOCK1` / `VFXLOCK2` / `RIFF` / `vfxL` headers and fake `key: / hint: / pin: / pass:` strings to bait anyone guessing keys or unpacking by hand;
  - the original name, hint and length are sealed in the innermost layer, so only this app's decoder can reapply the same permutation and give the rhythm back;
  - **no corruption, guaranteed**: fully reversible at byte level and byte-identical after unlocking. Right after locking it self-checks by decrypting once; if the result isn't identical it aborts and writes nothing.

**1. Whole-file lock (any format)**
- File name, extension, key, hint and cipher are all yours to set.
- Any extension works: `.vfxlock`, `.bin`, `.dat`, `.png`. The original name is stored inside and restored on unlock.
- Two ciphers: stream (fast) or AES-256-CTR (standard).
- The hint is stored in plain text and shown on unlock, in case you forget.
- No plaintext key is kept, only an 8-byte tag; a wrong key is reported as "wrong key" without damaging anything.

**2. Lock in place (WAV only, normal level)**
- The header stays valid and only the `data` chunk is encrypted, so other players still play it — as pure noise. A `vfxL` chunk at the end holds the lock and only the right key reopens it.
- Verify it yourself: play the file in any system player, you should hear static.

`.vfxlock` files in the work folder open straight into the workshop, no import step.

---

## 6. Work folder and safety

- Default `/Internal storage/修改声音`, changeable (sub/folders allowed).
- **Only files it created are modified**: photos, documents and other apps' audio are listed as read-only and never deleted, overwritten or rewritten.
- The storage root, `/Android` and shared system folders (DCIM, Downloads, Ringtones…) are rejected as work folders.
- No network permission is needed; audio never leaves the phone.

---

## 7. Language

The UI follows the system language: Chinese for Chinese systems, English for everything else. There is no language switch — two hard-coded sets of strings, no translation API, no network.

---

## 8. FAQ

**Why can't I see exported files in the gallery?**
Audio doesn't go to the gallery. Check "Work folder" or browse `/Internal storage/修改声音`.

**I forgot the key.**
Then it's gone for good. Only a verification tag is stored, never the key — otherwise the lock would be pointless.

**Why did editing an MP3 break the whole file?**
MP3 is a chain of frames with no single header. For stability, export a 16-bit WAV from the processor first, then play in the workshop.

**I destroyed it too hard.**
Tap Reset in the top bar, or apply a gentler preset. The original file was never modified.

---

## 9. Changelog

| Version | Highlights |
| --- | --- |
| v1.0–1.3 | Recording, processor, 22 presets / 50 parameters, import, early script console |
| v2.1 | Dropped the unreliable salvage feature, added 6 export formats and 7 sample rates |
| v2.2 | Parameters 50 → 112, new "Destroy This Audio" preset, many more instructions |
| v2.3 | Byte Workshop: container detection, 18 byte tricks, hand editing |
| v2.4 | 7 views, 8/16/32 bytes per row, structure map, key lock |
| v2.5 | Lock any format with any extension, custom file names, AES-256, hints |
| v2.6 | Chinese/English following the system; `.vfxlock` unlocks from the work folder |
| v2.7 | Two lock levels: normal / **advanced (decoy slots + byte permutation + post-lock self-check)**, fully lossless |

---

## 10. License

The source is public: change it, build it, share it with friends.
**One rule: the package name `com.gaisound.voicefx` must not be changed.** Details in `说明.md`.
