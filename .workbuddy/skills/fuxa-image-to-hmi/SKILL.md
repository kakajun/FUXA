---
name: fuxa-image-to-hmi
description: 把一张 SCADA/电气单线图截图 100% 还原成 FUXA 组态画面（底图法 + 可动数值）。当用户给一张组态截图说"照这个做/复刻/一模一样/100% 还原"、要在 FUXA 里搭画面、或画面数值显示为 "--" 需要修绑定时使用。
---

# 图片 → FUXA 组态画面（100% 还原）

核心思路：**别重画，拿原图当底图。**

重画矢量图永远差几个像素（字体、线宽、接地符号、竖排间隔名……），底图法把"像不像"这个问题直接消掉：
原图贴上去像素级一致，只在数值位置盖一层动态文本，先把原图数字涂黑。

本项目已验证：`目标.png`(1538×822) → 74 个动态点，结构差异 **0 px**。

---

## 0. 两条路线怎么选

| 路线 | 适用 | 代价 |
|---|---|---|
| **底图法（默认）** | 只要"看着一模一样 + 数值会动" | 单个图元不能独立变色/闪烁（要动只能整体换底图） |
| 矢量重绘 | 需要断路器变色、刀闸变位、管道流动等逐图元动画 | 工作量大 3~10 倍，且细节永远有偏差 |

只有用户明确要求"设备状态要变色/要能操作"时才走矢量重绘，其余一律底图法。

---

## 1. 环境（每次先确认）

```bash
# 服务在跑？
curl -s --noproxy '*' -o /dev/null -w "%{http_code}\n" http://127.0.0.1:1881/
# 不在就启动（工程目录下）
cd F:/git/FUXA && node server/main.js &
```

- 端口 **1881**，前端 Angular，后端 Node。
- 工程存在 `server/_appdata/project.fuxap.db`（SQLite），重启不丢。
- 图片资源目录：`server/_appdata/_upload_files/`，访问路径 `/resources/<文件名>`。
- **本机有全局代理**：所有 127.0.0.1 请求必须 `curl --noproxy '*'`，Python 用
  `urllib.request.build_opener(ProxyHandler({}))`，headless 浏览器加 `--no-proxy-server`。

---

## 2. 六步流程

工具：`.workbuddy/tools/fuxa_synoptic.py`（同目录还有 `template.fuxap` / `slots.json` / `tags.json` 三个样板）

### ① 扫描数值槽位（给候选，不是终稿）

```bash
python .workbuddy/tools/fuxa_synoptic.py scan 目标.png -o slots.json --preview scan.png
```

打开 `scan.png` 看青色框：把设备编号（101、311）、范围标签（`#01-#12`）、标题等误检删掉。
一列至少 3 行、行距 15~19px 的才是真测量值。**这一步必须人工过一遍。**

### ② 给每个槽位填点名

`slots.json` 的每个 slot：

```json
{"tag": "B110_Ua", "x": 232, "y": 101,
 "box": [228, 88, 266, 103], "orig": 67.12, "pad": 0}
```

- `x` = 原图数字**左边缘**，`y` = 原图数字**基线**（= 数字 bbox 下沿 +1）
- `box` = 涂黑区域，要包住原数字、不能压到单位（KV/A/MW 是底图里的，别擦）
- 点位表里没有的就照 `设备_量` 命名：`B110_Ua`、`T101_OIL1`、`311_I`
- 明知是占位（点表里确实没有）的槽位加 `"synthetic": true`，`build` 就不再对它报警

### ③ 生成工程

```bash
python .workbuddy/tools/fuxa_synoptic.py build \
  --img 目标.png --slots slots.json --tags tags.json \
  --title "国容罗素光伏电站" --view "电站主接线" \
  -o project.fuxap --bg-name bg_clean.png --out-bg bg_clean.png
```

同时产出：涂黑数字的 `bg_clean.png` + `project.fuxap`（底图 + 74 个 `<g type="svg-ext-value">` + 74 个内部点）。

`tags.json` 是 `点名 → 初值`，初值抄自原图（这样首屏不是 0 也不是 `--`）。

点位表没覆盖到的槽位会打 `[缺点位]` 清单出来，加 `--gaps gaps.json` 存清单、
加 `--strict` 直接中止不产出（详见第 4 节）。

### ④ 推上去

```bash
python .workbuddy/tools/fuxa_synoptic.py push project.fuxap --bg bg_clean.png
```
（会先把底图拷进 `_upload_files/`，再 `POST /api/project`）

### ⑤ 截图（1:1 像素，别用首页）

```bash
python .workbuddy/tools/fuxa_synoptic.py shot --name "电站主接线" -o shot.png --size 1538x822
```

**必须走 `/view?name=<画面名>` 路由**：首页带左侧工具栏，画面会被缩放/挤出屏幕，坐标全乱；
`/view` 是纯画面，`--window-size` 给足尺寸后与原图**逐像素对齐**（0 偏移，已实测）。

### ⑥ 校验 + 校正

```bash
# 结构差异（数值区已排除）
python .workbuddy/tools/fuxa_synoptic.py diff shot.png 目标.png --slots slots.json --map d.png
# → diff >40: 0 px (0.000%)  才算过关

# 数值位置微调（dx 取中位数、dy 逐槽位）
python .workbuddy/tools/fuxa_synoptic.py calib shot.png 目标.png --slots slots.json -o slots2.json
```

`calib` 输出 `median dx=+0` 且逐槽位 dy 全 0 就收敛了。改完 slots 从 ③ 重跑一遍。

---

## 3. 三个必踩的坑（都踩过）

### 坑 1：图元 `<g>` 上没有 `type="svg-ext-value"` → 数值永远 `--`

FUXA 靠 **SVG 元素上的 `type` 属性**认控件（`editor.component.ts` 里
`svg.attributes?.type?.value?.startsWith('svg-ext')`），不是靠 `items` 里有条目。
裸 `<text id="VAL_xxx">` 完全不会注册，画面原地显示占位 `--`。

正确结构（`<g>` 的 id 与 `items` 的 key 一致，内部只放**一个** `<text>`）：

```xml
<g id="VAL_<uuid>" type="svg-ext-value">
  <text x="232" y="101" fill="#E6E6E6" stroke="#E6E6E6" font-size="11.5"
        font-family="Consolas,monospace" text-anchor="start"
        letter-spacing="-0.5" xml:space="preserve" id="TXT_<uuid>">--</text>
</g>
```

渲染时 `value.component.ts` 取 `node.children[0]` 直接改 `textContent`，
所以**子节点超过 1 个就不刷新**——别在 `<g>` 里塞第二个元素。

### 坑 2：`property.variableId` 必须等于服务端 tag.id（纯点名）

`runtime/index.js`：

```js
const tags = Object.values(event.values).filter(tag => socket.tagsClientSubscriptions.includes(tag.id));
```

FuxaServer 设备的 `tag.id` 是纯点名（`311_I`）。写成 `FUXA Server^~^311_I`
（老 demo 格式）→ `includes()` 永远 false → 一个值都不推 → 全屏 `--`。
`variableSrc` 仍填设备名 `FUXA Server`（只用于编辑器显示）。

排查手法：socket.io-client 订阅 `['311_I','FUXA Server^~^311_I']`，只会回前者。

### 坑 3：`<image>` 必须放在黑底 `<rect>` 之后

```xml
<rect x="0" y="0" width="1538" height="822" fill="#000000"/>
<image x="0" y="0" width="1538" height="822" xlink:href="/resources/bg_clean.png"
       href="/resources/bg_clean.png" preserveAspectRatio="none"/>
```

顺序反了底图整块被盖住（画面全黑）；缺 `rect` 则白底 + 白字 = 看不见字。

### 坑 4：编辑器里底图消失 / 全是 `--`

`/editor` 和 `/view` 走**两条不同的加载路径**，属性要求不一样：

| | `/view`（运行） | `/editor`（编辑） |
|---|---|---|
| 加载方式 | `innerHTML = svgcontent` | `svgEditor.setSvgString()`（svg-edit，importNode） |
| image 链接 | `href` 可用 | **只认 `xlink:href`**（属性白名单里没有 `href`） |
| 数值 | 建立 gauge 实例，实时刷新 | **不建 gauge 实例**，只显示 SVG 里的静态文本 |

所以两条都要满足：

1. `<image>` **同时写 `xlink:href` 和 `href`**，根节点加 `xmlns:xlink="http://www.w3.org/1999/xlink"`；
2. 数值文本的静态内容**写该点初值**（不是 `--`），
   这样编辑器里看着也是正常数字，运行起来被实时值覆盖。

```xml
<svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" ...>
```

编辑器里值不实时刷新是 FUXA 自身设计（editor 只 `initGaugesMap`，不实例化控件），
不是绑定坏了——想看实时值用 `/view?name=<画面名>` 或首页。

---

## 4. 发现"缺失"怎么办

先把缺失分三类，处理方式完全不同。**别急着造，先归类。**

### 类型 A：图形符号缺失（避雷器、端子、接地刀闸、特殊柜型…）

**底图法下这类缺失不存在**——符号是原图的像素，原图有就有，不需要 FUXA 元件库提供。
只有走矢量重绘才会遇到"FUXA 没有这个符号"，这时：用基础图元（`line/rect/circle/path`）手拼，
拼不出来的就局部截图当 `<image>` 贴在那个位置（混合法）。

判断口诀：**底图法缺的永远不是形状，是"会动的值"。**

### 类型 B：动态值点位缺失（图上有数字，但点表/数据库里没这个 tag）← 最常见

三选一，按优先级：

| 方案 | 何时用 | 做法 |
|---|---|---|
| **① 补点位（首选）** | 点表只是没给全 | 问用户要完整点表；或按同设备命名规律推（`T101_35_I`←`T101_35_*`），推出来的标 `inferred` 待确认 |
| **② 内部点占位** | 短时间拿不到真实点 | 造 FuxaServer 内部点，`init` 写原图快照值 → 画面看起来正常，值不会变，**必须记进缺口清单** |
| **③ 不做动态值** | 该值不重要 / 只是标识 | slots 里删掉这个槽位，**不擦黑**，让原图数字留在底图上当静态标注 |

②和③的取舍：**要"看起来对"选②，要"不骗人"选③**。交付时说清楚。

### 类型 C：控件类型缺失（要设备变色/闪烁/点击，但没有对应的 svg-ext 控件）

FUXA 现成控件就那几个：`svg-ext-value`（数值）、`svg-ext-impulse`（按钮）、`svg-ext-switch`、
`svg-ext-slider`、`svg-ext-gauge`、`svg-ext-html`、`svg-ext-img`。降级顺序：

1. **变色** → `svg-ext-value` + `ranges`（每个 range 配一个颜色，值落在区间就变色，只改文字颜色）；
2. **要整块图形变色** → `svg-ext-img`（按值切成几张图）或按状态换底图；
3. **点击跳转/操作** → `svg-ext-impulse` 叠一个透明热区在符号上方；
4. 都不行 → 明确告诉用户"这处只能做只读展示"，别硬凑。

### 铁律

- **绝不静默编造点位**。`build` 会打印 `[缺点位]` 清单，加 `--gaps gaps.json` 存下来，
  `--strict` 直接中止。有意占位的槽位在 slots 里标 `"synthetic": true`，就不会报警。
- **交付必须带缺口清单**：哪几个值是死的、哪几个值是按规律推的、哪几处只能只读。
- **宁可值不动，也别让画面空一块或显示 `--`**——视觉完整性优先，真实性靠清单交代。

---

## 5. 数值排版参数（实测，直接抄）

原图 1538×822 上的数值是**位图小字**：字高 7px、五位数宽 28px、灰度约 #E6E6E6。

| 参数 | 值 | 说明 |
|---|---|---|
| `font-size` | **11.5** | 11 号字高只有 6px，偏小；12 号宽 31px 偏大 |
| `letter-spacing` | **-0.5** | 抵消 Consolas 比原字体宽的部分，宽度正好落回 28px |
| `fill` | `#E6E6E6` | 纯白 #FFF 比原图亮一档，很扎眼 |
| `font-family` | `Consolas,monospace` | 等宽才好对齐；中文标签不用管（底图里有） |
| `fractionDigits` | **-1** | 不要写 2，否则 `37.5` 被撑成 `37.50`，和原图对不上 |

涂黑框：`y-13 .. y+2`、`x-1 .. x+文字宽+1`。少了会残留原数字下沿的碎点；
宽度按原值字符数估：`ceil(len*5.9)+2`px。

---

## 6. 交付前自检

- [ ] `diff` 排除数值区后 = **0 px**
- [ ] `calib` 的 median dx / 逐槽位 dy = **0**
- [ ] 满屏肉眼扫一遍：无重影、无单位被擦、无中文标签被盖
- [ ] 数值不是 `--`（说明 `<g type>` 和 `variableId` 都对）
- [ ] **缺口清单已出**：占位点、推断点、只读处，都向用户交代过
- [ ] 重启服务后画面还在（工程已落库）

---

## 7. 换一张新图要改什么

1. `scan` 的 `--thresh`（默认 110）：截图偏暗就调低；
2. 字号按图缩放：`font-size ≈ 图宽 / 134`，`letter-spacing` 跟着试一轮；
3. `--size` 用原图真实像素，别缩放；
4. 底图文件名可以每张图一个，`:resources` 路径会写进 SVG。

细节（fuxap 结构、绑定链路源码位置、故障表）见 `references/svg-binding.md`。

---

## 8. 白底图 / 追加画面（第二种输入形态）

前面的流程默认输入是**黑底截图**。遇到**白底 CAD 图**、或要**往现有工程里再加一张画面**时走这一节。

### 8.1 白底 → 黑底：不能整图反相

白底黑线的电气图直接贴上去整块发白，直接整图 `255-x` 又会**把绿色母线反成品红**。
正确做法是保色相反相（`tools/banqiao/make_black_bg.py`）：

| 像素类型 | 处理 | 原因 |
|---|---|---|
| 中性色（白底/黑线/灰字） | 亮度反相 `255-V` | 白→黑、黑线→白 |
| 近白（`V>205`，含截图灰边框） | 强制压成 0 | 背景要真黑，不能是深灰；顺带清掉截图边框线 |
| 彩色（母线绿等，`S≥0.2`） | **保色相乘增益** `×1.55` | 只调亮度不动色相，绿还是绿 |
| 交界（`0.10<S<0.20`） | 按 S 平滑混合 | 防文字边缘出现彩边 |

```bash
cd .workbuddy/tools/banqiao
python make_black_bg.py src.png bg_black.png   # 默认清掉右 3px / 下 2px 截图边框
```

自检：纯黑占比应 ≥0.95；`255-反相`回白底与原图平均差 <3（只差抗锯齿）。

先查色相分布再动手：只有绿/青系才安全，出现红色说明图里有告警色，得单独保留。

### 8.2 追加画面：别覆盖已有工程

`build` + `push` 是**整包覆盖**，会把工程里其它画面全部冲掉。要加画面用 `add_view.py`：

```bash
python .workbuddy/tools/banqiao/add_view.py \
  --name "板桥电站主接线" --bg bg_black.png --out backup.fuxap
# 同名画面则替换，不同名则追加；--dry 先看一眼
```

脚本做四件事：`GET /api/project` → 追加/替换同名 view → 补工程里还没有的内部点 → `POST` 整包。

**还要挂到侧栏**，否则首页点不进去（`layout.navigation.items` 里加一项，`view` 填 **view.id** 不是名字）：

```json
{"icon": "account_tree", "view": "<view.id>", "link": "", "text": "板桥电站"}
```

### 8.3 画面缩放的真相（别开 autoresize）

| 方式 | 行为 |
|---|---|
| 默认 | 按 SVG 的 width/height **1:1** 显示，超出可滚动 → 截图能逐像素对齐 |
| `autoresize` | 调 `resizeViewRev(..., 'stretch')`，**XY 分别缩放，圆会变椭圆**，别用 |
| `/view?name=` | 纯画面，无侧栏，`--window-size` 给足尺寸即 1:1 |
| `/home?viewName=` | 带侧栏，画面会被缩放；**只有 query 参数生效**，`/home/<名>` 路径参数无效 |
| 侧栏点击 | 走事件 `goToPage.emit(view.id)`，与上面两个路由无关 |

小尺寸原图（如 748×490）在大屏上会显示偏小，这是 FUXA 按原尺寸摆放的设计。
要铺满只能让用户在浏览器里 Ctrl+滚轮 / F11，或者按目标屏尺寸重做底图——
**不要为了铺满去改 profile 尺寸**，那会让坐标和底图对不上。

---

## 9. 矢量重绘路线（底图放大发糊时走这条）

用户说"糊"、"要能接真实数据"、"要清晰"，就走矢量重绘：`svgcontent` 里不放 `<image>`，
直接用 `<line>/<circle>/<rect>/<text>` 画，`items` 里挂可动图元。**好处是任意缩放不糊**。

### 9.1 整块图形随值变色：`svg-ext-gauge_semaphore`

`svg-ext-value` 只能改**文字**颜色。要让「断路器/刀闸」整块图形变色，用 semaphore：

```json
{
  "id": "BR_301", "type": "svg-ext-gauge_semaphore", "label": "HtmlSemaphore",
  "property": {
    "variable": "BR_301", "variableId": "BR_301", "variableSrc": "FUXA Server",
    "bitmask": 0,
    "ranges": [
      {"type": 1, "min": 0,   "max": 0.5, "color": "#00E676", "text": "", "fractionDigits": -1},
      {"type": 1, "min": 0.5, "max": 2,   "color": "#FF3B30", "text": "", "fractionDigits": -1}
    ],
    "events": [{"type": "click", "action": "onToggleValue", "actparam": "", "actoptions": {}}]
  }
}
```

配套 SVG：

```xml
<g id="BR_301" type="svg-ext-gauge_semaphore">
  <rect x="..." y="..." width="..." height="..." fill="#00853F" stroke="#D8E8DC" fill-opacity="0.72"/>
</g>
```

- `<g>` 必须带 `type="svg-ext-gauge_semaphore"`，**第一个子元素的 `fill` 就是被改写的属性**。
- `stroke` 不会被改，所以边框色固定写浅色即可（这样空心矩形还有轮廓）。
- 数量：`gauges.component.ts` 里已注册 semaphore，`GaugeWithEvents` 也包含它，无需改源码。

### 9.2 ★ 事件 `type` / `action` 必须存「枚举键名」，不是枚举值（踩了一整轮）

这是本次最贵的坑：事件存对了但点击**毫无反应**，也不报错。

```jsonc
// ❌ 错的：点击事件绑不上，getBindMouseEvent 返回空数组
"events": [{"type": "shapes.event-click", "action": "shapes.event-ontogglevalue"}]
// ✅ 对的
"events": [{"type": "click", "action": "onToggleValue"}]
```

源码依据（别改代码，照着存就行）：

| 位置 | 逻辑 |
|---|---|
| `gauge-base.component.ts:49` `getEvents` | `Object.keys(GaugeEventType).indexOf(ev.type) === Object.values(GaugeEventType).indexOf(type)` |
| `fuxa-view.component.ts:590` `runEvents` | `Object.keys(GaugeEventActionType).indexOf(events[i].action)` |
| `flex-event.component.html:11,20` | 下拉框 `[value]="ev.key"` / `[value]="type.key"` —— 编辑器自己存的就是键名 |
| `Utils.getEnumKey()` | `Object.keys(e).find(k => e[k] === v)` → 返回键名 |

因为 `indexOf` 一边用 keys 一边用 values，只有存**键名**时两侧索引才对得齐。
存枚举值 → `indexOf` 返回 -1 → 所有 `if` 分支都不命中 → 点击静默失效。

常用对照：
- 事件类型：`click` / `dblclick` / `mousedown` / `mouseup` / `mouseover` / `mouseout` / `enter` / `select`
- 动作：`onSetValue` / `onToggleValue` / `onpage` / `onwindow` / `ondialog` / `onrunscript` / `onViewToPanel`

`onToggleValue` 若 `actoptions.variable` 为空，会回退用图元自身的 `property.variableId`，
所以**状态图元自带点击切换不用额外配动作参数**。

### 9.3 点位被点成 1 了怎么复位

运行期写过的值不回落到 `init`。重推工程后要显式复位：

```bash
python push_vector.py --name "画面名" --reset   # 把已有点位的 init 强制改回生成值
```

若服务已在内存里持旧值，还要重启服务（`cd server && node main.js`）让它重新 load。

### 9.4 矢量重绘的校对方法（别靠眼睛）

肉眼在缩略图上判断"母线画短了"会误判。用像素量：

```python
# 长横线
for y in range(H):
    xs = np.where(dark[y])[0]; ...   # 找跨度 >80 的连续段 → 得到母线真实 x 范围
# 文字框
bb(img, x0,x1,y0,y1)                  # 原图取 <200，黑底截图取 >60
# 最差区块（32px 网格 IoU）→ 直接定位漏画/错位的地方
```

黑底截图取墨是 `B > 60`（亮=有内容），白底原图是 `A < 200`（暗=有内容），**不要搞反**。
线宽 1px vs 2.2px 会让整行区块假报警，看"原=X 矢量=0"那种才是真漏画。
