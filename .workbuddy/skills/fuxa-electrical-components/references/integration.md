# 把电气器件接进 FUXA（命令与坑）

## 环境

- 服务：`cd F:/git/FUXA/server && node main.js`（**必须从 server/ 起**，否则读写根目录空 `_appdata`）
- 端口 1881；本机全局代理，所有本地请求 `--noproxy '*'` / 空 ProxyHandler
- 工程库：`server/_appdata/project.fuxap.db`
- 电气小部件：`server/_widgets/Electrical/*.svg`，对外 `/_widgets/Electrical/<名>.svg`

## 小部件接入

1. 编辑器左侧 **小部件 → Electrical** 展开，拖 SVG 到画布（静态符号）；
2. 或在 `svgcontent` 里手写 `<image xlink:href="/_widgets/Electrical/breaker-closed.svg" .../>`；
   **只认 `xlink:href`**，写 `href` 会被 svg-edit 白名单过滤掉；
3. `<image>` 必须放在黑底 `<rect>` **之后**，否则底图把符号盖掉；
4. 新增/修改 SVG 后，目录是运行时扫描的，**刷新浏览器即可**，不用重启服务。

验证接口：

```bash
curl -s --noproxy '*' http://127.0.0.1:1881/api/resources/widgets | python -m json.tool | head -20
```

## 动态器件接入

用 `.workbuddy/tools/banqiao/gen_vector.py` 的函数生成 `vector.svg` + `vector_items.json`，再推画面：

```bash
cd F:/git/FUXA
python .workbuddy/tools/banqiao/push_vector.py --name "<画面名>" --reset
```

`--reset` 让点位回到 `init`，否则运行期被点过的值不会回落。必要时重启服务让它重新 load。

### 绑定三铁律（踩过坑）

1. **事件存枚举键名**：`{"type":"click","action":"onToggleValue"}`。
   存 `shapes.event-click` / `shapes.event-ontogglevalue` → 前端索引比不上 → 点击静默失效，不报错。
2. **`property.variableId` = 服务端 `tag.id`（纯点名）**，`variableSrc` 才是 `FUXA Server`。
3. **整块随值变色用 `svg-ext-gauge_semaphore`**：`<g type="svg-ext-gauge_semaphore">` 的**第一个子元素 fill**
   会被改写，`stroke` 不改。`<g>` 必须带 `type` 属性。

## 加画面 / 改画面

- `fuxa_synoptic.py` 的 `build`+`push` 是**整包覆盖**，会冲掉其它画面；
- 加画面走 `add_view.py`，改单个矢量画面走 `push_vector.py --name <名>`；
- 服务被强杀但库里有数据时：`python .workbuddy/tools/banqiao/restore_from_db.py`。

## 截图校验

```bash
python .workbuddy/tools/fuxa_synoptic.py shot --name "<画面名>" -o out.png --size 748x490
```

- 只用 `/view?name=<画面名>`：`/home?viewName=` 带侧栏会缩放，`/home/<名>` 路径参数无效；
- 别靠眼睛量对齐：白底取墨 `A<200`，黑底截图取墨 `B>60`；按 32px 网格算 IoU，量文字 bbox；
- `autoresize` 用 `stretch` 会把圆拉成椭圆，电气图别开。

## 版本管理

- 电气 SVG 已纳入 git（`.gitignore` 里 `server/_widgets/*` + `!server/_widgets/Electrical/`）；
- 但 `.workbuddy/` 整个被忽略，skill 和工具脚本是本地工作区，不同步到远端；
- 不建手工备份：对比用 `git diff`，回滚用 `git checkout -- <file>`。
