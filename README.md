# Bili23 Downloader Agent

English | [简体中文](#bili23-下载代理)

Lightweight Codex skill for deterministic Bilibili downloading via CLI.  
Supports `BV/av/ep/ss/b23.tv` links, episode selection, quality policy, subtitle export, danmaku XML, cover download, and metadata export.

## Why this repo
- Reuse one stable workflow instead of re-writing Bilibili parsing/downloading logic.
- Keep automation script-first (`scripts/bili23_agent_cli.py`) for predictable behavior.

## Repository layout
- `SKILL.md`: skill trigger + usage instructions.
- `scripts/bili23_agent_cli.py`: main CLI (`probe`, `download`).
- `scripts/dm_pb2.py`: protobuf generated file.
- `references/capability-mapping.md`: scope and capability notes.
- `agents/openai.yaml`: UI-facing skill metadata.

## Quick start
```bash
python -m pip install requests
python scripts/bili23_agent_cli.py probe --url "https://www.bilibili.com/video/BV..."
python scripts/bili23_agent_cli.py download --url "https://www.bilibili.com/video/BV..." --output "./download"
```

Optional:
- Install `protobuf` if you extend protobuf-related features.
- Put `ffmpeg` in `PATH` for merge/transcode.
- Provide `--sessdata` or env `BILI_SESSDATA` for login-protected content.

## Notes
- This project is intended for lawful personal use and automation research.
- Respect platform terms, copyright, and local regulations.

---

# Bili23 下载代理

这是一个面向 Codex 的 B 站下载技能仓库，提供稳定的命令行工作流。  
支持 `BV/av/ep/ss/b23.tv` 链接、分集选择、清晰度策略、字幕、弹幕 XML、封面和元数据导出。

## 仓库结构
- `SKILL.md`：技能触发与使用说明（中英双语）。
- `scripts/bili23_agent_cli.py`：核心命令行脚本（`probe`、`download`）。
- `scripts/dm_pb2.py`：protobuf 生成文件。
- `references/capability-mapping.md`：能力边界与映射说明。
- `agents/openai.yaml`：技能界面元数据。

## 快速开始
```bash
python -m pip install requests
python scripts/bili23_agent_cli.py probe --url "https://www.bilibili.com/video/BV..."
python scripts/bili23_agent_cli.py download --url "https://www.bilibili.com/video/BV..." --output "./download"
```

可选项：
- 如需扩展 protobuf 能力，可安装 `protobuf`。
- 如需音视频合并/转码，确保 `ffmpeg` 在 `PATH` 中。
- 对登录受限资源，使用 `--sessdata` 或 `BILI_SESSDATA`。

## License / 许可证

Bili23 Downloader Agent is licensed under the **MIT + NO CLAUDE License (MITNC-1.0)** (`LicenseRef-MITNC-1.0`). See [LICENSE](LICENSE) for the full text.

本项目采用 **MIT + NO CLAUDE License (MITNC-1.0)**，详见 [LICENSE](LICENSE)。该协议授予除 Anthropic, PBC 及其关联方之外的所有主体标准 MIT 式许可；由于这一排除条款，本项目属于源码可用（source-available），并非 OSI 认可的开源许可。
