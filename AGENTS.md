# AGENTS.md

单页静态站点：中文科普页「人工智能与大模型」。纯 HTML + CSS + 原生 JS，**无构建、无依赖、无测试、无 CI**。

## 运行

- 直接打开 `index.html` 即可，没有编译或安装步骤。
- 需要 HTTP 时：`python3 -m http.server 8000`，访问 `http://localhost:8000`。
- 不要运行 `npm install` 或引入打包器/框架：本仓库没有 `package.json`，也没有任何工具链。

## 文件职责

- `index.html` — 全部页面结构与中文文案；6 个区块由导航锚点 `#what`/`#history`/`#how`/`#models`/`#apps`/`#future` 定位。
- `styles.css` — 全部样式；主题变量集中在 `:root`，命名沿用 BEM 风格 `block__element`，暗色主题。
- `script.js` — 原生 JS 交互，末尾直接执行，非模块、无框架。

## HTML / JS / CSS 契约（改结构时必须保留）

- `script.js` 依赖这些选择器：`#nav`、`#navToggle`、`.nav__links`、`.reveal`、`.stat__num[data-count]`（`data-suffix` 可选）。重命名会静默破坏交互。
- 滚动入场：元素需带 `.reveal`，JS 观察到后加 `.visible`；`.reveal` 初始 `opacity:0`，去掉 JS 会导致内容永久不可见。
- 数字滚动只对带 `data-count` 的 `.stat__num` 生效。
- 导航滚动态靠 `.nav.scrolled`；移动端菜单靠 `.nav__links.open` + `.nav__toggle.open`。

## 约定

- 所有用户可见文案与代码注释均为中文，改动时保持中文。
- 响应式断点为 `860px` / `560px`；已有 `prefers-reduced-motion` 降级，请勿删除。
- `test.md`、`test.txt`、`.DS_Store` 是临时/无关文件，不属于站点，不要引用或"修复"。
