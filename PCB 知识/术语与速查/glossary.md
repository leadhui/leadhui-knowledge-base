---
type: Note
category: 术语与速查
tags:
  - PCB
  - 术语
  - 速查
updated: 2026-12-07
related_to:
  - "[[PCB 知识总览]]"
  - "[[单位换算与速查]]"
---

# PCB 术语表

按主题分组的中英对照术语，每条一句话解释。用于快速对齐客户、工厂、供应商的说法。

## 一、板与结构

| 中文 | 英文 / 缩写 | 解释 |
| --- | --- | --- |
| 印制电路板 | PCB (Printed Circuit Board) | 承载并连接电子元件的基板 |
| 覆铜板 | CCL (Copper Clad Laminate) | 铜箔 + 基材的原材料 |
| 半固化片 | Prepreg | 含半固化树脂的玻纤布，压合时熔融粘接 |
| 芯板 | Core | 双面覆铜的基材，多层板的内层 |
| 金属基板 | MCPCB | 以金属（铝/铜）为基材的 PCB |
| 铝基板 | Aluminum PCB | MCPCB 的一种，铝基 + 导热介质 + 铜箔 |
| 铜基板 | Copper PCB | 铜基材，导热优于铝，成本高 |
| 陶瓷基板 | Ceramic PCB | Al₂O₃/AlN 基材，高压绝缘 + 高导热 |
| 软板 | FPC | 柔性印制电路板，聚酰亚胺基材 |
| 软硬结合板 | Rigid-Flex | 刚性区与柔性区结合的板 |
| 高密度互连板 | HDI | 含微盲孔、高布线密度的板 |

## 二、层与孔

| 中文 | 英文 / 缩写 | 解释 |
| --- | --- | --- |
| 通孔 | PTH (Plated Through Hole) | 贯穿全板并金属化的孔 |
| 非金属化孔 | NPTH | 不导电的孔（安装孔） |
| 盲孔 | Blind Via | 从外层通到内层，不贯穿 |
| 埋孔 | Buried Via | 只连接内层，外层看不到 |
| 微孔 | Microvia | 孔径 ≤0.1 mm，激光钻 |
| 过孔 | Via | 连接不同层的导通孔 |
| 长径比 | Aspect Ratio | 板厚 / 孔径，越大越难镀 |
| 环宽 | Annular Ring | 焊盘边缘到孔壁的铜环宽度 |
| 破环 | Ring Breakout | 孔偏导致环宽不足甚至破环 |

## 三、线路与图形

| 中文 | 英文 / 缩写 | 解释 |
| --- | --- | --- |
| 线宽/线距 | Line Width / Spacing | 导体宽度与间距，常写 4/4 mil |
| 干膜 | Dry Film | 光敏抗蚀膜，用于图形转移 |
| 曝光 | Exposure | 紫外光透过菲林使干膜固化 |
| 显影 | Development | 洗去未曝光干膜 |
| 蚀刻 | Etching | 化学溶解多余铜 |
| 退膜 | Stripping | 去除剩余干膜 |
| 侧蚀 | Undercut | 蚀刻向线路侧面侵蚀 |
| 蚀刻因子 | Etch Factor | 线厚 / 侧蚀量，越大越好 |
| 棕化 | Brown Oxide | 内层铜面氧化，增强压合结合力 |
| 黑化 | Black Oxide | 棕化的旧称 |

## 四、工艺与制程

| 中文 | 英文 / 缩写 | 解释 |
| --- | --- | --- |
| 开料 | Panel Cutting | 把大板裁成生产尺寸 |
| 压合 | Lamination | 高温高压把多层粘成整体 |
| 沉铜 | PTH / Electroless Copper | 化学沉积薄铜，使孔壁导电 |
| 全板电镀 | Panel Plating | 整板加厚铜 |
| 图形电镀 | Pattern Plating | 只在线路和孔壁镀铜 + 锡 |
| 除胶渣 | Desmear | 清除钻孔产生的树脂沾污 |
| 阻焊 | Solder Mask | 覆盖铜面、只露焊盘的绝缘油墨 |
| 字符 | Legend / Silkscreen | 印在板上的标识文字 |
| 表面处理 | Surface Finish | 保护焊盘可焊性的最终处理 |
| 成型 | Profiling / Routing | 加工外形 |
| V-CUT | V-Scoring | V 形槽，便于分板 |
| 邮票孔 | Castellated Hole | 半孔拼板方式 |

## 五、材料与性能

| 中文 | 英文 / 缩写 | 解释 |
| --- | --- | --- |
| 玻璃化转变温度 | Tg | 树脂由硬变软的临界温度 |
| 热分解温度 | Td | 树脂开始分解的温度 |
| 介电常数 | Dk / εr | 影响阻抗与信号速度 |
| 损耗因子 | Df / tanδ | 影响信号衰减 |
| 热膨胀系数 | CTE | 温度变化时的尺寸变化率 |
| 相对漏电起痕指数 | CTI | 耐漏电能力 |
| 导热系数 | Thermal Conductivity | W/(m·K) |
| 热阻 | Rth | ℃/W，越低散热越好 |
| 剥离强度 | Peel Strength | 铜箔与基材的结合力 |
| 吸水率 | Water Absorption | 影响回流爆板 |
| 铜箔 | Copper Foil | ED（电解）/ RA（压延）/ HVLP（超低粗糙） |

## 六、品质与标准

| 中文 | 英文 / 缩写 | 解释 |
| --- | --- | --- |
| 可接受性 | Acceptability | IPC-A-600 的外观判定 |
| 性能规范 | Performance Specification | IPC-6012 的数值要求 |
| 验收等级 | Class 1/2/3 | 按失效后果划分的严格度 |
| 目标条件 | Target Condition | 理想状态 |
| 可接受条件 | Acceptable Condition | 允许的偏差 |
| 不合格条件 | Nonconforming | 拒收 |
| 首件 | First Article | 批量前的确认样 |
| 切片 | Microsection | 研磨截面做显微观察 |
| 自动光学检测 | AOI | 图像比对找缺陷 |
| 飞针测试 | Flying Probe | 移动探针测通断 |
| 耐压测试 | Hi-Pot | 高压验证绝缘 |
| 黑盘 | Black Pad | ENIG 镍层过度腐蚀导致的脆断 |

## 七、常见缩写速查

| 缩写 | 全称 | 中文 |
| --- | --- | --- |
| HASL | Hot Air Solder Leveling | 热风整平（喷锡） |
| ENIG | Electroless Nickel Immersion Gold | 化学镍金（沉金） |
| ENEPIG | Electroless Nickel Electroless Palladium Immersion Gold | 化学镍钯金 |
| OSP | Organic Solderability Preservative | 有机保焊膜 |
| ImAg | Immersion Silver | 沉银 |
| ImSn | Immersion Tin | 沉锡 |
| FR-4 | Flame Retardant 4 | 阻燃环氧玻纤板 |
| CEM-3 | Composite Epoxy Material | 复合环氧板（成本低于 FR-4） |
| CAF | Conductive Anodic Filament | 阳极导电丝 |
| IMC | Intermetallic Compound | 金属间化合物 |
| DFM | Design for Manufacturing | 可制造性设计 |
| EQ | Engineering Query | 工程问询 |
| FA | Failure Analysis | 失效分析 |
| SPC | Statistical Process Control | 统计过程控制 |

## 主要来源

- IPC 标准术语定义
- 行业公开技术资料整理
