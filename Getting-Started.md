# 快速开始

## 需要什么

- Git
- Ruby 3.x
- Bundler

不需要 Node、数据库或任何后端服务。站点是 Jekyll 生成的纯静态文件。

## 在本地跑起来

```bash
git clone https://github.com/RatIron-Railworks-I/ratiron-railworks-i.github.io.git
cd ratiron-railworks-i.github.io
bundle install
bundle exec jekyll serve --livereload
```

打开 <http://127.0.0.1:4000/>。

只想构建、不启动服务器：

```bash
bundle exec jekyll build
```

输出在 `_site/`。这个目录已被 `.gitignore` 忽略，不要提交。

> Windows 上如果 `bundle` 不在 PATH 里，使用 RubyInstaller 自带的命令行，或把 Ruby 的 `bin` 目录加入 PATH。

## 仓库结构

```text
_config.yml              站点配置、导航、集合、默认布局
_data/site.yml           全站公告、更新时间、联络方式
_data/network.yml        线路、站序、首末班、路网坐标
_projects/               工程 Markdown
_stations/               车站 Markdown
_logs/                   工务日志 Markdown
_members/                成员 Markdown
_gallery/                画廊 Markdown
_history/                历史 Markdown
_layouts/                页面布局
_includes/               页头、页脚、地图、搜索、对比滑块
assets/css/main.css      全部样式
assets/js/               原生 JavaScript
assets/images/           Logo、插画、标准图、分享图
_site/                   构建产物（忽略）
```

## 分支与提交

建议按内容类型开分支：

```text
content/station-south-pond
content/log-2026-12
design/footer-compact
fix/planner-transfer
```

一次提交只做一件事。内容改动和样式改动尽量分开，评审时更容易看清。

提交信息用能读懂的中文或英文，例如：

```text
Add South Pond station file
Fix planner transfer estimate
Tighten footer site map
```

## 不要碰的东西

- `_site/`：构建产物，下一次构建会被覆盖。
- `assets/data/network.json`：由 `_data/network.yml` 和车站集合生成。
- `assets/data/search.json`：由页面与各内容集合生成。
- `shots/`：本地截图，已被忽略。
- `Gemfile.lock`：本地依赖锁文件，已被忽略。

新增内容时，改源文件，不要改生成物。

## 一个最小的贡献流程

1. 拉最新 `main`，开分支。
2. 新增/修改 Markdown 或样式。
3. `bundle exec jekyll build`，确认没有 Liquid 报错。
4. 本地打开相关页面，检查桌面与 390px 宽度。
5. `git status` 确认没有 `_site/`、`shots/`、生成 JSON。
6. 开 PR，写清楚改了什么、为什么改、截图（如果是视觉改动）。
7. 维护者合并并发布。贡献者不需要操作生产环境。

## 生产环境的 Jekyll 版本

本地 `Gemfile` 使用 Jekyll 4.x；GitHub Pages 的原生构建使用 Jekyll 3.10 / Liquid 4.0.4。

这意味着：

- 本地构建通过，不代表生产一定通过。
- 避免使用只有 Jekyll 4 才支持的 Liquid 写法。
- `where_exp` 的条件不要写 `and`；用多个 `where_exp` 串联。
- 修改模板后，尽量用 Jekyll 3.10 再构建一次，或至少检查是否用了新语法。

具体踩坑记录见[常见问题](FAQ)。
