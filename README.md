# DC02 双路 USB 摄像头网络转换盒

**当前首件版为 E2N-PL-M2 分体散热外壳，配 P1R1 电源板和 L1R1 指示灯板。**

鲁班猫 4-V1 通过前面板的两个 USB 接头连接摄像头，后面板 10 芯座连接网络和独立 24 V 电源。电脑端用于同时查看和录像。实物装配、带载温升、密封和双路 1080p30 仍需首件验证。

[整机 BOM](release/DC02-E2N-PL-M2-整机BOM.xlsx) · [采购与成本表](release/DC02-E2N-PL-M2-采购链接与单台成本.xlsx) · [CNC 一件一图总包](manufacturing/DC02-E2N-PL-M2-CNC-1S.zip) · [整机 STEP](manufacturing/DC02-E2N-PL-M2/05-Reference/DC02-M2-Assembly.step) · [装配剖面图](manufacturing/DC02-E2N-PL-M2/05-Reference/DC02-M2-Bench.pdf)

## CNC 一件一图版

[下载全部 3 件的 STP、PDF 和 DWG](manufacturing/DC02-E2N-PL-M2-CNC-1S.zip) · [浏览全部文件](manufacturing/DC02-E2N-PL-M2-CNC-1S)

每个零件各有一张 A3 图纸。总包平铺 9 个文件，分件询价时可直接使用下表中的单件 ZIP，每个 ZIP 只含同名的 STP、单页 PDF 和 DWG。

| 零件 | 每台数量 | 图纸与模型 | 单件加工包 | 孔加工 |
| --- | ---: | --- | --- | --- |
| 底壳 | 1 | [PDF](manufacturing/DC02-E2N-PL-M2-CNC-1S/DC02-M1-Hull.pdf) · [DWG](manufacturing/DC02-E2N-PL-M2-CNC-1S/DC02-M1-Hull.dwg) · [STP](manufacturing/DC02-E2N-PL-M2-CNC-1S/DC02-M1-Hull.stp) | [DC02-M1-Hull.zip](manufacturing/DC02-E2N-PL-M2-CNC-1S/00-CNC/DC02-M1-Hull.zip) | 24 处攻牙，其中前壁 2 处 M2 通牙 |
| 分体散热上盖 | 1 | [PDF](manufacturing/DC02-E2N-PL-M2-CNC-1S/DC02-M2-Lid.pdf) · [DWG](manufacturing/DC02-E2N-PL-M2-CNC-1S/DC02-M2-Lid.dwg) · [STP](manufacturing/DC02-E2N-PL-M2-CNC-1S/DC02-M2-Lid.stp) | [DC02-M2-Lid.zip](manufacturing/DC02-E2N-PL-M2-CNC-1S/00-CNC/DC02-M2-Lid.zip) | 12 个光孔，不攻牙 |
| 独立导热块 | 1 | [PDF](manufacturing/DC02-E2N-PL-M2-CNC-1S/DC02-M2-Block.pdf) · [DWG](manufacturing/DC02-E2N-PL-M2-CNC-1S/DC02-M2-Block.dwg) · [STP](manufacturing/DC02-E2N-PL-M2-CNC-1S/DC02-M2-Block.stp) | [DC02-M2-Block.zip](manufacturing/DC02-E2N-PL-M2-CNC-1S/00-CNC/DC02-M2-Block.zip) | 2 处 M2 盲牙，有效牙深 ≥5.5 mm |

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

装配和验收可参考 [M2 说明](manufacturing/DC02-E2N-PL-M2/00-先读我.txt)。其中的上传步骤对应旧包，当前铝件加工请使用本页上方的一件一图版。整机和上盖分总成仅供装配核对，禁止当作单件加工。底壳、密封平垫和导光柱沿用 M1 图号。已有合格底壳时只需更新上盖和导热块两件铝件。

## 电路板

[DC02-PL-R1 首件生产包](manufacturing/DC02-PL-R1-首件生产包.zip) · [下单说明](manufacturing/DC02-PL-R1/00-先读我.txt) · [电源板源工程](manufacturing/DC02-PL-R1/source/DC02-PWR-P1) · [指示灯板源工程](manufacturing/DC02-PL-R1/source/DC02-LED-L1) · [单板和拼板检查记录](manufacturing/DC02-PL-R1/review)

| 板卡 | 单片尺寸 | 拼板尺寸 | 工艺 | 每拼贴片数 |
| --- | --- | --- | --- | --- |
| [P1R1 电源板](manufacturing/DC02-PL-R1/P1R1) | 30 × 55 mm | 76 × 71 mm，2 片 | 双层 1.6 mm，2 oz，单面贴 | 74 |
| [L1R1 指示灯板](manufacturing/DC02-PL-R1/L1R1) | 14 × 31 mm | 72 × 78 mm，8 片 | 双层 1.6 mm，1 oz，双面贴 | 152 |

**贴片用料与坐标以各板 R1 目录内的 BOM 和 CPL 为准。** 两块板分开提交，各自配套使用 PANEL-Gerber.zip、BOM.csv 和 CPL.csv。BOM 和坐标按单片给出，需核对平台的拼板识别、器件方向和贴片总数。整机预算表中的板上器件仅供估价。

P1R1 的设计目标为 24 V 输入、5 V / 5 A 输出，带按键开关机功能。L1R1 用于电源、两路摄像头和网络状态指示。首件应先核对线序和极性，再逐项验证供电、按键、指示灯及持续负载下的温升。双路 1080p30 能力还需用目标摄像头和实际网络链路验证。

## 版本与校验

当前加工图标签为 `E2N-PL-M2-CNC-1S`。上一版分体外壳和多页图纸见 [E2N-PL-M2](https://github.com/tangjkd927-byte/DC02-LubanCat4/tree/E2N-PL-M2)。旧版一体上盖和原 BOM 留作历史比对，见 [E2N-PL-R1](https://github.com/tangjkd927-byte/DC02-LubanCat4/tree/E2N-PL-R1)。本次未改变两块板的 R1 生产文件。

[一件一图及其他交付件 SHA-256](SHA256SUMS.txt) · [M2 机械文件逐项校验值](manufacturing/DC02-E2N-PL-M2/SHA256SUMS.txt) · [电路板文件逐项校验值](manufacturing/DC02-PL-R1/SHA256SUMS.txt)
