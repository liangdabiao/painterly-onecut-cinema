# 范例 04｜首尾帧跨场景桥接 30 秒（冷压天台 → 暖金窗台 · 三窗口 + 粒子遮罩）

> **阅读说明**：本文件是「特定主旨」的案例答案，不是可换皮照抄的剧情模具。新题材先按 SKILL.md 第 0 步独立过内容同构四问；主旨不含「负重压迫」时参考 `05-ai-speed-inner-peace-30s-h3.md`。
> 适用场景：用户已经生成（或只想要）两张核心剧照——首帧「深夜暴雨天台边缘抱着膝盖的孤独女孩」与尾帧「清晨暖金阳光洒满的窗台前她捧着热茶微笑」，要求中间像一镜飞过去而不是硬转场。
> 模式：首尾帧桥接（首帧 + 尾帧）。时长 `30s`（`settings.duration=30`），画幅与两张图一致（示例 `16:9`）。

---

## 一、首尾帧生图提示词（保证同角色三锚点 + 同画风，差异在场景与光）

- 角色串（两张图必须一字不差地复用）：
  `a 20-year-old East Asian young woman with angular sculptural facial planes, messy dark brown short bob with a tiny silver hairclip on the left side, wearing an oversized off-white wool sweater and charcoal grey loose trousers`（左鬓一枚小银发夹=跨首尾帧最强识别锚点）

**首帧 Prompt（冷压首帧）：**
```text
Stylized 2.5D painterly 3D animation film still, wide-angle low side view of a 20-year-old East Asian young woman with angular sculptural facial planes, messy dark brown short bob with a tiny silver hairclip on the left side, wearing an oversized off-white wool sweater and charcoal grey loose trousers, sitting hugging her knees on the edge of a rain-soaked rooftop parapet suspended in a vast deep hazy teal-blue storm void, distant blurry city lights floating like faint bokeh in rain mist, cold crimson-orange neon rim light from below her shoulder, her expression exhausted and guarded, rough oil and gouache impasto brushstrokes, hand-painted matte texture, subtle film grain --ar 16:9
```

**尾帧 Prompt（暖金尾帧）：**
```text
Stylized 2.5D painterly 3D animation film still, warm medium close-up of the exact same 20-year-old East Asian young woman with angular sculptural facial planes, messy dark brown short bob with a tiny silver hairclip on the left side, wearing the same oversized off-white wool sweater and charcoal grey loose trousers, standing inside a sunlit room beside a wide open wooden window with small potted green plants on the windowsill, holding a steaming ceramic mug with both hands and smiling gently with clear relieved eyes, radiant golden-hour morning sunlight streaming through the window with dreamy amber volumetric god rays and soft glowing halation, visible thick oil paint and palette knife brushstrokes --ar 16:9
```

> 首尾帧提示：首帧在「室外雨夜天台坐着的侧身广角」，尾帧在「室内晨光窗台站立捧杯的暖调中近景」，跨度大，必须给足中段连续过渡介质（雨幕 → 雨滴升回天空逆流 → 云开金色光束 → 飞入窗口），首尾帧前各留稳定与落位时间。

---

## 二、Kling 4.5 Preview 首尾帧提示词

```text
【首尾帧素材绑定】
首帧图片锁定第0秒的开场构图：左侧小银发夹、微乱深棕短波波头、宽松米白羊毛毛衣与深灰宽松长裤的女孩，抱膝坐在悬浮深青蓝雨夜虚空中的天台边缘，冷青蓝光与下方橙红霓虹边缘光映在她紧绷侧脸上。尾帧图片锁定最后一帧的收束构图：同一个左鬓小银发夹、深棕短波波头、米白羊毛毛衣与深灰长裤的女孩，站在洒满暖金晨光的敞开的木窗旁，双手捧着冒热气的陶瓷马克杯，眉眼温柔微笑，窗台有绿色小盆栽，琥珀体积光充盈。两张图的油画与水粉厚涂笔触、雕塑感五官完全统一，中间由连续的一镜到底运镜、物理运动与雨雾光尘过渡自然抵达尾帧，绝不做生硬叠化溶解。

【全局导演设定】
质感护栏：电影级三渲二油画厚涂动画一镜到底长镜头，全程严守粗犷油画与刮刀笔触肌理、雕塑感几何切面与高反差冷暖边缘光，高速运动边缘呈现飞散的油画笔触拖尾，严禁转为光滑写实 3D。
空间与色彩过渡铁律：全片发生在同一个连续的三维世界里——雨夜天台、下方失重雨云虚空、以及天台旁一栋楼房的木质外窗内景彼此连通。色彩从天台深青蓝雨雾与冷红霓虹边缘光，随「雨滴逆流升空、云层裂开晨光」这一物理过程逐步浸染过渡为窗台的暖金琥珀晨光；米白羊毛毛衣全程保持米白本色，仅受冷红或暖金光染色。画面中的广告牌、远处霓虹与室内挂钟只呈现抽象几何色块与光斑，无文字数字。
角色与物理：全片女主始终为左鬓小银发夹、深棕短波波头、宽松米白毛衣与深灰长裤，双手双脚正常、五官与手指数量稳定。雨滴先正常下落，随后在急停与逆转段违反重力向上飞升（刻意设计的超现实时间逆流）；热茶蒸汽轻柔上升。
声音基调：原生音画同步。前段暴雨密集敲击水泥地与远处闷雷、孤独大提琴低音持续拉长；急停时雷声雨声骤停只剩呼吸与一颗悬停水滴落地的清脆声；中段转为温暖弦乐与钢琴缓慢上行旋律，尾段窗内安静温暖，只有热茶轻沸的水汽声与微风拂动窗帘声。

【时间轴分镜（0–30秒）】
00–03.5秒｜首帧启幕·雨夜孤坐（100% 继承首帧并微动态延续）
镜头从首帧构图极缓慢向前推近：女孩抱膝坐在湿漉漉的天台边缘，下巴抵在膝盖上，眼神疲惫戒备地望着前方，冰冷雨水不断打在肩头与发梢；狂风吹动她的深棕短发，米白毛衣湿痕加深，左鬓小银发夹被下方霓虹映出一丝冷红反光。她慢慢收紧抱住膝盖的双臂，把脸埋低了一点。声音：暴雨密集砸地、远处低沉雷声、孤独大提琴低音拉长。

03.5–9.5秒｜风起失重·跃入雨云虚空
镜头动词链：镜头猛地绕至她身后超低机位仰拍 → 随她跃起的动作向后急速螺旋拉远甩出。一阵狂暴上升气流卷起漫天雨水与天台碎石，女孩深吸一口气，松开抱膝的手，身体向后一仰跃入天台外的深青蓝雨云虚空——她没有坠落，而是像羽毛一样在失重雨雾里缓缓漂浮翻转，双臂自然舒展开，湿透的衣摆与短发在无重力中轻盈悬浮。镜头追着她一起翻转拉高，俯瞰下方整个雨夜天台的灯光正一点点缩小隐入青蓝雾海。节奏在旋转中渐缓。声音：狂风呼啸声、雨点失重漂浮的细碎叮咚声、弦乐音色由冷转柔。

9.5–17秒｜骤停留白·雨滴逆流升回天空
镜头动词链：镜头在距她面部两米处骤然停稳 → 近乎静止留白 2 秒 → 极缓慢平稳地绕至正面微距特写。17 秒过渡中段核心奇观——周围的暴雨在同一时刻全部悬停，紧接着无数透明雨滴违背重力，化作千万条闪亮的水晶细线向上飞升！女孩缓缓睁开眼，漂浮的雨滴微光映在她清澈起来的瞳孔里，她伸手想接住一颗正在向上飞升的雨滴，指尖穿过水光的刹那，一缕暖金色阳光从她指缝间漏了进来。她怔怔地看着那缕金光，紧绷的眉头一点点松开。声音：雨声与雷声在 9.5 秒瞬间全部抽空，世界仿佛瞬间静音；只剩舒缓呼吸声与一颗颗水滴升空时的空灵水晶风铃音，钢琴单音极轻响起。

17–25.5秒｜穿云逐光·飞向那扇暖金木窗
镜头动词链：顺着她伸出的手与那缕金光高速推进 → 镜头穿过层层金青色云霭持续前推 → 对准前方云海里亮起一扇亮着暖黄灯光的木质外窗直直飞入。第一缕金光迅速扩张成漫天琥珀色丁达尔体积光，深青蓝雨云被暖阳驱散开，化为大片温暖的粉金色云霞与飞舞的金色光尘。女孩顺着光的方向轻盈地向那片暖光游去/踏空走去，身体姿态越来越轻快，米白毛衣被晨光照成温暖奶油金色，她唇角逐渐浮起释然的微笑。镜头紧随她来到木窗前，窗台上几盆小绿植叶片被晨光镶上金边；她穿过敞开的窗口，镜头平稳跟随滑入室内。声音：温暖钢琴分解和弦与弦乐铺底全面铺开，风声变得和煦，混入清晨清脆鸟鸣。

25.5–30秒｜尾帧归位·晨光捧茶微笑
镜头平滑减速，从侧前方轻柔推到尾帧的中近景机位：女孩已经站在洒满暖金晨光的木窗旁，窗台上绿色小盆栽静静舒展，她双手捧起一只冒着袅袅白汽的陶瓷马克杯，低头轻轻吹了吹杯口热气，再抬起头来——左鬓小银发夹与雕塑感侧脸在暖阳下温润发亮，眼神清澈安宁，带着温柔释然的浅笑望向窗外晨光。运动在 29 秒前完全落位稳定，最后 1 秒画面温和静定，与尾帧严丝合缝对齐，只余热茶白汽与光尘轻轻浮动。声音：轻柔钢琴尾音与弦乐余韵温暖收束，热茶细微水汽声与窗外微风声轻柔延续至结束。

【稳定尾缀与全局开关】
女主全片保持左鬓一枚小银发夹、深棕短波波头、宽松米白羊毛毛衣与深炭灰长裤，五官保持雕塑几何切面与油画刮刀厚涂笔触，严禁中段变为光滑写实 3D。双手双脚与十指数量正确，雨滴逆流与消散过渡自然无残影乱块，首尾帧人物身份完全一致。尾帧前 1 秒运动稳定落位，全片无跳帧、无硬切黑场。无对白，无旁白，无字幕，无画面文字，无水印。
```

---

## 三、参数与检查点
- 参数：Kling 4.5 Preview 首尾帧模式，传首帧图 + 尾帧图，`settings.duration=30`，`16:9`（若首帧与尾帧图比例不同，先生图阶段统一成 `16:9`）。480p 样片（约 60 灵感值）→ 1080p。
- 检查点 1：`9.5s` 雨滴逆流段是否平滑、有没有肢体扭曲？若扭曲，缩短她在雨云里的身体翻转角度（删掉"翻转"，改为"直立缓缓漂浮上升"）。
- 检查点 2：末 4 秒是否自然落进尾帧而非硬跳？若硬跳，把 `25.5–30s` 的描述压缩动作，把 `镜头平滑减速` 提前到 `24s` 开始。
