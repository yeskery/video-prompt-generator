English | [简体中文](./README.zh-CN.md)

# Video Prompt Generator Skill

A **model-agnostic & agent-agnostic** AI coding/chat agent skill for turning rough or detailed video ideas into production-grade AI video generation prompts (Chinese or English), built on empirical patterns distilled from real community video prompt corpora across **Muse Video**, **Seedance 2.5**, **Kling 4.0**, **HappyWan (Wan 4.0)**, **MiniMax H3**, and **LTX-2.5**.

---

## Core Features

- **3-Tier Guided Intake Gate (No Blind Guessing)**: Evaluates user input across 6 core dimensions (format/genre, subject & reference assets, setting/lighting/props, timeline/actions, visual realism & camera, specs/audio/target model). When an idea is too brief (missing ≥ 3 dimensions), the agent pauses and guides the user with **3–4 numbered multiple-choice questions** (with recommended defaults) plus a fast-track option before drafting.
- **Two-Layer Prompt Architecture**:
  - **70–80% Universal Director Core**: Single-action-per-beat timeline discipline, fixed identity anchors (`<Subject>` / `@Name`), anti-AI smartphone realism cues (handheld shake, focus breathing, AE drift, compression grain, no HDR), physical continuity, layered audio, and targeted negative constraints.
  - **20–30% Model Dialect Adapter** ([`references/model-dialects.md`](./references/model-dialects.md)): Adapts asset `@` tagging syntax, duration/shot splitting, forced-audio requirements, first-frame image-to-video rules, parameter placement, and negative-prompt handling when targeting a specific model.
- **7 Battle-Tested Structural Templates (A–G)** in [`references/templates.md`](./references/templates.md):
  - **A**: Multi-shot beat-sync with reference sheet (10-section layout)
  - **B**: First-person / Boyfriend POV (10s continuous one-take, 4 emotional beats + lip-sync)
  - **C**: Mobile-realism selfie / Vlog (CN & EN anti-AI look)
  - **D**: Dance beat-sync (`1x real-time` + BPM / `TEMPO LOCK`)
  - **E**: Whip-pan & concealed hard-cut makeover transitions (no morph/particles)
  - **F**: Cinematic / Period / Fantasy / Multi-clip long-form (`State Inheritance` & `Format lock + Master + Clip`)
  - **G**: Sequential single-shot cinema & layered 3D-space ASMR
- **Agent-Agnostic Portability**: Uses standard Agent Skills structure (`SKILL.md` + `references/`) and plain numbered choice prompts with zero hard dependency on any single agent's proprietary tools.

---

## Supported Models

Works in **Universal Standard Mode** by default, or outputs protocol-aligned prompts for:

| Model | Key Protocol Adaptations Handled |
| :--- | :--- |
| **Meta Muse Video** | 10-section CN / `Format lock + Master` EN, ≤4000-char API segments, mutual exclusion of start-frame vs 1–4 reference images |
| **Seedance 2.5** | `@图1` / `@视频1` / `@音频1` role + exclusion syntax, 30s state-inheritance staging, single-action-per-beat rule |
| **Kling 4.0** | Strict `@image_1` / `@video_1` / `@first_frame` / `@Mia` mapping, mandatory `Sound:` + language-tagged dialogue, parameter separation |
| **HappyWan (Wan 4.0)** | Separate `图1` / `视频1` / `音频1` 1-based indexing, `[0-8s][8-20s]` hard-cut staging up to 45s, start/end vs `reference_*` guard |
| **MiniMax H3** | Frame-accurate audio cue tables, up to 6000+ char scripts, 9-image + 3-video + 3-audio Omni Reference |
| **LTX-2.5** | Single-paragraph chronological shot flow, no negative-prompt API field (inline constraints), action-only text when start-frame is provided |
| **Veo 3.1 / Sora / Runway / Luma** | Audio-visual causality or pure-visual translation (stripping unsupported audio instructions) |

---

## Repository Structure

```text
video-prompt-generator/
├── SKILL.md                               # Main agent workflow, 3-tier intake gate & quality rules
├── references/
│   ├── templates.md                       # 7 structured prompt templates (A–G)
│   ├── model-dialects.md                  # Multi-model protocol table & 5-step porting checklist
│   ├── realism-and-avoid-lexicon.md       # Anti-AI phone realism, camera, BPM, audio & Avoid lexicon
│   └── examples.md                        # Annotated benchmark examples & cross-model rewrites
├── README.md
├── README.zh-CN.md
└── LICENSE
```

---

## Installation

Clone this repository into your agent's global or project skills directory:

```bash
# Antigravity / Gemini config skills directory
git clone https://github.com/yeskery/video-prompt-generator.git ~/.gemini/config/skills/video-prompt-generator

# Generic ~/.agents/skills directory
git clone https://github.com/yeskery/video-prompt-generator.git ~/.agents/skills/video-prompt-generator

# Claude Code skills directory
git clone https://github.com/yeskery/video-prompt-generator.git ~/.claude/skills/video-prompt-generator
```

---

## Usage Examples

- **Brief idea (triggers guided intake)**:
  > "Write a video prompt for a girl turning around and smiling in a rainy café."
- **Model-specific prompt**:
  > "Using Kling 4.0 with 1 character reference image, create a 10s 9:16 kitchen makeover transition prompt."
- **Cross-model conversion**:
  > "Convert this Muse Video prompt into LTX-2.5 image-to-video format."

---

## Acknowledgments & License

- Prompting patterns and protocol insights were distilled from community-published prompt collections curated by [apimodels](https://github.com/apimodels) (`muse-video-prompts`, `awesome-seedance2.5-prompts`, `kling-4-0-prompts`, `happywan-prompts`, `stunning-minimax-h3-prompts`, and `ltx-2-5-prompts`).
- Licensed under the [MIT License](./LICENSE).
