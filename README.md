# Belle Ink（墨韵）

An Oriental ink-wash minimal theme for [Obsidian](https://obsidian.md) crafted for long-form technical reading, clean knowledge management, and zero-plugin multi-column layouts.

一款面向技术阅读与极简知识库的 **东方水墨风 Obsidian 主题**，兼顾 **宣纸松烟（浅色）** 与 **夜墨青岚（深色）** 双模式。

![Belle Ink Light & Dark Split Preview](screenshot.png)

---

## Previews / 效果预览

### Light Mode · 宣纸松烟 (Xuan Paper & Pine Ink)
![Light Mode](screenshots/light.png)

### Dark Mode · 夜墨青岚 (Night Ink & Celadon Mist)
![Dark Mode](screenshots/dark.png)

---

## Highlights / 核心特性

- **Dual Ink-Wash Palettes（宣纸松烟 × 夜墨青岚）**：Warm Xuan-paper light canvas (`#F8F6F0`) and calm night-ink dark canvas (`#171A19`), with every text color pair tuned for `>= 4.5:1` WCAG AA contrast.
- **Full-Width Fluid Layout（全宽自适应排版）**：Expands smoothly with your Obsidian window—no cramped narrow column squeezing code blocks, tables, or Bases views.
- **Multi-Pigment Markdown Emphasis（传统矿物多色强调）**：
  - **Bold** (`**text**`): Vermilion ink (`朱砂`) + crisp `700` weight
  - *Italic* (`*text*`): Indigo ink (`花青`)
  - ***Bold Italic*** (`***text***`): Ink plum (`墨紫`) + dotted underline
  - ==Highlight== (`==text==`): Soft gamboge wash (`藤黄`)
  - `Inline Code`: Bamboo green pill (`竹青`)
  - Links: Celadon (`青黛`)
  - ~~Strikethrough~~: Quiet slate ink (`烟灰`)
- **Card-Style Code Blocks（卡片化代码块）**：Clean top header bar with aligned language flair (`Go`, `JSON`, `Python`, etc.) in both Live Preview and Reading View; decorative dots automatically hide when editing fences.
- **Zero-Plugin Multi-Column Callouts（零插件分栏）**：Built-in `[!multi-column]`, `[!multi-column|2:1]`, `[!multi-column|1:2]`, and `[!blank]` / `[!blank|noborder]`.
- **Native Obsidian Bases, Properties & Outline Styling**：Polished full-width Bases tables/cards, rounded pill properties, crisp left/right Outline TOC tree, and clear gutter spacing for H1/H2 fold indicators.
- **HTML / JS Widget Foundation（HTML/JS 扩展底座）**：Includes `.belle-widget` scope isolation, `.belle-card`, `.belle-grid`, `.belle-badge`, `.belle-btn`, `.belle-panel`, `.belle-embed`, plus styled native `<details>` and `<kbd>`.
- **Print & PDF Friendly**：`@media print` rules reset bottom overscroll padding and prevent mid-page splits inside code blocks, callouts, and tables.

---

## Zero-Plugin Multi-Column Usage / 零插件分栏用法

### Equal Columns（等宽双栏 / 三栏）

```markdown
> [!multi-column]
>
>> [!danger] Before
>> Left column content...
>
>> [!tip] After
>> Right column content...
```

### Custom Ratio + Borderless Column（2:1 / 1:2 + 无标题栏容器）

```markdown
> [!multi-column|2:1]
>
>> [!blank]
>> Primary content (takes 2/3 width)...
>
>> [!warning] Key Notes
>> Sidebar takeaways (takes 1/3 width)...
```

*(Use `[!blank|noborder]` for a completely borderless column.)*

---

## HTML / JS Widget Classes / 预置 HTML 组件类

Wrap custom HTML, SVG, DataviewJS, or `<iframe>` widgets with `.belle-widget` to isolate them from global Markdown heading/code decorations, and reference `var(--belle-*)` CSS tokens for automatic Light/Dark theme switching:

```html
<div class="belle-widget belle-grid">
  <div class="belle-card">
    <span class="belle-badge">Celadon</span>
    <span class="belle-badge belle-badge--seal">Vermilion</span>
    <h3>Custom Card</h3>
    <p>Automatically adapts to Light & Dark modes.</p>
  </div>
</div>
```

Available color tokens: `--belle-bg`, `--belle-sidebar`, `--belle-surface`, `--belle-border`, `--belle-text`, `--belle-muted`, `--belle-accent`, `--belle-seal`, `--belle-indigo`, `--belle-bamboo`, `--belle-plum`, `--belle-ochre`.

---

## Recommended Fonts / 推荐字体（可选）

`Belle Ink` gracefully falls back to system fonts (`PingFang SC`, `-apple-system`, `Menlo`), and pairs best with:
- **Body**: [LXGW WenKai Screen R](https://github.com/lxgw/LxgwWenKai-Screen) / LXGW WenKai（霞鹜文楷）
- **Monospace**: [JetBrains Mono](https://www.jetbrains.com/lp/mono/) or Fira Code

---

## Installation / 安装方式

### From Obsidian Community Themes
1. Open **Settings → Appearance → Themes → Manage**.
2. Search for **Belle Ink** and click **Install and use**.

### Manual Installation
1. Download `manifest.json` and `theme.css` from the [latest release](https://github.com/uvmplus/belle-ink/releases/latest).
2. Place both files into `<YourVault>/.obsidian/themes/Belle Ink/`.
3. Enable **Belle Ink** under **Settings → Appearance → Themes**.

---

## Companion Plugins / 配套插件

- [Belle Swipe Nav](https://github.com/uvmplus/belle-swipe-nav) — Browser-style two-finger trackpad swipe Back/Forward navigation（触控板双指前进/后退）
- [Belle Fold Anchor](https://github.com/uvmplus/belle-fold-anchor) — Keeps headings pinned under your cursor when folding/unfolding（标题折叠/展开不跳动）
- [Belle Widget Bridge](https://github.com/uvmplus/belle-widget-bridge) — Embeds vault-relative interactive HTML/JS files with live theme sync（库内 HTML 嵌入与主题同步）

---

## Support / 支持项目

If **Belle Ink** makes your daily reading and note-taking more enjoyable, please consider giving the repository a **Star ⭐** on GitHub ([uvmplus/belle-ink](https://github.com/uvmplus/belle-ink)) — it helps more Obsidian users discover the theme and motivates ongoing improvements!

如果 **Belle Ink** 让你的日常阅读和笔记体验更舒心，欢迎顺手去 GitHub（[uvmplus/belle-ink](https://github.com/uvmplus/belle-ink)）点个 **Star ⭐** 支持一下，你的每一颗星都是持续打磨和更新的最大动力！

---

## License

[MIT](LICENSE) © 2026 [uvmplus](https://github.com/uvmplus)
