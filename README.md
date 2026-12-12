English | [简体中文](./README.zh-CN.md)

# Video Prompt Generator Skill

A **model-agnostic & agent-agnostic** AI coding/chat agent skill for turning rough or detailed video ideas into production-grade AI video generation prompts (Chinese or English), built on empirical patterns distilled from real community video prompt corpora across **Muse Video**, **Seedance 2.5**, **Kling 4.0**, **HappyWan (Wan 4.0)**, **MiniMax H3**, and **LTX-2.5**.

---

## How it works

- **Start with a rough idea.** The agent offers a few concrete choices for an open-ended brief. Accept the recommended combination or ask for a direct draft. A complete brief skips intake.
- **Revise a specific beat.** Try “Keep V4 and delay the gasp by half a second after the tunnel exit.” Preserve the approved camera path, timing and dialogue outside the edit.
- **Work from a shot list.** Keep selected shot IDs, durations and verbatim narration. Each shot gets a copyable prompt.
- **Compare or adapt.** A same-prompt comparison preserves the exact wording. An adaptation changes asset references, sound instructions and settings for the chosen interface. Examples cover Muse, Seedance, Kling, HappyWan, HappyHorse, MiniMax, LTX, Veo, Sora, Runway and Luma. Check current limits in the target interface.

Choose among [seven templates](./references/templates.md) for montages, POV, phone footage, dance, transitions, longer stories and single shots. See the [worked examples](./references/examples.md) for a train window reveal, a walking café shot and a targeted revision. This skill writes prompts only. It does not submit video jobs.

## Repository Structure

```text
video-prompt-generator/
├── SKILL.md                               # Main agent workflow, guided intake & revision checks
├── references/
│   ├── templates.md                       # 7 structured prompt templates (A–G)
│   ├── model-dialects.md                  # Model-specific examples & 5-step porting checklist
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
  > "Write a video prompt for a chance encounter at a café."
- **Model-specific prompt**:
  > "Using Kling 4.0 with 1 character reference image, create a 10s 9:16 kitchen makeover transition prompt."
- **Cross-model conversion**:
  > "Convert this Muse Video prompt into LTX-2.5 image-to-video format."

---

## Acknowledgments & License

- Prompting patterns and protocol insights were distilled from community-published prompt collections curated by [apimodels](https://github.com/apimodels) (`muse-video-prompts`, `awesome-seedance2.5-prompts`, `kling-4-0-prompts`, `happywan-prompts`, `stunning-minimax-h3-prompts`, and `ltx-2-5-prompts`).
- Licensed under the [MIT License](./LICENSE).
