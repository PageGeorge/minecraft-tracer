# Minecraft Tracer 实时体素路径追踪演示归档

## 项目简介

本目录归档了使用不同提示词在 **Gemini Web** 与 **Google AI Studio** 两条路线上生成的纯原生 WebGL2（GLSL 300 es）单文件 Minecraft 风格实时体素路径追踪演示程序（两层复式住宅室内光追与交互 Demo）及对应提示词。

所有完整版本均为零外部依赖的单文件离线 HTML，可直接通过浏览器打开 `index.html` 导航页或单个 HTML 文件运行。

## 目录结构

```text
minecraft-tracer/
├── index.html                  # 本地可视化导航页，可一键打开各版本与提示词
├── README.md                   # 本说明文档
├── prompts/                    # 3 份中文提示词
│   ├── gemini_raw_prompt.md
│   ├── gemini_refined_prompt.md
│   └── gemini_open_prompt.md
├── web/                        # Gemini Web 路线生成的 3 个全中文界面版本（24×14×24 体素网格）
│   ├── gemini_4_neon_high_web_v1.html
│   ├── gemini_4_neon_high_web_v2.html
│   └── gemini_4_neon_high_web_v3.html
└── ai-studio/                  # Gemini AI Studio 路线生成的 3 个全英文界面版本（28×16×26 体素网格）
    ├── gemini_4_neon_high_ai_studio_v1.html
    ├── gemini_4_neon_high_ai_studio_v2.html
    └── gemini_4_neon_high_ai_studio_v3.html
```

- `index.html`：本地可视化导航页，可一键打开各版本与提示词。
- `README.md`：本说明文档。
- `prompts/`：3 份中文提示词，保留原文件名（`gemini_raw_prompt.md`、`gemini_refined_prompt.md`、`gemini_open_prompt.md`）。
- `web/`：Gemini Web 路线生成的 3 个全中文界面版本，采用 `24×14×24` 体素网格。
- `ai-studio/`：Gemini AI Studio 路线生成的 3 个全英文界面版本，采用 `28×16×26` 体素网格。

## 版本对照表

| 文件 | 路线 / 界面 | 体素网格 | 行数 / 大小 | 状态 | 核心特性与说明 |
| --- | --- | --- | --- | --- | --- |
| `web/gemini_4_neon_high_web_v3.html`（推荐首选） | Gemini Web / 中文 | 24×14×24 | 2634 行 / 90 KB | 完整 | `LuxVoxel · 流光体素`；3-MRT + SVGF 运动重投影 + 反照率解调 + 4-Pass À-Trous 降噪；楼梯全对齐、二楼全包围围栏、开放式水景池、精致玻璃与海晶灯纹理。 |
| `web/gemini_4_neon_high_web_v2.html` | Gemini Web / 中文 | 24×14×24 | 2601 行 / 88 KB | 完整 | 降噪架构攻坚版，首次完整引入 SVGF 运动重投影、反照率解调、全灯 NEE 与 4-Pass À-Trous。 |
| `web/gemini_4_neon_high_web_v1.html` | Gemini Web / 中文 | 24×14×24 | 2428 行 / 82 KB | 完整 | 中文首版基线，3D DDA + 子体素交互 + 2-Pass À-Trous（无运动重投影）。 |
| `ai-studio/gemini_4_neon_high_ai_studio_v3.html`（AI Studio 最高版） | AI Studio / 英文 | 28×16×26 | 2244 行 / 81 KB | 完整 | 5-Pass 管线（3-MRT + 3-Pass 反照率解调 À-Trous + 统一 NEE），优化了着色器编译兼容与精度自动回退。 |
| `ai-studio/gemini_4_neon_high_ai_studio_v2.html` | AI Studio / 英文 | 28×16×26 | 1755 行 / 65 KB | **残缺（不可运行）** | 原样保留作迭代记录，代码在第 1755 行 `rebuildActiveLights()` 处意外截断，缺失碰撞交互与主渲染循环。 |
| `ai-studio/gemini_4_neon_high_ai_studio_v1.html` | AI Studio / 英文 | 28×16×26 | 2258 行 / 83 KB | 完整 | 英文基准版，4-Pass（Path Trace + 2-Pass À-Trous + Display），12 灯 NEE 采样。 |

## 提示词说明

- `prompts/gemini_raw_prompt.md`（56 行）：初版原始需求规格，限定 WebGL2 + 3D DDA + 帧累积与复式住宅交互。
- `prompts/gemini_refined_prompt.md`（51 行）：架构精修版提示词，强制要求 3-MRT、SVGF 运动重投影、反照率解调 À-Trous 与多光源 NEE。
- `prompts/gemini_open_prompt.md`（40 行）：效果导向开放提示词，只定画质红线（无雪花、无火点、不糊纹理）与交互体验，不写死底层实现。

## 运行与操作说明

### 运行方式

- **方式一（直接打开）**：直接在浏览器中打开 `index.html` 选择版本，或直接双击打开目标 `.html` 文件（所有完整 Demo 均无外部依赖，支持 `file://` 协议直接运行）。
- **方式二（本地静态服务）**：若需在浏览器中顺畅预览 `.md` 提示词文档，可在当前目录运行以下命令，随后访问 `http://127.0.0.1:8000/`：

```bash
python3 -m http.server 8000
```

### 通用操作

| 按键 / 操作 | 功能 |
| --- | --- |
| 点击画布 | 锁定鼠标进入第一人称视角 |
| `W` `A` `S` `D` | 前后左右移动 |
| `Space` | 跳跃 |
| `Shift` / `Ctrl` | 下蹲 |
| 准星对准室内开关 / 门 / 天窗后按 `E` 或左键 | 交互开关灯光、门、天窗等物体 |
| `Esc` | 释放鼠标 |
