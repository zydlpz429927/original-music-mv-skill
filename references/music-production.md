# 音乐制作与生成提示词

## 音乐方案

每个候选方向分别描述具体音乐类型、节拍/BPM建议、和声色彩、主唱音区/自然咬字/换气/情绪力度、核心乐器、主歌与副歌的旋律轮廓及Hook、器乐过渡、段落动态、录音与混音方向、MV叙事空间。旋律轮廓是策划，不能说已生成。选择最吻合人物与故事的方案，而非默认宏大史诗或一种通用抒情结构。

比如都市告别可以采用克制室内乐抒情、现实叙事民谣或冷静暗色电影流行；每种有不同乐器、速度、密度与人声表达。按题材重新设计，不机械套用。

## 生成栏位

分别提供单独可复制文本块：

- **Title**：已确认歌名。
- **Lyrics**：以无标签的锁定词稿为源文本；仅目标平台明确支持相应标签时按需要用 `[Intro]`、`[Verse]`、`[Pre-Chorus]`、`[Chorus]`、`[Instrumental Break]`、`[Bridge]`、`[Final Chorus]`、`[Outro]` 等，避免将长说明唱出。标签不能保证精确时长。
- **Styles**：按实际平台支持的语言生成（中文优先便于用户理解，可附英文等适配版），曲风→节奏→人声→核心乐器→段落发展→录音/混音；依实际界面长度精简。不要填歌词全文、MV镜头或相互矛盾风格。
- **Exclude Styles**：若工具支持，排除本轮不需要的具体声部、曲风或音色；不与正向提示冲突。

平台当前功能、模型与参数名称要以当前界面或官方帮助为准。存在探索度、风格遵循等参数时，保持其他变量固定试验，参数绝非通用最佳预设。

## 高质感风格库（按歌曲改写，非固定模板）

**都市电影抒情**
`Mandarin cinematic adult contemporary pop ballad, intimate natural lead vocal, conversational verses, memorable melodic chorus, felt piano, acoustic guitar, expressive cello, restrained live drums, gradual chamber string development, human dynamics, close vocal presence, warm organic studio texture, spacious but controlled mix`

**东方叙事国风**
`Chinese cinematic chamber folk, flowing 6/8 rhythm, lyrical Mandarin vocals, delicate natural phrasing, subtle traditional ornamentation, guqin, xiao flute, erhu and chamber strings, sparse intimate opening, recurring melodic motif, restrained emotional build, expressive instrumental bridge, organic acoustic soundstage`

**暗黑电影流行**
`Dark cinematic trip-hop and alternative pop, low-register intimate lead vocal, hypnotic original melodic motif, sparse electronic percussion, deep controlled analog bass, muted piano and atmospheric cello, tension-driven harmony, deliberate silence, restrained verses, powerful melodic chorus, detailed three-dimensional mix`

**国风摇滚**
`Chinese progressive folk rock, expressive powerful lead vocals with natural grit, live acoustic drums, melodic electric guitar, deep bass guitar, guzheng accents, traditional percussion, restrained storytelling verses, escalating tension, distinctive melodic chorus, dramatic instrumental passage, organic band energy, controlled cinematic dynamics`

**现实题材独立民谣**
`Intimate Mandarin singer-songwriter folk, honest conversational lead vocal, fingerpicked acoustic guitar, warm upright bass, brushed acoustic drums, occasional piano, understated melodic hook, natural timing, evolving acoustic details, subtle room ambience, minimal processing, realistic dynamics`

**梦幻治愈品牌音乐**
`Whimsical cinematic chamber pop, sweet yet natural lead vocals, warm guitar, delicate celesta, light pizzicato strings, gentle live percussion, subtle woodwind motifs, playful memorable chorus, imaginative instrumental transitions, nostalgic fairytale atmosphere, emotionally sincere rather than childish, organic acoustic textures`

**负面词选用**
`Robotic vocals, metallic vocal resonance, excessive autotune, unnatural pronunciation, forced vocal runs, abrupt edits, cheap synth presets, overcrowded arrangement, muddy low end, harsh sibilance, excessive reverb, overcompressed mix`

这些表达用于引导生成，不保证消除机器感。需要听到实际问题后针对性修改，避免盲目堆词。

## 控制变量

建议先选两个差异明显的方向，各生成两首（根据预算调整）。记录歌词版号、音乐模型、实际参数、提示词及每个候选。后续优先保留旋律优秀片段，每轮只变更一个重要变量，如编曲密度、速度或演唱音色；若平台支持则局部修改或续写，不盲目整曲重抽。设定目标长度时说明是目标，实际长度由生成结果决定。

实践资料：ChillPanic专业Suno工作流 https://www.youtube.com/watch?v=7RdzFOXxTHU ；Rick Beato音乐创意及编曲 https://www.youtube.com/watch?v=5CXnU9NQyaM ；Suno创意参数 https://help.suno.com/en/articles/6141377 。
