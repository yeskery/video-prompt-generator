# 高质量视频提示词标杆示例（Benchmark Examples）

以下 4 个精简示例覆盖最常用的结构范式，并在最后附「跨模型协议改写对比」，用于校准分镜颗粒度与限制写法。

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
2. 1.5–4.3秒，中景：人物一手扶头顶，另一只手先放到唇边做飞吻，再伸向镜头比可爱手势，同时俏皮眨单眼、歪头微笑。
3. 4.3–6.3秒，近景特写：再次咬住爱心吐司，侧面微低头后抬眼看镜头，发丝自然散落脸侧。
4. 6.3–7.6秒，中景：双手撩起头发，一手扶后脑一手拨弄耳边碎发，表情慵懒看向镜头。
5. 7.6–10秒，中近景：一手扶头顶，咬着爱心吐司静静凝视镜头，以轻微呼吸感与发丝轻晃收尾。

**运镜：** 手机手持微晃，偏低角度仰拍；每次切镜严格卡在音乐重拍上，干脆利落。
**风格：** 抖音/小红书氛围感卡点短视频，写实，暖色调午后柔光滤镜，肤色通透，自然光斑与浅景深。
**音频：** 节奏感强的流行卡点音乐。
**参数参考：** 16:9 横屏，10 秒。
**负面提示词：** 换脸、服装变化、吐司变形、爱心形状消失、手指畸形、多余肢体、把参考拼图画入画面、画面闪烁、低清、水印、字幕。
```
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
> **设计解析**：严格用 `0–2 / 2–5 / 5–8 / 8–10s` 完成情绪递进，并用“禁用稳定器、禁用电影级浅景深、保留对焦呼吸”精准消灭 AI 广告塑料感。

---

## 示例 3 · 英文舞蹈卡点（Format lock + TEMPO LOCK + Master，多段拼接）

```text
Format lock: Aspect ratio 9:16 — keep exact vertical framing, no cropping or letterbox change.
TEMPO LOCK: Real-time 1x speed throughout — music grid 130.4 BPM (one beat every 0.46s). Every pose lands cleanly on its beat and leaves on the next; strictly NO slow motion or dreamy floating (only hair tips and dress hem may lag half a beat behind the hips).

Master (include verbatim with every clip):
DANCE DECLARATION: Pure dance video — one young woman dancing continuously from first frame to last against a plain light-gray studio wall; no miming lyrics, no narrative pauses.
Identity & costume lock: One young East Asian woman in her mid-twenties, oval face, fair skin, natural makeup, long straight dark-brown hair past chest, wearing a fitted pale teal-green floral qipao with black frog buttons and knee-length hem.
Setting & composition: Plain light-gray studio wall and pale floor, centered framing from head top to shins.
CAMERA: Locked tripod, no camera movement throughout.

Clip 1 (0–10s):
- 0.0–1.8s: Rhythmic in-place alternating fist-pounding motif in front of torso, sharp hip bounce on each beat.
- 1.8–3.6s: Quick torso twist left-right with crisp elbow snaps on beats, hair swinging half a beat behind.
...
Avoid: Slow motion, languid floating, face drift, costume change, warped hands, extra fingers, text, subtitles, watermarks.
```
> **设计解析**：舞蹈最怕 AI 自动放慢动作或改成摆拍 MV。通过 `TEMPO LOCK` 给出精确 BPM 与节拍间隔，并用 `DANCE DECLARATION` 声明纯舞蹈不演歌词，大幅提升动作力度。

---

## 示例 4 · 同一创意的跨模型协议改写对比（10 秒咖啡店雨天单镜）

**通用标准核心**：穿米色风衣的年轻女子坐在咖啡馆窗边，听见门铃响后转头微笑，用自然普通话轻声说“你终于来了”，窗外细雨落下，镜头缓慢推近，柔和日光，真实质感。

- **改写为 Seedance 2.5（有角色参考图 + 台词）**：
  - 加 `@图1` 职责与排除项（`@图1 提供<女子>的外貌与米色风衣穿搭，不要采用原图背景与姿势`），正文去掉 `10秒 9:16` 参数交给接口，结尾补「禁止把参考拼图画入画面、禁止复制主体」。
- **改写为 Kling 4.0（API 带参考图 + 强制音频）**：
  - 将 `@图1` 改为 `@image_1`（与请求数组严格对应），所有动作按时间段拆分并确保每段单动作，结尾必须加上 `Sound: Rain pattering on glass, café door chime, soft indoor murmur; <女子> says in Mandarin in a warm tone: "你终于来了".`
- **改写为 LTX-2.5（传入首帧图 `image_url`）**：
  - **删掉所有已在首帧图里定死的描述**（米色风衣、咖啡馆窗边外貌均不再重复写），只写发生的顺序动作、运镜与声音：`The woman turns her head from the rainy window toward the camera as a shop bell chimes, breaks into a warm smile, and says softly in Mandarin: "你终于来了". Slow smooth dolly-in on her face; soft rain on glass and gentle café room tone.`（且不传 `aspect_ratio`，并将禁止水印文字融入正文约束）。
