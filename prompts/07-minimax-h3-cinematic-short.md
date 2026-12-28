# MiniMax H3 电影短片 · 中英双语增强提示词

- **适用模型**：MiniMax H3 音视频
- **模式与时长**：MiniMax H3 · T2VA · 8s
- **质量提升**：57 分 → **96 分**

## 原始输入

- **想法**：雨夜霓虹闪烁的街头，穿米色风衣的年轻女孩撑着透明雨伞缓缓回头微笑，雨水沿着伞骨滴落
- **目的**：电影级情绪短片，强调整体光影质感、雨滴环境声与柔和钢琴配乐，人物五官和服装全程稳定不变形

## 中文增强提示词

```text
integrated_multimodal_description:
[Shot 1] 真人实拍，电影质感，细腻胶片颗粒与柔和的高光晕染，浅景深自然虚化，16:9 横屏电影构图。画面中，雨夜霓虹闪烁的街头。物理细节真实可感，光线层次与材质肌理清晰。镜头以小幅度、缓慢速度向前推进，焦点稳定锁定主体神态与细节。
[Shot 2] 00:04.000，镜头切至特写/近景镜头，呈现：穿米色风衣的年轻女孩撑着透明雨伞缓缓回头微笑，雨水沿着伞骨滴落。承接上一镜头的角色外貌、服饰与光影一致性，动作连贯流畅，结尾自然留白收束。
核心创作目标：电影级情绪短片，强调整体光影质感、雨滴环境声与柔和钢琴配乐，人物五官和服装全程稳定不变形。无意外跳切，无画面文字与水印，人物五官、手部结构与服装纹理全程保持稳定不变形。

overall_soundscape:
细密雨滴敲打伞面与积水路面的立体声环境音，偶有远处潮湿车轮驶过声；山风掠过树叶与衣袂翻飞的沙沙自然声，空间感开阔。

non_diegetic_music:
柔和克制的独奏钢琴配乐，慢速散拍与画面雨滴/情绪节奏呼应，尾音自然淡出。

video_specs:
模式 T2VA | 时长 8s | 画幅 16:9 | 分镜数 2
```

## English Enhanced Prompt

```text
integrated_multimodal_description:
[Shot 1] Live-action, cinematic, fine film grain with soft highlight halation, natural shallow depth of field, widescreen 16:9 framing. The frame captures a rain-slicked neon-lit city street at night. Physical materials, micro-expressions, and light falloff behave realistically. The camera pushes in with small amplitude at slow speed, keeping crisp focus locked on the subject.
[Shot 2] At 00:04.000, the camera cuts to a tight close-up shot showing a young woman wearing a beige trench coat holding a clear umbrella, turning her head slowly back over her shoulder with a warm genuine smile, raindrops glistening and dripping steadily along the transparent umbrella ribs. Character identity, wardrobe, and lighting remain strictly continuous from the prior shot, with fluid physical motion settling cleanly at the end.
Creative objective: a cinematic mood short emphasizing rich light-and-shadow texture, crisp raindrop ambience, and a gentle piano score while keeping facial features and wardrobe strictly stable without deformation. No unexpected cuts. No on-screen text or watermarks. Keep character identity, facial structure, hand anatomy, and wardrobe consistent throughout.

overall_soundscape:
Crisp stereo raindrops pattering against the umbrella and wet pavement, with distant muted traffic on slick asphalt; Wind rushing through foliage and rustling fabric sleeves with open outdoor spatial depth.

non_diegetic_music:
Gentle solo piano score in a slow, spacious tempo echoing the visual rhythm, fading naturally at the end.

video_specs:
Mode T2VA | Duration 8s | Aspect Ratio 16:9 | Shots 2
```
