[English](./README.md) | 简体中文

# Video Prompt Generator Skill（通用视频生成提示词技能）

一个**不绑定单一视频模型、也不绑定特定 AI Agent** 的通用 Skill，用于将零散想法转化为高质量、可直接投入生产的 AI 视频生成提示词（支持中文 / 英文）。沉淀自 **Muse Video**、**Seedance 2.5**、**Kling 4.0（可灵）**、**HappyWan（阿里万相 4.0）**、**MiniMax H3（海螺 3.0）** 与 **LTX-2.5** 等真实社区提示词库的实战规律。

---

## 怎么用

- **从一句话开始**。想法过简时，先用两三个选择题确定拍什么、从哪儿拍和节奏。可以直接回复“按推荐展开”。已有充分信息或要求直接出稿时，跳过问卷。
- **按反馈改一段**。例如“沿用 V4，只把出洞后的惊叹推迟半秒”。保留之前认可的构图、时长和台词，只交付请求的修改。
- **从分镜表出稿**。保留选中镜号、原有秒数和旁白原文，分镜独立可复制。
- **跨模型使用**。同词对比保留正文。指定适配时，按入口调整素材标签、声音与参数。模型示例包括 Muse、Seedance、Kling、HappyWan、HappyHorse、MiniMax、LTX、Veo、Sora、Runway 和 Luma。具体能力以所用平台与版本为准。

从[七个模板](./references/templates.md)中按需选用多镜卡点、互动 POV、手机自拍、舞蹈、转场、长片或单镜结构。[完整示例](./references/examples.md)包含火车侧窗出隧道、咖啡店跟拍及局部修改。这个 Skill 负责写提示词，不调用视频生成服务。

## 仓库结构

```text
video-prompt-generator/
├── SKILL.md                               # 主工作流、引导提问与改稿检查
├── references/
│   ├── templates.md                       # 7 大场景结构模板（A–G）
│   ├── model-dialects.md                  # 模型写法对照表与 5 步迁移清单
│   ├── realism-and-avoid-lexicon.md       # 反 AI 手机真实感、运镜、BPM、声场与负向词库
│   └── examples.md                        # 标杆示例与跨模型改写对照
├── README.md
├── README.zh-CN.md
└── LICENSE
```

---

## 安装方式

将本仓库克隆到你所用 Agent 的全局或项目 `skills` 目录即可：

```bash
# Antigravity / Gemini config skills 目录
git clone https://github.com/yeskery/video-prompt-generator.git ~/.gemini/config/skills/video-prompt-generator

# 通用 ~/.agents/skills 目录
git clone https://github.com/yeskery/video-prompt-generator.git ~/.agents/skills/video-prompt-generator

# Claude Code skills 目录
git clone https://github.com/yeskery/video-prompt-generator.git ~/.claude/skills/video-prompt-generator
```

---

## 使用示例

- **简短想法（自动触发引导提问）**：
  > 「帮我写一个咖啡店偶遇的视频提示词」
- **指定模型生成**：
  > 「用 Kling 4.0，我有 1 张女主参考图，想要一个 10 秒 9:16 的厨房变装转场提示词」
- **已有提示词跨模型改写**：
  > 「把这条 Muse Video 提示词转换成 LTX-2.5 首帧图生视频格式」

---

## 致谢与许可

- 本 Skill 中的多模型提示词方法论与协议总结参考自 [apimodels](https://github.com/apimodels) 整理的开源社区提示词库（`muse-video-prompts`、`awesome-seedance2.5-prompts`、`kling-4-0-prompts`、`happywan-prompts`、`stunning-minimax-h3-prompts`、`ltx-2-5-prompts`）。
- 基于 [MIT License](./LICENSE) 开源。
