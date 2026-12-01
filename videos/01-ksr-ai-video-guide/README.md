# Vibe Video — AI 视频制作方法论与实战工作流

> 整理自 B 站 UP 主 **Ksr桑** 50 分钟超长教程：[《新手入坑必看！AI视频到底该怎么做？》（BV1HJpN65EUi）](https://www.bilibili.com/video/BV1HJpN65EUi/)（发布于 2026-10-07，时长 50:29）

## 核心公式

**人写调度（80%–90%） → 调度转译为 CLIP 提示词（10%–20% AI 辅助） → 无限画布多图锚定生成 → 剪映 24fps 拆镜精剪**

```mermaid
flowchart LR
    A["1. 美术定调与空镜场景图<br/>(4K 16:9 / 无人)"] --> B["2. 角色灰底定妆<br/>+ 9:16 四宫格三视图"]
    B --> C["3. 极简剧情<br/>+ 人工手写调度 (核心)"]
    C --> D["4. 核心道具查漏<br/>(重复出现则补三视图)"]
    D --> E["5. Skill 转译为 CLIP 提示词<br/>(5 大模块结构)"]
    E --> F["6. 无限画布绑定参考图生成<br/>(21:9 · 720P · 30s)"]
    F --> G["7. 二次抽卡调优<br/>(删时间戳放开节奏)"]
    G --> H["8. 剪映 24fps 剪辑<br/>(智能分割 + J-cut 音频)"]
    H -.->|"边剪边定下一段"| C
```

## 仓库目录

| 文件 | 内容说明 |
| :--- | :--- |
| [docs/01-core-concepts-and-blocking.md](docs/01-core-concepts-and-blocking.md) | 消除“AI味”的底层心法、影视基础速查、**调度 6 大维度**（含《删除》案例）与单镜 8 步检查清单 |
| [docs/02-workflow-sop.md](docs/02-workflow-sop.md) | **从 0 到 1 的 7 步实战工作流 SOP**（含无限画布参数、二次抽卡删时间戳技巧、剪映 `24fps` 与 J-cut 剪辑） |
| [templates/clip-prompt-template.md](templates/clip-prompt-template.md) | 可直接复制使用的 **CLIP 5 大模块标准提示词模板** 与 3 条语言纪律 |
| [templates/character-4panel-prompt.md](templates/character-4panel-prompt.md) | 可直接复制使用的 **9:16 角色四宫格三视图原版英文 Prompt** |

## 30 秒速记避坑清单

1. **情绪不写形容词**：不要写“他很紧张”，要写`低头 → 抬眼 → 抿嘴 → 小吸一口气 → 没说话又闭上`。
2. **多用「同时」，少用「随后」**：用「同时」串联哭、说话、弯腰，画面立刻有“活人感”。
3. **正文禁写否定词**：`不要 / 禁止 / no / not` 容易被模型反向读取，全部移到 `[NEGATIVE]`。
4. **防止抄参考图机位**：在 `[参考图锚定]` 声明 `camera angle defined by the shot text only`，并在 `Shot 1` 开头先写具体前景物体与光影物理事实。
5. **剪映帧率设为 `24fps`**：切勿用默认 `60fps`，否则 24fps 的 AI 生成素材会出现卡顿掉帧。
