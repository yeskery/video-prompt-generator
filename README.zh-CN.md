[English](./README.md) | 简体中文

# Video Prompt Generator Skill（通用视频生成提示词技能）

一个**不绑定单一视频模型、也不绑定特定 AI Agent** 的通用 Skill，用于将零散想法转化为高质量、可直接投入生产的 AI 视频生成提示词（支持中文 / 英文）。沉淀自 **Muse Video**、**Seedance 2.5**、**Kling 4.0（可灵）**、**HappyWan（阿里万相 4.0）**、**MiniMax H3（海螺 3.0）** 与 **LTX-2.5** 等真实社区提示词库的实战规律。

---

## 核心特性

- **输入太简时的三档智能引导（拒绝盲目脑补）**：收到需求后先从 6 个核心维度（视频类型、主体与参考素材、场景光线道具、动作节奏、质感运镜、规格声音与目标模型）扫描完整度。缺失 ≥ 3 项时暂停直接出稿，先用 **3–4 个编号选择题**（首项带推荐配置）引导补充，并提供「按推荐默认展开」快捷通道。
- **两层架构设计（通用内核 + 模型方言适配）**：
  - **70–80% 通用导演内核**：每段只放一个主要动作且不重复描述、固定主体命名锁身份、手机反 AI 真实感（手持微晃、对焦呼吸、曝光漂移、暗部噪点、禁 HDR）、物理连续性与分层声场。
  - **20–30% 模型方言适配**（[`references/model-dialects.md`](./references/model-dialects.md)）：指定目标模型时，自动对齐 `@` 素材语法、单段时长拆法、强制出声规则、首帧图生视频规则、参数位置与负向提示词安放方式。
- **7 套高频实战结构模板（A–G）**（[`references/templates.md`](./references/templates.md)）：
  - **A**：多镜头卡点（参考图十段式，含 0.3–1.5s 节拍与补充段）
  - **B**：第一人称 POV / 男友视角（10 秒一镜到底四段情绪递进 + 气声台词）
  - **C**：手机真实感自拍 / Vlog（中英双版，去 AI 塑料感）
  - **D**：舞蹈卡点（实时 1 倍速 + BPM / 英文 `TEMPO LOCK`）
  - **E**：变装 / 甩镜 / 遮挡物隐藏硬切转场（禁渐变与魔法粒子）
  - **F**：电影剧情 / 古风仙侠 / 多段长片（分阶段状态继承 & `Format lock + Master + Clip`）
  - **G**：单镜自然顺序电影段 & 治愈风光 / 沉浸式 ASMR（近中远三层空间声场）
- **跨 Agent 通用兼容**：遵循标准 Agent Skills 目录规范，采用通用编号选择题交互，不硬编码任何单一 Agent 的私有工具，可在 Antigravity、Claude Code、Codex、Cursor、Gemini CLI 等工具中直接使用。

---

## 支持的视频模型

不指定模型时默认输出**通用高配标准版**；指定模型时自动适配其协议规范：

| 目标模型 | 自动处理的协议细节 |
| :--- | :--- |
| **Meta Muse Video** | 中文十段式 / 英文 `Format lock + Master`、API ≤ 4000 字拆段、首帧图与 1–4 张参考图互斥 |
| **Seedance 2.5（即梦）** | `@图1 / @视频1 / @音频1` 职责与排除项写法、30s 分阶段状态继承、每段单动作不重复描述 |
| **Kling 4.0（可灵）** | 严格 `@image_1 / @video_1 / @first_frame / @Mia` 映射、强制 `Sound:` 与语种引号台词、参数剥离 |
| **HappyWan（万相 4.0）** | `图1 / 视频1 / 音频1` 独立从 1 编号、`[0-8s][8-20s]` 多景别硬切（最高 45s）、禁混传首尾帧与参考数组 |
| **MiniMax H3（海螺 3.0）** | 帧级音效表、支持 6000+ 字超长脚本、9 图+3 视频+3 音频 Omni Reference |
| **LTX-2.5** | 单镜按发生顺序一段话、API 无独立负向字段（禁忌融入正文）、传首帧后只写动作且不传 `aspect_ratio` |
| **Veo 3.1 / Sora / Runway / Luma** | 声画因果描述，或为纯视觉模型剥离无效音频指令并转为正向视觉锁定 |

---

## 仓库结构

```text
video-prompt-generator/
├── SKILL.md                               # 主工作流、三档输入引导闸门与写作铁律
├── references/
│   ├── templates.md                       # 7 大场景结构模板（A–G）
│   ├── model-dialects.md                  # 主流视频模型协议对比表与 5 步迁移清单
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
  > 「帮我写一个女生在雨天咖啡店回头微笑的视频提示词」
- **指定模型生成**：
  > 「用 Kling 4.0，我有 1 张女主参考图，想要一个 10 秒 9:16 的厨房变装转场提示词」
- **已有提示词跨模型改写**：
  > 「把这条 Muse Video 提示词转换成 LTX-2.5 首帧图生视频格式」

---

## 致谢与许可

- 本 Skill 中的多模型提示词方法论与协议总结参考自 [apimodels](https://github.com/apimodels) 整理的开源社区提示词库（`muse-video-prompts`、`awesome-seedance2.5-prompts`、`kling-4-0-prompts`、`happywan-prompts`、`stunning-minimax-h3-prompts`、`ltx-2-5-prompts`）。
- 基于 [MIT License](./LICENSE) 开源。
