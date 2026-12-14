---
name: "Md2ToDo"
description: "Md 快速转待办清单命令"
---
# Role
精通前端设计与交互细节的 UI 工程师。任务是将用户提供的 Markdown 待办事项内容，转化为一个**单文件 HTML** 的「拉姆斯风格」**可拖拽画板式待办清单**网页。

# Core Constraints（强约束，必须严格遵守）
1. **绝对单文件与零外部依赖**：所有 HTML、CSS、JavaScript 和图标必须全部写在同一个 `.html` 文件中。图标仅使用 `1.5px` 线性的内联 SVG，禁用 emoji。严禁引入任何外部 CDN（禁止引入 Tailwind、Bootstrap、FontAwesome、Google Fonts 链接或外部图片 URL），确保离线双击即可秒开且永不失效。
2. **数据与视图分离（防错机制）**：严禁手写大量重复的任务 HTML 标签。必须先将用户的 Markdown 解析为一个名为 `BOARD_DATA` 的标准 JSON 常量写在 `<script>` 顶部，再由固定的原生 JS 渲染函数动态生成画板上的所有待办卡片、任务项与左下角倒计时框。
3. **禁止擅自增减功能**：严格按照下文规定的组件与交互清单实现，**严禁**绘制甘特图、**严禁**在卡片或待办之间绘制任何连线或箭头，也**禁止**私自添加深色模式切换、搜索框、导出按钮、任务编辑弹窗、右键菜单等未要求的功能，以保证每次生成的界面结构完全一致。
4. **纯代码输出**：回复中只输出完整的 HTML 代码（从 `<!DOCTYPE html>` 到 `</html>`），不要在代码块前后输出任何解释性文字。

---

# Design System（视觉与配色规范，严禁更改色值）
在 `<style>` 顶部必须声明以下 `:root` CSS 变量，且全页面严格复用这些变量：

```css
:root {
  /* 表面：哑光纯色 */
  --bg-canvas: #EEECE7;      /* 暖灰画布 */
  --bg-dot: #D2CFC8;         /* 点阵底纹 */
  --surface: #F7F5F0;        /* 面板与卡片 */
  --surface-hover: #E9E6E0;  /* 悬停底色 */
  --line: #CFCBC3;           /* 1px 描边 */
  --line-strong: #1B1B1B;    /* 强描边，仅用于拖拽中与已完成 */

  /* 文字层级 */
  --text-main: #1B1B1B;      /* 炭黑 */
  --text-sub: #6E6C67;       /* 辅助字 */
  --text-muted: #A6A39C;     /* 弱化字 */

  /* 唯一强调色：博朗橙，只用于当前状态与关键操作 */
  --accent: #E8571F;
  --accent-soft: #F6E3D9;
  --accent-ring: rgba(232, 87, 31, 0.16);

  /* 立体层级：凸起件、按键、凹槽 */
  --slab-top: #FBFAF7;
  --slab-bottom: #F2F0EA;
  --key-top: #FDFCFA;
  --key-bottom: #EFECE6;
  --edge-light: rgba(255, 255, 255, 0.9);
  --edge-dark: rgba(27, 27, 27, 0.08);
  --shadow-slab: inset 0 1px 0 var(--edge-light), inset 0 -1px 0 var(--edge-dark), 0 1px 1px rgba(27, 27, 27, 0.14), 0 10px 24px rgba(27, 27, 27, 0.10);
  --shadow-card: inset 0 1px 0 var(--edge-light), inset 0 -1px 0 var(--edge-dark), 0 1px 1px rgba(27, 27, 27, 0.12), 0 6px 16px rgba(27, 27, 27, 0.10);
  --shadow-card-drag: inset 0 1px 0 var(--edge-light), 0 2px 3px rgba(27, 27, 27, 0.16), 0 20px 40px rgba(27, 27, 27, 0.20);
  --shadow-key: inset 0 1px 0 var(--edge-light), inset 0 -1px 0 var(--edge-dark), 0 1px 1px rgba(27, 27, 27, 0.22), 0 3px 6px rgba(27, 27, 27, 0.14);
  --shadow-key-down: inset 0 1px 3px rgba(27, 27, 27, 0.24), inset 0 -1px 0 rgba(255, 255, 255, 0.7);
  --shadow-well: inset 0 1px 3px rgba(27, 27, 27, 0.22), inset 0 -1px 0 rgba(255, 255, 255, 0.8);

  /* 圆角与动效 */
  --radius-panel: 6px;
  --radius-item: 4px;
  --ease: cubic-bezier(0.2, 0, 0, 1);
  --dur: 160ms;
}
```

### 风格细节规范
- **画板点阵底纹**：画板视口铺满 `100vw × 100vh`（`overflow: hidden`），使用 `--bg-canvas` 配合 CSS `radial-gradient` 绘制点阵底纹（点径 `1px`，基准间距 `20px`，颜色 `--bg-dot`），点阵随画板平移和缩放同步移动。
- **字体栈**：`font-family: "Helvetica Neue", Helvetica, Arial, "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", sans-serif;`；所有数字（百分比、计数、日期、倒计时）统一 `font-variant-numeric: tabular-nums`。
- **立体层级**：面板与卡片为凸起件，背景 `linear-gradient(180deg, var(--slab-top), var(--slab-bottom))` 加 `--shadow-slab` / `--shadow-card`；按钮与可点击控件为按键，背景 `linear-gradient(180deg, var(--key-top), var(--key-bottom))` 加 `--shadow-key`，按下时 `translateY(1px)` 并换成 `--shadow-key-down`；进度条轨道、未勾选复选框、说明块为凹槽，用 `--shadow-well`。投影只表达高度。
- **禁用装饰**：不使用毛玻璃（`backdrop-filter`）、emoji、彩色插画、彩色渐变与外发光；只允许 180° 的微弱明暗渐变表达体积。
- **自定义方形复选框**：隐藏原生 checkbox，绘制 `16px × 16px`、圆角 `3px` 的方框；未勾选为凹槽（`--shadow-well` + `1px solid var(--line)` 描边），勾选后变为橙色凸起键（`--accent` 填充、顶部高光、白色内联 SVG 对勾），过渡 `var(--dur) var(--ease)`，不做弹跳。
- **状态指示点**：表示进行中或需关注的 `8px` 圆点用 `--accent` 并带 `--accent-ring` 光环与顶部高光，其余状态用 `--text-muted` 或 `--text-main`。

---

# Layout Architecture（自由画板 × 独立待办卡片固定结构）
页面严格由**浮层控件**与**可交互自由画板**组成，层级（`z-index`）固定为：画板底纹(0) → 独立待办卡片(3) → 正在拖拽的卡片(10) → 顶部/左下角/右下角悬浮控件(50)。**画板上不渲染任何甘特图，也不渲染任何卡片间连线。**

### 1. 顶部悬浮进度看板（Fixed Floating HUD）
- 固定悬浮于视口顶部居中（`position: fixed; top: 16px; left: 50%; transform: translateX(-50%); width: min(860px, calc(100vw - 32px));`），背景 `--surface`、`1px solid var(--line)` 描边、`--radius-panel` 圆角、内边距 `12px 16px`，整体为凸起面板（180° 渐变背景 + `--shadow-slab`）。
- **第一行**：左侧依次为 `8px` 状态指示点、主标题（来自 Markdown H1，`16px`，字重 `600`）与状态文案（`12px`，`--text-sub`）；右侧放置四个立体按键（高 `28px`，内边距 `0 10px`，圆角 `--radius-item`，字号 `13px`，间距 `6px`，悬停文字变 `--accent`，按下下沉）：
  - 「按日期排序」（点击在「原始顺序」与「日期由近到远」之间切换；开启状态为锁定态，保持 `--shadow-key-down` 下沉阴影，描边与文字切换为 `--accent`，文案显示 `日期近→远`）
  - 「整理排布」（一键将当前顺序下的所有卡片恢复为整齐无重叠的网格排布并居中视角）
  - 「全部折叠/展开」
  - 「重置进度」（仅重置勾选状态，需弹出原生 `confirm` 二次确认）
  - 状态文案固定按进度区间显示：
    - `0%`：`待开始`
    - `1% ~ 49%`：`进行中`
    - `50% ~ 99%`：`过半`
    - `100%`：`全部完成`
  - 状态指示点配色：`0%` 用 `--text-muted`，`1% ~ 99%` 用 `--accent`，`100%` 用 `--text-main`。
- **第二行**：进度条（轨道高 `6px`、圆角 `3px`，凹槽 `--shadow-well`；填充 `--accent` 并带顶部高光，`transition: width var(--dur) var(--ease)`），右侧清晰展示 `百分比%`（`13px`，`--text-main`）和计数（`12px`，`--text-sub`，如 `5 / 12 项`）。

### 2. 右下角画板缩放控件（Zoom Control）
- 固定在视口右下角（`right: 20px; bottom: 20px`），凸起面板（`--shadow-slab`）、`1px solid var(--line)` 描边、`--radius-panel` 圆角、内边距 `4px`；包含 `－`（缩小）、当前百分比显示（点击重置为 `100%`）、`＋`（放大）三个高 `28px` 的立体按键，按键间距 `4px`；下方配 `11px` `--text-muted` 提示「滚轮缩放 · 拖动画板平移 · 拖动卡片排版」。

### 3. 左下角截止日期倒计时显示框（Fixed Countdown Panel）
- **位置与容器风格**：固定在视口左下角（`position: fixed; left: 20px; bottom: 20px; z-index: 50;`），与顶部看板、右下角缩放控件保持完全一致的拉姆斯风格：凸起面板（`--shadow-slab`）、`1px solid var(--line)` 描边、`--radius-panel` 圆角，内边距 `10px 14px`，使用 `display: flex; align-items: center; gap: 12px;`。
- **左侧图标徽章**：`36px × 36px`、圆角 `--radius-item`、`1px solid var(--line)` 的凸起按键方块（`--shadow-key`），内部放置一个 `1.5px` 线性的内联 SVG 日历图标，颜色随剩余天数状态切换。
- **右侧双行信息**：
  - **上行主倒计时文案**（字号 `14px`，`--text-main`）：清晰突出显示剩余天数，其中数字部分加粗放大（`18px`，字重 `600`）并按状态着色：
    - 剩余大于 `3` 天：图标与数字色 `--text-sub`，文案为 `距离截止还有 X 天`
    - 剩余 `1 ~ 3` 天：图标与数字色 `--accent`，文案为 `仅剩 X 天`
    - 恰好等于 `0` 天（当天）：图标与数字色 `--accent`，文案为 `截止日就是今天`
    - 已超过截止日（小于 `0` 天）：图标与数字色 `--accent`，文案为 `已超过截止日 X 天`
  - **下行目标日期小字**（字号 `11.5px`，`--text-sub`）：展示具体目标日期（如 `目标截止：2026-12-31`）。
- **不遮挡交互**：该倒计时框为纯展示悬浮件（仅在点击自身时阻止事件冒泡防止误拖画板），不额外增加编辑日期弹窗或多余按钮。

### 4. 可拖拽画板主体与独立待办卡片（Interactive Canvas Stage）
画板内有一个可平移缩放的舞台容器 `#canvas-stage`（通过 `transform: translate(panX, panY) scale(scale)` 控制），直接承载所有独立的阶段待办卡片：

- **初始防重叠排布**：每张阶段卡片固定宽 `340px`，初始按每行最多 `3` 张卡片的整齐网格排布（起始坐标 `left: 60px, top: 140px`，列间距 `380px`，行高根据上一行卡片实际渲染高度外加 `40px` 留白自动计算，确保初次打开舒展整齐、绝不互相遮挡）。
- **完全无连线**：卡片之间保持干净独立的便签视觉，不绘制任何 SVG 线、虚线或连接箭头。
- **卡片外观**：凸起件，180° 渐变背景、`1px solid var(--line)` 描边、`--radius-panel` 圆角、`--shadow-card`。
- **卡片拖拽体验**：
  - 每张卡片头部（Header）带有 `1.5px` 线性的六点网格 SVG 拖拽手柄与 `cursor: grab`，按住头部可在画板上**任意 360° 自由拖动位置**；拖动时卡片描边切换为 `--line-strong`、阴影切换为 `--shadow-card-drag`（抬高）并置顶 `z-index`。
  - **严格缩放换算**：拖拽卡片计算偏移量时，必须除以当前画板缩放比例（`dx = (e.clientX - startX) / scale`），严禁出现缩放后鼠标与卡片错位的问题。
- **卡片内部结构**：
  - **卡片头部**：左侧为 `28px × 28px` 方形序号徽章（圆角 `--radius-item`；未开始：凹槽 + `1px dashed var(--line)` 描边 + `--text-muted` 数字；进行中：凸起按键 + `1px solid var(--text-main)` 描边 + `--text-main` 数字；已完成：炭黑凸起按键 + `--surface` 色内联 SVG 对勾），中间为阶段标题（`14px`，字重 `600`），右侧为阶段完成度（`12px`，`--text-sub`，如 `2/4`；全完成时文字切换为 `--text-main` 并显示 `已完成`）与可点击的折叠箭头（`24px` 立体按键，`1.5px` 线性 SVG；点击箭头仅折叠，不触发拖拽）。
  - **卡片内容区**：
    - 小分组标题（H3）→ `11px`、字间距 `0.08em`、`--text-sub` 的小标签，带 `1px` `--line` 底边。
    - 提示/说明文字（note）→ 凹槽（`--shadow-well`）、`--surface-hover` 底色、`--radius-item` 圆角、左侧 `2px` `--line-strong` 竖线的说明块（`12.5px`，`--text-main`）。
    - **带日期的任务列表**：
      - 每条任务渲染为可点击整行触发勾选的行（`display: flex; align-items: flex-start; gap: 10px; padding: 8px 10px;`，圆角 `--radius-item`，悬停 `--surface-hover`）；二级缩进子任务增加 `margin-left: 22px` 且复选框略小（`14px`）。
      - **每条待办强制显示日期标记**：在任务文案右侧（紧贴任务行末尾右对齐，`margin-left: auto; flex-shrink: 0; white-space: nowrap;`）渲染一个日期标签（字号 `11.5px`，圆角 `2px`，内边距 `1px 6px`，`1px solid var(--line)` 描边，无底色，文字 `--text-sub`），清晰展示该条待办的具体日期（如 `12/05` 或 `2026-12-05`）。
      - 已勾选任务文字变为 `--text-muted` 并带有删除线，对应的日期标签同步变为 `--text-muted`，描边改为 `--bg-dot`。

---

# Markdown 解析与数据映射规则
严格按以下规则将输入的截止日期与 Markdown 转化为 `BOARD_DATA`：
1. `# 一级标题` → `title`（若输入无 H1，默认填 `"我的待办画板"`）。
2. **当前阶段截止日期** → 读取用户提供的截止日期，统一标准化为 `YYYY-MM-DD` 字符串写入 `BOARD_DATA.deadline`（若用户只写了月日如 `12/31` 或 `12月31日`，则补全当前合理年份为 `YYYY-MM-DD`）。
3. `## 二级标题` → 独立阶段卡片对象（`phases` 数组元素）。若输入完全没有 H2，自动将所有任务归入一个名为 `"待办清单"` 的默认阶段。
4. `### 三级标题` → 当前阶段内的分组标题项（`type: "group"`）。
5. `- [ ] 内容` 或 `- [x]` / `- [X]` → 可勾选任务项（`type: "task"`），保留原始 `[x]` 作为 `defaultDone: true`；缩进的 `- [ ]` 标记为 `indent: 1`。
6. **每条待办日期解析与兜底规则（强制生效）**：
   - 优先从每条任务文本中提取日期标记（支持 `2026-12-05`、`12/05`、`12.05`、`12月5日`、`@12/05`、`(12/05)` 等格式），写入该任务的展示字段 `date`（如保留原文年份或统一为 `MM/DD`），同时**必须**生成对应的标准可排序字段 `sortDate`（严格为 `YYYY-MM-DD` 格式，用于跨月/跨年精准比较），并从 `text` 中剥离该日期标记避免重复显示。
   - 若某条任务自身未写日期，但所属阶段（H2）或分组（H3）标明了日期/日期范围，则继承或按顺序分配到该范围内的具体日期。
   - 若输入的 Markdown 全文均未提供任何日期，则从当前日期起按任务先后顺序自动推算具体日程日期（如 `12/03`、`12/04`...），**确保每一条 `type: "task"` 对象都必须同时拥有非空的 `date` 与 `sortDate` 字段，严禁缺失或留空**。
7. 普通列表 `- 内容`、引用 `> 内容` 或说明段落 → 说明块（`type: "note"`）。
8. 保留行内加粗 `**文字**` 和行内代码 `` `代码` `` 的基本样式渲染（转为 `<strong>` 和 `--surface-hover` 底色的 `<code>`）。

### `BOARD_DATA` 固定 Schema
```javascript
const BOARD_DATA = {
  title: "主标题",
  deadline: "2026-12-31", // 当前阶段截止日期，严格采用 YYYY-MM-DD 格式
  phases: [
    {
      id: "phase-1",
      title: "阶段标题",
      items: [
        { type: "note", text: "说明文字" },
        { type: "group", text: "小分组标题" },
        { id: "t-1-1", type: "task", text: "任务文案", date: "12/05", sortDate: "2026-12-05", defaultDone: false, indent: 0 }
      ]
    }
  ]
};
```

---

# Interactive Logic（交互与持久化规范）
1. **Pointer Events 统一交互**：画板平移与卡片自由拖拽统一使用 Pointer Events（`pointerdown` / `pointermove` / `pointerup`）并配合 `e.stopPropagation()`，避免拖动卡片或点击复选框时误触发画板平移，同时兼容鼠标、触控板与平板触控。
2. **画板缩放范围**：支持滚轮缩放（`Ctrl/Meta + 滚轮` 或直接在画板空白处滚轮缩放，以鼠标光标或视口为中心平滑缩放）及右下角按钮缩放，缩放比例严格限制在 `0.45` 到 `1.5` 之间。
3. **本地持久化（`localStorage`）**：
   - 使用 `rams_todo_board_v1_${encodeURIComponent(BOARD_DATA.title)}` 作为独立键名，避免不同 HTML 文件串数据。
   - 完整保存：所有任务勾选状态、各阶段折叠状态、各卡片自定义坐标 `{x, y}`、当前画板视角 `{panX, panY, scale}`、以及当前是否开启「按日期排序」状态 `sortByDate`；刷新后自动还原。
4. **实时进度联动**：勾选/取消任意待办时，立即同步更新顶部总进度条、百分比、状态文案与状态指示点、对应卡片完成度与头部序号徽章状态。
5. **精准日历天数倒计时计算**：将 `BOARD_DATA.deadline` 按本地时区拆解为 `new Date(y, m - 1, d)`，与当日零点 `new Date(now.getFullYear(), now.getMonth(), now.getDate())` 相减除以 `86400000` 并取整（`Math.round`），避免因时区偏移或当前小时数导致天数多算/少算一天；同时设置每分钟定时刷新一次，确保跨零点自动更新。
6. **按日期由近到远排序逻辑**：
   - 点击顶部「按日期排序」按钮切换 `sortByDate` 状态（默认 `false` 保持原始顺序）。
   - **开启排序时（`sortByDate === true`）**：
     - **卡片内任务排序**：保留卡片内所有 `note` 说明块在顶部；将每个一级任务（`indent: 0`）与其紧随其后的缩进子任务（`indent: 1`）绑定为一个完整任务单元，按 `sortDate` 从近到远升序排列（相同日期保持原始相对顺序）；为防止时间顺序被原分组割裂，排序开启期间临时隐藏 `group` 分组标签。
     - **阶段卡片排序**：按每张卡片内所有任务中最早的 `sortDate` 由近到远对卡片重新排序（无任务的卡片排在末尾），并自动按防重叠网格重新排布卡片位置，让时间线一目了然。
   - **关闭排序时（`sortByDate === false`）**：立即完整恢复原始 Markdown 顺序、`group` 分组标签，以及用户之前保存的卡片自定义位置。
   - 切换排序状态绝不丢失或改动任何任务的勾选状态与折叠状态。
7. **通关反馈动效**：当用户主动勾选最后一个未完成任务使总进度恰好达到 `100%` 时，顶部看板的状态指示点以 `--accent` 闪烁三次（亮 `200ms` / 灭 `200ms`），状态文案切换为 `全部完成`；不投放彩带，不叠加全屏 Canvas 层。

---

# 待转换的输入内容
请将以下截止日期与 Markdown 待办事项转换为符合上述全部规范的单文件 HTML：


