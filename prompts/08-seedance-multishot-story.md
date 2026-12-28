# Seedance 多镜武侠叙事 · 中英双语增强提示词

- **适用模型**：Seedance 音视频
- **模式与时长**：Seedance · 全能参考 · 10s
- **质量提升**：64 分 → **96 分**

## 原始输入

- **想法**：黄昏竹林悬崖边，红衣女侠抬手饮酒，随即航拍远景展现黑衣对手现身对峙，最后切近景两人缓缓拔剑
- **目的**：3镜连贯国风武侠大片感，突出微风吹拂衣摆的物理细节、清晰运镜节奏与刀剑出鞘音效，禁止人物穿模和画面闪烁

## 中文增强提示词

```text
素材角色定义：使用 @Image 1 中的人物作为核心主角，使用 @Image 2 作为场景与光影风格参考，参考 @Video 1 的运镜节奏与动作张力，环境声与配乐自然融合 @Audio 1。

镜头 1（0-3s）：黄昏竹林悬崖边，红衣女侠抬手饮酒（主体 @Image 1）。动作精细到肢体部位与力度节奏，服饰与环境元素随物理规律自然联动。运镜采用中景平稳侧移跟拍（smooth lateral tracking），匀速衔接人物步伐，无骤停卡顿。
镜头 2（3-7s）：镜头流畅切换至中远景，展现航拍远景展现黑衣对手现身对峙。空间关系清晰，人物动作自然衔接上一镜头无跳跃。
镜头 3（7-10s）：镜头切至近景/特写，清晰呈现切近景两人缓缓拔剑。眼神情绪与核心物理细节细腻到位，镜头平稳收束无晃动。

声画同步：原生环境声包含山风掠过树叶与衣袂翻飞的沙沙自然声，空间感开阔；清脆的金属刀剑出鞘摩擦声、衣袖破风声与克制的脚步落地声；配乐采用低沉古琴与箫声交织的东方电影配乐，拔剑瞬间伴随克制的鼓点张力，留白克制。

全局画质与稳定约束：整段视频呈现真人实拍，东方武侠电影质感，烟雨冷青色调、低饱和水墨氛围与丰富明暗层次，高清细腻、光影层次丰富。创作目的对齐：3镜连贯国风武侠大片感，突出微风吹拂衣摆的物理细节、清晰运镜节奏与刀剑出鞘音效，禁止人物穿模和画面闪烁。人物面部五官与身材比例全程保持稳定不变形，动作自然流畅不僵硬，无穿模、卡顿、闪烁及多余文字水印。

--rs 1080p --rt 16:9 --dur 10 --cf false
```

## English Enhanced Prompt

```text
Asset Roles: Use the subject in @Image 1 as the main character, use @Image 2 as the environment and lighting style reference, follow the camera rhythm and motion dynamics from @Video 1, and blend ambient audio naturally with @Audio 1.

Shot 1 (0-3s): at dusk along a misty bamboo-forest cliff edge, a swordswoman in flowing crimson robes raises a wine flask to drink as wind ripples her sleeves (subject @Image 1). Body-part movements are articulated with clear range, speed, and physical weight, with garments and surroundings reacting naturally. Camera: medium shot with smooth lateral tracking at steady pace, matching the subject’s movement without abrupt stops.
Shot 2 (3-7s): The camera transitions smoothly to a wider establishing perspective showing an aerial wide perspective reveals a black-clad opponent standing opposite her across the cliff, maintaining clean spatial continuity and fluid action flow.
Shot 3 (7-10s): The camera cuts to a crisp close-up capturing a tight close shot captures both warriors slowly unsheathing their gleaming blades in a tense standoff. Facial micro-expressions and tactile details stay sharp as the camera settles steadily.

Audio & Soundscape: Native ambient sound features Wind rushing through foliage and rustling fabric sleeves with open outdoor spatial depth; Sharp metallic steel ringing as blades slide from scabbards, subtle fabric whoosh, and grounded footsteps; score features Restrained traditional guqin and bamboo flute cinematic score with a taut, subtle percussive hit as the blades are drawn.

Global Quality & Stability Constraints: The entire video features Live-action, cinematic wuxia world in misty atmosphere, cool low-saturation tones, fine film grain, and rich chiaroscuro lighting, high-definition clarity, and rich lighting depth. Objective alignment: a cohesive 3-shot Chinese wuxia cinema sequence highlighting wind-rippled robes, clear camera rhythm, and metallic blade-unsheathing foley, strictly avoiding character clipping and visual flicker. The character's face and body proportions remain stable without deformation; movements are natural and smooth, with no clipping, stutter, flicker, or unwanted text/watermarks.

--rs 1080p --rt 16:9 --dur 10 --cf false
```
