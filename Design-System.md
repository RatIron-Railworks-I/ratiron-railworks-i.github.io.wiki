# 视觉规范

站点只有浅色主题，不做暗色模式切换。整体是“纸质工程档案 + 手绘技术图”的视觉：暖纸底、鼠铁红、钢蓝、苔绿、黄铜色。

全部样式在 `assets/css/main.css`。没有 Sass 编译步骤，没有 Tailwind，没有外部字体。

## 主题色

```css
--paper: #f4efe4;   /* 纸张底 */
--paper-deep: #ece4d5;
--card: #fbf8f0;
--ink: #252a25;     /* 主文字 */
--ink-soft: #464b43;
--muted: #73756a;
--rust: #b54831;    /* 鼠铁红，主强调 */
--steel: #3f6068;   /* 钢蓝，在建/技术 */
--moss: #65764d;    /* 苔绿，已完工/自然 */
--brass: #ad7e40;   /* 黄铜，图纸/辅助 */
--cream: #f8f2e6;   /* 深色块上的文字 */
```

新增组件时优先使用变量，不要直接写新的十六进制颜色。确实需要新色，先在 `:root` 里加变量并说明用途。

## 字体

```css
--font-serif: "Noto Serif SC", "Source Han Serif SC", "Songti SC", "STSong", "SimSun", serif;
--font-sans: "Noto Sans SC", "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", "Segoe UI", sans-serif;
--font-mono: "Cascadia Mono", "SFMono-Regular", "Consolas", "Liberation Mono", monospace;
--font-condensed: "Bahnschrift Condensed", "Bahnschrift", "DIN Condensed", "Arial Narrow", sans-serif;
```

- 大标题、工程名、站名：`--font-serif`。
- 正文、按钮、说明：`--font-sans`。
- 编号、里程、坐标、技术标签：`--font-mono`。
- 大数字、日期：`--font-condensed`。

不加载 Google Fonts 或任何外部字体。网络受限时也要能完整显示。

## 字号与注释

正文常规 `0.8–1rem`；技术标签可以小，但**解释性注释不能小到看不清**。

- 页面正文：`0.9–1rem`。
- 卡片说明：`0.74–0.85rem`。
- 正文旁的解释性注释：**不低于 `0.7rem`**；目前 `.thanks-note`、`.pass-note` 使用 `0.74rem`。
- 纯装饰/编号标签可以到 `0.5rem`，但不要用它承载完整句子。

如果一句话需要读，不要用 `0.52rem`。

## 布局

- 主容器：`.container`，最大 `1240px`。
- 窄内容：`.container--narrow`，最大 `1040px`。
- 页面结构：`bulletin-bar` → `site-header` → `page-hero`（可选）→ `page-section` → `site-footer`。
- 间距使用 `clamp()` 做流体缩放，桌面不逐像素对齐，移动端保持呼吸感。
- 大区块用 `.section`，内页用 `.page-section`。

### 页面类型

| 布局 | 用途 |
| --- | --- |
| `home` | 首页 |
| `page` | 通用内页（关于、鸣谢、404） |
| `projects` / `project` | 工程列表 / 详情 |
| `network` / `station` | 路网总览 / 车站详情 |
| `log` | 工务日志 |
| `guide` | 乘车指南与计算器 |
| `gallery` | 画廊与对比滑块 |
| `members` | 成员名册 |
| `history` | 时间线 |
| `manual` | 工务手册 |
| `pass` | 通行证生成器 |

## 常用组件

- `.eyebrow` + `.eyebrow__num`：区块眉标与编号。
- `.page-hero`：内页大标题、编号、右侧摘要。
- `.section-head`：首页/区块标题与说明。
- `.project-grid` / `.project-card`：工程卡。
- `.station-card` / `.line-card`：车站与线路卡。
- `.prose`：Markdown 正文排版。
- `.tag-list`：标签。
- `.progress`：工程进度。
- `.departure-panel`：深色出发板，站点中少见的深色组件。
- `.compare`：通车前后对比滑块。
- `.thanks-panel`：鸣谢名单，两列网格。
- `.planner`：乘车计算器。

## 视觉规则

1. **不要用大面积纯白。** 用 `--paper` / `--card`，让页面像纸。
2. **红色只做强调。** 标题里的一个词、按钮、编号、线路；不要整段红色。
3. **技术图保持线稿感。** 细线、网格、尺寸线、等宽编号；不要加照片纹理。
4. **卡片不要过度圆角。** 站点整体是直角/1px 描边，圆角只用于圆形印章。
5. **阴影克制。** 卡片默认无阴影，hover 才轻微抬起。
6. **站点地图不要加回浮空编号牌。** 线路颜色 + 图例 + 下方线路卡已经足够。
7. **页脚站点地图只放一级栏目。** 子页面由顶部导航的下拉承担，不要把所有子链接重新铺回页脚。

## 响应式

断点：

- `1180px`：顶部导航收紧，搜索文字隐藏。
- `980px`：切换移动端菜单；两栏布局开始折叠。
- `720px`：单列卡片、单列页脚、单列表单。
- 检查宽度：`1440px` 与 `390px`。

移动端要求：

- 页面本身不能横向滚动；允许内部组件（如路网图）在自己的容器里横向滚动。
- 触控目标至少 40px。
- 移动端菜单里的下拉必须是点击展开，不依赖 hover。

## 可访问性

- 图片必须有 `alt`；装饰性 SVG 用 `aria-hidden="true"`。
- 按钮必须有可读文字或 `aria-label`。
- 状态不能只靠颜色区分，配文字或形状。
- 进度条使用 `role="progressbar"` 与 `aria-valuenow`。
- 对比度：深色文字在纸底上应达到 4.5:1；不要用浅灰写正文。
- 所有交互都应有 `:focus-visible` 样式。
- 尊重 `prefers-reduced-motion`。

## 修改样式时

- 优先追加规则，不要整段重写现有组件。
- 新增颜色先加变量。
- 新增字号前先看是否已有 `.eyebrow`、`.index-label`、`.text-link`。
- 改完在 1440 和 390 两个宽度各看一次。
- 不要把 `shots/` 或 `_site/` 提交进仓库。
