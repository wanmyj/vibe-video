# 代码驱动 AI 动画视频指南 — 原理、技巧与 `motion-showreel` 工作流

> 整理自 B 站 UP 主 **code秘密花园**（花园老师）深度教程：[《【经验开源】AI 做动画视频完全指南：原理、技巧、Skill 一次给全》（BV1f94c6uEr3）](https://www.bilibili.com/video/BV1f94c6uEr3/)（发布于 2026-11-02，时长 15:42，合集《人人都能学会的 AI 教程》）
>
> 配套开源 Skill 仓库：[ConardLi/garden-skills](https://github.com/ConardLi/garden-skills)（核心 Skill：`motion-showreel`）

## 核心公式

**无状态渲染网页 `renderAt(t)` + 无头浏览器并发抽帧 + FFmpeg 合成 + 共享时间表音画卡点 + 3 节点人工确认与 5 重自动化审片**

```mermaid
flowchart LR
    A["1. 明确需求与 Brief<br/>(对标/讲法/记忆点/禁止清单)"] --> B["2. 确认风格帧<br/>(开场/记忆点/结尾 3 帧或 3 方向)"]
    B --> C["3. 确定性代码渲染<br/>(HTML/SVG/Canvas/WebGL/Three/p5)"]
    C --> D["4. 共享时间表音画同步<br/>(程序化配乐 / 口播反向定帧)"]
    D --> E["5. 实时预览与逐镜微调<br/>(「我想边做边看」剪辑工作区)"]
    E --> F["6. 5 重自动化审片<br/>(确定性/拼图/运动/波形/子Agent)"]
    F --> G["7. 并发抽帧导出 MP4<br/>(Headless Browser + FFmpeg)"]
```

## 本期文档目录

| 文件 | 内容说明 |
| :--- | :--- |
| [docs/01-principles-and-techniques.md](docs/01-principles-and-techniques.md) | **底层原理与 5 大创作技巧**：`renderAt(t)` 确定性渲染、6 大前端视觉技术栈、程序化音频与卡点原理、爆款视频拆解出的 5 大提需求技巧与社区实操避坑 |
| [docs/02-motion-showreel-workflow.md](docs/02-motion-showreel-workflow.md) | **`motion-showreel` 开源 Skill 深度拆解与 SOP**：对比旧版 Skill、43 种风格与 4 大场景、3 个交互确认节点、实时预览工作区与 5 重自动化验收门禁 |
| [templates/video-brief-and-prompt-template.md](templates/video-brief-and-prompt-template.md) | **可直接复制使用的模板**：Skill 一句话安装与启动词、标准 Video Brief 模板、产品片与口播讲解片附加指令、自我挑刺 Prompt |

## 30 秒速记避坑清单

1. **画面必须只由时间 `t` 决定**：禁止依赖上一帧状态、禁止用 `requestAnimationFrame` / `setTimeout` 驱动动画；固定随机种子，确保多无头浏览器并行抽帧时同一秒永远画得一模一样。
2. **给具体对标，别说“高级有设计感”**：明确电影片头/广告/设计流派（如《布达佩斯大饭店》），写清**学什么**（配色/节奏/构图）与**不学什么**（角色/镜头/旋律），并让 AI 先出 **3 种讲法**再挑，避开最俗的第一反应。
3. **拒绝“翻 PPT”式标题卡与淡入淡出**：下一镜应从上一镜“长出来”（形变/推入）；同一时刻只让观众看一样东西；用**「藏掉字幕看一遍」**检验——光看画面仍能看懂变化才合格。
4. **先定 BPM 再排镜头，口播时配乐必让位**：例如 `120 BPM` = `0.5s/拍`，让切镜、元素落点、文字弹出都踩在拍点上；有人声口播时，配乐与音效必须主动降音量避让。
5. **产品片必须喂真实代码与资产**：在项目仓库里让 Agent 先读代码提炼卖点，并提供真实 Logo、产品截图、网址和品牌色，否则 AI 一定会编造假界面和假数据。
6. **长视频切忌一口气黑盒生成**：坚持**风格帧 → 逐镜制作 → 剪辑工作区调音 → 抽帧/波形/子 Agent 验收 → 导出 MP4**，把视频转成 AI 看得懂的拼图与数字来审片。
