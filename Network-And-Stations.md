# 路网与车站

路网不是一张静态图片。`/network/` 的地图、车站索引、`/guide/` 的行程计算器，都由同一套数据生成。

涉及两个源文件：

- `_data/network.yml`：线路名称、颜色、状态、站序、首末班、间隔、SVG 路径。
- `_stations/*.md`：车站档案与地图坐标。

以及两个自动生成文件（不要手改）：

- `assets/data/network.json`：给前端行程计算器。
- `assets/data/search.json`：给全站搜索。

---

## 线路数据

```yaml
lines:
  - id: r1
    code: R1
    name: 鼠铁一号线
    name_en: RatIron Line 1
    color: "#b54831"
    status: open
    status_text: 运营中
    kind: 客运正线
    path: "M120 650 L230 600 L340 570 ..."
    stations: [west-shed, stone-bridge, south-pond, central-hub]
    termini: [西工棚, 北岸]
    first_train: "06:00"
    last_train: "23:20"
    headway: 6
    duration: 25
    description: 一句话线路介绍。
```

字段说明：

| 字段 | 作用 |
| --- | --- |
| `id` | 稳定标识，不要随便改；车站的 `line_ids` 用它 |
| `code` | 界面显示的 R1 / F1 / R2 / C1 |
| `color` | 线路色，地图与徽章共用 |
| `status` | `open` 运营中 / `construction` 在建 |
| `path` | 路网 SVG 的路径，坐标基于 1200 × 820 画布 |
| `stations` | 站序数组，必须使用 `station_id`，不是文件名 |
| `termini` | 出发板方向与线路卡片区间 |
| `first_train` / `last_train` | 出发板首末班；在建线路可为空 |
| `headway` | 发车间隔（分钟）；在建线路写 0 |
| `duration` | 全程估算时间（分钟） |

### 站序与 station_id

这是最容易出错的地方。

`station_id` 是**线路数据使用的短 ID**，例如 `central-hub`。  
文件名的 slug 会带排序前缀，例如 `04-central-hub`，**不要**把它写进 `stations` 数组。

```yaml
# _stations/04-central-hub.md
station_id: central-hub
line_ids: [r1, f1, r2]
```

```yaml
# _data/network.yml
stations: [west-shed, stone-bridge, south-pond, central-hub, ...]
```

两边对不上，行程计算器就会找不到站，表现为“暂无路线”。

---

## 车站地图坐标

车站 front matter 的 `map` 控制它在 SVG 上的位置与标签方向：

```yaml
map:
  x: 500
  y: 520
  label_dx: 22
  label_dy: -14
  anchor: start
```

- `x` / `y`：站点圆点坐标，画布 1200 × 820。
- `label_dx` / `label_dy`：站名相对圆点的偏移。
- `anchor`：`start` / `middle` / `end`，对应站名在圆点右/中/左。
- 换乘站会自动多一圈环；`interchange: true`。
- `status: construction` 的车站使用虚线圆点，不出现在行程计算器可选列表中（取决于线路状态）。

> 地图上的线路编号牌已移除，线路颜色由图例和下方线路卡片承担。不要为了“更好看”重新加回浮在路线外的旋转标签。

---

## 新增一座车站

1. 在 `_stations/` 新建 `<序号>-<slug>.md`，填写 `station_id`、`line_ids`、`map`。
2. 在 `_data/network.yml` 对应线路的 `stations` 数组中加入 `station_id`，位置就是站序。
3. 如果是换乘站，在 `line_ids` 中加入所有经过线路，并设置 `interchange: true`。
4. 如果需要出现在行程计算器中，确保所在线路 `status: open`。
5. 构建后检查：
   - `/network/` 地图上是否出现；
   - 车站索引是否出现；
   - `/guide/` 的起终点下拉是否出现；
   - 全站搜索是否能搜到；
   - 站名标签是否压住线路或别的站名。

### 在建车站

- `status: construction`；
- `status_text: 未启用`；
- `opened` 可写“计划 2027”；
- 不要让在建车站出现在已运营线路的 `stations` 数组里，除非线路本身也标记为 `construction`。

---

## 行程计算器

`assets/data/network.json` 自动导出：

- 线路 ID、名称、颜色、状态；
- 每条线的站序；
- 车站 ID、名称、坐标。

前端逻辑在 `assets/js/guide.js`：

- 只为 `status: open` 的线路建边；
- 每个站间用时按 `duration / (站数 - 1)` 估算；
- 换乘额外加 5 分钟；
- 用 Dijkstra 找最短时间路线；
- 结果按“线路段”输出，而不是逐站罗列。

改线路站序或 `duration` 后，计算结果会跟着变；不需要手动改 JS。

---

## 出发板

`/network/` 的出发板读取：

- `first_train` / `last_train`；
- `headway`；
- 线路 `status`。

只有 `status: open` 的线路会进入出发板；在建线路不会列出。当前时间由浏览器本地时间计算，所以它是一块“按固定间隔推算”的示意牌，不是实时数据。

---

## 站名与标签

- 站名 2–5 字最稳；超过 6 字时检查移动端地图。
- `label_dx/dy` 的微调要在整张图上看，不能只看单个站。
- 换乘站标签优先放在线路交叉点的右上或左上。
- 不要让站名压住 `RRI` 水印、图例与比例尺。

---

## 修改后检查

```bash
bundle exec jekyll build
```

然后确认：

- `assets/data/network.json` 已重新生成；
- `/network/` 地图可点；
- `/guide/` 起点/终点都有新站；
- 搜索索引里有新站；
- 移动端没有横向溢出（地图本身允许在容器内横向滚动）。

## 路网工作台（本地工具）

路网编辑器不再作为站点页面发布。它放在仓库的 `tools/` 目录里，直接双击 `tools/network-editor.html` 打开。`tools/` 已加入 `_config.yml` 的 `exclude`，不会进入构建结果，也不会出现在导航、搜索或 sitemap 中。

工作台能做的事：

- 打开时载入 `tools/seed-data.js` 里的路网快照，也可以点「导入 network.json」读取构建后的数据，或导入上次下载的草稿 JSON；
- 拖动站点圆点修改 `map.x` / `map.y`，拖动站名修改 `label_dx` / `label_dy`；
- 选中线路后，右侧进入线路编辑：点击线段选中，Ctrl/⌘ 点击加选，Shift 点击连选；
- 多选后可以批量调弯曲度、拉直或反向弯曲；单选时可插入节点，非车站节点可在右侧列表删除；
- 已有 `C` 曲线也能按段识别，调弯曲度后会写成 `Q` 曲线；
- 工具栏支持撤销/重做（`Ctrl/⌘+Z`、`Ctrl/⌘+Shift+Z` 或 `Ctrl/⌘+Y`）；
- 在车站检查器里勾选「所属线路」，把车站接入该线最近的一段；取消勾选会同时移除线路上的站点节点；
- 新增车站，导出站点/线路 YAML，或下载完整草稿 JSON。

它不会写服务器、提交仓库或自动发布。编辑结果只存在当前浏览器，刷新会丢失，所以改完先下载 JSON 或复制 YAML。

写回仓库时：

- 站点 `map`、`line_ids` 写回 `_stations/*.md`；
- 线路 `path`、`stations` 写回 `_data/network.yml`；
- 再按本页前面的步骤检查路网、计算器和搜索。

`tools/seed-data.js` 是构建后 `assets/data/network.json` 的快照。路网数据改动后，可以重新从 `_site/assets/data/network.json` 生成它，或者直接导入最新的 `network.json`。
