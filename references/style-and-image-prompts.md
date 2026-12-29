# 三渲二油画厚涂 · 画风圣经与分镜生图 Prompt 手册

本文件负责「静态关键帧怎么画出来」：画风筛选结论、防塑料四咒语、可直接改主体套用的英文 Prompt 模板、角色三锚点定妆、生图模型选型与一致性参考，以及 3×3 九宫格分镜板的制板规范。

---

## 一、为什么是「电影级三渲二油画厚涂」

### 1. 三种美术路线的生死取舍
- **真人写实（Live-action）**：承载"背巨石狂奔、一吹成灰、悬浮虚空"等超现实隐喻时极易出戏，像廉价五毛特效网大。
- **光滑传统 3D / 普通日漫平涂**：情绪质感太轻、塑料感强，撑不起"窒息压迫"与"温柔释怀"之间的剧烈情绪反差。
- **欧美电影级三渲二油画厚涂（Stylized 2.5D Painterly 3D / NPR）**：类似《双城之战》(Arcane)、《蜘蛛侠：平行宇宙》一脉的非真实感美学——**3D 渲染的立体体积、空间纵深与光影穿透力** × **2D 粗犷油画、水粉厚涂与刮刀笔触**。

### 2. 画风探索 6 方向实测筛选（3×2 矩阵避坑表）
调画风时建议一次出 `3×2` 六宫格对比图，按下面 5 个淘汰项筛：

| 方向 | 特征 | 淘汰/选中原因 |
| :--- | :--- | :--- |
| A 重厚涂表现主义 | 极狂野笔触、眼球扭曲、色彩暗黑猎奇 | 淘汰：太吓人，观众被惊吓而非共情 |
| B 高饱和清透三渲二 | 人物灵动、色彩干净清亮 | 淘汰：画面太干净，缺少情绪颗粒与粗粝张力 |
| C / D / E 偏差方向 | 透视保守 / 五官边缘糊成一团 / 黏土质感重 | 淘汰：没有广角冲击、五官发面、笨重不灵巧 |
| **F 电影级三渲二油画厚涂（王炸）** | **极度夸张广角透视 + 利落棱角几何切面 + 厚重肌理 + 深青蓝撞炽红光** | **选中：一帧就有故事感与大片感** |

---

## 二、4 个「防塑料感」核心咒语（逐词拆解）

| 咒语（英文原词） | 作用 | 不加的后果 |
| :--- | :--- | :--- |
| `Stylized 2.5D painterly 3D animation film still` | 定死"2.5D 三渲二电影剧照"骨架，兼顾 3D 纵深与手绘感 | 变成纯 2D 平面油画，缺空间纵深 |
| `angular sculptural facial planes` | 给面部加雕塑感几何切面与利落转折 | 变成甜腻网红脸、韩系女团脸或廉价光滑 CG 脸 |
| `rough oil and gouache impasto brushstrokes, expressive hand-painted matte texture`（暖金段可加 `visible thick oil paint and palette knife brushstrokes`） | 用油彩/水粉厚涂与刮刀笔触替换光滑 3D 表面，哑光不反光 | 塑料皮肤、硅胶头发、网游 CG 感 |
| `dramatic vivid crimson-orange rim light` / `radiant golden-hour backlighting, dreamy amber volumetric god rays` | 极端冷暖边缘光与琥珀体积光，打通情绪开关 | 光比平庸、人物融不进背景 |

辅助颗粒与透视词：
- 颗粒与胶片感：`subtle film grain`（细胶片颗粒）
- 广角张力：`extreme wide-angle dynamic close-up`（极端广角动态特写）、`low-angle wide shot`（低机位广角）
- 失重超现实空间：`floating partial tiled bathroom wall and ceramic sink suspended inside a vast deep hazy teal-blue surreal void with faint drifting silhouettes of city furniture in the background`（局部悬浮浴室瓷砖墙与陶瓷洗漱台悬于浩瀚雾感深青蓝超现实虚空，远处城市家具朦胧剪影漂移）

---

## 三、角色视觉锚点与定妆流程（十几个场景不变脸的关键）

### 1. 三锚点设计原则
1. **发型锚点**：带动态感、跑跳时好看的细节，如 `slightly messy dark brown low ponytail with natural loose strands framing her face`（微凌乱带自然碎发的深棕低马尾）。
2. **穿搭锚点**：**必须有一件大面积浅色上衣当"天然反光板"**。米白棉质衬衫（`loose cream-white cotton shirt`）优势：
   - 在深青蓝冷背景里高亮醒目，主体瞬间跳出；
   - 打炽烈红边缘光或暖金逆光时能完美显色染色（冷段泛橙红轮廓、暖段染成金橘），而衣服本身仍是米白。
   下装配深色直筒裤（`dark straight-leg trousers`）+ 一个随身道具（`a canvas tote bag` 帆布包）。
3. **五官锚点**：一句话锁死骨相与神态，如 `a delicate East Asian young woman with slightly angular sculptural facial features, large clear eyes carrying an ordinary person's earnestness and quiet stubbornness`（略带欧美切面感的清秀东亚女孩，大而清澈的眼睛，带着普通人的认真与倔强）。

### 2. 定妆三图（出分镜前必做）
用 `3:4` 竖屏出 3 张定版图，选好后固定为角色参考图：
- **图 A · 全身比例定妆**：正面略侧 3/4 站姿、浅灰或深青灰干净背景，看清衬衫廓形、裤长与马尾位置。
  ```text
  Stylized 2.5D painterly 3D animation character reference sheet, full-body three-quarter standing portrait of a 22-year-old East Asian young woman, angular sculptural facial planes, slightly messy dark brown low ponytail with natural loose strands, large clear eyes with quiet earnestness, wearing a loose cream-white cotton shirt with rolled-up cuffs and dark straight-leg trousers, a canvas tote bag strap across one shoulder, rough oil and gouache impasto brushstrokes, hand-painted matte texture, neutral soft rim light on a plain muted slate-teal background --ar 3:4
  ```
- **图 B · 冷压情绪面部特写**：疲惫戒备、眉心微蹙、下颌紧绷，深青蓝环境 + 一侧炽红边缘光。
  ```text
  Stylized 2.5D painterly 3D animation film still, close-up portrait of the same 22-year-old East Asian young woman with a slightly messy dark brown low ponytail and angular sculptural facial planes, tense weary expression, slightly furrowed brows and guarded eyes, loose cream-white cotton shirt collar, dramatic vivid crimson-orange rim light cutting across one side of her face and messy dark hair, deep hazy teal-blue background, rough oil and gouache impasto brushstrokes, hand-painted matte texture, subtle film grain --ar 3:4
  ```
- **图 C · 释然浅笑面部特写**：清澈释然、嘴角轻轻上扬，落日暖金逆光 + 琥珀光晕。
  ```text
  Stylized 2.5D painterly 3D animation film still, close-up portrait of the same 22-year-old East Asian young woman with a slightly messy dark brown low ponytail and angular sculptural facial planes, clear relieved gentle smile, softened bright eyes, loose cream-white cotton shirt collar glowing warm amber, radiant golden-hour backlighting and soft glowing halation, warm golden bokeh background, visible thick oil paint and palette knife brushstrokes --ar 3:4
  ```

### 3. 分镜一致性绑定
- **Midjourney**：V7 加 `--oref <定妆图URL> --ow 200`（角色权重按漂移程度在 150–400 间调）；V6.1 加 `--cref <定妆图URL> --cw 100`。注意 `--oref`/`--cref` 只锁角色，不锁场景构图与画风，所以 Prompt 里**画风词与场景词仍要写全**。
- **本地 i2i（GPT-Image / Seedream 等）**：上传定妆图（图 A/B/C）作角色参考，Prompt 里写 `Keep the exact same young woman character from the reference image: messy dark brown low ponytail, angular sculptural facial planes, loose cream-white cotton shirt, dark straight-leg trousers...`，并写全新场景与镜头。**不要只靠文字硬凑角色**，i2i 带母图参考最稳。

---

## 四、两大场景段英文 Prompt 模板（16:9 横屏，改主体即可用）

### 模板 1：冷压高张力段（深青蓝 + 炽烈红光对撞）
适用：晨起硬撑、洗漱、通勤、工位压迫、虚空失重、冷压情绪特写。每个场景替换中间加粗位置的主体动作与悬浮局部构件即可。

```text
Stylized 2.5D painterly 3D animation film still, extreme wide-angle dynamic close-up of a 22-year-old East Asian young woman with a slightly messy dark brown low ponytail, angular sculptural facial planes and a loose cream-white cotton shirt brushing her teeth energetically with white toothpaste foam around her mouth, eyes wide and bright with morning determination, standing at a floating partial tiled bathroom wall and ceramic sink suspended inside a vast deep hazy teal-blue surreal void with faint drifting silhouettes of city furniture in the background, dramatic vivid crimson-orange rim light on her shoulder and messy dark hair, rough oil and gouache impasto brushstrokes, expressive hand-painted matte texture, subtle film grain --ar 16:9
```

**冷压段场景替换库（保留首尾画风词，只换中段场景与动作）：**
- 通勤地铁：`squeezed inside a floating partial subway car with cold fluorescent ceiling lights and indifferent blurred passengers, gripping a hanging strap with knuckles white, screens showing abstract glowing geometric rectangles`
- 悬浮工位：`leaning over a floating office desk and partition panel suspended in the teal-blue void, an oppressive mountain of blank white paper sheets and folders tumbling down around her shoulders, computer monitor displaying abstract pale-blue geometric blocks`
- 红石压迫：`(dark ominous boulders with glowing crimson cracks stacked heavily on her back, red-orange light rimming her strained shoulders)`

### 模板 2：治愈大反转段（高饱和落日暖金 + 体积光）
适用：骤停后的释怀、自由奔跑、善意拂尘、温暖街角。角色锚点串原样保留。

```text
Stylized 2.5D painterly 3D animation film still, joyful fluid medium tracking shot along a wide open golden-hour sunlit city boulevard lined with glowing autumn-gold trees and swaying wild yellow flowers in the grass, the 22-year-old East Asian young woman with a slightly messy dark brown low ponytail and angular sculptural facial planes in her loose cream-white cotton shirt walks and lightly jogs forward at her own relaxed happy pace, shoulders completely unburdened, smiling brightly with her hair blowing in the warm sunset breeze, radiant golden-hour backlighting, dreamy amber volumetric god rays and soft glowing halation, visible thick oil paint and palette knife brushstrokes --ar 16:9
```

**暖金段镜像与善意变体：**
- 街角轻拂陌生人：`reaching out gently with a warm smile to touch a glowing crimson-cracked dark boulder on the bent back of a stranger in a grey jacket, the boulder dissolving into a shower of golden stardust sparkling in amber volumetric sunbeams between two buildings`
- 镜像温暖工位：`the exact same office desk now bathed in golden sunset light streaming through a large window, a kind middle-aged colleague with glasses and a warm smile leaning down patiently pointing at a computer screen (abstract glowing geometric shapes on screen) explaining to the young woman, who takes notes with relief, warm golden dust motes in the light beams`

---

## 五、生图模型实测横评与选型

| 模型 | 实测气质 | 优势 | 短板 | 本片型建议 |
| :--- | :--- | :--- | :--- | :--- |
| **Midjourney（V7 / V6.1）** | 电影美学、构图大胆（极端仰角+失重碎片） | 「3D 体积 + 2D 厚涂」融合最平衡，一眼大片感最稳 | 需配 `--oref`/`--cref` 锁脸 | **首选定调与主分镜**，美学断层领先 |
| **GPT-Image 2.6（Flare）** | 指令遵循极强、笔触肌理扎实 | 精确执行复杂场景叙事与多元素位置，i2i 参考改造稳 | 构图信息易塞太满、画面呼吸感略逊 | **强叙事复杂帧、镜像同构帧、角色参考 i2i 首选**；Prompt 里主动留白（`uncluttered negative space, strong focal point`） |
| **Seedream 5.5（即梦）** | 光影通透、人物唯美，偏日系动漫 | 光影通透讨喜、人物好看、出图快 | 气质偏"乖"，粗粝锋芒与戏剧冲突稍弱 | 做暖金唯美段或角色美化参考时可用，冷压段需加重 `rough palette knife strokes` |
| **MiniMax H3 图像** | 颜料堆积厚 | 油画感足 | 偏纯 2D 平面油画，缺三渲二纵深与镜头冲击 | 不作主风格 |
| **Kling Img 4** | 氛围柔和文艺 | 浪漫柔和 | 极端透视与情绪张力保守 | 柔焦抒情空镜备选 |
| **Nano Banana** | 欧美手绘漫画感 | 线稿干净利落 | 立体光影偏平 | 本作不推荐作主帧 |

> 本地环境生图通道提示：本机已登录即梦 CLI（`dreamina-canvas.exe`，`seedream_5.5`）与小云雀 `apiz`（首选 `apiz/gpt-image-2.6-flare`）。若用户没有 Midjourney 订阅，**复杂超现实道具与精确动作帧优先 `gpt-image-2.6-flare`**（带定妆参考图 i2i 更稳）；纯文生定调想要极致构图可用 MJ。
>
> **同提示词实测补充（《等一秒》关键帧对比）**：在同一三渲二厚涂 Prompt 下，`gpt-image-2.6-flare` 对刮刀厚涂肌理、「无腿悬浮薄桌」、「纯空白光卡」与「悬手不落/跌出桌沿」动作的执行显著更准，已被确认为可用首帧；`seedream_5.5` 纯文生容易把笔触抹平成干净概念插画、给悬浮桌长出桌腿/抽屉、把白卡加上细灰线格。用 `seedream_5.5` 时须显式写结构约束：
> - 无支撑悬浮物：`no legs, no supports, no chair, a single thin floating slab hovering over a bottomless fog void, visible empty space beneath it`
> - 纯空白卡面：`completely blank pure white glowing surface, no text, no grid lines, no dots, no symbols`
> - 增强镜头张力（避免对称摆拍定妆感）：`low-angle 16mm wide-angle lens, slight Dutch tilt, desk edge receding diagonally into depth`

### 首帧/关键帧交付前自查（必做）
生成后先下载到本地，大图用 Pillow 缩出 ≤1280 宽 JPEG 预览，**自己先 `ViewImage` 检查**：
1. 脸与气质（五官雕塑切面、神态对情绪、无网红塑料脸）；
2. 手部（五指正常、动作确为提示词要求的姿态——「悬停不落」不能画成按在屏上，「跌出」不能画成坐站桌面）；
3. 小道具锚点（如「右耳后唯一一支旧木杆铅笔」是否存在、数量是否为 1、两边有没有重复）；
4. 道具物理结构（悬浮桌无腿、卡片纯空白等）；
5. 厚涂笔触与冷暖边光是否到位、画面有无乱码文字或水印。
自查不合格先改词重出；合格后再 `present_files` 给用户看。若用户指定了生图后端，该后端因余额/限额不可用时先如实报差额与错误码，得到同意再换后端，不私自换。

---

## 六、3×3 九宫格分镜板制作规范

1. **格子顺序**：严格按「从左到右、从上到下」对应剧情节拍 1→9。前 1–5 格冷压青蓝，第 5–6 格交界处是"骤停去魅"（第 5 格背负极值或急停凝视，第 6 格吹灰+第一缕暖光），第 7–9 格暖金治愈与镜像闭环。
2. **统一公共底色**：9 格中前半段格子必须共享同一个深青蓝雾色虚空底色，后半段共享同一个落日暖金天空底色，不能一格白底、一格黑底——否则模型跨格时容易把色温跳变当成硬切。
3. **角色在每格都穿同一件米白衬衫**：这是 9 格之间最强的视觉串联线。
4. **拼图与编号**：
   - 用脚本（Pillow 等）将 9 张 `16:9` 图等比缩放到 `1280×720`，加 `8px` 深色细间隔，拼成 `3856×2184` 大图；或裁成 `1:1` 子格拼 `3×3` 方板。
   - **默认不往像素里烧大号数字编号**（避免 Kling 把数字当画面文字渲染或当水印继承）；如需给用户对照顺序，另存一份带编号的标注预览图，喂模型的原图保持干净。若用户自己提供的分镜图已带编号，告知用户并可由其决定保留或去除。
