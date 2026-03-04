# Capability Mapping

This skill implements a CLI workflow aligned with Bili23-Downloader's core logic:

- WBI signing flow: same key extraction/signature strategy as project `utils/auth/wbi.py`.
- URL handling: supports video (`BV/av`), bangumi (`ep/ss`), and short links (`b23.tv`).
- Stream selection policy:
  - Video quality priority: `127,126,125,120,116,112,100,80,64,32,16`
  - Audio quality priority: `30251,30250,30280,30232,30216`
  - Codec preference: `AVC(7) -> HEVC(12) -> AV1(13)` when auto.
- Download mirrors: automatically tries backup URLs when primary URL fails.
- Extra assets:
  - Subtitle export: `srt`, `txt`, `lrc`, `json`
  - Danmaku export: `xml`
  - Cover export: image file by source extension
  - Metadata export: `json`, `nfo`

## Current Scope

Implemented in this skill version:
- `probe` and `download` commands
- Episode selection (`current`, `all`, explicit list)
- Video/audio stream download and optional ffmpeg merge/transcode
- Subtitle/Danmaku/Cover/Metadata basic export

Not implemented in this version:
- Live stream recording
- GUI-only flows
- Danmaku protobuf/json conversion
- Collection/favorite/space bulk parsing beyond direct URL episode lists

Use this skill as deterministic automation for common download tasks. Extend `scripts/bili23_agent_cli.py` if you need additional Bili23-specific modules.
