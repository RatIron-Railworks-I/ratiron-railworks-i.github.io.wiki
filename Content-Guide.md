# 内容维护

所有正文都在 Markdown 中。改内容不需要写 HTML，也不需要碰构建产物。

## 通用规则

1. **日期加引号**：`shot_date: "2026.12"`、`joined: "2026.12"`。不加引号会被 YAML 当成数字。
2. **文件名即 URL**：工程和车站的文件夹/文件名会影响链接，发布后尽量不要改名。
3. **排序字段**：`order` 越小越靠前；日志用 `sort_date` 倒序。
4. **中文标点**：正文使用中文标点；代码、线路编号、坐标保留半角。
5. **不写没有根据的数据**：不确定的里程、进度、日期，要么查档案，要么标成计划/估算。
6. **新增图片必须有 `alt`**：描述画面，不写“图片1”。

---

## 工程档案

位置：`_projects/`，一个工程一个 `.md`。

```yaml
---
title: 工程名称
title_en: PROJECT NAME
code: P-08
status: ongoing            # completed / ongoing
order: 8
period: 2026.12 — 2027.12（计划）
location: 所在区段
chief: 负责人
featured: false            # true 会进入首页精选
facts:
  - label: 线路里程
    value: 5.0 km
  - label: 车站
    value: 2 座
  - label: 桥隧
    value: 1 隧 / 1 桥
progress: 30               # 仅在建显示；已完工可写 100
cover: /assets/images/gallery/your-cover.svg
cover_alt: 封面替代文字
cover_caption: 工程概念插画
summary: 一句话简介，显示在卡片和详情页顶部。
tags: [在建, 新线]
description: 页面描述，用于搜索与分享。
---

## 工程背景
正文……

## 当前进展
正文……
```

要点：

- `status` 只有 `completed` / `ongoing` 两种；决定筛选、状态徽章和首页精选。
- `facts` 建议三项；卡片只显示前三项。
- `progress` 只对在建工程有意义，写 0–100。
- `cover` 建议用 `assets/images/gallery/` 内的图；工程详情会自动生成 `/projects/<文件名>/`。
- 已完工工程也要写 `progress: 100` 吗？可以写，但页面不显示进度条。

---

## 车站档案

位置：`_stations/`，一个车站一个 `.md`。车站会同时进入路网图、车站索引、行程计算器和搜索。

```yaml
---
title: 车站名
title_en: STATION NAME
code: S-13
station_id: new-station      # 与线路站序一致，必须唯一
order: 13
line_ids: [r1]               # r1 / f1 / r2 / ring
line_labels: [R1]
station_type: 中间站
status: open                 # open / construction
status_text: 运营中
opened: "2027.01"
zone: 所在区段
coords: "X 0 / Z 0"
platforms: 2
tracks: 2
interchange: false
map:
  x: 500
  y: 520
  label_dx: 16
  label_dy: 4
  anchor: start              # start / middle / end
facilities: [站台, 雨棚, 信号所]
connections: [鼠铁一号线]
summary: 一句话简介。
description: 页面描述。
---

## 站台与设施
正文……
```

`station_id`、`line_ids`、`map` 的完整规则见[路网与车站](Network-And-Stations)。

---

## 工务日志

位置：`_logs/`，按时间倒序显示在 `/log/`，首页取最近三条。

```yaml
---
title: 日志标题
log_no: L-015
date_label: "2027.01"
sort_date: 202701
category: 工程进度
project: 工程名
project_url: /projects/your-project/
author: 记录人
summary: 一句话摘要。
description: 页面描述。
---

日志正文，支持 Markdown。
```

- `sort_date` 用 `YYYYMM` 整数，便于排序。
- `project_url` 必须是站内路径；没有关联工程可以省略。
- 日志正文不要写成完整施工报告；写当天最值得记住的事。

---

## 画廊条目

位置：`_gallery/`。

```yaml
---
title: 作品标题
title_en: Work Title
category: 站房          # 站房 / 桥梁 / 线路 / 货场 / 隧道 / 信号 / 图纸
shot_date: "2026.12"
location: 拍摄地点
order: 9
image: /assets/images/gallery/your-image.jpg
alt: 图片替代文字
description: 灯箱里显示的说明。
---
```

- 图片放在 `assets/images/gallery/`；支持 SVG / PNG / JPG / WebP。
- 建议宽度 1600–2000px，单张 400KB 以内。
- 第一幅会占较大版位。
- 如果同时是工程封面，记得同步 `_projects/*.md` 的 `cover`。

---

## 成员

位置：`_members/`，按 `order` 排序。

```yaml
---
name: 游戏 ID
name_en: English ID
code: RI-010
role: 工种 / 职位
department: 规划组
joined: "2026.12"
order: 10
tone: rust              # rust / steel / moss / brass
sigil: 鼠               # 头像单字
lead: false
status: 在岗            # 在岗 / 暂离
specialties: [选线, 测绘]
bio: 一句话介绍。
---
```

部门目前使用：规划组、工程组、技术组、建筑组、运营组。新增部门时同步检查 `/members/` 的统计与 `about.md` 的「五个专业组」表述。

---

## 历史节点

位置：`_history/`。

```yaml
---
slug: node-slug
year: 2026
season: 冬
archive: A-009
category: 节点
order: 9
title: 节点标题
---

正文。
```

`order` 控制时间线顺序；`slug` 会成为 `/history/#node-slug` 锚点。

---

## 独立页面

- `about.md`：公会介绍与加入方式。
- `manual.md`：工务手册正文，图片在 `assets/images/manual/`。
- `guide.md`：乘车指南正文；计算器在布局里。
- `thanks.md`：特别鸣谢独立页，**不在顶部导航**，只从页脚进入。
- `pass.md`：通行证说明；表单在布局里。
- `404.md`：404 页面。

页面 front matter 常用：

```yaml
layout: page
title: 页面标题
title_en: Page Title
nav: none
permalink: /page/
section_no: "11"
eyebrow: "SECTION / 标签"
lead: 引导语。
aside: 右侧短句。
description: 页面描述。
```

`section_no` 只影响页头的编号装饰，不参与导航排序。

---

## 图片与文件命名

- 用英文小写、短横线：`south-pond.svg`，不要用空格。
- 画廊图放 `assets/images/gallery/`；手册图放 `assets/images/manual/`。
- 工程封面优先复用画廊图，避免重复维护两套。
- 替换截图时保持主体在画面中间；卡片会按容器比例裁切。
- 矢量 SVG 优先，文件小、缩放清晰；照片用 WebP。

---

## 文风

- 工程档案用“记录”语气，不用广告语气。
- 场景描写可以有一点温度，但不要编造不存在的事件。
- 数字、日期、负责人必须能对上；不确定就标注“计划”“约”“待核”。
- 特别鸣谢只写真实发生过帮助的人/组；不要写成空泛的致谢名单。
