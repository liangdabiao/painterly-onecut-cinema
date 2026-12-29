# 模型路由与 MiniMax H3（秘塔原生接口）实战手册

负责「选哪个模型出片、怎么调接口、提示词怎么按后端改、生成后怎么自查并交付给用户检查」。
主线方法论见 `SKILL.md`，美术与关键帧英文词见 `style-and-image-prompts.md`，镜头与微表情配方见 `onecut-director-playbook.md`。

---

## 一、后端路由决策表（按需求选，不死磕单一平台）

| 需求场景 | 推荐通道 | 关键参数 / 单价参考 | 注意事项 |
| :--- | :--- | :--- | :--- |
| **严格 45s 一次直出、复杂多空间一镜到底** | 可灵 Kling 4.5 Preview（官方 MCP 或即梦画布） | 官方 MCP 480p 样片约 2 灵感值/s（45s≈90 灵感值）；即梦 `dreamina_kling_45_preview_draft` 480p 约 8 积分/s（4s=32 积分） | 先跑样片锁节奏再升 1080p；即梦 1080p 正片很贵（实测报价 5s=140 积分），余额不足先查报价 |
| **30s 以内一次直出、强动效 + 原生音画同步、快速出片迭代** | **秘塔 MiniMax H3 原生接口**（`metaso.cn`） | 480p 基础 **6.82 积分/秒**，**时长 >15s 整条按 2 倍费率计**：4s=27.28，15s=102.3，30s=**409.2** 积分 | **单次上限 30s，不支持一次出 45s**；4s 实测约 16 秒出片，30s 约 2–4 分钟；用户要求不拆时直接压成 30s |
| **4–5s 动效/画风小样测试** | H3 优先（快、便宜），或即梦 Kling 4.5 draft 4s | H3 4s 480p ≈27.28 积分；即梦 draft 4s ≈32 积分 | 短测只验证 1 个变量（如动势或画风），不要用 600 字长镜全要素去测 |
| **跨时代/跨场景首尾帧桥接（最省钱）** | 秘塔 H3 `first_frame` + `last_frame`（或首尾帧 + `reference_image` 混用，总图 ≤9） | 拆成任意 **≤15s** 小段，每段 `first_frame` 与上段 `last_frame` 用**同一个关键帧文件** | >15s 单条翻倍，拆成 ≤15s 段直接**省一半钱**（如 20s 拆 6+6+8 只需 136.4 积分，单条 20s 要 272.8）。4 个时代先各出 1 张 i2i 关键帧，再首尾帧互接，换装终点像素级锁定、接缝零漂移 |
| **小云雀（xyq / pippit-tool-cli）** | 小云雀独立积分（`get-credit-balance` 查） | 生图 `Seedream 5.5`（支持 `--image` i2i）；视频 `Seedance_2.5` / `Seedance_2.6`（支持首尾帧与 draft 样片） | **小云雀 ≠ apiz，也 ≠ 即梦**！小云雀没有 Kling，视频是 Seedance/Wan 系列 |
| **apiz 聚合平台**（`apiz.exe`，不是小云雀） | 仅在其**账号级日限额未触顶**时可用 | `apiz/gpt-image-2.6-flare` 生图；`fal-ai/kling-video/...` 视频 | 图片与视频各自有账号级每日调用上限（HTTP 403 `已达到每日调用限制`），**与积分余额无关**；遇 403 当天立刻停手，不要换同平台模型空重试 |
| **生图首帧 / 关键帧** | 首选 `apiz/gpt-image-2.6-flare`（未限额时）；或小云雀 `Seedream 5.5` i2i / 即梦 `seedream_5.5` | 小云雀 `generate-image --model "Seedream 5.5" --ratio 2 --resolution 2K --image 参考图.png`；即梦 `seedream_5.5` 1.5K=4 积分、2K=6 积分 | `gpt-image-2.6-flare` 厚涂肌理更强；`seedream_5.5` 构图光影戏剧化但偏干净半厚涂、悬浮物易生腿，需结构词约束（见 §五） |

---

## 二、MiniMax H3 秘塔原生接口调用规范

> 密钥纪律：从环境变量 `METASO_API_KEY` 读取，或从项目根目录 `.env`（推荐）加载；本机已有环境文件位于 `D:\glm-image-skills\.work\hlm\metaso.env`（格式 `METASO_API_KEY=...`）。**绝不把密钥明文写进 SKILL 文件或提交到 git。**

### 1. 接口清单
- 鉴权头：`Authorization: Bearer <METASO_API_KEY>`，`Content-Type: application/json`
- 余额查询：`GET https://metaso.cn/api/minimax/v2/credits/balance`
- 费用预估：`POST https://metaso.cn/api/minimax/v2/credits/estimate`
- 提交视频：`POST https://metaso.cn/api/minimax/v2/video_generation`
- 轮询任务：`GET https://metaso.cn/api/minimax/v2/query/video_generation/{task_id}`

### 2. 请求体与返回结构（图生视频首帧实测可用）
费用预估 body：
```json
{"model":"MiniMax-H3","taskType":"GENERATION","resolution":"480p","outputVideoSeconds":30,"inputVideoSeconds":0,"inputImageCount":1,"fastMode":false,"contextIrEnabled":false}
```
返回 `data.totalCreditCost` 即总价（提交前先估价报给用户，尤其是 30s）。

视频生成 body：
```json
{
  "model": "MiniMax-H3",
  "content": [
    {"type": "image_url", "image_url": {"url": "data:image/jpeg;base64,<base64>"}, "role": "first_frame"},
    {"type": "text", "text": "<完整提示词>"}
  ],
  "resolution": "480p",
  "duration": 30,
  "ratio": "16:9",
  "generate_audio": true,
  "context_ir_enabled": false
}
```
- `resolution` 用小写 `480p` / `720p` / `1080p`；`duration` 为整数秒（`4–30`）；`ratio` 用 `16:9` / `9:16`。
- 首帧建议先缩到长边 `≤1280` 转 JPEG quality 88 再 base64（避免 5MB PNG 原图直接编码导致请求过大）。
- 提交返回顶层 `task_id`（部分错误在 `data` 或返回 HTTP 非 200，需先打印原始返回检查，不要盲目取 `None` 轮询 5 分钟）。
- 轮询返回任务对象在 `task`（或 `data`）字段下：`status` 成功为 `completed` / `succeeded` / `success`，失败为 `failed` / `error` / `canceled`；成片下载 URL 为 `task['content']['url']`。轮询间隔 5s，超时设 ≥10 分钟（30s 片）。
- `generate_audio: true` 时产出自带音轨（环境声、呼吸、配乐），提示词里的声音/抽空指令会进入生成；不需要音轨时设 `false`。

### 3. 最小可跑 Python 模板（提交 + 轮询 + 下载）
```python
import base64, io, json, os, pathlib, time, urllib.request
from PIL import Image

KEY = os.environ.get("METASO_API_KEY", "").strip()
if not KEY:
    for p in [".env", r"D:\glm-image-skills\.work\hlm\metaso.env"]:
        if pathlib.Path(p).exists():
            for line in pathlib.Path(p).read_text(encoding="utf-8").splitlines():
                if line.startswith("METASO_API_KEY="):
                    KEY = line.split("=", 1)[1].strip()
H = {"Authorization": "Bearer " + KEY, "Content-Type": "application/json"}

def req(method, path, body=None, timeout=90):
    data = json.dumps(body).encode() if body is not None else None
    r = urllib.request.Request("https://metaso.cn" + path, data=data, headers=H, method=method)
    return json.loads(urllib.request.urlopen(r, timeout=timeout).read().decode())

im = Image.open("first_frame.png").convert("RGB")
im.thumbnail((1280, 1280))
buf = io.BytesIO(); im.save(buf, "JPEG", quality=88)
u = "data:image/jpeg;base64," + base64.b64encode(buf.getvalue()).decode()

sec = 30
est = req("POST", "/api/minimax/v2/credits/estimate", {
    "model": "MiniMax-H3", "taskType": "GENERATION", "resolution": "480p",
    "outputVideoSeconds": sec, "inputVideoSeconds": 0, "inputImageCount": 1,
    "fastMode": False, "contextIrEnabled": False})
print("预估积分:", est.get("data", {}).get("totalCreditCost"), flush=True)

resp = req("POST", "/api/minimax/v2/video_generation", {
    "model": "MiniMax-H3",
    "content": [{"type": "image_url", "image_url": {"url": u}, "role": "first_frame"},
                {"type": "text", "text": pathlib.Path("prompt.txt").read_text(encoding="utf-8").strip()}],
    "resolution": "480p", "duration": sec, "ratio": "16:9",
    "generate_audio": True, "context_ir_enabled": False}, timeout=120)
tid = resp.get("task_id") or resp.get("data", {}).get("task_id")
print("task_id:", tid, flush=True)

for _ in range(150):
    q = req("GET", "/api/minimax/v2/query/video_generation/" + str(tid), timeout=30)
    t = q.get("task") or q.get("data") or q
    st = str(t.get("status", "")).lower()
    if st in ("completed", "succeeded", "success"):
        urllib.request.urlretrieve(t["content"]["url"], "out.mp4")
        print("DONE out.mp4", flush=True)
        break
    if st in ("failed", "error", "canceled"):
        raise RuntimeError("生成失败: " + json.dumps(t, ensure_ascii=False)[:800])
    time.sleep(5)
```

---

## 三、其他视频通道速查（踩坑后确认可用的调用方式）

### 1. 即梦画布 CLI（`C:/Users/49707/bin/dreamina-canvas.exe`）
- 查模型：`model list --type video --format json`、`model find dreamina_kling_45_preview --format json`（模型 id：`dreamina_kling_45_preview` 与样片 `dreamina_kling_45_preview_draft`）。
- 上传首帧：`resource upload --file gpt_p1.png --project-id <PID> --name 首帧 --format json` → `data.resourceId`。
- 建视频节点：`node create video --project-id <PID> --mode first_last_frame --model dreamina_kling_45_preview_draft --ratio 16:9 --resolution 480p --duration 4 --ref "res:<RID>" --prompt "$(cat prompt.txt)" --title 标题 --format json` → `data.node.nodeId`（首帧用 `--mode first_last_frame` 传单个 `res:` 即可，实测通过）。
- **报价必做**：`node quote --project-id <PID> --node-id <NID> --format json`，先比对余额（`space current --format json` → `data.credits`）再跑。
- 提交与等待：`node run --project-id <PID> --node-id <NID> --format json`（**不加 `--wait` 更稳**，返回 `data.submissions[0].submitId`）→ `operation wait <submitId> --project-id <PID> --format json`（成功返回资源 id）→ `resource download <resourceId> -o ./out.mp4 --format json`。
- 若 `--credit-ceiling` 低于报价会拒绝扣费；报 `insufficient credits` 时给用户看报价与差额，不偷偷降规格冒充正片（说明是 480p 样片还是 1080p 正片）。

### 2. 小云雀 CLI（`pippit-tool-cli`，字节小云雀平台）
- **定位/启动**：可执行文件在 `C:\Program Files\nodejs\node_modules\@pippit-dev\cli\bin\pippit-tool-cli.exe`；若路径失效，运行 `node "C:/Users/49707/.agents/skills/xyq-skill/scripts/ensure-cli.js"` 拿最新 `cli_path`。
- **积分与空间**：`get-credit-balance` 查当前空间积分，`space list` 看空间（个人 `team_id=0`）。小云雀积分独立，与 apiz、即梦不互通。
- **生图（支持 i2i 多参考）**：`generate-image --prompt "<词>" --model "Seedream 5.5" --ratio 2 --resolution 2K --image 参考图.png --source workbuddy`（`--ratio` 整数枚举：`2`=16:9、`3`=9:16、`6`=1:1、`0`=自适应；`--image` 可重复传多张）。返回 `thread_id` 与 `run_id`。
- **视频（支持首尾帧）**：`generate-video --model Seedance_2.5 --prompt "<词>" --duration 6 --resolution 720p --generate-type 1 --image 首帧.png --image 尾帧.png --source workbuddy`。**首尾帧必须 `--generate-type 1`，且 `--image` 按首帧、尾帧顺序传，ratio 不传或传 `adaptive`**（时长 4–30s）。
  - Draft 省钱试片：`--model Seedance_2.5_draft --draft --task-type reference --ratio 16:9 --duration 10`（固定 480p 样片）；满意后 `--model Seedance_2.5_draft --draft-task-id <样片draft_task_id>` 升 1080p 成片。
- **轮询下载**：`query-result --thread-id <TID> --run-id <RID> --download-dir ./out`（只有 `status=running` 且无 `error_message` 才继续等；产物在 `images[].output_path` / `videos[].output_path`）。

### 2b. apiz CLI（第三方聚合平台 `C:/Users/49707/.local/bin/apiz.exe`，不是小云雀）
- 生图可用：`generate "<prompt>" --model "apiz/gpt-image-2.6-flare" --params '{"aspect_ratio":"16:9","size":"2K","output_format":"png"}' --wait --json` → 图片 URL 在 `result.images[0].url`。不要用 `apiz tasks wait`（会 404）。
- 若报 `HTTP 403 ... 已达到每日调用限制`：是 apiz 账号日额度耗尽，**与余额无关**，立刻停止重试，切换小云雀 `pippit-tool-cli`、秘塔 H3 或即梦。

### 3. 可灵官方 MCP（连接器 `kling-ai-plugin`）
- 提交前先调 `query_membership_and_credits` 查灵感值，不足就直接告知用户，不盲目提交报错。
- 走 `image_to_video` + `draft_to_final_video`（480p 样片 → draftId 升 1080p）。

---

## 四、提示词在不同模型上的实测规律（实验结论）

1. **单段时长 vs 动作量（4s 对照实验）**：
   - 同一首帧、同一 H3：600 字复杂词（360°螺旋 + 俯冲 + 荷兰角 + 20 个动作 + 5 条严禁）→ 模型取最大公约数「往前飘 + 白片乱飞」，笔触糊成柔焦、白卡出现黑点、整屏遮白。
   - 45 字单动作词（`镜头跟随她从悬浮桌边猛地前冲跌出，双手护脸，燕麦开衫衣摆与黑发被气流向后掀飞，白色发光卡片从两侧扑向镜头。`）→ 前冲、护脸、黑发后甩、推镜全部清晰，厚涂与针织质感保住，白卡干净。
   - **结论**：动作清晰度来自**单轴运动与明确动词**，不来自字数；短段按 §一 密度预算写。
2. **长片格式（30s H3）**：
   - 秒表切格 `00–04秒` 会被当成分镜切换指令，出现硬切与动作重复（如「画弧线」演两次）；连续轨迹流 + 首尾咬合句明显改善。
   - 30s 内塞 7 拍会挤压首尾（开头急停提前 4 秒发生、关键雪崩段被跳过、末段露一新场景）；**收敛到 3–4 拍**、减少空间跳跃数量后，H3 能把完整内核四步演全。
   - H3 的「骤停声音抽空 + 呼吸 + 一声钢琴单音」执行力极强，这类强感官对比比复杂视觉粒子更容易出片。
3. **Kling 4.5 与 H3 的差异**：Kling 4.5 擅长多拍镜头动词链、空间连续与微表情精确卡秒，吃长词；H3 吃单轴清晰动势、物理材质细节与音画节奏反差，怕多运镜互搏与多景点硬跳。同一故事给两个后端时，**保内核与隐喻不变，重写动作密度与结构**。

---

## 五、关键帧生图后端实测对比（影响视频上限的第一步）

同一套三渲二厚涂提示词实测 `gpt-image-2.6-flare` vs `seedream_5.5`（2K 16:9）：

| 维度 | `gpt-image-2.6-flare`（用户确认正确） | `seedream_5.5` 纯文生 |
| :--- | :--- | :--- |
| 油画刮刀肌理 | 刮刀/画布质感明显，哑光不塑料 | 偏干净概念插画，笔触平、容易偏柔 |
| 道具结构执行 | 无腿悬浮薄桌两段都准、纯空白光卡干净 | 易画出桌腿/椅子/抽屉旧书桌，白卡自带细灰线格 |
| 动作执行 | 「手悬停不落」「从桌边跌出」姿态准确 | 易变成坐跪桌沿/光脚等偏摆拍姿势 |
| 光影纵深 | 冷雾与边缘光稳 | 纵深与橙红光点戏剧感强、人物漂亮 |

**因此**：复杂道具/非日常物理设定（悬浮无支撑桌、纯空白无网格卡片、特定手势）优先 `gpt-image-2.6-flare`（纯文生定调或带定妆图 i2i）。`seedream_5.5` 出图快且人像美，适合暖金唯美近景，但用 t2i 时必须在 Prompt 里**显式锁结构**：
- 无腿悬浮物：`no legs, no supports, no chair, a single thin floating slab hovering over a bottomless fog void, visible empty space beneath it`
- 纯空白发光卡：`completely blank pure white glowing surface, no text, no grid lines, no dots, no symbols`
- 破对称定妆感（防首帧太正太僵）：`low-angle 16mm wide-angle lens, slight Dutch tilt, desk edge receding diagonally into depth`

---

## 六、生成后自查与交付标准流程（强制）

每次视频生成完成后立刻执行（不要只凭任务状态 success 就汇报）：

1. **下载 + 校验容器与音轨**：确认文件非 0、时长符合请求、`ffprobe` 确认是否有 audio stream（要求原生音频时）。
2. **抽帧拼接触表**：
   - 4–6s 短片：`ffmpeg -y -i out.mp4 -vf "fps=1,scale=640:-1,tile=2x2" -frames:v 1 -update 1 contact.jpg`
   - 15–30s 长片：`ffmpeg -y -i out.mp4 -vf "fps=1/3,scale=480:-1,tile=2x5" -frames:v 1 -update 1 contact.jpg`（30s 出 10 格，每 3 秒一格）
3. **用 `ViewImage` 逐格检查**：
   - **内容层**：主旨四步因果是不是按顺序发生了？有没有「讲错故事」或「多演了重复动作」？
   - **连续性层**：相邻格之间是不是硬切？接缝遮罩有没有生效？慢段是不是死图？
   - **造型层**：三锚点、浅色衣、配饰唯一性（铅笔有没有变两支）、五指五官、光幕/纸面有没有乱码文字？
4. **把成片交付给用户亲验**：调用 `present_files`，把 **`out.mp4` 放第一位**，`contact.jpg` 放第二位一起推给用户；正文给出客观自查结论（好在哪里、哪里没达标、下一步旋钮），不夸大、不隐瞒。
5. **图片同理**：生图完成先 `ViewImage`（大图超尺寸先缩到 1280 宽 JPEG 再看，避免工具读图超限），自查合格后再 `present_files` 原图或预览图。
