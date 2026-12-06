# 代码与数据

这一页给需要改模板、脚本或数据流的人。只改内容的话，读[内容维护](Content-Guide)就够了。

## 布局与片段

```text
_layouts/
  default.html      全站外壳：head、header、search、main、footer
  home.html         首页
  page.html         通用内页
  projects.html     工程列表
  project.html      工程详情
  network.html      路网总览
  station.html      车站详情
  log.html          工务日志
  guide.html        乘车指南 + 计算器
  gallery.html      画廊 + 灯箱
  members.html      成员名册
  history.html      时间线
  manual.html       工务手册
  pass.html         访客通行证
```

```text
_includes/
  head.html          meta / OG / JSON-LD
  header.html        顶部导航、下拉、搜索按钮
  footer.html        页脚与特别鸣谢入口
  page-hero.html     内页大标题
  project-card.html  工程卡片
  network-full-map.html  路网 SVG
  before-after.html  画廊对比滑块
  search.html        搜索弹窗
  logo.html          鼠头 + 双轨标志
```

## 前端脚本

全部是原生 JavaScript，无构建步骤。

| 文件 | 职责 |
| --- | --- |
| `main.js` | 移动导航、下拉、滚动、筛选、灯箱、对比滑块、回到顶部 |
| `network.js` | 路网线路高亮、出发板、坐标复制 |
| `guide.js` | 行程计算器、Dijkstra 寻路 |
| `pass.js` | Canvas 通行证、随机条码、下载 |
| `search.js` | 全站搜索弹窗、索引过滤、快捷键 |

### 通行证

- 没有二维码，也不编码个人信息。
- 右下角条码由 `crypto.getRandomValues()` 生成，只做视觉装饰，不参与验票。
- 条码使用纸张网格作为背景，不铺白色底板，也不覆盖 `RRI` 钢印。
- 票号由名字 + 车站哈希生成，仍然会随输入变化。

不要把姓名、车站、身份写进条码或 URL 查询参数。隐私优先。

## 自动生成的数据

以下文件由 Liquid 在构建时生成，**不要手动编辑**：

- `assets/data/network.json`：路网与车站，供 `guide.js` 使用。
- `assets/data/search.json`：全站搜索索引，供 `search.js` 使用。

改源数据后，重新构建即可更新。

### 搜索索引

`assets/data/search.json` 当前覆盖：

- 页面；
- 线路；
- 工程；
- 车站；
- 画廊；
- 日志；
- 成员。

新增一种内容集合时，必须同时在这个模板里加循环，否则搜索找不到它。

每条记录包含 `title`、`url`、`category`、`excerpt`。`url` 可以带锚点，例如：

```text
/projects/05-cloudsea-viaduct/
/members/#01-zhenmu
/gallery/#g-01-central-station
/log/#01-2026-12-north-track
```

新增集合后，检查锚点对应的 `id` 是否真的存在。

## Jekyll 3.10 兼容

本地是 Jekyll 4.x，生产是 Jekyll 3.10 / Liquid 4.0.4。模板要按旧版本写。

已经踩过的坑：

```liquid
{% comment %} ❌ Jekyll 3.10 的 where_exp 不支持 and {% endcomment %}
{% assign pages = site.pages | where_exp: "p", "p.title and p.url != '/404.html'" %}
```

改成多个 `where_exp` 串联：

```liquid
{% assign pages = site.pages | where_exp: "p", "p.title" | where_exp: "p", "p.url != '/404.html'" %}
```

其他规则：

- 不要用自定义 Ruby 插件；GitHub Pages 原生构建不加载。
- 不要依赖 Jekyll 4 独有的过滤器/标签。
- 新增 Liquid 逻辑后，至少用 Jekyll 3.10 构建一次，或让维护者在合并前验证。
- 构建失败时先看 Liquid 行号，不要先怀疑 CSS。

## 新增一个页面

1. 在根目录建 `.md`，写 front matter。
2. 选择现有 `layout`；需要新布局时在 `_layouts/` 新建。
3. 如果页面要进顶部导航，先和維護者确认，不要直接改 `_config.yml`。
4. 如果要从搜索进入，确认 `assets/data/search.json` 会收录（`title` 存在即可）。
5. 确认 sitemap 会自动包含它（`sitemap.xml` 会遍历页面与工程/车站集合）。

## 新增一个 JS 模块

- 放在 `assets/js/`，用 IIFE 包裹，避免全局污染。
- 在对应布局里用 `defer` 引入，不要放到 `<head>` 里阻塞。
- 查询 DOM 前先判空；页面可能没有这个组件。
- 不引入第三方库，除非它解决的是无法用几十行原生代码解决的问题，并且能本地化。
- 不在客户端请求外部 API；站点是纯静态的。

## 修改页头 / 页脚

- 顶部导航在 `_config.yml` 的 `nav`。
- 支持一级项与 `children` 下拉。
- 页脚站点地图只遍历一级项；不要再展开 children。
- 特别鸣谢页 `/thanks/` 不在顶部导航，只在页脚「档案备注」里链接。
- 页脚 CTA 与站点地图是两块，不要合并。

## 调试顺序

1. 页面是否构建出来？看 `_site/`。
2. Liquid 是否报错？看构建输出。
3. JS 是否 404？看 Network。
4. DOM 是否存在？看 Elements。
5. 样式是否被覆盖？看 Computed。
6. 移动端是否横向溢出？检查 `document.documentElement.scrollWidth`。
