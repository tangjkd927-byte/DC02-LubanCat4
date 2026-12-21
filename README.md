# VL-02 · USB CAMERA GATEWAY

双路 USB 摄像头转以太网，**C5N 结构 / UV08 白墨标识**。右侧按顺序保留 CRT 公司图标和白框、USB CAMERA GATEWAY、VL-02。前面板有两个 USB 插座和五个指示灯窗，后面板为电源与网络混合座和按键。

[下载完整资料 ZIP](release/VL02-C5N-UV08-完整资料.zip) · [CNC 加工包 ZIP](release/VL02-C5N-UV08/03-CNC/VL02-C5N-UV08-CNC.zip) · [UV 图纸包 ZIP](release/VL02-C5N-UV08/VL02-UV08-UV图纸.zip) · [整机效果图 PDF](release/VL02-C5N-UV08/02-Views/VL02-UV08-整机效果图.pdf)

![VL-02 右侧与前端外观](release/VL02-C5N-UV08/02-Views/VL02-UV08-overview.png)

[前视角](release/VL02-C5N-UV08/02-Views/VL02-UV08-front.png) · [后视角](release/VL02-C5N-UV08/02-Views/VL02-UV08-rear.png) · [右侧正视](release/VL02-C5N-UV08/02-Views/VL02-UV08-side.png)

## UV08 印刷工程图

底壳前、后、右三面印单色白墨。右侧图文总宽 138 mm，左右各留 15 mm，中心线距底边 20 mm。图文已经转曲，按 1∶1 印刷，仅实填 `UV_WHITE` 封闭轮廓，字内孔露底。参考图层不印。

[三页定位图 PDF](release/VL02-C5N-UV08/01-UV08/VL02-UV08-Drawings.pdf) · [三面合图 DXF](release/VL02-C5N-UV08/01-UV08/VL02-UV08-FRS.dxf) · [三面合图 DWG](release/VL02-C5N-UV08/01-UV08/VL02-UV08-FRS.dwg) · [分面图纸](release/VL02-C5N-UV08/01-UV08/Separate)

## CNC 试制文件

[分件上传说明](manufacturing/VL02-C5N-UV08/00-上传说明.txt) · [浏览全部零件](manufacturing/VL02-C5N-UV08)

每台各 1 件。每件单独上传 STP 和对应的 PDF，DWG 供编辑或备用。底壳追加一份 UV 三面合图，DXF 与 DWG 二选一。机械图号沿用 DC02-C5N，螺纹与公差以各零件图为准。

| 零件 | STP | 单页工程图 | 表面处理 |
| --- | --- | --- | --- |
| 底壳 | [Hull](manufacturing/VL02-C5N-UV08/01-Hull/DC02-C5N-Hull.stp) | [PDF](manufacturing/VL02-C5N-UV08/01-Hull/DC02-C5N-Hull.pdf) · [DWG](manufacturing/VL02-C5N-UV08/01-Hull/DC02-C5N-Hull.dwg) | 喷砂、哑黑普通阳极氧化、封孔后印白墨 |
| 分体散热上盖 | [Lid](manufacturing/VL02-C5N-UV08/02-Lid/DC02-C5N-Lid.stp) | [PDF](manufacturing/VL02-C5N-UV08/02-Lid/DC02-C5N-Lid.pdf) · [DWG](manufacturing/VL02-C5N-UV08/02-Lid/DC02-C5N-Lid.dwg) | 石墨灰普通阳极氧化，不印刷 |
| 独立导热块 | [Block](manufacturing/VL02-C5N-UV08/03-Block/DC02-C5N-Block.stp) | [PDF](manufacturing/VL02-C5N-UV08/03-Block/DC02-C5N-Block.pdf) · [DWG](manufacturing/VL02-C5N-UV08/03-Block/DC02-C5N-Block.dwg) | 机加工本色，不氧化、不打标 |

## 版本与验证

版本标记为 `VL02-C5N-UV08`。解压完整资料包后，在本地打开 `00-打开资料.html` 可浏览效果图和图纸。文件已做数字校验。实物配合、小字清晰度、白墨附着和定位精度仍待首件验证。

[UV08 校验值](release/VL02-C5N-UV08/SHA256SUMS.txt) · [机械加工文件校验值](manufacturing/VL02-C5N-UV08/SHA256SUMS.txt) · [仓库交付件校验值](SHA256SUMS.txt) · [核验记录](release/VL02-C5N-UV08/04-Review)

本次仅更新工程图、整机效果图和 CNC 加工资料。下方归档中的四灯板、导光柱、原 BOM 及旧版图纸仅供追溯，请勿与本版五灯窗底壳混用。

<details>
<summary>历史交付记录 · UV04 及更早版本</summary>

## 历史交付记录 · 双镜通 TwinLink DC-02

**本节归档 UV 04 白字标识和 E2N-PL-M2 分体散热外壳，配 P1R1 电源板和 L1R1 指示灯板。**

[下载 UV 04 完整加工包](manufacturing/TwinLink-DC02-M2-UV04.zip) · [三页工程图 PDF](manufacturing/TwinLink-DC02-M2-UV04/TwinLink-DC02-UV04-Drawings.pdf) · [提交说明](manufacturing/TwinLink-DC02-M2-UV04/00-提交说明.txt) · [浏览全部文件](manufacturing/TwinLink-DC02-M2-UV04)

![双镜通 TwinLink DC-02，前端双 USB 座和右侧白色标识](manufacturing/TwinLink-DC02-M2-UV04/03-Preview/TwinLink-DC02-Front.png)

[前侧效果图](manufacturing/TwinLink-DC02-M2-UV04/03-Preview/TwinLink-DC02-Front.png) · [右侧效果图](manufacturing/TwinLink-DC02-M2-UV04/03-Preview/TwinLink-DC02-Right.png) · [后侧效果图](manufacturing/TwinLink-DC02-M2-UV04/03-Preview/TwinLink-DC02-Rear.png) · [矢量标识](manufacturing/TwinLink-DC02-M2-UV04/04-Logo)

鲁班猫 4-V1 通过前面板的两个 USB 接头连接摄像头，后面板 10 芯座连接网络和独立 24 V 电源。电脑端用于同时查看和录像。实物装配、带载温升、密封和双路 1080p30 仍需首件验证。

[整机 BOM](release/DC02-E2N-PL-M2-整机BOM.xlsx) · [采购与成本表](release/DC02-E2N-PL-M2-采购链接与单台成本.xlsx) · [整机 STEP](manufacturing/DC02-E2N-PL-M2/05-Reference/DC02-M2-Assembly.step) · [装配剖面图](manufacturing/DC02-E2N-PL-M2/05-Reference/DC02-M2-Bench.pdf)

## UV 04 白字工程图

只在底壳的前端、后端和右侧印刷。底壳选喷砂、黑色哑光普通阳极氧化，封孔后印单色不透明白墨。只取 `UV_WHITE` 图层的封闭轮廓，字内孔留黑。图中的深色背景、灰色孔位、尺寸和说明均不印。

三面一起印时，在 UV 图纸栏选 [FRS 三面合图 DXF](manufacturing/TwinLink-DC02-M2-UV04/01-UV/TwinLink-DC02-UV04-FRS.dxf) 或 [同版 DWG](manufacturing/TwinLink-DC02-M2-UV04/01-UV/TwinLink-DC02-UV04-FRS.dwg) 中的一份。若加工方要求分面交图，可选用下表中的文件，避免重复提交。

| 外侧正视 | 白墨位置 | 1∶1 图纸 |
| --- | --- | --- |
| 右侧面 | [公司图标、双镜通 TwinLink 和 DC-02](manufacturing/TwinLink-DC02-M2-UV04/03-Preview/TwinLink-DC02-UV04-SIDE.png) | [DWG](manufacturing/TwinLink-DC02-M2-UV04/02-Separate/TwinLink-DC02-UV04-SIDE.dwg) · [DXF](manufacturing/TwinLink-DC02-M2-UV04/02-Separate/TwinLink-DC02-UV04-SIDE.dxf) |
| 前端面 | [CAM 01、CAM 02 与四个灯名](manufacturing/TwinLink-DC02-M2-UV04/03-Preview/TwinLink-DC02-UV04-FRONT.png) | [DWG](manufacturing/TwinLink-DC02-M2-UV04/02-Separate/TwinLink-DC02-UV04-FRONT.dwg) · [DXF](manufacturing/TwinLink-DC02-M2-UV04/02-Separate/TwinLink-DC02-UV04-FRONT.dxf) |
| 后端面 | [电源与网络混合座、开关](manufacturing/TwinLink-DC02-M2-UV04/03-Preview/TwinLink-DC02-UV04-REAR.png) | [DWG](manufacturing/TwinLink-DC02-M2-UV04/02-Separate/TwinLink-DC02-UV04-REAR.dwg) · [DXF](manufacturing/TwinLink-DC02-M2-UV04/02-Separate/TwinLink-DC02-UV04-REAR.dxf) |

校样 PDF 按 A5 横向、100% 实际大小打印。首件请确认白墨附着、细字和图案对位，装上法兰、密封垫与导光柱后检查遮挡。

## 配套 CNC 单件加工包

每台各需一件。每个 ZIP 内含同名 STP、单页 A3 零件图 PDF 和 DWG。底壳图已注明按确认的 UV 图印白墨，请使用下表中的底壳包，避免与旧版本的端面标记要求冲突。上盖和导热块不做 UV 印刷。

| 零件 | 单件加工包 | 孔加工 |
| --- | --- | --- |
| 底壳 | [DC02-M1-Hull.zip](manufacturing/TwinLink-DC02-M2-UV04/00-CNC/DC02-M1-Hull.zip) | 24 处攻牙，其中前壁 2 处 M2 通牙 |
| 分体散热上盖 | [DC02-M2-Lid.zip](manufacturing/TwinLink-DC02-M2-UV04/00-CNC/DC02-M2-Lid.zip) | 12 个光孔，不攻牙 |
| 独立导热块 | [DC02-M2-Block.zip](manufacturing/TwinLink-DC02-M2-UV04/00-CNC/DC02-M2-Block.zip) | 2 处 M2 盲牙，有效牙深 ≥5.5 mm |

底壳沿用 M1 图号。三件铝件的模型与 M2 版一致。螺纹规格、有效牙深和底孔深度见各视图引线，STP 仅表示螺纹底孔。DWG 标注由可编辑的图元和文字组成，修改几何后需同步检查标注。

![分体上盖、导热块与芯片侧导热垫的装配剖面](manufacturing/DC02-E2N-PL-M2/05-Reference/DC02-M2-Section.png)

## M2 备料与试装

机身尺寸为 106 × 168 × 54 mm。底壳、上盖和导热块三件铝件合计约 **494.04 g**，不含紧固件、导热材料及电子件。分体上盖和独立导热块一起替代旧件 A02，旧一体盖请勿重复备料。

| 编号 | 零件 | 单台用量 | 装配要求 |
| --- | --- | --- | --- |
| A02a | 分体散热上盖 | 1 件 | 黑色阳极氧化，平底，17 片非等距翅片，12 个光孔 |
| A02b | 独立导热块 | 1 件 | 16 × 16 × 24.40 mm，本色铝，两个盲牙朝上盖 |
| F10 | A2 内六角圆柱头全牙螺钉 | 2 颗 | DIN 912，M2 × 0.4 × 8，头径 ≤3.8 mm，头高 ≤2 mm，不加垫圈 |
| A07 | 非导电导热硅脂 | 1 处 | 上盖与导热块之间薄涂，避开螺孔 |
| A04 | 绝缘软导热垫 | 1 片 | 沿用，芯片与导热块之间，16 × 16 mm，按实测间隙选厚 |

先装上盖组件，检查导热块凸出量 **24.40 ± 0.08 mm**，再实测芯片间隙。名义间隙为 1.20 mm，1.5 mm 软垫仅供试配。机内螺钉合计 34 颗，现场支架螺钉另配。首件需核实 LP24 接头、按键锁母、线束、导光柱间隙、螺钉防松及新增通孔密封。

整机表中「备料总览」C6 可改台数。「采购比价」新增和替换的四项尚无实报价，在 H8、H106、H107、H108 分别填入上盖、导热块、硅脂和螺钉的单位价格，合报已含项填 0。表内其余参考价格沿用原预算。机械目录中的 [01-M2-BOM.csv](manufacturing/DC02-E2N-PL-M2/01-M2-BOM.csv) 仅列分体改动，整机备料请使用本页顶部的 Excel。

## 装配模型与配套件

| 用途 | 文件与说明 |
| --- | --- |
| 整机装配 | [SolidCraft 原生模型](manufacturing/DC02-E2N-PL-M2/05-Reference/DC02-M2-Assembly.sc) · [STEP](manufacturing/DC02-E2N-PL-M2/05-Reference/DC02-M2-Assembly.step) · [线束及装配检查](manufacturing/DC02-E2N-PL-M2/05-Reference) |
| 上盖分总成 | [SolidCraft 原生模型](manufacturing/DC02-E2N-PL-M2/05-Reference/DC02-M2-Bench.sc) · [STEP](manufacturing/DC02-E2N-PL-M2/05-Reference/DC02-M2-Bench.step) · [剖面 PDF](manufacturing/DC02-E2N-PL-M2/05-Reference/DC02-M2-Bench.pdf) |
| 修改单件 | [5 个零件的 SolidCraft 源模型](release/DC02-E2N-PL-M2-CAD) 含底壳、分体上盖、独立导热块、密封平垫和导光柱 |
| 另行配套 | [黑色硅胶平垫](manufacturing/DC02-E2N-PL-M2/03-Seal) 1 件，按 DXF 刀切。[透明 PMMA 导光柱](manufacturing/DC02-E2N-PL-M2/04-Guide) 4 根，按图抛光两端 |

装配和验收可参考 [M2 说明](manufacturing/DC02-E2N-PL-M2/00-先读我.txt)。其中的上传步骤对应旧包，复刻历史版本时请使用 UV 04 对应的配套单件加工包。整机和上盖分总成仅供装配核对，禁止当作单件加工。底壳、密封平垫和导光柱沿用 M1 图号。已有合格底壳时只需更新上盖和导热块两件铝件。

## 电路板

[DC02-PL-R1 首件生产包](manufacturing/DC02-PL-R1-首件生产包.zip) · [下单说明](manufacturing/DC02-PL-R1/00-先读我.txt) · [电源板源工程](manufacturing/DC02-PL-R1/source/DC02-PWR-P1) · [指示灯板源工程](manufacturing/DC02-PL-R1/source/DC02-LED-L1) · [单板和拼板检查记录](manufacturing/DC02-PL-R1/review)

| 板卡 | 单片尺寸 | 拼板尺寸 | 工艺 | 每拼贴片数 |
| --- | --- | --- | --- | --- |
| [P1R1 电源板](manufacturing/DC02-PL-R1/P1R1) | 30 × 55 mm | 76 × 71 mm，2 片 | 双层 1.6 mm，2 oz，单面贴 | 74 |
| [L1R1 指示灯板](manufacturing/DC02-PL-R1/L1R1) | 14 × 31 mm | 72 × 78 mm，8 片 | 双层 1.6 mm，1 oz，双面贴 | 152 |

**贴片用料与坐标以各板 R1 目录内的 BOM 和 CPL 为准。** 两块板分开提交，各自配套使用 PANEL-Gerber.zip、BOM.csv 和 CPL.csv。BOM 和坐标按单片给出，需核对平台的拼板识别、器件方向和贴片总数。整机预算表中的板上器件仅供估价。

P1R1 的设计目标为 24 V 输入、5 V / 5 A 输出，带按键开关机功能。L1R1 用于电源、两路摄像头和网络状态指示。首件应先核对线序和极性，再逐项验证供电、按键、指示灯及持续负载下的温升。双路 1080p30 能力还需用目标摄像头和实际网络链路验证。

## 版本与校验

历史白字版标签为 `TwinLink-DC02-M2-UV04`。此前的一件一图版见 [E2N-PL-M2-CNC-1S](https://github.com/tangjkd927-byte/DC02-LubanCat4/tree/E2N-PL-M2-CNC-1S)。上一版分体外壳和多页图纸见 [E2N-PL-M2](https://github.com/tangjkd927-byte/DC02-LubanCat4/tree/E2N-PL-M2)。旧版一体上盖和原 BOM 留作历史比对，见 [E2N-PL-R1](https://github.com/tangjkd927-byte/DC02-LubanCat4/tree/E2N-PL-R1)。本次未改变两块板的 R1 生产文件。

[UV 04 文件逐项校验值](manufacturing/TwinLink-DC02-M2-UV04/SHA256SUMS.txt) · [交付件 SHA-256](SHA256SUMS.txt) · [M2 机械文件逐项校验值](manufacturing/DC02-E2N-PL-M2/SHA256SUMS.txt) · [电路板文件逐项校验值](manufacturing/DC02-PL-R1/SHA256SUMS.txt)

</details>
