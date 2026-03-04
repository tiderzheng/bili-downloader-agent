---
name: bili23-downloader-agent
description: Download Bilibili media/assets with a deterministic CLI workflow based on Bili23-Downloader logic. Use for BV/av/ep/ss/b23 links, stream probing, media download, subtitles, danmaku XML, cover, and metadata export. 支持 B 站链接解析、探测与下载。
---

# Bili23 Downloader Agent / Bili23 下载代理

## Overview / 概述
Use this skill when the task is to parse and download Bilibili resources with a stable, script-first workflow.
当任务是解析并下载 B 站资源时，优先使用该技能的稳定命令行流程。

Always call `scripts/bili23_agent_cli.py` instead of reimplementing request/signing logic.
始终调用 `scripts/bili23_agent_cli.py`，不要重复实现请求与签名逻辑。

## Quick Start / 快速开始
1. Ensure Python 3.9+ is available.  
   确保 Python 3.9+ 可用。
2. Install dependencies / 安装依赖:
   - `pip install requests`
   - Optional / 可选: `pip install protobuf`
3. Optional / 可选: put `ffmpeg` in `PATH` for merge/transcode.  
   若需合并或转码，请确保 `ffmpeg` 在 `PATH` 中。
4. Run from this skill directory / 在技能目录执行:
   - `python scripts/bili23_agent_cli.py probe --url <bilibili_url>`
   - `python scripts/bili23_agent_cli.py download --url <bilibili_url> --output <dir>`

## Core Workflow / 核心流程
1. Run `probe` first to detect stream type, episode list, and qualities.  
   先执行 `probe`，确认流类型、分集与清晰度。
2. Choose episode scope / 选择分集范围:
   - `--episode current`
   - `--episode all`
   - `--episode 1,3,5`
3. Choose media mode / 选择下载模式:
   - `--content video_audio` (default)
   - `--content video`
   - `--content audio`
4. Choose quality policy / 选择质量策略:
   - `--video-quality auto|<id>`
   - `--audio-quality auto|<id>`
   - `--video-codec auto|avc|hevc|av1|<id>`
5. Enable extras when needed / 需要时附加资源:
   - `--subtitle-format none|srt|txt|lrc|json`
   - `--danmaku-format none|xml`
   - `--cover`
   - `--metadata-format none|json|nfo`

## Command Patterns / 命令示例
- Probe capability snapshot / 探测能力:
  - `python scripts/bili23_agent_cli.py probe --url "https://www.bilibili.com/video/BV..."`
- Download merged video+audio / 下载并合并音视频:
  - `python scripts/bili23_agent_cli.py download --url "..." --output "D:/downloads" --content video_audio`
- Download audio only + transcode / 仅音频并转码:
  - `python scripts/bili23_agent_cli.py download --url "..." --content audio --audio-format mp3 --ffmpeg ffmpeg`
- Download all episodes with extras / 全集+字幕弹幕封面元数据:
  - `python scripts/bili23_agent_cli.py download --url "..." --episode all --subtitle-format srt --danmaku-format xml --cover --metadata-format nfo`

## Input Rules / 输入规则
- Supported URLs / 支持链接: `BV`, `av`, `ep`, `ss`, `b23.tv`.
- For login-protected resources, use `--sessdata <value>` or env `BILI_SESSDATA`.  
  对登录受限资源，使用 `--sessdata` 或环境变量 `BILI_SESSDATA`。
- `--filename-template` placeholders / 占位符:
  - `{title}`, `{full_title}`, `{index}`, `{global_index}`, `{bvid}`, `{aid}`, `{cid}`, `{ep_id}`

## Output Behavior / 输出行为
- DASH streams are saved then merged to `mp4` unless `--no-merge`.  
  DASH 流默认先分离保存再合并为 `mp4`（除非 `--no-merge`）。
- FLV/MP4 multi-part streams are saved as `.partN.*`.  
  FLV/MP4 分段流保存为 `.partN.*`。
- Filenames are sanitized for Windows-safe paths.  
  文件名会做 Windows 安全字符清洗。

## Error Handling / 错误处理
- API returns `-101` or permission errors: retry with valid `SESSDATA`.  
  出现 `-101` 或权限报错时，使用有效 `SESSDATA` 重试。
- Merge/transcode fails: confirm `ffmpeg` is installed and callable.  
  合并/转码失败时，确认 `ffmpeg` 可执行。
- Primary mirror fails: script automatically tries backup mirrors.  
  主镜像失败时，脚本会自动尝试备用地址。

## Resources / 资源
- Main executable / 主程序: `scripts/bili23_agent_cli.py`
- Scope mapping / 能力映射: `references/capability-mapping.md`
