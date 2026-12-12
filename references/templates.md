# 通用视频提示词七大结构模板（Templates A–G）

根据用户题材选取最匹配的模板并填充具体细节。参数、制作说明和负向词按需另列，交付时删除占位符和未选分支。若用户指定了特定模型，生成时再结合 [model-dialects.md](./model-dialects.md) 调整 `@` 引用、参数位置与负向字段。

---

## Template A · 多镜头卡点（参考图十段式，最通用）

适用：穿搭展示、氛围感卡点、人物高光变装/打卡（常见 `9:16` 或 `16:9`，`8–15s`）。

```text
**人物：**
人物的长相、发型、妆容、服装穿搭和配饰全部严格按照【参考图/主体锚点】，每个镜头都保持脸部、身材和服装一致，不要改变造型。

**场景：**
<具体室内外空间、背景层次、陈设细节>。时间是<时段>，<光线方向、光源色温与阴影质感>，整体是<核心氛围>。

**道具：**（无特殊道具可删去此段）
- <关键道具材质、颜色、尺寸与拿取方式>

**分镜与动作（<总时长>秒，<N>个卡点镜头）：**
1. 0–<t1>秒，<景别与机位>：<一个主要可见动作 + 表情/眼神 + 物理细节如发丝/衣料摆动>。
2. <t1>–<t2>秒，<景别与机位，切镜卡在重拍>：<具体身体姿态与互动动作>。
3. <t2>–<t3>秒，<景别与机位>：<具体动作与神态变化>。
...
（可选补充段：<t_last>–<总时长>秒，用于结尾收束定格，镜头极缓慢推近约 5%，以呼吸感和发丝轻晃收尾。）

**运镜：**
<拍摄载体如手机手持 / 固定支架 / 轻跟拍>，<镜头晃动与视角规律>，每次切镜都卡在音乐节拍上，切换干脆利落。

**风格：**
<社媒卡点实拍感 / 电影写实>，<色调滤镜>，<光影与肤质质感>，<景深>。

**音频：**
<音乐风格与 BPM 节奏感，切镜点对齐重拍；或写明台词/环境声>。

**参数建议（按平台填入接口或保留参考）：**
<画幅 9:16 或 16:9>，<时长>秒，写实。

**负面提示词 / Avoid：**
换脸、服装变化、身材比例改变、道具变形、手指畸形、多余肢体、画面闪烁、光影跳变、把参考拼图本身画入画面、复制主体、低清、水印、字幕。

**制作与剪辑用法（给用户的操作提示，不贴入模型）：**
- 参考图建议拼为「左侧人物大头特写 + 右侧全身服装三视图」。
- 若包含 0.3–0.5 秒的高频小跳切，建议生成一段连贯镜头后在剪辑软件裁帧加轻微缩放，比直接让 AI 硬切更稳。
```

---

## Template B · 第一人称 POV / 男友视角（一镜到底四段式）

若人物需要持续行走，用[示例 6](./examples.md)的前进跟拍替换下方站定动作。先确定摄影者与人物各自的移动方向和距离变化。

适用：日常互动、情侣/第一人称沉浸体验、带口型台词的情感短片（常见 `9:16`，`10s` 一镜到底）。

```text
竖屏 9:16，第一人称<关系/视角> POV，<时段与地点>。<整体拍摄载体与情绪基调，如真实手机生活抓拍，安静、松弛、情绪递进>。

0–2 秒：
<入镜方式与开场互动>，“你”的镜头带真实手机手持轻微晃动，<环境光铺陈>。<人物名字/称呼>听到动静后<转身/抬头/走向镜头>，眼神先落在镜头上，露出<初始微表情>。

2–5 秒：
<人物>走到你面前站定，<近距离眼神与小动作互动>，<情绪进一步拉近的肢体细节，避免夸大摆拍>。

5–8 秒：
<情绪或距离推到高潮的贴近动作>，<碎发/衣料/手部小物随贴近自然轻晃与反光>。

8–10 秒：
<人物>贴近镜头，用<气声/轻笑/嗔怪>的语气，自然说出：“<按自然语速能在剩余时间说完的短台词>”，尾音<上扬/拖软/停顿>，口型与声音自然同步。镜头因贴近产生轻微自动曝光与对焦呼吸变化，在这一瞬自然收尾。

人物表现：<年龄、外貌气质与穿搭锚点，若用参考图则声明严格锁脸锁服装>；核心情绪是“<一句话情绪内核>”。

镜头语言：手机主摄普通视频模式，真实手持感，轻微呼吸晃动与对焦呼吸，10 秒一个连续镜头不切镜。不用稳定器感、大幅推拉、环绕、慢动作。

环境动态：<稳定光源、衣料与发丝随动作轻晃、环境细节反光>。

声音：<环境底噪（如空调/风声）>、<关键动作拟音（开门/脚步/衣料摩擦）>、人物台词清晰自然带气息感。

限制：拍摄者（“你”）全程不露脸（最多短暂露手或前臂），不要夸张走秀摆拍、不要面部漂移、不要衣服变形、不要手指畸形、不要过度磨皮、不要电影级浅景深与商业广告感、不要文字水印。
```

---

## Template C · 手机真实感自拍 / Vlog（去 AI 味专项）

适用：打破“AI 塑料完美质感”，做出像真实手机上传社媒的随手拍（中/英双版）。

### 中文版
```text
时长 <10> 秒，全程一镜到底——从头到尾一个连续镜头，没有任何剪辑切换或跳切。
<人物称呼>从头到尾手持手机自拍/被身边人随手记录，手机状态自然连贯（自拍时手机不入镜，他拍时手持感真实）。
画面为 <9:16> 竖屏，主体设定：<严格按参考图或明确写出五官、发型、日常穿搭与肤质纹理，保留自然毛孔与轻微瑕疵>。
场景与光线：<日常室内/街头真实环境>，<普通自然日光或室内台灯光，非商业布光>。
动作流程：
- 0–3 秒：<自然开场动作，如轻拨头发、随手整理衣领或看向一侧>
- 3–6 秒：<听见动静转向镜头，自然微笑或用自然普通话口吻说出“<台词>”，口型同步>
- 6–10 秒：<随节奏小幅度律动/走动或靠近镜头收尾，表情松弛自然>
画质与手机真实感：真实 iPhone/手机前置或主摄日常视频质感，轻微手持呼吸晃动、自动对焦缓慢合焦的呼吸感、轻微自动曝光漂移、暗部保留细小 ISO 噪点，发丝与快速手势允许轻微自然运动模糊。
声音：<真实室内外环境底噪 + 轻声人声或日常轻快 BGM，无多余杂音>。
禁止：HDR 高动态、影棚级完美打光、电影级过度浅景深、过度磨皮塑料肌、超清锐利广告大片感、换脸、服装变化、多余手指、字幕水印。
```

### English Variant
```text
A <10>-second, <9:16> vertical authentic casual smartphone <selfie / candid handheld> video in one continuous uncut take.
Subject: <Exact identity & everyday outfit description, or strict reference identity lock>, natural skin texture, unposed relaxed demeanor.
Setting & Lighting: <Ordinary everyday room / street>, <ordinary window daylight / warm indoor lamp, unpolished everyday exposure>.
Action Timeline:
- 0–3s: <Simple opening action, slight natural handheld movement>.
- 3–6s: <Turns toward lens, natural micro-expression or spoken line in natural tone: "<short line>" with natural lip-sync>.
- 6–10s: <Gentle movement or stepping slightly closer, natural ending>.
Camera & Mobile Realism: Natural smartphone footage, natural handheld shake, subtle focus breathing, mild auto-exposure drift, slight grain in shadows, natural motion blur on fast hand/hair movement. Smartphone device itself is not visible in selfie view.
Audio: <Natural room tone / street ambience + clear casual voice / light ambient sound>.
Avoid: HDR, studio lighting, cinematic shallow depth of field, airbrushed skin, overly sharp commercial look, jump cuts, morphing, extra fingers, text, watermarks.
```

---

## Template D · 舞蹈卡点（实时 1 倍速 + BPM 节拍锁）

适用：真人或二次元角色卡点手势舞、编舞表演，核心难点是**防止 AI 自动变慢动作与乱演剧情**。

### 中文实时卡点版
```text
<10>秒，真人实拍，手机固定支架拍摄真实质感，明亮中性色调，<9:16> 竖屏。全程固定机位，背景保持稳定，以中近景/全身为主突出力度与表情，<固定简约背景如米白墙+木地板>贯穿全片。
时间流速锁定：全程 real-time 实时 1 倍速，严禁升格慢放或飘浮慢动作。动作发力瞬间带轻微动态模糊，长发与衣摆甩动有真实拖影；允许手机 ISO 细微噪点与移动端压缩感，禁电影级完美打光。
主角：<外貌、发型、修身穿搭与配饰锁定，全程保持眼神与镜头互动>。纯舞蹈律动表演，不做脱离节奏的戏剧哑剧。
分镜卡点（音乐约 <BPM> BPM，每拍约 <60/BPM> 秒）：
- 0–<t1>秒：<开场卡点 Hook 动作，动作精准砸在鼓点上>
- <t1>–<t2>秒：<衔接动作与重心转移，发丝衣料滞后半拍甩动>
...
- <t_last>–<10>秒：<利落定格收尾动作，自信直视镜头>
音频：<节奏感强的流行/电子舞曲，卡点重拍清晰>。
禁止：慢动作、升格飘浮、面部漂移、服装变形、多余肢体、背景改变、任何文字、字幕、LOGO 或水印。
```

### English Format-Lock + TEMPO-LOCK Version (Multi-Clip Ready)
```text
Format lock: Aspect ratio <9:16> — keep exact framing, no cropping or letterbox change.
TEMPO LOCK: Real-time 1x speed throughout — music grid <130> BPM (one beat every <0.46> seconds); every pose lands cleanly on its beat and leaves on the next without drifting. Strictly NO slow motion, NO dreamy floating body motion (only hair tips and hem may trail half a beat behind the hips).

Master (repeat verbatim for every clip):
DANCE DECLARATION: Pure dance performance — <Subject> dancing continuously from first frame to last; no miming lyrics, no narrative pauses.
Identity & costume lock: <Detailed, immutable age, facial structure, hairstyle, makeup, and outfit description>.
Setting & composition: <Minimal/fixed studio or location, exact framing height, e.g., centered head-to-shins>.
CAMERA: <Locked tripod / subtle handheld beat bounce, no unmotivated zooms>.

Clip 1 (0–10s):
- 0.0–1.5s: <Beat-aligned opening motif>
- 1.5–3.0s: <Next hip/arm weight shift on beat>
...
Avoid: Slow motion, languid pacing, identity drift, costume changes, warped hands/fingers, extra limbs, background shifts, text, subtitles, watermarks.
```

---

## Template E · 变装 / 甩镜 / 遮挡物隐藏硬切转场

适用：丝滑换装、昼夜切换或空间穿越，核心是**利用高速运动模糊或前景遮挡隐藏硬切**，避免廉价特效融图。

### 中文手机甩镜 1 秒转场版
```text
<10>秒，<9:16> 竖屏，一镜到底感手机甩镜转场，时机严格按秒执行。
人物：<外貌特征与转场前穿搭锁定；转场后更换为<新服装与妆造>，但五官、脸型、身材比例全程严格保持一致>。
场景：<固定或前后呼应的环境，交代时间与光线>。
分镜动作：
1. 0–2秒，<机位角度>：人物随音乐轻轻摆动或向前迈步，手持轻微晃动。这两秒内不要提前甩镜。
2. 2–3秒，甩镜翻转转场：第2秒整卡着音乐重拍立刻将镜头快速甩动旋转一圈，带来强烈运动模糊，地面、天空或墙面快速闪过，1秒内完成旋转并隐藏切镜。
3. 3–4秒，转场揭示：第3秒准时转回，<人物已完成换装/场景光线切换>，人物正顺势甩发或抬眼看向镜头，承接运动惯性。
4. 4–10秒，<新造型下的展示动作、走近互动与微笑收尾>。
禁止：渐变溶解、魔法发光粒子、服装慢慢融化变形、人物换脸、多余肢体、字幕、水印。
```

### English Concealed Hard-Cut Version
```text
Create a <10>-second, <9:16> vertical realistic phone-video makeover transition. Two scenes connected by one concealed hard cut around <3.90>s.

CORE TRANSITION:
<Subject> in <Outfit 1> approaches <foreground occluder / sliding door frame / rapid camera whip>. Use the brief full-frame motion blur of the occluder passing the lens to conceal a crisp hard cut. After the cut, reveal the exact same <Subject> in <Outfit 2> in the same room geometry under <Lighting 2>. Strictly NO gradual costume morphing, dissolve, flash frame, or magical particles.

IDENTITY: <Immutable facial features, hair texture, age, body proportions preserved across cut>.
FIXED GEOMETRY: <Exact room walls, window, furniture positions preserved identically across the cut>.

SCENE 1 — 0.00–3.90s (<Look 1 / Daylight>):
- 0.00–1.50s: <Initial action with prop/movement>
- 1.50–3.90s: <Approaches occluder/frame; motion accelerates into full-frame blur at 3.90s>

SCENE 2 — 3.90–10.00s (<Look 2 / Dramatic Night Lighting>):
- 3.90–4.80s: <Emerges past the occluder seamlessly in new outfit, matching motion momentum>
- 4.80–10.00s: <Confident reveal pose and ending>

AVOID: Costume morphing, cross-dissolve, glitter/magic particles, room layout changes, face drift, extra fingers, text, watermarks.
```

---

## Template F · 电影剧情 / 古风仙侠 / 长片与多段拼接

### F1 · 分阶段状态继承模板（适合单次 20–45s 原生输出）
```text
【目标】
生成一段 <时长> 秒、<画幅> 的<题材，如古风动作/悬疑喜剧/科幻电影>短片。核心主体：<固定命名角色，如 <主角A> 与 <主角B>>；核心主线：<一句话剧情冲突>。

【全局视觉与声音基调】
<画质质感、时代美术风格、光影色温、物理真实度>；全程<配乐情绪 + 环境底噪基调>。

【第一阶段｜0–<t1>秒】
开场状态：<景别、机位、人物站位、道具归属与环境初始状态>。
主线事件：<只放一个核心推进事件或对白（引号标注语种）与关键拟音>。
结束状态：<该事件完成后的人物位置、道具去向或情绪结果，供下一阶段继承>。

【第二阶段｜<t1>–<t2>秒】
承接状态：<明确必须保持不变的上一阶段状态与道具归属>。
主线事件：<一个升级冲突或转折动作，切新景别>。
结束状态：<转折后的新画面状态>。

【第三阶段｜<t2>–<总时长>秒】
承接状态：<保持前段状态>。
主线事件：<高潮或反转收尾，写清最后定格/离场动作>。
结束状态：<最终画面定格或留白状态>。

【保持一致与限制】
保持<角色外貌、服装、人数、空间方位与道具归属（尤其伏笔道具出现前不可提前穿帮）>全程稳定；<具体禁止项，如禁现代建筑、禁字幕水印、禁穿模与面部漂移>。
```

### F2 · 全局风格锚点 + SEG 多段拼接模板（适合拆段 10s 级模型拼长片）
```text
=== 全局风格锚点（每段提示词前原样复制拼接）===
<画质、年代/世界观、固定环境布局、光源色温、各角色固定外貌服装与核心关系（如竞速/对峙），全程配乐风格>。

=== 片段 SEG01｜00:00–00:10 ===
[全局风格锚点]
0–2秒：[<景别>｜<视角>｜<运镜>｜<机位角度>] <一个主要动作与环境反馈>。<<拟音>> (<配乐变化>) [硬切]
2–5秒：[<景别>｜<视角>｜<运镜>｜<机位角度>] <动作推进与反击/交互>。<<拟音>> [硬切]
5–8秒：...
8–10秒：... [甩镜/动作衔接下一段]
约束：<本段物理连续与角色服装约束，禁字幕/水印/面部漂移/无关角色>。

=== 片段 SEG02｜00:10–00:20（承接 SEG01 末尾站位与惯性）===
[全局风格锚点]
...
```

### F3 · 英文长片 Format-Lock + Master + Clip 模板
```text
Format lock: Aspect ratio <16:9 / 21:9>, <24fps / 30fps> cinematic look; no reframing.

Master (include verbatim with every clip):
Identity & costume lock: <Character A / Character B exact visual specs; note progressive wear like dirt/rain if intentional>.
World & scenes: <Fixed architectural & lighting palette>.
CAMERA: <Consistent lens style, e.g., urgent handheld tracking or locked wide cinematic framing>.

Clip 1 (0–10s):
- Shot 1 (0–4s): <Single clear action, camera move, audio cue>.
- Shot 2 (4–10s): <Next beat, dialogue in quotes if any, transition end-state>.

Clip 2 (10–20s — continues directly from Clip 1 end-state):
...
Avoid: Character redesign, face drift, sudden teleporting, unmotivated slow motion, modern artifacts, text, subtitles, watermarks.
```

---

## Template G · 单镜顺序电影段 / 治愈风光 / 沉浸式 ASMR

### G1 · 单镜自然顺序一段话（通用单镜 / LTX-2.5 / Veo）
按「景别与主体 → 发生动作 → 镜头轨迹 → 光线色调 → 焦段质感 → 声音」的物理发生顺序撰写，不堆砌无序关键词：
```text
<景别与主体初始画面，如贴近地面的中景中，一位穿素白亚麻衫的女生站在雨后石板巷口>。<按发生顺序写 1–2 个连贯动作与微表情，如她先低头收起透明雨伞，甩落伞面水珠，随后抬头望向巷尾亮起的暖黄灯笼>。<镜头运动轨迹，如镜头从她身侧缓慢向前推进并微微上摇至半身侧脸>。<光线与质感，如阴雨黄昏的冷蓝天光与暖橙灯影交织，50mm f/2 浅景深，自然胶片细颗粒与湿润地面反光>。<声音设计，如清楚的雨滴敲打伞面声、收伞布料摩擦声、远处隐约车流低鸣，无配乐无人声对白>。
```

### G2 · 沉浸式 ASMR 与治愈风光（近/中/远三层声场）
```text
<时长，如 8–15 秒>，<画幅>，写实电影画面，一镜到底，运镜极缓慢平稳。
【画面与环境】
<安静且富材质细节的主体与微环境，如临水木廊、沾雨荷叶与石槽，或木盘上的薄脆甜品>。光线：<柔和散射光或冷暖对比微光>，材质纹理高度真实。镜头：<贴近主体低机位极缓慢前移，保留呼吸空间>。

【按秒同步节奏】
- 0–<t1>秒：<近景物理微动作（雨滴落叶/刀刃压碎薄脆外壳）与同步发声>
- <t1>–<t2>秒：<中景或远景呼应动态（锦鲤游过/远空冷白闪光先亮起）>
- <t2>–<总时长>秒：<因果延迟声响（短暂停顿后传来低沉闷雷）与温和收尾涟漪>

【三层声音设计】
- 近景主声：<清晰高保真的物理触碰/摩擦/滴答声，贯穿全片>
- 中景辅声：<轻柔环境动态声，如流水、蛙鸣、叶片颤动>
- 远景空间声：<低沉闷雷、远处风声或微弱远方人声吟唱，远近分明>
严格保证声画因果同步（如先见闪光后闻雷声）。

【禁止】
无背景音乐（BGM）、无解说旁白、无人声对话（除非明确需要极轻吟唱）、无镜头突然晃动或切镜、无过度锐化、无文字与水印。
```
