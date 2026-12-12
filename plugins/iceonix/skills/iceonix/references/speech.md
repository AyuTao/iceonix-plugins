# 字幕与配音

转文字、配音和声音克隆。本地配音与声音克隆使用 VoxCPM2；选择 Gemini 在线转写或配音时会上传音频并调用用户在冰爪里配置的 Gemini Key。

转写、配音可能要几十秒到几分钟，中间不逐步播报，只在需要确认输入文件时和给最终结果时说话。

## 工具

| 用途 | MCP 工具 | CLI（仅没有 MCP 时） | 产物 |
|---|---|---|---|
| 语音转字幕 | `transcribe_video` | `iceonix transcribe` | 字幕段（start/end/text），可带词级时间 |
| 查看 TTS 提供方 | `list_tts_providers` | — | 配置与密钥是否就绪，不返回密钥 |
| 查看音色 | `list_tts_voices` | `iceonix voices list` | 本地克隆音色或 Gemini 预置音色 |
| 查看保存的克隆音色 | `list_clone_voices` | `iceonix voices list` | 稳定 `voiceId` |
| 文字转语音、声音克隆 | `synthesize_speech` | `iceonix tts` | WAV 音频 |
| 下载模型 | — | `iceonix download-model voxcpm2` | — |

CLI 装在 `/usr/local/bin/iceonix`，需要 macOS 15 以上和 Apple Silicon。

## 模型

本地配音模型需要先下载。不确定时先 `iceonix download-model voxcpm2`：已下载会立即返回，未下载会自动下，大模型要几分钟。也可以让用户在冰爪「AI 与模型 → 本地模型」里点下载。

| 用法 | 需要的模型 / 配置 |
|---|---|
| 本地配音与克隆 | `voxcpm2`（中文、声音克隆、文字造音色） |
| 在线转写 / 配音（Gemini） | 无本地模型；需要用户在冰爪里配置的 Gemini Key |

报「模型尚未下载」时，告诉用户模型大小并问是否现在下载，同意后下载再重试原命令。不要伪造结果。

## 转字幕

```bash
iceonix transcribe --video "/绝对路径/a.mov" --language zh-CN --engine gemini
```

- 用 `transcribe_video(videoPath, engine="gemini")` 转写，需要词级时间传 `includeWords=true`（CLI 加 `--include-words`）。Gemini 固定用逐字原话（VERBATIM）词表，最长 30 分钟，时间为源素材秒数；使用前确认用户已配置 Gemini Key 并同意上传音频。
- 语言：`zh-CN` / `en-US` / `ja-JP` / `ko-KR`。
- 输出 JSON 字幕段。用户要 SRT/VTT 文件时，请他在冰爪里导出，或你按 JSON 拼好再给他。

## 配音与克隆

```bash
iceonix tts --text "要合成的文字" --output "/绝对路径/out.wav" \
  --provider local --engine voxcpm2 --language chinese --voice-id "稳定 UUID"
```

- **保存的克隆音色**：先 `list_clone_voices`（CLI `iceonix voices list`）按名称选 `id`，再给 `synthesize_speech` 传 `voiceId`。不要猜文件路径。
- **一次性参考音**：`cloneRefPath`（CLI `--clone-ref /绝对路径/ref.wav`），建议再加 `cloneRefText`（CLI `--ref-text "参考音的逐字稿"`）。参考音 3～5 秒、单人、无音乐和混响最好；超过 5 秒只取前 5 秒并忽略文字稿。
- **Gemini 配音**：`synthesize_speech(provider=gemini)` 用用户自己的 Gemini Key；`list_tts_voices(provider=gemini)` 列预置音色（默认 Kore），`remoteVoice` 选音色。密钥只由用户在冰爪里保存，不要让用户发给你。
- **长文本**：VoxCPM2 自动按每段最多 80 字切分并对齐响度。
- **整篇保持同一音色（铁律）**：音色只在一次请求内稳定。整篇旁白尽量一次合成；确需分段调用时，每次都传同一个 `voiceId` 或同一份参考音。不要分多次只带 `instruct`（CLI `--instruct`），每次都会变成不同的声音。
- **逐句回听校对**：重要配音生成后，可用 `transcribe_video` 回听，把识别文字和原稿逐字对照，检查英文缩写、近音字是否读错或句尾被截掉；有错就改写文字重配这一句。
- 参数不兼容被拒绝时按错误改参数，不要删掉被拒的参数后假装音色没变。

## 拿到输入文件

聊天通道（如 Hermes 的微信、飞书）里，用户发的音视频可能只显示成占位符，文件其实已下载到本地缓存。不要卡住让用户给路径，自己找最新文件：

```bash
find ~/.hermes/cache/videos ~/.hermes/cache/documents ~/.hermes/cache/audios -type f \
  \( -iname "*.mov" -o -iname "*.mp4" -o -iname "*.wav" -o -iname "*.mp3" -o -iname "*.m4a" \) 2>/dev/null \
  -exec stat -f '%Sm %z %N' -t '%H:%M:%S' {} \; | sort -r | head -5
```

用最新文件前，先把文件名、时间和大小报给用户确认；连发了多个就列出来让他选。

## 汇报

- 告诉用户产物路径，或直接把音频、字幕内容发给他。产物默认写在用户指定目录或 `/tmp`。
- 本章只产出本地音频和字幕文件，不替用户发布；要发布按[发布与登录](publish.md)做。
