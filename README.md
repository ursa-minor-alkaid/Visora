<p align="center">
  <img src="docs/assets/ars-graphica-icon.svg" alt="Ars Graphica icon" width="120">
</p>

<h1 align="center"><i>Visora</i></h1>

<p align="center">
  <img alt="Agent Plugins 1.0" src="https://img.shields.io/badge/Agent%20Plugins-1.0-2f6feb">
  <img alt="version 0.2.1" src="https://img.shields.io/badge/version-0.2.1-3fb950">
  <img alt="1 skill" src="https://img.shields.io/badge/skills-1-8957e5">
  <img alt="2 commands" src="https://img.shields.io/badge/commands-2-ff9f1c">
</p>

<p align="center">English | <a href="docs/README.zh-CN.md">简体中文</a> | <a href="docs/README.fr.md">Français</a></p>

A graphics and document-visualization plugin organized around the Agent Plugins 1.0 layout. One skill, ArsGraphica, is included as a Git submodule, keeping its own repository and full commit history. Two slash commands turn Markdown into single-file HTML pages.

## Components

### Skills

| Skill | Purpose | Entry point |
|---|---|---|
| ArsGraphica | Precision figure generation: text description to standalone static SVG, image to SVG replication, SVG to high-resolution PNG | `skills/arsgraphica/SKILL.md` |

<p align="center">
  <img src="docs/assets/ars-graphica-specimen.svg" alt="Ars Graphica specimen plate: workflow, figure types, and five color palettes" width="820">
</p>

Takes a text description or an image and outputs a standalone static SVG file. Text constraints keep text placement exact, elements aligned and arrow directions correct; this removes the detail misalignment that commonly appears in flowchart SVGs. The specification budget is concentrated on drawing precision.

- **Text description → SVG** (`references/text-to-figure.md`): parses the description and determines the figure type (process, sequence, data, mechanism, comparison, architecture), then organizes the structure by the composition rules for that type; asks first when required data is missing and does not invent data
- **Image → SVG replication** (`references/image-replication.md`): rebuilds the figure after four parsing steps of layout recognition, element inventory, color extraction and proportion measurement; layout, text, connectors and color must match the original, with only fonts and minor decoration normalized
- **SVG → high-resolution PNG** (`scripts/export-png.mjs`): rasterizes an SVG to 3× PNG on demand, ready to embed in documents, papers and presentations

#### Activation

Enter `/ars`, or issue an explicit drawing or replication instruction. An explicit command is the intent; the skill makes no "is this worth visualizing" judgement and does no scenario routing.

#### Exporting PNG

Use `scripts/export-png.mjs` when a bitmap is needed from an SVG artifact. The script renders through the local Chrome or Edge in headless mode and introduces no npm dependencies.

```bash
node scripts/export-png.mjs figure.svg
node scripts/export-png.mjs figure.svg figure@300dpi.png --dpi=300
node scripts/export-png.mjs figure.svg --width=1950
node scripts/export-png.mjs figure.svg --white-bg
```

- Default 3×: a 960-wide canvas produces 2880 px width, about 443 ppi at a 6.5 in print width
- Scale parameters `--scale` / `--dpi` / `--width` / `--height` take effect one at a time; `--dpi` converts against 96 CSS DPI
- Transparent background by default (a transparent channel when the SVG itself has no background); add `--white-bg` only when a white background is needed
- Without an output path, the PNG is written next to the SVG with the same name
- Runtime: Node 22+, with Chrome or Edge installed locally; use `--browser=<path>` when the browser sits in a non-default location

#### Output

**SVG artifacts**

- The artifact is a complete standalone `.svg` file (UTF-8) written to the given path; without a path it is written to the current working directory
- Default canvas width is 960; the canvas is derived from the content bounding box plus equal padding on all four sides (`W = cw + 2M`, `H = ch + 2M`), and given dimensions take precedence; the file carries `<title>` and `<desc>`
- Padding is the same value M on all four sides (≥ 28, a multiple of 4), recomputed per side against the content bounding box before output
- Colors are always `var(--token)`; token declarations live in the `svg {}` selector of the first `<style>` block
- Purely static output: no `<script>`, no event attributes, no CDN references, no external libraries, no HTML page shell

**Palette**

Switching: replace the color tokens in the token declaration block with the full set of values from the chosen palette; the five semantic palettes share the same roles.

| Palette | Hue composition | Typical use |
| --- | --- | --- |
| Mist blue and oats (default) | Muted blue focus + oat secondary accent | General default: flowcharts, architecture diagrams, data charts; paper figures, technical documentation |
| Bean green and terracotta | Muted bean green focus + terracotta secondary accent | Life sciences, medicine, cognitive science |
| Cool violet and smoke pink | Cool violet focus + smoke pink secondary accent | Theoretical frameworks, conceptual structures; mathematics and physics; logic, analytic philosophy and adjacent fields |
| Warm sand and scarlet orange | Scarlet orange focus + warm sand secondary accent | Engineering processes; practical procedures and operations; action-oriented content |
| Ochre and lemon | Ochre focus + lemon secondary accent | Philosophy, linguistics; history, geography; literature, social science; bibliography; humanities presentations |

Image replication keeps the original colors faithfully by default; the "use my palette" instruction maps roles onto the token framework.

### Commands

| Command | Purpose | Definition |
|---|---|---|
| `/Md2Roadmap` | Turns Markdown to-dos into a draggable board checklist as single-file HTML | `commands/Md2Roadmap.md` |
| `/Md2Mindmap` | Turns Markdown into an interactive mind map as single-file HTML | `commands/Md2Mindmap.md` |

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
├── docs/                    # documentation: translations and figures
│   ├── README.zh-CN.md
│   ├── README.fr.md
│   ├── assets/              # README figures
│   │   ├── ars-graphica-icon.svg
│   │   └── ars-graphica-specimen.svg
│   └── 设计风格参考网站.md
├── demos/                   # slash command examples
│   ├── md2mindmap-demo.md   # example input for the mind map command
│   ├── md2mindmap-demo.html # example output of the mind map command
│   ├── md2roadmap-demo.md   # example input for the checklist command
│   └── md2roadmap-demo.html # example output of the checklist command
├── README.md
├── ROADMAP.md
└── .gitignore
```

## Usage

- Clone with submodules: `git clone --recurse-submodules https://github.com/ursa-minor-alkaid/Visora.git`
- Existing clone: `git submodule update --init --recursive`
- Client loading: read `plugin.json` at the root, scan the direct subdirectories of `skills/`, and treat every directory containing `SKILL.md` as a skill; every `.md` under `commands/` is treated as a slash command.
- Updating the submodule: commit and push inside `skills/arsgraphica`, then run `git add skills/arsgraphica` in this repository and commit the updated gitlink.
- Distribution: GitHub source archives do not include submodule contents. Build release packages from a worktree with initialized submodules.

## Dependencies

- ArsGraphica: SVG generation itself has no runtime dependencies.
- `scripts/export-png.mjs`: Node 22+; Chrome or Edge must be installed locally; no npm dependencies.
