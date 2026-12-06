# 常见问题

## 日期显示成 `2026-12-07 03:20:24 +0800`

YAML 把 `2026.10` 解析成数字了。给日期加引号：

```yaml
shot_date: "2026.10"
joined: "2026.12"
```

## 行程计算器提示“暂无路线”

最常见的原因是 `station_id` 不匹配：

- `_stations/*.md` 的 `station_id` 是 `central-hub`；
- `_data/network.yml` 的 `stations` 数组也必须是 `central-hub`；
- 不能写文件名 `04-central-hub`。

另一个原因：线路 `status` 不是 `open`。计算器只使用运营中的线路。

## 新车站出现在路网图，但计算器下拉没有

检查：

1. 车站 `status` 是否为 `open`；
2. 线路 `status` 是否为 `open`；
3. `station_id` 是否加入了对应线路的 `stations` 数组；
4. 浏览器是否加载了新的 `assets/data/network.json`（强刷或重新构建）。

## 新页面搜不到

`assets/data/search.json` 是搜索索引。新增一种内容集合时，要在模板里加循环；普通页面只要有 `title` 会被收录。

如果页面有 `title` 仍搜不到，检查：

- 构建后 `_site/assets/data/search.json` 是否有该条；
- `url` 是否正确；
- 浏览器缓存。

## 本地 Jekyll 4 构建通过，线上构建失败

生产环境是 Jekyll 3.10 / Liquid 4.0.4。最常见的是 `where_exp` 里用了 `and`：

```liquid
{% comment %} ❌ {% endcomment %}
{% assign pages = site.pages | where_exp: "p", "p.title and p.url != '/404.html'" %}
```

改成：

```liquid
{% assign pages = site.pages | where_exp: "p", "p.title" | where_exp: "p", "p.url != '/404.html'" %}
```

不要在模板里使用 Jekyll 4 独有的标签、过滤器或自定义插件。

## 首页路网图看起来是歪的

`.map-board` 曾经有 `transform: rotate(0.55deg)`，已移除。不要再给地图卡片加旋转。

另外，**不要**把线路编号牌以旋转矩形浮在路线外；线路颜色与图例已经足够。全图编号牌已移除。

## 页脚站点地图好长

页脚只遍历 `site.nav` 的一级项，不展开 children。子页面放在顶部导航的下拉里。不要再把成员、日志、手册、通行证全部铺到页脚。

## 特别鸣谢为什么不在顶部导航

`/thanks/` 是独立页，只从页脚「档案备注」里的「特别鸣谢 →」进入。不要加进 `_config.yml` 的 `nav`，除非整体导航结构重新设计。

## 通行证右下角为什么不是二维码

二维码会携带姓名/车站信息，存在隐私顾虑。现在改为**随机装饰条码**：

- 不编码任何个人信息；
- 每次打开页面随机生成；
- 没有白色底板；
- 不覆盖 `RRI` 水印。

它不是验票凭证。

## 图片不显示 / 404

- 路径大小写必须一致。
- 用根路径 `/assets/images/...`，不要用相对当前页面的路径。
- 文件名不要有空格。
- 新增图片后重新构建。

## 样式改了但页面没变

- 浏览器缓存：强刷。
- 构建是否成功。
- CSS 选择器是否被后面的规则覆盖。
- 是否改的是 `_site/` 而不是 `assets/css/main.css`（永远不要改 `_site/`）。

## 手机页面横向溢出

页面级 `scrollWidth` 应等于视口宽度。路网图是例外：它可以在 `.network-map-scroll` 内部横向滚动，但不能撑宽 `body`。

检查是否有元素：

```js
document.documentElement.scrollWidth
```

大于 `clientWidth`，再逐层找。

## 我该在哪里问

- 内容与工程数据：工务所值班员 / 对应工程负责人。
- 模板与样式：站点维护者。
- Wiki 本身：直接改 Wiki 仓库，或在主仓库开 issue。
