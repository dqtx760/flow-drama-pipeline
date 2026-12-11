# flow-drama-pipeline

Google Flow 竖屏 / 横屏 AI 短片端到端四技能制作工作流，将用户的碎片化画面构思转化为可在 Google Flow 中批量入队生图、出视频的完整短片生产流水线。

---

## 核心四步工作流

1. **第 0 步：一段话强冲突先审（铁律）**
   - 当用户只给出角色、场景或画面想法时，禁止直接跳过故事直接出词或开浏览器。
   - 遵循强戏剧性原则（突发障碍、情绪反差、局势反转或核心矛盾，并安排关键人物说中文台词），先输出一段通俗连贯、包含冲突转折、结局画面、目标画幅与大概总时长的故事梗概，等待用户拍板后再推进。

2. **第 1 步：`ksr-director-plus` 变时长导演分镜**
   - 故事确认后，调用 `ksr-director-plus` 按 KSR 35 条镜头语言原则与表演工艺层拆解分镜，严禁全片均分时长：
     - `2–3 秒`：眼神特写、反应镜头、爆发冲击、转场空镜；
     - `4–5 秒`：核心动作推进、双人互动、机位跟拍；
     - `6–8 秒`：开篇环境建立、情绪长镜头、结尾拉升/背影余韵。
   - 每镜写清前景/焦点/背景三层画面、站位坐标、光位方向、眼任务与中文台词，并确保相邻两镜景别与机位明显变化。

3. **第 2 步：`ai-drama-reference-art` / `ksrmj` / `ksrsdv7` 并行出词与中文对白**
   - **设定图（`ai-drama-reference-art`）**：生成 `3:4` 的 4 面板角色设定图及场景参考图，规避敏感过滤词（使用 `Collarbone-to-boots outfit view, cropped cleanly at the collarbone` 替代 `headless`），单条提示词控制在 1800 字符以内。
   - **首帧图（`ksrmj`）**：按目标画幅生成电影级首帧提示词，移除 Midjourney CLI 参数并改为自然语言负向描述，禁用 `8K`、`ultra detailed`、`dolly`、`pan`、`tracking`。
   - **图生视频（`ksrsdv7`）**：按每镜变时长（3s/4s/5s/6s/8s）生成纯正向动态与物理指令（禁用否定词，去掉 `[STYLE LOCK]` 等模板头），并在合适镜头嵌入简短自然的中文对白（`Mandarin Chinese dialogue`）与环境音效描述。

4. **第 3 步：Google Flow 三波次防风控入队**
   - **方式 A（内置浏览器云端极速入队）**：每次新建干净项目，分三波次提交（同波次内不等待渲染，跨波次等缩略图进入 `资源列表`）：
     - **Wave 1（设定图）**：`图片` 模式、`Nano Banana 3`、`3:4`、`x1`；
     - **Wave 2（首帧图）**：切换目标画幅（如 `9:16 故事`），通过 `+` 关联设定图连续提交分镜首帧；
     - **Wave 3（图生视频）**：切换 `视频 -> 帧`、`9:16`、`720p`、`Omni 1.2 Flash`（支持 `3–15 秒` 逐秒调节；或 `Veo 3.1 - Lite` 支持 `4/6/8 秒`），绑定首帧为 `开始` 帧并按分镜设置秒数。
   - **防风控与 UI 避坑**：点击按钮使用 `{ force: true }` 或 `boundingBox` 中心坐标；同波次连续提交之间保持 **3–5 秒** 随机间隔；一旦触发 reCAPTCHA / 验证码立即停止自动重试并交由用户手动处理。
   - **方式 B（`gflow-cli` 命令行通道）**：配置代理环境变量后批量生图并自动落盘，单条提示词不超过 2000 字符。

---

## 目录结构

```text
.
├── SKILL.md    # Skill 主定义文件（根目录直装）
└── README.md   # 项目说明与安装指引
```

---

## 安装到 Antigravity

将本仓库克隆到 Antigravity 的 `.gemini/config/skills/` 目录下即可生效：

### Windows (PowerShell)

```powershell
git clone https://github.com/dqtx760/flow-drama-pipeline.git "$env:USERPROFILE\.gemini\config\skills\flow-drama-pipeline"
```

### macOS / Linux

```bash
git clone https://github.com/dqtx760/flow-drama-pipeline.git ~/.gemini/config/skills/flow-drama-pipeline
```

> **前置依赖提示**：完整工作流会联动调用 `ksr-director-plus`、`ai-drama-reference-art`、`ksrmj`、`ksrsdv7` 四个提示词技能，请确保它们已安装在你的本地技能目录（如 `~/.agents/skills/`）中。
