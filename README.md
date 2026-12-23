# 修改声音 VoiceFX

一个纯本地、不联网的安卓变声 / 毁声 / 造声 / 字节级改音频小工具。零第三方依赖，界面全部用代码搭，`minSdk 24 / targetSdk 34`。

**流程**：录音或导入音频 → 处理台（112 个参数 / 23 个预设 / 自写算法脚本）→ 试听 → 按任意格式导出到指定目录。还能进「二进制工坊」直接按字节改文件，或者用「密钥锁」把音频锁起来。

## 功能

- **处理台**：112 个参数分 18 页（基础/破坏/电子/频率/音色/空间/合唱/镶边/和声/节奏/人声/噪声/撕裂/极端/频谱/时间/动态/怪声），23 个预设（含「彻底毁灭该音频」），🎲 随缘一发，折磨程度总滑杆。
- **算法台**：自带声音指令解释器（不是 Python、不联网），100+ 条指令、`p 字段 值` 直写底层参数、12 个算法预选、自动分析（gain/tone/pitch/space）。
- **二进制工坊**：识别 WAV/MP3/M4A/OGG/FLAC；18 个字节级玩法；7 种视图（十六进制/十进制/二进制/八进制/字符/int16 采样/结构标注）；每行 8/16/32 字节；手写字节；内置新手指南。
- **密钥锁**：锁成 `.vfxlock`（整体加密，改名也打不开），或原地锁 WAV 的 `data` 区（播放器能播但只剩噪声）。迭代 SHA-256 派生 + 计数器密钥流，错密钥直接拒开。
- **导出**：WAV 16/24/32f/8bit、裸 PCM、M4A，采样率 7 档、声道 2 档。
- **工作目录**：可指定任意目录，自有文件登记制 + 危险目录保护。

## 源码结构

```
app/src/main/java/com/gaisound/voicefx/
├── MainActivity.java      录音页：权限、AudioRecord、实时波形、导入
├── ProcessActivity.java   处理台：预设、18 页参数、试听、导出
├── ScriptActivity.java    算法台 UI
├── HexActivity.java       二进制工坊 UI
├── FilesActivity.java     工作目录页
├── EffectParams.java      116 个参数字段 + 23 个预设
├── DspEngine.java         基础 DSP 链
├── ExtraFx.java           62 个扩展效果（颗粒/整形/频谱/调制/动态）
├── ScriptEngine.java      声音指令解释器
├── HexEdit.java           字节层：容器识别、18 个玩法、多视图、指南
├── LockBox.java           密钥锁：派生、密钥流、整体锁、原地锁
├── Formats.java           6 种导出格式 + 重采样
└── AudioDecoder / AudioRecorder / AudioPlayer / WavIO / M4aEncoder / WaveformView / Ui / StorageHelper / Permissions
```

## 构建

无 Android Studio 也能编：`aapt2 compile/link → javac → d8 → zipalign → apksigner`，脚本见 `tools/build-apk.sh`。需要 JDK 17 + Android SDK（build-tools 34、platform android-34）。

## 说明

- 原件永不覆盖：产物另存 `_已修改` / `_二进制` / `_上锁` 后缀。
- 不联网、不上传、不采集任何数据。
- 密钥不落盘，忘了就真的解不开。
