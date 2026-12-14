<p align="center">
  <img src="assets/ars-graphica-icon.svg" alt="Ars Graphica icon" width="120">
</p>

<h1 align="center"><i>Visora</i></h1>

<p align="center">
  <img alt="Agent Plugins 1.0" src="https://img.shields.io/badge/Agent%20Plugins-1.0-2f6feb">
  <img alt="version 0.2.1" src="https://img.shields.io/badge/version-0.2.1-3fb950">
  <img alt="1 skill" src="https://img.shields.io/badge/skills-1-8957e5">
  <img alt="2 commands" src="https://img.shields.io/badge/commands-2-ff9f1c">
</p>

<p align="center"><a href="../README.md">English</a> | 简体中文 | <a href="README.fr.md">Français</a></p>

按 Agent Plugins 1.0 布局组织的图形与文档可视化插件。当前纳入一个技能 ArsGraphica，以 Git 子模块方式跟踪，保留其独立仓库与完整提交历史；另有两个斜杠命令，把 Markdown 转成单文件 HTML 页面。

## Components

### Skills

| Skill | Purpose | Entry point |
|---|---|---|
| ArsGraphica | 精准图形生成：文字描述转独立静态 SVG、图片转 SVG 复刻、SVG 转高清 PNG | `skills/arsgraphica/SKILL.md` |

<p align="center">
  <img src="assets/ars-graphica-specimen.svg" alt="Ars Graphica specimen plate: workflow, figure types, and five color palettes" width="820">
</p>

输入文字描述或图片，输出独立静态 SVG 文件，使用文字约束保证文字定位精确、元素对齐、箭头方向正确；解决了 SVG 在流程图中任意出现的细节错位情况。规范预算集中投在绘制的精确性上。

- **文字描述 → SVG**（`references/text-to-figure.md`）：解析描述并判定图形类型（流程、时序、数据、机制、对比、架构），按对应类型的构图规则组织结构；缺少必要数据时先提问，不虚构数据
- **图片 → SVG 复刻**（`references/image-replication.md`）：布局识别、元素清单、颜色提取、比例测量四步解析后重建；布局、文字、连线、配色须与原图一致，仅允许字体与细微装饰规范化
- **SVG → 高清 PNG**（`scripts/export-png.mjs`）：按需把 SVG 栅格化为 3× PNG，供文档、论文与演示直接嵌图

#### 激活

输入 `/ars`，或直接下达明确的绘制、复刻指令。显式命令即意图，技能无「是否值得可视化」判断及场景路由功能。

#### 导出 PNG

SVG 产物需要位图时使用 `scripts/export-png.mjs`。脚本调用本机 Chrome / Edge 无头渲染，不引入 npm 依赖。

```bash
node scripts/export-png.mjs figure.svg
node scripts/export-png.mjs figure.svg figure@300dpi.png --dpi=300
node scripts/export-png.mjs figure.svg --width=1950
node scripts/export-png.mjs figure.svg --white-bg
```

- 默认 3×：960 宽画布输出 2880 px 宽，6.5 in 印刷宽度下约 443 ppi
- 倍率参数 `--scale` / `--dpi` / `--width` / `--height` 四选一；`--dpi` 以 96 CSS DPI 为基准换算
- 默认透明背景（SVG 自身无底色时输出透明通道）；仅需白底时加 `--white-bg`
- 未指定输出路径时，PNG 写入 SVG 同目录同名文件
- 运行环境：Node 22+，本机安装 Chrome 或 Edge；浏览器在非默认路径时用 `--browser=<path>`

#### 输出

**SVG 产物**

- 产物为完整独立的 `.svg` 文件（UTF-8），写入指定路径；未指定时写入当前工作目录
- 默认画布宽 960，画布由内容外接盒与四边同值留白反推（`W = cw + 2M`、`H = ch + 2M`），指定尺寸时从其规定；文件含 `<title>` 与 `<desc>`
- 四边留白同值 M（≥ 28，取 4 的倍数），输出前按内容外接盒逐边复算
- 颜色一律 `var(--token)`，token 声明放在首个 `<style>` 块的 `svg {}` 选择器中
- 纯静态输出：无 `<script>`、无事件属性、无 CDN 引用、无外部库、无 HTML 页面壳

**配色**

切换方式：用所选方案的整套色值替换 token 声明块中的颜色 token；语义色五套共用。

| 方案 | 色相构成 | 适用场景 |
| --- | --- | --- |
| 雾蓝燕麦（默认） | 灰蓝焦点 + 燕麦次强调 | 通用默认：流程图、架构图、数据图表；论文插图、技术文档 |
| 豆绿陶土 | 灰豆绿焦点 + 陶土次强调 | 生命科学、医学、认知科学 |
| 冷紫烟粉 | 冷紫焦点 + 烟粉次强调 | 理论框架、概念结构；数学与物理学领域；逻辑学、分析哲学等 |
| 暖砂绯橘 | 绯橘焦点 + 暖砂次强调 | 工程流程；实践流程、实践操作；行动相关 |
| 赭黄柠檬 | 赭黄焦点 + 柠檬次强调 | 哲学、语言学；历史、地理；文学、社会科学内容；文献；人文向演示 |

图片复刻默认忠实取原图颜色，指令「用我的配色」时按角色映射表切换到 token 框架。

### Commands

| Command | Purpose | Definition |
|---|---|---|
| `/Md2Roadmap` | 把 Markdown 待办事项转换成单文件 HTML 的可拖拽画板式待办清单 | `commands/Md2Roadmap.md` |
| `/Md2Mindmap` | 把 Markdown 转换成单文件 HTML 的交互式思维导图 | `commands/Md2Mindmap.md` |

## Layout

```text
Visora/
├── plugin.json
├── .gitmodules
├── AGENTS.md                # collaboration constraints
├── commands/                # slash commands
│   ├── Md2Roadmap.md
│   └── Md2Mindmap.md
├── skills/
│   └── arsgraphica/         # Git submodule
│       ├── SKILL.md
│       ├── references/
│       ├── tokens/
│       ├── scripts/
│       └── examples/
├── docs/                    # 文档：翻译、配图
│   ├── README.zh-CN.md
│   ├── README.fr.md
│   ├── assets/              # README 配图
│   │   ├── ars-graphica-icon.svg
│   │   └── ars-graphica-specimen.svg
│   └── 设计风格参考网站.md
├── demos/                   # 斜杠命令示例
│   ├── md2mindmap-demo.md   # 思维导图命令示例输入
│   ├── md2mindmap-demo.html # 思维导图命令示例输出
│   ├── md2roadmap-demo.md   # 待办画板命令示例输入
│   └── md2roadmap-demo.html # 待办画板命令示例输出
├── README.md
├── ROADMAP.md
└── .gitignore
```

## Usage

- 带子模块克隆：`git clone --recurse-submodules https://github.com/ursa-minor-alkaid/Visora.git`
- 已有克隆补全子模块：`git submodule update --init --recursive`
- 客户端加载：读取根目录 `plugin.json`，扫描 `skills/` 的直接子目录，含 `SKILL.md` 的目录视为一个技能；`commands/` 下每个 `.md` 视为一个斜杠命令。
- 更新子模块：在 `skills/arsgraphica` 内提交并推送，回到本仓库执行 `git add skills/arsgraphica`，提交更新后的 gitlink。
- 分发：GitHub 源码压缩包不含子模块内容，发布包需在已初始化子模块的工作区中构建。

## Dependencies

- ArsGraphica：SVG 生成本身无运行时依赖。
- `scripts/export-png.mjs`：Node 22+，本机需装有 Chrome 或 Edge，无 npm 依赖。
