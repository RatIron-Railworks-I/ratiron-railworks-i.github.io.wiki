# 鼠铁轨道工程一局 · 站点贡献者 Wiki

这里写给**维护官网的人**，不写给第一次坐鼠铁的乘客。

官网是纯静态的 Jekyll 站点：没有后端，没有数据库，所有内容都在 Markdown / YAML 里。这个 Wiki 的目标是让任何一个愿意认真改一页的人，都能在不破坏现有结构的前提下完成修改。

- 线上站点：<https://ratiron-railworks-i.github.io/>
- 主仓库：<https://github.com/RatIron-Railworks-I/ratiron-railworks-i.github.io>

## 从这里开始

| 你想做的事 | 先读 |
| --- | --- |
| 第一次参与、把站点跑起来 | [快速开始](Getting-Started) |
| 新增工程 / 车站 / 日志 / 画廊 / 成员 | [内容维护](Content-Guide) |
| 改路网、站序、行程计算器 | [路网与车站](Network-And-Stations) |
| 改颜色、排版、组件 | [视觉规范](Design-System) |
| 改模板、脚本、搜索、通行证 | [代码与数据](Code-And-Data) |
| 提交前自检 | [评审清单](Review-Checklist) |
| 遇到报错 | [常见问题](FAQ) |

## 十分钟上手

1. 克隆主仓库，安装 Ruby 依赖：见[快速开始](Getting-Started)。
2. 运行 `bundle exec jekyll serve`，打开 `http://127.0.0.1:4000/`。
3. 选一个内容集合改，不要直接动 `_site/`。
4. 本地构建通过、手机宽度看过、链接点过，再开 PR。
5. 合并与发布由维护者完成；贡献者不需要碰生产环境。

## 三条原则

**一、内容先于装饰。**  
先确认站名、里程、日期、负责人是否准确，再考虑卡片和间距。工程档案不是宣传页，宁可少一句，不要写错一格。

**二、不要破坏别人的线。**  
新增车站、线路、工程时，优先沿用既有字段和命名。不要为了一个页面方便，去改全站导航或重写公共布局。

**三、不要把构建产物当源码。**  
`_site/`、`assets/data/*.json`、`shots/` 都是生成物或本地文件，不应提交。真正要改的是 Markdown、YAML、模板、CSS 和 JS。

## 站点结构速览

```text
_projects/     工程档案
_stations/     车站档案
_logs/         工务日志
_members/      成员名册
_gallery/      画廊条目
_history/      历史年表
_data/         全站数据与线路数据
_layouts/      页面布局
_includes/     页头、页脚、地图、搜索等片段
assets/        CSS、JS、图片、自动生成的 JSON
```

具体字段和示例见[内容维护](Content-Guide)与[路网与车站](Network-And-Stations)。

## 这个 Wiki 怎么维护

Wiki 和主仓库分开。新增或修改 Wiki 页面时：

1. 修改对应 `.md`；
2. 更新 `_Sidebar.md`（如果新增页面）；
3. 提交到 Wiki 仓库。

Wiki 页面应当描述**当前真实做法**。如果站点结构改了，Wiki 要一起改；不要让新贡献者照着一份过期的说明书修铁路。
