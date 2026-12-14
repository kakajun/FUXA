# AGENTS.md — 本机 FUXA 工作区操作须知

> 本仓库 = 上游 FUXA 1.3.5（frangoteam/FUXA）+ 本地组态画面工作区。
> 详细方法论见 `.workbuddy/skills/fuxa-image-to-hmi/SKILL.md`，本文只记**每次动手都会踩的运营坑**。

---

## 1. 启动 / 重启服务

```bash
cd F:/git/FUXA/server && node main.js
```

**必须从 `server/` 目录启动。** 这是本仓库最容易踩的坑：

- 服务里 `workDir = path.resolve(process.cwd(), '_appdata')`，**取决于启动时的工作目录**。
- 从仓库根 `F:/git/FUXA` 启动 → 读写 `F:/git/FUXA/_appdata/`（一个空库）→
  表现为「工程突然全空、`views: []`」，**不是被强杀搞坏的**，别再往那个方向查。
- 根目录下那个 `_appdata/` 是误启动留下的空壳，真正在用的是 `server/_appdata/`。

端口 **1881**；工程落库 `server/_appdata/project.fuxap.db`（SQLite 分表：`general / views / devices / …`）；
图片资源放 `server/_appdata/_upload_files/`，对外 `/resources/<文件名>`。

重启时不要用「`taskkill` + 结尾 `&`」的写法。直接前台起、或交给受管的后台任务。
旧进程被结束会让对应的后台任务报一次「exit code 1」——那是**正常收尾**，不是服务坏了，
判断服务死活只看端口和 HTTP，不看那个退出码。

健康检查：

```bash
curl -s --noproxy '*' -o /dev/null -w "%{http_code}\n" http://127.0.0.1:1881/
```

## 2. 本机全局代理

所有本地请求必须显式绕开代理，否则连不上 127.0.0.1：

- curl → `--noproxy '*'`
- 浏览器 headless → `--no-proxy-server`
- Python → `urllib.request.build_opener(urllib.request.ProxyHandler({}))`

## 3. 画面路由（截图/调试用哪个）

| 路径 | 行为 |
|---|---|
| `/view?name=<画面名>` | 纯画面、无侧栏，1:1 像素，**截图校验只用这个** |
| `/home?viewName=<画面名>` | 带侧栏，画面会被缩放；**只有 query 参数生效**，`/home/<名>` 无效 |
| `/editor` | 走 svg-edit，与 `/view` 是两条加载路径，表现可能不同 |

侧栏点击走事件 `goToPage.emit(view.id)`，`layout.navigation.items[].view` 要填 **view.id**。
`autoresize` 用 `stretch` 会把圆拉成椭圆，电气图别开。

## 4. 两条做画面的路线

1. **底图法**（默认）：原图当 `<image>` 底图、数字涂黑、上面盖动态文本。
   `<image>` 必须在黑底 `<rect>` 之后；编辑器里只认 `xlink:href`（写 `href` 会被白名单过滤，底图消失）。
2. **矢量重绘**：用户嫌糊 / 要能缩放 / 要接真实数据时走这条，`svgcontent` 里不放底图。
   整块图形随值变色用 `svg-ext-gauge_semaphore`，`<g>` 必须带 `type` 且第一个子元素是 `fill`。

## 5. ★ 事件必须存「枚举键名」，不是枚举值

这是最贵的一个坑：存错时**点击完全没反应，也不报错**。

```jsonc
// ❌ 错的：getBindMouseEvent 返回空数组，压根不绑 handler
"events": [{"type": "shapes.event-click", "action": "shapes.event-ontogglevalue"}]
// ✅ 对的
"events": [{"type": "click", "action": "onToggleValue"}]
```

原因：前端用 `Object.keys(枚举).indexOf(ev.type)` 去比 `Object.values(枚举).indexOf(type)`，
只有存**键名**两侧索引才对得齐；存值 → `indexOf = -1` → 所有分支不命中 → 静默失效。

## 6. 写工程的方式

- `fuxa_synoptic.py` 的 `build` + `push` 是**整包覆盖**，会冲掉工程里其它画面。
- 加画面 / 改单画面必须走 GET→修改→POST：`add_view.py`（底图法）、
  `push_vector.py --name <画面名>`（矢量法）。
- 运行期被点过的值不回落到 `init`，复权重推要 `push_vector.py --reset`，
  必要时重启服务让它重新 load。
- 服务被强制结束后内存丢失但库里有数据时，用 `banqiao/restore_from_db.py` 从 db 重建。

## 7. 校验别靠眼睛

缩略图上目测判断「这条线画短了」会误判（实际量过：原图 169..448 vs 我 168..448，完全一致）。
用像素量：

- 白底原图取墨：`A < 200`；黑底截图取墨：`B > 60`（**别搞反**）
- 找长横线：逐行找跨度 >80 的连续段
- 定位漏画/错位：按 32px 网格算 IoU，看「原=X 矢量=0」那种
- 文字：直接量 bbox 比左右边界与基线

线宽 1px vs 2.2px 会让整行区块假报警，属噪声。

## 8. 本仓库的工程约定

- **不建手工备份**：一律用 git。原地改原文件，不要 `_bak_YYYYMMDD_*`、不要 `.bak`。
  对比用 `git diff`，回滚 `git checkout -- <file>`，看历史 `git log -p` / `git show`。
- `.workbuddy/` 与 `AGENTS.md` 已被 `.gitignore` 忽略，是本地工作区，不算上游改动。
- 组态相关产出统一放 `.workbuddy/tools/`，方法论放 `.workbuddy/skills/fuxa-image-to-hmi/`。

## 9. 常用命令速查

```bash
# 看当前工程（画面名 / 尺寸 / 图元数 / 点位）
python -c "
import json,urllib.request
op=urllib.request.build_opener(urllib.request.ProxyHandler({}))
d=json.load(op.open('http://127.0.0.1:1881/api/project'))
print([(v['name'],v['profile']['width'],v['profile']['height'],len(v['items'])) for v in d['hmi']['views']])
"

# 1:1 截某画面
python .workbuddy/tools/fuxa_synoptic.py shot --name "<画面名>" -o out.png --size 748x490

# 矢量画面重推（带点位复位）
python .workbuddy/tools/banqiao/push_vector.py --name "<画面名>" --reset
```
