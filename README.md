<p align="center">
  <img src="./assets/readme/hero.svg" alt="flow-drama-pipeline — Google Flow AI 短片端到端四技能工作流" width="100%" />
</p>

把脑海里的一个画面想法，自动走完 **强冲突故事梗概先审 → 变时长导演分镜 → 角色/场景/首帧/视频四技能并行出词 → Google Flow 三波次防风控入队**，直接产出带中文对白与环境音效的 AI 短片素材。

---

## 📦 前置依赖：4 个 KSR 视频技能打包下载

本工作流需要联动以下 4 个底层提示词技能（已打包整理好，下载解压到你的本地技能目录即可）：

- **迅雷云盘直达**：[点击下载 4 个 KSR 视频技能压缩包](https://pan.xunlei.com/s/VP8ZLA-1qLceev6hhYqG2cuWA1?pwd=h8ij)
- **提取码**：`h8ij`
- **包含技能**：`ksr-director-plus`（导演分镜）· `ai-drama-reference-art`（设定图）· `ksrmj`（电影首帧）· `ksrsdv7`（视频动态与中文对白）

---

## 🗺️ 工作原理一览

<p align="center">
  <img src="./assets/readme/workflow-card.jpg" alt="AI 短片端到端工作流 · flow-drama-pipeline" width="100%" />
</p>

| 阶段 | 调用技能 / 角色 | 核心职责与防坑机制 |
|---|---|---|
| **第 0 步** | 主控 Agent | **一段话强冲突先审（铁律）**：补齐突发障碍、反差或转折，先用一段话交由创作者审核，不盲目出词或开浏览器 |
| **第 1 步** | `ksr-director-plus` | **变时长导演分镜**：按 `2–3s / 4–5s / 6–8s` 错落拆镜，写清三层画面、站位、眼任务与中文台词，严禁相邻镜景别撞车 |
| **第 2 步** | `ai-drama-reference-art`<br/>`ksrmj` · `ksrsdv7` | **三技能多路并行出词**：角色 4 面板设定图（自动避开敏感过滤词）→ 去掉 MJ 参数的 `9:16` 电影首帧 → 纯正向动态 + 中文对白（`Mandarin Chinese dialogue`） |
| **第 3 步** | 内置浏览器 / `gflow-cli` | **Google Flow 三波次入队**：Wave 1 设定图（`3:4`）→ Wave 2 关联设定图连发首帧（`9:16`）→ Wave 3 绑定首帧逐镜设秒数生成视频；按钮强制 `{ force: true }`，同波次间隔 **3–5 秒**防风控 |

---

## 🚀 安装到 Antigravity

> 本 Skill 专为 **Antigravity（Google 技能目录）** 设计，包含内置浏览器子代理三波次编排规范，直接克隆到 `.gemini/config/skills/` 即可生效：

### Windows (PowerShell)

```powershell
git clone https://github.com/dqtx760/flow-drama-pipeline.git "$env:USERPROFILE\.gemini\config\skills\flow-drama-pipeline"
```

### macOS / Linux

```bash
git clone https://github.com/dqtx760/flow-drama-pipeline.git ~/.gemini/config/skills/flow-drama-pipeline
```

安装完成后，请同时将上方网盘里的 **4 个 KSR 视频技能** 解压放入你的本地技能目录（如 `~/.agents/skills/`），然后在对话中直接说出一个画面想法（例如「女生开着战机在高空突遇屏障，9:16，约 30 秒」）即可启动整套流水线。

---

## 📁 仓库结构

```text
.
├── SKILL.md                      # Skill 主定义文件（根目录直装）
├── README.md                     # 项目说明、网盘依赖与安装指引
└── assets/readme/
    ├── hero.svg                  # 顶部主视觉矢量图
    ├── workflow-card.jpg         # 工作流原理知识卡
    └── wechat-qr.webp            # 公众号二维码
```

---

## 👨‍💻 关于我

**大强同学（Derek Zhao）**
AI 工具与工作流实践者 · GitHub 开源项目作者

我在 Windows、AI Agent、Obsidian 和个人网站这些真实场景里，
把能跑通的工具、Skill 和流程，整理成可复用的开源项目与交付方案。

- 文章与工具：[dqtx.cc](https://www.dqtx.cc/) · [os.dqtx.cc](https://os.dqtx.cc/) · [blog.dqtx.cc](https://blog.dqtx.cc/)
- 关注更新：[B 站](https://space.bilibili.com/491358682/upload/video) · [YouTube](https://www.youtube.com/@dqtx760/videos) · [即刻](https://web.okjike.com/u/24236868-c3e9-49ef-ab93-93a60e1a25db) · [CSDN](https://blog.csdn.net/2402_82616859?type=blog)
- 公众号：微信搜索「大强同学」

![](./assets/readme/wechat-qr.webp)

卡在安装、配置、报错，或想把 AI 接进自己的工作流，可以直接找我。
