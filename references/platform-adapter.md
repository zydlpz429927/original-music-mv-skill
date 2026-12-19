# 音乐AI通用适配层 V2.0

## 1. 原则与能力识别

没有任何固定提示词能保证在所有平台生成同一作品。把歌曲创意、歌词和制作意图从平台语法中独立出来。先看当前产品/模型/账号的输入界面或官方文档；平台不支持某能力时降级，不杜撰按钮、参数、版权许可或功能。用户未告知平台：先给简洁的中文自然语言单栏版，英文风格版及纯歌词版，并询问工具或截图；不要在未知平台上声称标签一定生效。

能力卡（实际可用填写“是/否/待核对”）：完整人声歌曲｜自定义准确歌词｜单栏提示｜风格单栏/标签｜语言支持｜正负向提示｜指定主唱/对唱｜目标时长｜速度/调性｜段落控制｜续写/局部编辑｜授权参考音频/哼唱｜MIDI/乐谱｜导出/分轨｜商业使用条件。先判断能否完成这次核心任务，再选择路线；若缺少必须能力，建议改用合适平台、组合工具或改变交付目标。

## 2. 通用 SongSpec（平台无关源记录）

```yaml
project_id: MUS-0001
version: V1
song_title: 待定
mode: vocal-song # vocal-song | instrumental | short-clip | loop | melody-first | voice-only
intended_length: 180-240s target, or Auto
purpose: 剧情MV
lyrics_language: 普通话中文
theme_and_story: 一句话核心经历
lyrics: 锁定的完整原创歌词文件，纯文本与段落分开保存
genre: 主风格 + 必要融合元素
mood_arc: 起点 -> 发展 -> 情绪落点
vocal_design: 主唱声区、音色、力度、自然咬字、呼吸、和声
tempo_meter: 闻感方向或具体建议BPM/节拍，不确定Auto
harmonic_color: 稳定/张力/明暗方向，不确定Auto
melodic_hook: 可哼的节奏与旋律轮廓；已有原创音频/MIDI则引用文件
instruments: 主奏/支持/节奏分工
arrangement: 前奏、主歌、副歌、桥段等实际需要的动态安排
production: 主唱空间、真实乐器、人声质地与动态目标
avoid: 实际需避免的曲风、错误音色、表演或拥挤编曲
source_rights: 原创/已授权来源、限制（未知则待核对）
platform: 待确认产品与实际版本
```

这份规格由AI替小白填，不是用户必须手写的表，也不是直接粘贴进所有平台的JSON。歌词内容、段落名、表演说明分开存，技术参数与创作目标分开存。需要精确指定音符只能在有相应控制能力时使用。

## 3. 六种输入类型与转换规则

| 平台输入形态 | 适配方式 | 不支持时 |
| --- | --- | --- |
| 单栏自然语言（含自动歌词） | 短句组合：用途+曲风+主唱+情绪+核心乐器+节奏+动态+语言；若官方支持带准确歌词，则按其说明分隔词与制作要求 | 无法锁词时作为创意/旋律试样，不宣称成曲保持锁词；切换歌词转歌工具 |
| 分栏 Lyrics / Prompt/Styles | 纯歌词与必要且已证实的结构标签放歌词栏；曲风、人声、编曲另栏；若有歌名、排除、时长等独立栏再分填 | 无负面栏时将“少量/稀疏/自然”等正向表述写入曲风；不要把排除列表塞进歌词 |
| 标签/预设/滑块 | 选最接近的主曲风、心情、人声、速度等现有标签；有自由描述栏再补重要意图 | 只提供实际可选的设置，不编造标签；没有精确BPM或调式则Auto/相近节奏 |
| 纯音乐/伴奏/短片段/循环 | 去掉演唱和歌词，明确 instrumental only；主旋律由特定乐器承担；按目标时长、叙事或可循环需要设计开头/收尾 | 无全曲能力时分段或规划器乐素材并进行合法编辑；需要完整歌曲则换支持人声工具 |
| 音频参考/续写/局部编辑 | 确认参考来源、文件、保留区段、允许改动区段；用当前模型支持的参考/编辑字段，小范围生成对照 | 不支持参考时只能用抽象听感描述重新生成，不保证原旋律、人声、节奏不变 |
| API/开源MIDI/结构化计划/虚拟歌手 | 映射实际参数（caption/prompt、lyrics、language、duration、instrumental、可用BPM等），遵守所查文档；用真实旋律/MIDI/乐谱驱动虚拟歌手，不将文本转歌提示当音符输入 | 普通用户默认GUI；未经确认的API字段不输出可执行载荷；不支持歌词或音符时分工用其他合适工具 |

## 4. 已知平台示例（核对时间2026-12-16，非全量兼容承诺）

以下仅说明适配入口，当前模型、地区、会员及账户功能可变；实际界面优先。区分厂商网页与API，不能把API字段直接视为网页按钮。

| 产品 | 建议适配路线 | 官方参考 |
| --- | --- | --- |
| Suno | Simple：短自然语言创意；Custom：自己的歌词＋Styles；实际有Exclude时才放排除词；调整参数或编辑须核对界面 | https://help.suno.com/en/articles/2415873 ; https://help.suno.com/en/articles/3161921 |
| Udio | Prompt＋Custom Lyrics；Manual仅在支持适用标签时用，普通输入用自然语言；实际能否下载/编辑以账号当前状态为准 | https://help.udio.com/en/articles/10716221-create-a-song-with-your-own-lyrics ; https://help.udio.com/en/articles/10716541-prompt-like-a-master |
| 海绵音乐 | 一句灵感用于草案；需要锁词时选择自定义创作，填歌词并选择当前提供的曲风、心情、音色与其他设置 | https://www.haimian.com/about |
| Mureka | 歌词转歌型用lyrics＋prompt；模型、时长、参考音色等限制随当前版本而变 | https://platform.mureka.ai/docs/api/operations/post-v1-song-generate.html |
| MiniMax Music/新版本网页 | 带歌词的模式按当前表单拆内容与风格；不同渠道/API开放情况需现场核对，不能承诺所有账号有API | https://www-sg.tencentcloud.com/ind/document/product/1300/85440 |
| Eleven Music | 自然语言适合快速试样，支持时可用分段编辑或composition plan；API方案按当前模型与schema输出，不混用不同版本结构 | https://elevenlabs.io/docs/api-reference/music/compose ; https://elevenlabs.io/docs/eleven-api/guides/how-to/music/composition-plans |
| ACE-Step/ComfyUI等本地实现 | 以具体版本的caption/tags与lyrics为核心，只有界面/模型明确支持时填duration、bpm、keyscale、language等字段；不同工作流参数名不同 | https://github.com/ACE-Music/ACE-Step-1.5/blob/main/docs/en/INFERENCE.md |
| Lyria系列 | 先确认具体版本：支持歌曲文本的模型可描述语言、人声与准确歌词；Lyria 2等器乐模式不能输出自定义歌词歌曲 | https://docs.cloud.google.com/gemini/platform/models/music/music-gen-prompt-guide ; https://docs.cloud.google.com/gemini/platform/models/lyria/lyria-002 |
| Stable Audio等音频/器乐工具 | 用音乐类型、主奏/支持乐器、速度、声学纹理、结构与用途描述器乐或音频；未确认该版本支持完整准确演唱前不承诺锁词 | https://stability.ai/guides/stable-audio-25-prompt-guide |

未列出的音乐AI：读取其界面帮助或用户截图，用能力卡映射上述六类，不用猜测品牌专有语法。在官网无明确说明时做最低成本短试，先验证语言、歌词、长度及导出。

## 5. 同一规格的可复制示例（不要求用户复制所有版）

主题：故乡旧车站、对亲人的未尽告别。普通话男声，克制叙事民谣，故事感重于煽情。

**单栏中文版（写歌草案或有歌词引用能力时的制作说明）**
> 创作一首普通话原创叙事民谣，男声温暖略带颗粒、克制自然，像回忆一件真实往事。指弹木吉他主奏，少量大提琴，轻鼓刷；主歌留白，副歌以短而可记的旋律展开，桥段降低编曲密度，尾声回到吉他，主唱清晰、不嘶吼。歌唱故乡车站的离别与多年后才意识到再也无法重逢的亲情。

**多栏风格（中文版）**
> 华语叙事民谣，舒展步调，成熟自然男声，贴耳叙述，指弹吉他与大提琴，歌词重音清晰，主歌稀疏，副歌逐层展开，尾声回归独奏，温暖而克制，清晰有动态的录音质感。

**多栏风格（英文版）**
> Mandarin narrative indie folk, intimate mature male vocal, natural phrasing and breathing, fingerpicked acoustic guitar, restrained cello and brushed drums, sparse verses, memorable melodic chorus with gradual development, quiet guitar outro, organic studio texture, clear vocal presence and dynamic contrast.

**纯歌词栏**：实际锁定的全词。只有已确认支持段落标签才加 `[Verse]`/`[Chorus]` 等；不把上面风格、镜头和制作说明混入歌词。排除项若有独立栏，选机器式人声、过度修音、过密编曲等实际不需要特征。

**纯音乐适配**
> Instrumental-only cinematic acoustic folk cue for a quiet farewell at an old railway station, recurring fingerpicked guitar motif, restrained cello response, sparse brushed percussion, gradual emotional tension and a quiet guitar ending, clear foreground melody, no singing or vocal sounds.

**短片段适配**：生成一段包含核心吉他动机与弦乐回应的短器乐；若有长度控制用实际可用范围。短片段拼接需验证速度、调性、音量、尾音、声像；有续写则优先沿用合适的片段。不能把数十秒假称为完整歌曲。

## 6. 交付格式

每次只给用户实际要用的版本，并标注“复制到哪里”“需要开关”“确认支持的功能”“该结果能不能保留原歌词/旋律”。提供更多平台版本时用相同SongSpec生成，不重新改变已锁内容；记录平台、版本、实际输入及输出文件。跨平台时允许重做乐曲但不声称听感一致；任何新生成都需重新试听、核对授权及锁定Master。
