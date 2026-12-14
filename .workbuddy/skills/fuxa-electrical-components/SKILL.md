---
name: fuxa-electrical-components
description: 在 FUXA 里做电气单线图、配电室/变电站画面、开关柜或电机回路时，按器件目录选型并复用现成 SVG 符号与动态控件，避免手画。触发场景：画断路器/隔离开关/接地刀闸/变压器/CT/PT/母线/电抗器/电容器/电机/发电机等电气元件，问"有没有现成的电气符号"、"这个器件怎么画"、"批量下载电气小部件"，或需要把电气符号接点位做分合/变色。
agent_created: true
---

# FUXA 电气器件选型与复用

## 概述

FUXA 本体只有过程流程（P&ID）图形，没有电气图库。本 skill 提供一条**先查现成、再决定扩展、最后才动手画**的路径：

1. `server/_widgets/Electrical/` —— 24 个电气单线图符号 SVG，在小部件面板可直接拖用；
2. `server/_widgets/PV-光伏/` —— 50 个光伏/光储直柔符号（图集国标画法，含逆变器/变换器/保护/计量）；
3. `client/src/assets/lib/svgeditor/shapes/img/` —— 154 个内置形状图标，覆盖部分通用元件；
3. `.workbuddy/tools/banqiao/gen_vector.py` —— 已验证的**动态**电气器件生成函数（带点位绑定、分合/变色）；
4. `.workbuddy/tools/fuxa_synoptic.py` / `add_view.py` / `push_vector.py` —— 把器件落进画面的工具。

电气器件**优先复用上述资源，不要重新手画 SVG**。手工画会踩 FUXA 的事件枚举、`xlink:href` 白名单、`<g type>` 首子元素 fill 等坑（见本仓 `AGENTS.md`）。

## 决策流程

```
需求：画面里要一个电气器件
├─ 只是静态符号（不随值变化）？
│   ├─ 是 → 查 references/catalog.md 的「Electrical 小部件」/「PV-光伏 小部件」表
│   │       ├─ 命中 → 从 小部件 → Electrical / PV-光伏 拖到画面；或用 <image xlink:href="/_widgets/<组>/<名>.svg">
│   │       └─ 未命中 → 查「内置形状库」表（154 图标）
│   └─ 否 → 随点位分合 / 变色 / 走事件？
│       ├─ 是 → 查 references/catalog.md 的「动态器件函数」表
│       │       ├─ 命中 → 直接调用 gen_vector.py 里的函数，或 push_vector.py 推送
│       │       └─ 未命中 → 按同文件里的 `_sem()` 模式扩展，照抄 breaker/disconnector 的绑定写法
│       └─ 否 → 说明具体器件，先确认是不是 FUXA 已有控件（gauge / semaphore / pipe）能替代
```

## 使用方式（三种落图途径）

### 1. 小部件（静态符号，最快）

编辑器左侧 **小部件 → Electrical / PV-光伏** 展开，直接拖 SVG 到画布。

- 数据源：`/api/resources/widgets` 扫描 `server/_widgets/<分组名>/*.svg`；
- 目录被 `.gitignore` 忽略，但 `Electrical/` 与 `PV-光伏/` 已加白名单纳入版本管理；
- 换机器/重装后若分组消失：从 git 恢复目录，或跑 `gen_electrical_widgets.py` / `gen_pv_widgets.py` 重新生成；
- 批量导出：把该目录打包 zip 即可，用户不需要逐个点下载。

### 2. 工具函数（动态器件，推荐用于真实数据）

参考 `.workbuddy/tools/banqiao/gen_vector.py`：

- `breaker(gid, var, cx, cy, w, h)` —— 断路器，`svg-ext-gauge_semaphore` 随值红/绿；
- `disconnector(gid, var, cx, cy, ln, ang, thick)` —— 隔离开关，点击切换；
- `ground_switch(gid, var, cx, cy, side, ln)` —— 接地刀闸，含接地箭头；
- `transformer(cx, cy1, cy2, r1, r2, c1, c2)` —— 双绕组变压器；
- `generator(cx, cy, r)` / `ct(cx, cy, r, color)` / `diamond(...)` / `arrow(x, y, d, size)`；
- 所有可点击器件走 `_sem()`：`{"type":"click","action":"onToggleValue"}`。

**事件 type/action 必须存枚举键名**，存 `shapes.event-click` / `shapes.event-ontogglevalue` 会静默失效。

### 3. 底图法叠符号

已有电气截图要复刻时，走 `.workbuddy/skills/fuxa-image-to-hmi/SKILL.md`：
原图当 `<image>` 底图、数字涂黑、上面盖动态文本/符号。`<image>` 必须在黑底 `<rect>` 之后，
且编辑器只认 `xlink:href`（写 `href` 会被白名单过滤掉）。

## 扩展器件

缺失器件时**不要临场画一个**：

1. 在 `references/catalog.md` 确认确实没有（含内置形状库和动态函数）；
2. 电气一次符号在 `gen_electrical_widgets.py` 按 `save(name, body)` 追加；光伏/光储直柔符号在 `gen_pv_widgets.py` 按 `save(name, label, kind)` 追加（图集框+代号画法）；均保持 `viewBox="0 0 40 40"`、浅灰描边；
3. 重跑脚本 → 刷新编辑器（小部件目录是运行时扫描的，无需重启服务）；
4. 若是动态器件，在 `gen_vector.py` 里照 `_sem()` + `svg-ext-gauge_semaphore` 模式写，并补进画面后截图验证。

## 资源

- `references/catalog.md` —— 完整器件目录（Electrical 24 + PV-光伏 50 + 内置形状库 + 动态函数）与选型对照；
- `references/integration.md` —— 把器件接点位、推画面、截图的命令与坑；
- `../../tools/gen_electrical_widgets.py` —— 电气一次符号生成脚本（相对本 skill 目录）；
- `../../tools/gen_pv_widgets.py` —— 光伏/光储直柔符号生成脚本（图集画法）。
