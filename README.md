<h1 align="center">Visora</h1>

<p align="center">
  <img alt="Agent Plugins 1.0" src="https://img.shields.io/badge/Agent%20Plugins-1.0-2f6feb">
  <img alt="version 0.1.0" src="https://img.shields.io/badge/version-0.1.0-3fb950">
  <img alt="1 skill" src="https://img.shields.io/badge/skills-1-8957e5">
</p>

按 Agent Plugins 1.0 布局组织的精准图形生成插件。当前纳入一个技能 ArsGraphica，以 Git 子模块方式跟踪，保留其独立仓库与完整提交历史。

## Components

### Skills

| Skill | Purpose | Entry point |
|---|---|---|
| ArsGraphica | 精准图形生成：文字描述转独立静态 SVG、图片转 SVG 复刻、SVG 转高清 PNG | `skills/arsgraphica/SKILL.md` |

### Commands

| Command | Purpose | Definition |
|---|---|---|
| `/Md2Roadmap` | 把 Markdown 待办事项转换成单文件 HTML 的可拖拽画板式待办清单 | `commands/Md2Roadmap.md` |
| `/Md2MindMap` | 把 Markdown 转换成单文件 HTML 的交互式思维导图 | `commands/Md2MindMap.md` |

## Layout

```text
Visora/
├── plugin.json
├── .gitmodules
├── AGENTS.md                # collaboration constraints
├── commands/                # slash commands
│   ├── Md2Roadmap.md
│   └── Md2MindMap.md
├── skills/
│   └── arsgraphica/         # Git submodule
│       ├── SKILL.md
│       ├── references/
│       ├── tokens/
│       ├── scripts/
│       ├── examples/
│       └── local/           # ignored
├── README.md
└── .gitignore
```

## Usage

- 带子模块克隆：`git clone --recurse-submodules <仓库地址>`
- 已有克隆补全子模块：`git submodule update --init --recursive`
- 客户端加载：读取根目录 `plugin.json`，扫描 `skills/` 的直接子目录，含 `SKILL.md` 的目录视为一个技能；`commands/` 下每个 `.md` 视为一个斜杠命令。
- 更新子模块：在 `skills/arsgraphica` 内提交并推送，回到本仓库执行 `git add skills/arsgraphica`，提交更新后的 gitlink。
- 分发：GitHub 源码压缩包不含子模块内容，发布包需在已初始化子模块的工作区中构建。

## Dependencies

- ArsGraphica：SVG 生成本身无运行时依赖。
- `scripts/export-png.mjs`：Node 22+，本机需装有 Chrome 或 Edge，无 npm 依赖。
