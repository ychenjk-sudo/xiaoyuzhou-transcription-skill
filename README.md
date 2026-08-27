# 小宇宙播客转录 Skill

将小宇宙播客链接自动转录为文字，生成结构化总结和逐字稿。

## 功能特性

- 🎙️ 自动提取小宇宙音频链接
- 🤖 使用 Qwen ASR (qwen3-asr-flash-filetrans) 转录，支持 8 小时长音频
- 👥 按说话人分段 + 时间戳
- 📝 超过 300 字自动分段
- 📌 AI 生成核心要点和 Q&A（按主题分组）

## 模型配置

| 步骤 | 模型 | 说明 |
|------|------|------|
| ASR 转录 | `qwen3-asr-flash-filetrans` | 阿里云语音识别 |
| 核心要点 | Agent 当前会话模型 | 由 Agent 生成 |
| 关键问答 | Agent 当前会话模型 | 由 Agent 生成 |
| 逐字稿格式化 | 无需模型 | Python 脚本处理 |

## 安装

### Hermes Agent

```bash
# 方式一：从 SKILL.md URL 直接安装
hermes skills install https://raw.githubusercontent.com/ychenjk-sudo/xiaoyuzhou-transcription-skill/main/SKILL.md

# 方式二：clone 后手动复制
git clone https://github.com/ychenjk-sudo/xiaoyuzhou-transcription-skill.git
cp -r xiaoyuzhou-transcription-skill ~/.hermes/skills/xiaoyuzhou-transcription
```

### OpenClaw

```bash
git clone https://github.com/ychenjk-sudo/xiaoyuzhou-transcription-skill.git
cp -r xiaoyuzhou-transcription-skill /path/to/openclaw/skills/xiaoyuzhou-transcription
```

## 环境变量

```bash
export QWEN_API_KEY="sk-xxx"  # 阿里云 DashScope API Key
```

在 Hermes Agent 中，将此变量添加到 `~/.hermes/.env`：

```bash
echo 'QWEN_API_KEY=sk-xxx' >> ~/.hermes/.env
```

## 使用方法

### 方式一：直接发送链接给 Agent

发送小宇宙链接，Agent 会自动识别并执行转录流程。

### 方式二：手动执行脚本

```bash
# Step 1: 转录音频
./scripts/transcribe.sh "https://www.xiaoyuzhoufm.com/episode/xxxxx" /tmp/raw.json

# Step 2: 格式化逐字稿
python3 ./scripts/format_transcript.py /tmp/raw.json /tmp/formatted.md

# Step 3: 由 Agent 生成核心要点和 Q&A
```

## 输出格式

```markdown
# [播客名称] [期号]｜[标题]

**播客链接**: https://www.xiaoyuzhoufm.com/episode/xxxxx
**主播**: [主播名]（[身份介绍]）
**嘉宾**: [嘉宾名]（[身份介绍]）

---

## 📌 核心要点

### 1. [主题一]
- 要点内容
- 要点内容

### 2. [主题二]
- 要点内容

...

---

## ❓ 关键问答

### Q1: [问题]？
[回答内容]

### Q2: [问题]？
[回答内容]

...

---

## 📝 逐字稿

**说话人** [00:00:00]
段落内容...

**说话人** [00:01:23]
段落内容...
```

## 兼容性

| Agent 平台 | 支持情况 |
|------------|---------|
| Hermes Agent | ✅ 完整支持 (v1.1.0+) |
| OpenClaw | ✅ 完整支持 |

## 文件结构

```
xiaoyuzhou-transcription/
├── SKILL.md                    # Skill 定义（兼容 Hermes / OpenClaw）
├── README.md                   # 本文件
└── scripts/
    ├── transcribe.sh          # 转录脚本
    └── format_transcript.py   # 格式化脚本
```

## 依赖

- `curl`
- `jq`
- `python3`

## License

MIT
