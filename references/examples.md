# 高质量视频提示词标杆示例（Benchmark Examples）

示例 1–3 展示卡点、互动与舞蹈结构，示例 4 对照不同模型写法，示例 5–6 展示侧窗视差和跟拍改稿。按用户要求选择片段。

---

## 示例 1 · 多镜头参考图卡点（十段式，10 秒 `16:9`）

```text
**人物：**
人物的长相、发型、妆容、服装穿搭和配饰全部严格按照【参考图】，每个镜头都保持脸部、身材和服装一致，不要改变造型。

**场景：**
温馨的日系居家室内，人物坐在木地板上。左侧背景是一面落地镜，映出白色衣柜门和一只坐在地上的黑猫；右侧是白色纱帘与窗边。午后暖金色阳光斜射进来，在人物和墙面形成百叶窗条纹光影。

**道具：**
- 一片白吐司，中间镂空成一个爱心形状。
- 头顶戴着一个吐司边造型的小发夹（如参考图已有头饰则省略）。

**分镜与动作（10秒，5个卡点镜头）：**
1. 0–1.5秒，近景特写：人物嘴里咬着爱心镂空吐司，单手扶着吐司，眼神无辜直视镜头，镜头微微仰拍。
2. 1.5–4.3秒，中景：人物一手拿吐司，另一只手从唇边向镜头送出一个飞吻。
3. 4.3–6.3秒，近景特写：再次咬住爱心吐司，侧面微低头后抬眼看镜头，发丝自然散落脸侧。
4. 6.3–7.6秒，中景：一手拿吐司，一手拨开耳边碎发，表情慵懒看向镜头。
5. 7.6–10秒，中近景：一手扶头顶，咬着爱心吐司静静凝视镜头，以轻微呼吸感与发丝轻晃收尾。

**运镜：** 手机手持微晃，偏低角度仰拍；每次切镜严格卡在音乐重拍上，干脆利落。
**风格：** 抖音/小红书氛围感卡点短视频，写实，暖色调午后柔光滤镜，肤色通透，自然光斑与浅景深。
**音频：** 节奏感强的流行卡点音乐。
```

如有独立负向框，可填“吐司变形、爱心镂空消失、人物重复”。

> **设计解析**：先用落地镜+黑猫+百叶窗光影锚定空间层次，再把 10 秒拆为 `1.5s / 2.8s / 2.0s / 1.3s / 2.4s` 五个单动作节拍，避免一拍塞多动作导致手部与吐司穿模。

---

## 示例 2 · 第一人称 POV（一镜到底四段式 + 手机真实感，10 秒 `9:16`）

```text
竖屏 9:16，第一人称男友视角（POV），夜晚公寓玄关。整体是真实 iPhone 手机生活抓拍，安静、松弛、情绪暧昧升温。

0–2秒：门被钥匙推开，“你”走进玄关，镜头带真实手机手持晃动，暖光铺在木地板上。她听到动静从墙边转身，眼神先落在镜头上，嘴角带笑朝你走来。
2–5秒：她在你面前站定，微仰头直视镜头，慢慢眨眼，手指轻轻勾住你的衣领往下拽，把距离拉近。
5–8秒：她另一只手顺势搭上你肩头再向前半步，碎发和衬衫衣料随贴近轻晃，目光在眼睛与嘴唇间停留。
8–10秒：她贴近镜头几乎耳语的气声轻声说：“……怎么现在才回来呀。”尾音上扬拖软，口型自然同步，镜头因贴近产生轻微对焦呼吸与晃动，在这一瞬自然结束。

人物表现：年轻成年东方女性，松弛、轻熟、带一点等久了的嗔怪。
镜头语言：iPhone 主摄普通视频模式，真实手持晃动与对焦呼吸，10 秒一镜到底不切镜；禁用稳定器、环绕与慢动作。
声音：开门声、钥匙窸窣、空调底噪、赤脚踩木地板轻微摩擦、衣料摩擦，台词带气声清晰自然。
限制：拍摄者全程不露脸，不要夸张扭腰走秀、不要低俗露骨、不要面部漂移、不要手指畸形、不要过度磨皮、不要电影级浅景深、不要字幕水印。
```
> **设计解析**：严格用 `0–2 / 2–5 / 5–8 / 8–10s` 完成情绪递进，并用“禁用稳定器、禁用电影级浅景深、保留对焦呼吸”减少过度平滑的广告感。

---

## 示例 3 · 英文舞蹈卡点（Format lock + TEMPO LOCK + Master，多段拼接）

```text
Format lock: Aspect ratio 9:16 — keep exact vertical framing, no cropping or letterbox change.
TEMPO LOCK: Real-time 1x speed throughout — music grid 130.4 BPM (about 0.46s per beat). Land each change on the beat and hold the closing pose. Only hair tips and the dress hem may lag half a beat behind the hips.

Master (include verbatim with every clip):
DANCE DECLARATION: Pure dance video — one young woman dancing continuously from first frame to last against a plain light-gray studio wall; no miming lyrics, no narrative pauses.
Identity & costume lock: One young East Asian woman in her mid-twenties, oval face, fair skin, natural makeup, long straight dark-brown hair past chest, wearing a fitted pale teal-green floral qipao with black frog buttons and knee-length hem.
Setting & composition: Plain light-gray studio wall and pale floor, centered framing from head top to shins.
CAMERA: Locked tripod, no camera movement throughout.

Clip 1 (0–10s):
- 0.0–1.84s: Rhythmic in-place alternating fist-pounding motif in front of torso, sharp hip bounce on each beat.
- 1.84–3.68s: Quick torso twist left-right with crisp elbow snaps on beats, hair swinging half a beat behind.
- 3.68–7.36s: Alternate side steps for eight beats, arms swinging with each weight shift.
- 7.36–9.20s: Draw both forearms inward over four beats, landing square to camera.
- 9.20–10s: Hold the final pose as the dress hem settles.
Avoid: Slow motion, languid floating, face drift, costume change, warped hands, extra fingers, text, subtitles, watermarks.
```
> **设计解析**：舞蹈最怕 AI 自动放慢动作或改成摆拍 MV。通过 `TEMPO LOCK` 给出精确 BPM 与节拍间隔，并用 `DANCE DECLARATION` 声明纯舞蹈不演歌词，明确动作力度和停顿位置。

---

## 示例 4 · 同一创意的跨模型协议改写对比（10 秒咖啡店雨天单镜）

**通用标准核心**：穿米色风衣的年轻女子坐在咖啡馆窗边，听见门铃响后转头微笑，用自然普通话轻声说“你终于来了”，窗外细雨落下，镜头缓慢推近，柔和日光，真实质感。

以下假设目标入口已绑定相应素材，且支持同步音频。标签以实际入口为准。

- **Seedance 2.5**。若已绑定人物参考，开头写“@图1 仅提供女子的外貌与米色风衣。女子坐在雨天咖啡馆的窗边，听见门铃才转向镜头。”接上原稿的微笑、台词与推镜。
- **Kling 4.0**。若人物图对应 `@image_1`，用它替换上例标签，声音可单列 `Sound: Rain on glass, then a door chime. The woman says softly in Mandarin: "你终于来了".`
- **LTX-2.5**。已有窗边首帧时直接写变化。 `The camera eases closer. A door chime sounds over soft rain on glass. The woman turns toward the camera, smiles and says softly in Mandarin: "你终于来了".`

---

## 示例 5 · 乘客侧窗出隧道

参数为 6 秒、16:9、手机横拍、一镜到底。这里选择在景色显现时发出惊叹，安静观察版可以只留车厢声。

```text
乘客坐在行进的列车里，手机后置镜头水平正对身侧玻璃。画面下缘只有一线窗台，始终与画面底边平行。全程是这台手机拍下的画面。

0–2.2 秒　窗外漆黑，车厢微光让玻璃映出一双手横握手机的淡淡轮廓。车轮声低沉而有节奏。
2.2–2.5 秒　车窗越过隧道口，日光从侧面骤然铺满画面，自动曝光迅速回落。
2.5–6 秒　阳光照亮整片翠绿峡谷。近处崖边树梢快速横掠，远山同向缓移，谷底河流在两山间展开。山谷显现时，近处乘客轻声叹出“哇——”，尾音融进持续的车轮声。
```

---

## 示例 6 · 咖啡店门口的向前跟拍

参数为 8 秒、9:16、手机手持、一镜到底。若人物参考仅供外貌与穿搭，保留背影开场。假设入口支持普通话对白。

```text
傍晚步行街，咖啡店外。摄影者举着手机往前走，镜头与成年女子肩膀齐高。街声很轻，近处能听见两人的脚步。

0–2 秒　女子背对镜头向前走过两张露天桌。摄影者从三步外跟到一步半远，画面随左右脚落地轻轻起伏，桌沿依次从画面下方滑出。
2–3 秒　她听见脚步靠近，放慢脚步，回头看见镜头。摄影者随她停下。
3–4.5 秒　她用普通话轻声说“别拍我了”，抬起的手掌从画面下缘靠近，说到尾字才短暂挡住镜头。
4.5–5.5 秒　她放下手，轻轻呼气，抿着的嘴角忍不住翘起来。
5.5–7 秒　她看着镜头，用普通话半开玩笑地问“拍够了吗？”，眉梢略抬。
7–7.5 秒　她伸手轻拍摄影者肩头，袖口掠过画面边缘，传来一声轻轻的衣料闷响。
7.5–8 秒　接触的瞬间手机向右下方一偏，路面晃入画面，余晃还没完全停下就结束。
```

**若反馈是“最后半秒甩得太猛，只改这里”**，只交付下面这一行。

```text
7.5–8 秒　肩头被轻拍的瞬间，镜头向右下方小幅一沉，画面下沿带到一点石板路，随后轻轻回弹，停在她的笑脸上。
```
