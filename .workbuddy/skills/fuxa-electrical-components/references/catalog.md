# 电气器件目录（FUXA 1.3.5 本机）

## A. Electrical 小部件（`server/_widgets/Electrical/`，24 个）

静态 SVG，40×40 `viewBox`，浅灰描边，深色画布上清晰。路径统一为
`/_widgets/Electrical/<文件名>.svg`。

| 分类 | 文件 | 用途 |
|---|---|---|
| 开关 | `breaker-closed.svg` | 断路器，合闸 |
| 开关 | `breaker-open.svg` | 断路器，分闸 |
| 开关 | `disconnector-closed.svg` | 隔离开关，合闸 |
| 开关 | `disconnector-open.svg` | 隔离开关，分闸 |
| 开关 | `earth-switch-closed.svg` | 接地刀闸，合 |
| 开关 | `earth-switch-open.svg` | 接地刀闸，分 |
| 开关 | `load-switch.svg` | 负荷开关 |
| 保护 | `fuse.svg` | 熔断器 |
| 保护 | `arrester.svg` | 避雷器 |
| 变压器 | `transformer.svg` | 双绕组变压器 |
| 变压器 | `transformer-3w.svg` | 三绕组变压器 |
| 变压器 | `transformer-tap.svg` | 有载调压变压器 |
| 互感器 | `ct.svg` | 电流互感器 |
| 互感器 | `pt.svg` | 电压互感器 |
| 母线 | `busbar.svg` | 母线/汇流排 |
| 母线 | `bus-section.svg` | 母联/分段 |
| 电缆 | `cable-terminal.svg` | 电缆终端 |
| 无功 | `reactor.svg` | 电抗器 |
| 无功 | `capacitor.svg` | 电容器 |
| 电机 | `motor.svg` | 电动机（M） |
| 电机 | `generator.svg` | 发电机（G） |
| 接地 | `earth.svg` | 接地符号 |
| 指示 | `power-arrow.svg` | 潮流方向箭头 |
| 屏柜 | `panel-cabinet.svg` | 开关柜/保护屏 |

**局限**：这些是静态符号，**不随点位变化**。需要分合/变色时改用下面的动态函数。

## A2. PV-光伏 小部件（`server/_widgets/PV-光伏/`，50 个）

依据《建筑光储直柔系统设计及安装标准图集-2024》（川 2024G169-TY）图例页绘制，
**国标「矩形框 + 代号」画法**，40×40 `viewBox`，浅灰描边。文件名保留图集代号前缀。
生成器：`.workbuddy/tools/gen_pv_widgets.py`。路径 `/_widgets/PV-光伏/<文件名>.svg`。

| 分类 | 代号 → 文件 | 名称 |
|---|---|---|
| 发电汇流 | `PV-pv-module` `pv-string` `pv-array` | 光伏组件 / 组串 / 子方阵 |
| 发电汇流 | `HLX-combiner-box` `combiner-box-negative` `combiner-ct` | 汇流箱 / 负汇流箱 / 汇流箱 CT |
| 储能（图例） | `SB-battery-pack` | 储能电池组 |
| 变换器 | `PVC-dcdc-pv` `BPC-dcdc-unidir` `GIC-acdc-bidir` `PCS-acdc-unidir` `ESC-dcdc-ess` `BVC-dcdc-bidir` | 单向/双向 DC-DC、AC-DC 隔离型变换器 |
| 逆变器 | `inverter-central` `inverter-string` `pv-integrated-inverter` | 集中式 / 组串式 / 一体式光伏接入机 |
| 开关保护 | `QA-ac-breaker` `QD-dc-breaker` `QR-dc-rcd-breaker` `QS-dc-isolator` `TST-transfer-switch` | 交直流断路器、剩余电流断路器、隔离开关、电子切换 |
| 开关保护 | `SPD-dc-surge-protector` `IMD-insulation-monitor` `RCM-residual-current-1` `RCMn-residual-current-n` `MP-micro-protection-1` `MPn-micro-protection-n` | 浪涌 / 绝缘监测 / 剩余电流 / 微机保护 |
| 计量传感 | `Ad1-dc-meter-unidir` `Ad2-dc-meter-bidir` `ac-meter` `HOE-hall-sensor` `FL-shunt` `PT-temp-probe` `CTZ-residual-ct` `HCT-arc-detector` `IDT-smart-terminal` | 电表 / 霍尔 / 分流器 / 温度 / 剩余电流 / 电弧 / 终端 |
| 系统图特有 | `anti-reverse-diode` `power-protection-controller` `pv-ocp` `pv-array-ocp` | 防反二极管 / 电源保护控制 / 过电流保护 |
| 配电 | `dc-bus` `dc-cable` `grid-tie-cabinet` `box-transformer` `grid-10kv` `dc-load` `ac-load` | 直流母线 / 电缆 / 并网柜 / 箱变 / 电网 / 负载 |
| 辅件 | `tracker` `irradiance-sensor` `JB-joint-clamp` | 跟踪支架 / 辐照仪 / 并沟线夹 |

**用途**：光伏 / 光储直柔项目的静态一次图。要随点位变化时走 C 类动态函数（本批尚未动态化）。

## B. 内置形状库（`client/src/assets/lib/svgeditor/shapes/img/`，154 个）

FUXA 自带，编辑器「图形 / 动画 / 过程工程」面板里拖用。以 P&ID 为主，少量可借用于电气：

- 基础几何：`shape-rectangle` `shape-circle` `shape-circlehalf` `shape-circleindi` `shape-cloud` `shape-cone` `shape-cross` `shape-cylinder` `shape-delay` `shape-diamond` `shape-display` `shape-docu` `shape-doublearrow` `shape-drop` `shape-halfcircle` `shape-heart` `shape-looplimit` `shape-nosymbol` `shape-octagon` `shape-offpage` `shape-or` `shape-or2` `shape-parallelogram` `shape-pentagon` `shape-poval` `shape-radiuskorner` `shape-rectindi` `shape-star4` `shape-switch` `shape-tape` `shape-tee` `shape-ticket` `shape-trape` `shape-triangle` `shape-vor` `shape-arrow`
- 阀门管件：`valve-ax` `valve-bx` `valve-cx` `fitting1`…`fitting13` `pipi1`…`pipi7` `nozzle` `nozzle2`
- 泵/风机/压缩机：`pumpcentri1/2` `pumpfeed` `pumpgear/2` `pumphidra` `pumphorizo` `pumpjet` `pumpperis` `pumpscreew/2` `pumpturbi` `pumpvacuum` `pumpblower` `compair` `compdiaph` `compejector` `compreci/2` `compring/2` `comprotary/2` `compscrew` `compsilence` `compturbo` `compressor-fan/piston/void`
- 容器/换热：`tank1`…`tank9` `exchanger1`…`exchanger9` `exchanger-filter/heat/tube` `filter2/3` `drier1`…`drier5` `centrifuge1`…`4` `centrifugal/1` `crusher1`…`7` `feeder/2/3` `misc1`…`misc8` `motor-simb` `webcam`
- 动画：`anim-eli` `anim-piston`

形状定义分别在 `my-shapes.js`（组名 `editor.shape`）、`ape-shapes.js`（`editor.animated`）、
`proc-shapes.js`（`editor.processeng`）。另有 `proc-comp-shapes.js` / `proc-pumps-shapes.js` 未被
`shapes.js` 的 `shapesToLoad` 加载，默认不出现在面板里。

## C. 动态器件函数（`.workbuddy/tools/banqiao/gen_vector.py`）

用于「随点位分合 / 变色」的真实数据画面。全部走 `svg-ext-gauge_semaphore` 或 `_sem()` 绑定。

| 函数 | 签名 | 行为 |
|---|---|---|
| `breaker` | `(gid, var, cx, cy, w=6.5, h=10.5)` | 分合变色，红/绿 |
| `disconnector` | `(gid, var, cx, cy, ln=9.5, ang=-38, thick=1.6)` | 点击切换分合 |
| `ground_switch` | `(gid, var, cx, cy, side='left', ln=13)` | 接地刀闸，灰/黄 |
| `transformer` | `(cx, cy1, cy2, r1=15.5, r2=14.5, c1=GREEN, c2=INK)` | 双绕组，静态 |
| `generator` | `(cx, cy, r=17)` | 发电机，静态 |
| `ct` / `diamond` | `(cx, cy, r=4, color=CYAN)` | 电流互感器/节点标记 |
| `arrow` | `(x, y, d='up', size=4)` | 潮流方向箭头 |
| `_sem` | `(gid, var, inner, init=0, label='', ranges=None)` | 通用绑定骨架，新器件照抄 |

**颜色约定**（与板桥电站画面一致）：母线绿 `#00853F` / `#00A651`，线条墨色，强调青色，
分合红 `#FF0000` / 绿 `#00CC00`。

## 选型速查

| 场景 | 用什么 |
|---|---|
| 复刻一张电气截图 | 底图法 + `fuxa-image-to-hmi` skill，符号只做叠加 |
| 静态一次系统图，接点位只显示数值 | A 类小部件拖入即可 |
| 光伏 / 光储直柔项目 | A2 类 PV-光伏 50 个（图集画法，含逆变器/PCS/保护/计量） |
| 开关要能点、能变色 | C 类 `breaker` / `disconnector` / `ground_switch` |
| 整幅矢量图要随值联动 | C 类函数 + `push_vector.py --name <画面名> --reset` |
| 器件库里没有 | 扩展 `gen_electrical_widgets.py` / `gen_pv_widgets.py`（静态）或 `gen_vector.py`（动态），**不要临场手画** |
