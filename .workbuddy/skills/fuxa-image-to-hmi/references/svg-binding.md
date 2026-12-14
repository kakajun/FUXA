# FUXA 图元绑定链路与故障表

> 对应版本：FUXA 1.3.5（Angular 18 + Node）
> 项目：`F:/git/FUXA`

## 1. 工程数据形状

`GET/POST /api/project` 收发的是整包 JSON：

```
{
  "version": {"version":"1.00","name":"画面名","charts":[],"recipes":[],"ar":{...},"server":{...}},
  "name": "画面名",
  "devices": { "0": {"id":"0","name":"FUXA Server","type":"FuxaServer","property":{},
                     "enabled":true,"tags":{ "<tagId>": {...} },"polling":0} },
  "hmi": { "views": [ { "id","name","profile":{"width","height","bkcolor"},
                        "items": { "<itemId>": {...} },
                        "variables": {},
                        "svgcontent": "<svg .../>" } ],
           "layout": null },
  "charts": [], "recipes": [], "ar": {...}, "server": {...}
}
```

- `view.items` 是**字典**（不是数组），key = SVG 里那个 `<g>` 的 id。
- `view.svgcontent` 是整段 SVG 字符串，用 `innerHTML` 注入，不带 `<svg>` 外的任何东西。
- `devices['0']` 是内部点设备 FuxaServer，标签 `{id,name,type:'number',init:<初值>}`。
  带 `init` 的标签在客户端订阅时就会推初值，首屏不空。

## 2. 值图元（svg-ext-value）

```json
"VAL_<uuid>": {
  "id": "VAL_<uuid>",
  "type": "svg-ext-value",
  "name": "311_I",
  "label": "Value",
  "property": {
    "events": [], "variable": "311_I", "variableId": "311_I",
    "variableSrc": "FUXA Server",
    "alarmId": "", "alarmSrc": "", "alarm": "", "alarmColor": "",
    "ranges": [{"type": 1, "text": "", "fractionDigits": -1}]
  }
}
```

- `text` 是单位后缀（本项目单位都在底图里，留空）。
- `fractionDigits`：`-1` 或省略 = 不强制小数位；`0..n` = `toFixed(n)`。

## 3. 注册与刷新源码位置

| 环节 | 位置 | 关键逻辑 |
|---|---|---|
| 识别控件 | `client/src/app/editor/editor.component.ts:314` | 元素 `attributes.type` 以 `svg-ext` 开头 |
| 值控件定义 | `client/src/app/gauges/controls/value/value.component.ts` | `TypeTag='svg-ext-value'` |
| 写入文本 | 同上 `processValue` | `node.children.length<=1` → `children[0].textContent = val (+unit)` |
| 服务端过滤 | `server/runtime/index.js:604` | `socket.tagsClientSubscriptions.includes(tag.id)` |

`server/_appdata/mysettings.json` 里 `broadcastAll:false` → 服务端只推**客户端订阅过的** tag，
所以 `variableId` 拼错一点就静默失效，前端只显示 `--`，控制台不报错。

## 4. 故障表

| 现象 | 原因 | 处理 |
|---|---|---|
| 全屏 `--` | `<g>` 缺 `type="svg-ext-value"` | 补属性（不用重启，重新上传即生效） |
| 单个 `--` | `variableId` 在 devices.tags 里不存在 | 脚本校验 `variableId in tags` |
| 全部 `--` + 控制台无错 | `variableId` 带 `^~^` 前缀 | 改成纯点名 |
| 文字不刷新但初值在 | `<g>` 里塞了多个子节点 | 只保留一个 `<text>` |
| 底图不显示 | `<image>` 在 `<rect fill=#000>` 之前 | 调换顺序 |
| **编辑器里底图消失，只剩浮空的 `--`** | `<image>` 只有 `href`；svg-edit 的属性白名单只收 `xlink:href` | 两个属性都写 + 根节点加 `xmlns:xlink` |
| **编辑器里所有值都是 `--`（运行时正常）** | 编辑器不实例化 gauge，只显示 SVG 静态文本 | 静态文本写点初值，别写 `--` |
| 白底看不见字 | 缺黑底 `rect` | 补 `rect` |
| 数值 `37.50` 而原图 `37.5` | `fractionDigits: 2` | 改 `-1` |
| 截图坐标全错 | 用了首页 `/` 而不是 `/view` | 改 `?name=<画面名>` |
| `curl` 连不上 1881 | 全局代理 | `--noproxy '*'` |
| **点击图元无任何反应（不报错）** | `events[].type/action` 存了枚举值（`shapes.event-click`）而非键名 | 改成 `type:"click"`、`action:"onToggleValue"`，见 SKILL.md 9.2 |
| **semaphore 整块不变色** | `<g>` 缺 `type="svg-ext-gauge_semaphore"`，或第一个子元素没有 `fill` | 补 type；子元素用 `fill`（`stroke` 不会被改写） |
| **整块图形被点成 1 后回不去** | 运行期值不回落 `init`，服务内存里还是 1 | `push_vector.py --reset` + 重启服务 |
| 脚本订阅收不到值 | socket 订阅发了裸数组 | 发 `{tagsId:[...], sendLastValue:true}` |

## 5. 常用调试片段

```bash
# 整包取下来看
curl -s --noproxy '*' http://127.0.0.1:1881/api/project > cur.json

# 校验：图元 id 是否都在 SVG 里 / 变量是否都有 tag
python - <<'EOF'
import json
d=json.load(open('cur.json',encoding='utf-8'))
v=d['hmi']['views'][0]; tags=d['devices']['0']['tags']
print('items',len(v['items']),'svg',len(v['svgcontent']))
print('missing in svg',[k for k in v['items'] if 'id="%s"'%k not in v['svgcontent']])
print('missing tag',[it['property']['variableId'] for it in v['items'].values()
                     if it['property']['variableId'] not in tags])
EOF
```

改单点值（验证刷新链路是否通）：`devices.tags['311_I'].init` 改个数 → 整包 POST → 看画面变不变。
