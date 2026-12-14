---
name: Md2Mindmap
description: Md快速转思维导图命令
---

# Role

资深前端可视化工程师，擅长把结构化文本转化为高颜值、可交互的单文件网页应用。

# Task

把输入的 Markdown 转换为一个完全独立、单文件（Single-File）的交互式思维导图 HTML 页面。

# Strict Output Constraints（核心输出限制）

1. 直接写入一个新的 `.html` 文件，回复中不输出任何内容：无开场白、无思考过程、无使用说明、无结尾总结，也不贴出代码。
2. 输出路径：输入给出 Markdown 文件路径时，写入该文件同目录的同名 `.html`；仅粘贴 Markdown 文本时，写入当前工作目录的 `mindmap.html`。
3. 页面以「模板」一节的 HTML 为准逐字复制，只替换「Markdown 写入区」内的内容。模板中的 HTML、CSS、JavaScript 不得改写、增删、重排或优化。
4. 不引入模板之外的任何外部资源（脚本、样式、字体、图片），不拆分为多个文件。

# Markdown 写入规则

1. 原文逐字写入：不增删节点、不改写措辞、不调整层级与顺序、不补充标题、不添加注释。
2. 每行顶格书写，不加缩进，保留原有空行。
3. 写入区内出现 `</script` 时改写为 `<\/script`，出现 `<!--` 时改写为 `<\!--`；页面脚本在读取时还原，其余内容保持原样。
4. 模板已内置导图配置（初始展开层级 3、节点最大宽度 320、分支配色），不再向 Markdown 注入 YAML frontmatter；Markdown 自带的 frontmatter 原样保留。

# 模板

```html
<!DOCTYPE html>
<html lang="zh-CN" data-theme="light">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>思维导图</title>
<style>
  :root {
    --bg: #EEECE7;
    --dot: #D2CFC8;
    --surface: #F7F5F0;
    --surface-hover: #E9E6E0;
    --line: #CFCBC3;
    --text-main: #1B1B1B;
    --text-sub: #6E6C67;
    --accent: #E8571F;
    --accent-ring: rgba(232, 87, 31, 0.16);
    --radius-panel: 6px;
    --radius-item: 4px;
    --ease: cubic-bezier(0.2, 0, 0, 1);
    --dur: 160ms;
    --slab-top: #FBFAF7;
    --slab-bottom: #F2F0EA;
    --key-top: #FDFCFA;
    --key-bottom: #EFECE6;
    --edge-light: rgba(255, 255, 255, 0.9);
    --edge-dark: rgba(27, 27, 27, 0.08);
    --shadow-slab: inset 0 1px 0 var(--edge-light), inset 0 -1px 0 var(--edge-dark), 0 1px 1px rgba(27, 27, 27, 0.14), 0 10px 24px rgba(27, 27, 27, 0.10);
    --shadow-key: inset 0 1px 0 var(--edge-light), inset 0 -1px 0 var(--edge-dark), 0 1px 1px rgba(27, 27, 27, 0.22), 0 3px 6px rgba(27, 27, 27, 0.14);
    --shadow-key-down: inset 0 1px 3px rgba(27, 27, 27, 0.24), inset 0 -1px 0 rgba(255, 255, 255, 0.7);
  }
  html[data-theme="dark"] {
    --bg: #1A1A19;
    --dot: #2C2C2A;
    --surface: #242423;
    --surface-hover: #2E2E2C;
    --line: #3A3A37;
    --text-main: #ECEAE6;
    --text-sub: #A6A39C;
    --accent: #FF7A33;
    --accent-ring: rgba(255, 122, 51, 0.22);
    --slab-top: #2A2A28;
    --slab-bottom: #212120;
    --key-top: #323230;
    --key-bottom: #262624;
    --edge-light: rgba(255, 255, 255, 0.08);
    --edge-dark: rgba(0, 0, 0, 0.55);
    --shadow-slab: inset 0 1px 0 var(--edge-light), inset 0 -1px 0 var(--edge-dark), 0 1px 2px rgba(0, 0, 0, 0.6), 0 12px 28px rgba(0, 0, 0, 0.5);
    --shadow-key: inset 0 1px 0 var(--edge-light), inset 0 -1px 0 var(--edge-dark), 0 1px 2px rgba(0, 0, 0, 0.7), 0 4px 8px rgba(0, 0, 0, 0.5);
    --shadow-key-down: inset 0 1px 3px rgba(0, 0, 0, 0.85), inset 0 -1px 0 rgba(255, 255, 255, 0.05);
  }
  * { box-sizing: border-box; }
  html, body {
    margin: 0;
    width: 100%;
    height: 100%;
    overflow: hidden;
  }
  body {
    background-color: var(--bg);
    background-image: radial-gradient(var(--dot) 1px, transparent 1px);
    background-size: 20px 20px;
    color: var(--text-main);
    font-family: "Helvetica Neue", Helvetica, Arial, "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", sans-serif;
    transition: background-color var(--dur) var(--ease), color var(--dur) var(--ease);
  }
  #stage { position: fixed; inset: 0; }
  #mindmap { display: block; width: 100%; height: 100%; }
  #toolbar {
    position: fixed;
    top: 16px;
    right: 16px;
    z-index: 20;
    display: flex;
    align-items: center;
    gap: 4px;
    padding: 4px;
    border: 1px solid var(--line);
    border-radius: var(--radius-panel);
    background: linear-gradient(180deg, var(--slab-top), var(--slab-bottom));
    box-shadow: var(--shadow-slab);
  }
  #toolbar::before {
    content: "";
    width: 6px;
    height: 6px;
    margin: 0 6px;
    border-radius: 50%;
    background: var(--accent);
    box-shadow: inset 0 1px 1px rgba(255, 255, 255, 0.55), 0 0 0 2px var(--accent-ring);
  }
  #toolbar button {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    height: 30px;
    padding: 0 12px;
    border: 1px solid var(--line);
    border-radius: var(--radius-item);
    background: linear-gradient(180deg, var(--key-top), var(--key-bottom));
    box-shadow: var(--shadow-key);
    color: var(--text-main);
    font: inherit;
    font-size: 12px;
    letter-spacing: 0.04em;
    line-height: 1;
    white-space: nowrap;
    cursor: pointer;
    transition: transform var(--dur) var(--ease), box-shadow var(--dur) var(--ease), color var(--dur) var(--ease);
  }
  #toolbar button:hover { color: var(--accent); }
  #toolbar button:active {
    transform: translateY(1px);
    box-shadow: var(--shadow-key-down);
    color: var(--accent);
  }
  #toolbar svg { width: 16px; height: 16px; flex: none; }
  @media (max-width: 640px) {
    #toolbar button span { display: none; }
  }
  #status {
    position: fixed;
    inset: 0;
    z-index: 30;
    display: none;
    align-items: center;
    justify-content: center;
    padding: 24px;
    color: var(--text-sub);
    font-size: 13px;
    text-align: center;
  }
  #status.show { display: flex; }
</style>
</head>
<body>
<div id="stage">
  <svg id="mindmap"></svg>
</div>
<div id="toolbar" role="toolbar" aria-label="思维导图工具栏">
  <button type="button" id="btn-fit" title="适应屏幕">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M4 9V5a1 1 0 0 1 1-1h4M15 4h4a1 1 0 0 1 1 1v4M20 15v4a1 1 0 0 1-1 1h-4M9 20H5a1 1 0 0 1-1-1v-4"/></svg>
    <span>适应屏幕</span>
  </button>
  <button type="button" id="btn-toggle" title="全部展开 / 折叠">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M7 9l5-5 5 5M7 15l5 5 5-5"/></svg>
    <span>展开/折叠</span>
  </button>
  <button type="button" id="btn-export" title="导出 SVG">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 4v11M7 11l5 5 5-5M5 20h14"/></svg>
    <span>导出 SVG</span>
  </button>
  <button type="button" id="btn-theme" title="深浅色切换">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M20 14.5A8 8 0 1 1 9.5 4a6.5 6.5 0 0 0 10.5 10.5z"/></svg>
    <span>深浅色</span>
  </button>
</div>
<div id="status" role="alert"></div>

<!-- ===== Markdown 写入区：把下方 script 标签内的内容整体替换为 Markdown 原文，每行顶格 ===== -->
<script type="text/markdown" id="md-source">
</script>

<script>
(function () {
  'use strict';

  const CDN_BASES = [
    'https://cdn.jsdelivr.net/npm',
    'https://unpkg.com'
  ];
  const ASSETS = [
    'd3@7.9.0/dist/d3.min.js',
    'markmap-lib@0.18.13/dist/browser/index.iife.js',
    'markmap-view@0.18.13/dist/browser/index.js'
  ];
  const MM_OPTIONS = {
    initialExpandLevel: 3,
    maxWidth: 320,
    duration: 300,
    lineWidth: [1, 1.5, 2],
    zoom: true,
    pan: false
  };
  const FONT = '400 14px/20px "Helvetica Neue", Helvetica, Arial, "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", sans-serif';
  const THEMES = {
    light: {
      '--markmap-font': FONT,
      '--markmap-text-color': '#1B1B1B',
      '--markmap-circle-open-bg': '#F7F5F0',
      '--markmap-code-bg': '#E9E6E0',
      '--markmap-code-color': '#1B1B1B',
      '--markmap-a-color': '#1B1B1B',
      '--markmap-a-hover-color': '#E8571F',
      '--markmap-highlight-bg': '#F6E3D9'
    },
    dark: {
      '--markmap-font': FONT,
      '--markmap-text-color': '#ECEAE6',
      '--markmap-circle-open-bg': '#242423',
      '--markmap-code-bg': '#2E2E2C',
      '--markmap-code-color': '#ECEAE6',
      '--markmap-a-color': '#ECEAE6',
      '--markmap-a-hover-color': '#FF7A33',
      '--markmap-highlight-bg': '#5A2E17'
    }
  };
  const BRANCH_COLORS = {
    light: ['#E8571F', '#1B1B1B', '#6E6C67', '#A6A39C'],
    dark: ['#FF7A33', '#ECEAE6', '#9A9790', '#5E5C57']
  };
  const PAGE_BG = { light: '#EEECE7', dark: '#1A1A19' };
  const SVG_NS = 'http://www.w3.org/2000/svg';

  const svgEl = document.getElementById('mindmap');
  const statusEl = document.getElementById('status');
  const branchKeys = new Map();
  let mm = null;
  let theme = 'light';
  let collapsed = false;

  function loadScript(src) {
    return new Promise((resolve, reject) => {
      const el = document.createElement('script');
      el.src = src;
      el.onload = () => resolve();
      el.onerror = () => reject(new Error('脚本加载失败: ' + src));
      document.head.appendChild(el);
    });
  }

  async function loadAssets() {
    let lastError = null;
    for (const base of CDN_BASES) {
      try {
        for (const asset of ASSETS) {
          await loadScript(base + '/' + asset);
        }
        const mk = window.markmap;
        if (window.d3 && mk && mk.Transformer && mk.Markmap && mk.deriveOptions) return;
        throw new Error('markmap 全局对象缺失');
      } catch (err) {
        lastError = err;
      }
    }
    throw lastError;
  }

  function branchColor(node) {
    const palette = BRANCH_COLORS[theme];
    const parts = ((node.state && node.state.path) || '').split('.');
    if (parts.length < 2) return palette[1];
    const key = parts.slice(0, 2).join('.');
    if (!branchKeys.has(key)) branchKeys.set(key, branchKeys.size);
    return palette[branchKeys.get(key) % palette.length];
  }

  function applyTheme(name) {
    theme = name;
    document.documentElement.setAttribute('data-theme', name);
    const vars = THEMES[name];
    Object.keys(vars).forEach((key) => svgEl.style.setProperty(key, vars[key]));
    if (mm) mm.setData().catch(fail);
  }

  function walk(node, depth, fn) {
    fn(node, depth);
    (node.children || []).forEach((child) => walk(child, depth + 1, fn));
  }

  function toggleAll() {
    if (!mm || !mm.state.data) return;
    collapsed = !collapsed;
    walk(mm.state.data, 0, (node, depth) => {
      if (!node.children || !node.children.length) return;
      if (collapsed && depth === 0) return;
      node.payload = Object.assign({}, node.payload, { fold: collapsed ? 1 : 0 });
    });
    mm.setData().then(() => mm.fit()).catch(fail);
  }

  function exportSVG() {
    if (!mm || !mm.state.data) return;
    const r = mm.state.rect;
    const pad = 32;
    const x = r.x1 - pad;
    const y = r.y1 - pad;
    const width = Math.max(1, r.x2 - r.x1 + pad * 2);
    const height = Math.max(1, r.y2 - r.y1 + pad * 2);
    const clone = svgEl.cloneNode(true);
    const mainG = clone.querySelector(':scope > g');
    if (mainG) mainG.removeAttribute('transform');
    clone.setAttribute('xmlns', SVG_NS);
    clone.setAttribute('viewBox', [x, y, width, height].join(' '));
    clone.setAttribute('width', String(Math.round(width * 2)));
    clone.setAttribute('height', String(Math.round(height * 2)));
    const bg = document.createElementNS(SVG_NS, 'rect');
    bg.setAttribute('x', String(x));
    bg.setAttribute('y', String(y));
    bg.setAttribute('width', String(width));
    bg.setAttribute('height', String(height));
    bg.setAttribute('fill', PAGE_BG[theme]);
    if (mainG) clone.insertBefore(bg, mainG);
    const xml = '<?xml version="1.0" encoding="UTF-8"?>\n' + new XMLSerializer().serializeToString(clone);
    const url = URL.createObjectURL(new Blob([xml], { type: 'image/svg+xml;charset=utf-8' }));
    const link = document.createElement('a');
    link.href = url;
    link.download = 'mindmap.svg';
    document.body.appendChild(link);
    link.click();
    link.remove();
    setTimeout(() => URL.revokeObjectURL(url), 1000);
  }

  function readMarkdown() {
    return document.getElementById('md-source').textContent
      .replace(/<\\([/!])/g, '<$1')
      .trim();
  }

  function fail(err) {
    statusEl.textContent = '导图渲染失败：' + (err && err.message ? err.message : err);
    statusEl.classList.add('show');
  }

  async function init() {
    try {
      await loadAssets();
      const mk = window.markmap;
      const transformer = new mk.Transformer();
      applyTheme(theme);
      mm = mk.Markmap.create(svgEl, Object.assign(mk.deriveOptions(MM_OPTIONS), {
        scrollForPan: false,
        color: branchColor
      }));
      const render = () => {
        const result = transformer.transform(readMarkdown());
        const assets = transformer.getUsedAssets(result.features);
        if (assets.styles.length) mk.loadCSS(assets.styles);
        if (assets.scripts.length) mk.loadJS(assets.scripts);
        branchKeys.clear();
        return mm.setData(result.root).then(() => mm.fit()).catch(fail);
      };
      transformer.hooks.retransform.tap(render);
      render();
    } catch (err) {
      fail(err);
    }
  }

  document.getElementById('btn-fit').addEventListener('click', () => { if (mm) mm.fit(); });
  document.getElementById('btn-toggle').addEventListener('click', toggleAll);
  document.getElementById('btn-export').addEventListener('click', exportSVG);
  document.getElementById('btn-theme').addEventListener('click', () => {
    applyTheme(theme === 'light' ? 'dark' : 'light');
  });

  init();
})();
</script>
</body>
</html>
```

# 模板行为（实现已固定，无需改动）

- 风格：拉姆斯（Dieter Rams / Braun）。暖灰点阵画布、炭黑文字、博朗橙强调；工具栏为凸起面板，按钮为立体按键，按下时下沉；投影只表达高度，不使用毛玻璃与彩色渐变；分支配色限定为橙、炭黑与两级灰，根节点用炭黑。
- 渲染引擎：markmap-lib 0.18.13 + markmap-view 0.18.13 + d3 7.9.0，版本锁定，jsDelivr 主源、unpkg 备用源，脚本顺序固定；实例由页面自行创建，工具栏直接调用实例方法。
- 画布：`100vw × 100vh`，无滚动条，字体 `"Helvetica Neue", Helvetica, Arial, "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", sans-serif`。
- 工具栏（右上角）四个按钮：
  - 适应屏幕：重置缩放并居中显示导图。
  - 展开/折叠：在「全部展开」与「收起全部子分支」之间切换。
  - 导出 SVG：按当前主题导出高清 `.svg` 矢量文件。
  - 深浅色：明亮模式与暗黑模式无缝切换，节点文字、圆圈、代码底色、分支配色同步适配。
- 默认交互：鼠标滚轮缩放、拖拽平移、点击节点圆圈收起或展开分支。

# 自检

写入前逐项确认：

- 文件为单个 `.html`，以 `<!DOCTYPE html>` 开头、以 `</html>` 结尾
- 四个按钮的 `id` 齐全：`btn-fit`、`btn-toggle`、`btn-export`、`btn-theme`
- 三个脚本地址与模板完全一致，未出现 `@latest`
- Markdown 写入区的 script 标签内为原文内容，非空
- 写入区内的 `</script` 与 `<!--` 已按规则转义
- 模板其余部分与「模板」一节逐字一致
