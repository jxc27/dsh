# STORY.md — DeepSeek Harness 视讯行业落地·领导汇报 PPT

## ① 用户意图对齐

- **目标受众**：决策层 + 战略层 + 技术领导（混合），面向"研发向领导汇报战略想法"的内部正式评审场合。
- **核心目标**：讲完后领导相信"现在应低成本立项做 DeepSeek Harness 技术预研"，记住"它是可私有化、可定制、不被模型绑定的 Agent 底座，正好契合我们涉密视讯业务"，并批准一个极低风险的 POC。
- **PPT 长度**：24 页（Hero 占比约 29%，落在 20–30% 区间）。
- **视觉调性**：科技权威 / 数据驱动 / 克制专业 / 蓝色主调 + 青色强调。
- **内容边界**：
  - 必讲：机会窗口、项目本质、核心能力（含边界）、两场景落地、路线图、投入产出与风险、能力差距、核心建议。
  - 不讲：源码实现细节、Cordis 内部机制教学、涉密具体单位/系统名/密钥。
  - 禁碰：任何涉密具体细节，只讲通用技术架构层方案。

## ② 页面布局骨架

- **总页数**：24 页，分 5 章。
- **目录 ↔ 章节扉页契约**：目录声明 5 章 → 全篇有且仅有 5 个 `type: section` 扉页（03/06/09/14/20），编号 01–05 连续，标题与页码区间逐字对应。
- **Hero 页定位**：01 封面、05 卡位窗口、08 架构理念、16 场景一架构、18 场景二架构、21 路线图、24 结束页 = 7 个 Hero（29%）。任意两个 Hero 之间至少间隔 1 个 Supporting。
- **rhythm 曲线**：封面 peak → 目录 valley → §扉页 transition → 内容 valley/peak 交替 → 结束 peak。
- **非对称版式预算**：非对称页共 17 页（71%）≥ 40%；对称页（封面/扉页/结束）共 7 页（29%）。
- **对称版式预算**：全篇 0 页使用 `N卡片横排`（≤ 2 上限）。

## ③ 页面大纲

| # | 文件 | 类型 | 角色 | rhythm | 版式 | 视觉 | visual_role | 密度 | anti_pattern |
|---|---|---|---|---|---|---|---|---|---|
| 01 | 01_cover | cover | hero | peak | 全屏视觉+骑线文字 | 抽象科技网格 SVG | atmosphere | 30字/1图/35% | 禁止装饰小图；禁止四卡片 |
| 02 | 02_catalog | catalog | supporting | valley | 左标题+右图文 | 五章条目 | evidence | 120字/0图/25% | 禁止铺满正文 |
| 03 | 03_sec1 | section | transition | transition | 全屏视觉+大字 | 章节序号 01 | atmosphere | 30字/1图/40% | 禁止四卡片预览 |
| 04 | 04_three_waves | content | supporting | valley | 非对称双栏 | 三浪堆叠 SVG | evidence | 200字/1图/28% | 禁止等分双栏 |
| 05 | 05_window | content | hero | peak | 巨型数字+洞察 | 15.7万/5天 大数字 | anchor | 120字/0图/40% | 禁止等宽卡片横排 |
| 06 | 06_sec2 | section | transition | transition | 全屏视觉+大字 | 章节序号 02 | atmosphere | 30字/1图/40% | 禁止四卡片预览 |
| 07 | 07_profile | content | supporting | valley | 非对称双栏 | 数据卡（星/叉/MIT/TS） | evidence | 180字/1图/30% | 禁止等分双栏 |
| 08 | 08_architecture | content | hero | peak | 左大图+右侧文字 | Cordis 八层架构 SVG | anchor | 220字/1图/30% | 禁止缩小主图 |
| 09 | 09_sec3 | section | transition | transition | 全屏视觉+大字 | 章节序号 03 | atmosphere | 30字/1图/40% | 禁止四卡片预览 |
| 10 | 10_capability_map | content | supporting | valley | 上大图+下方卡片 | 能力分层 SVG | anchor | 240字/1图/28% | 禁止线性列表 |
| 11 | 11_boundary | content | supporting | valley | 左标题+右内容 | 7条边界清单 | evidence | 260字/0图/30% | 禁止等宽卡片 |
| 12 | 12_compare | content | supporting | valley | 图表+洞察 | 框架对比表 | evidence | 240字/1表/25% | 禁止堆砌无结论 |
| 13 | 13_community | content | supporting | valley | 非对称双栏 | 成熟度柱状图 | evidence | 200字/1图/28% | 禁止等分双栏 |
| 14 | 14_sec4 | section | transition | transition | 全屏视觉+大字 | 章节序号 04 | atmosphere | 30字/1图/40% | 禁止四卡片预览 |
| 15 | 15_shared_base | content | supporting | valley | 上大图+下方卡片 | 共用底座 SVG | anchor | 200字/1图/28% | 禁止线性列表 |
| 16 | 16_scene1_arch | content | hero | peak | 左大图+右侧文字 | 控制面/智能面解耦 SVG | anchor | 220字/1图/30% | 禁止缩小主图 |
| 17 | 17_scene1_secure | content | supporting | valley | 左标题+右内容 | 合规要点清单 | evidence | 230字/0图/30% | 禁止等宽卡片 |
| 18 | 18_scene2_arch | content | hero | peak | 左大图+右侧文字 | 大小模型协同 SVG | anchor | 220字/1图/30% | 禁止缩小主图 |
| 19 | 19_scene2_model | content | supporting | valley | 非对称双栏 | 选型表+决策树 | evidence | 240字/1表/28% | 禁止等分双栏 |
| 20 | 20_sec5 | section | transition | transition | 全屏视觉+大字 | 章节序号 05 | atmosphere | 30字/1图/40% | 禁止四卡片预览 |
| 21 | 21_roadmap | content | hero | peak | 上大图+下方卡片 | P0/P1/P2 Gantt SVG | anchor | 160字/1图/30% | 禁止缩小主图 |
| 22 | 22_risk | content | supporting | valley | 非对称双栏 | 风险矩阵 | evidence | 220字/1图/28% | 禁止等分双栏 |
| 23 | 23_gap | content | supporting | valley | 左标题+右内容 | 能力差距清单 | evidence | 240字/0图/30% | 禁止等宽卡片 |
| 24 | 24_ending | ending | hero | peak | 居中金句/巨型数字 | 核心建议金句 | atmosphere | 40字/0图/35% | 禁止装饰小图 |

**数据落点示例（关键页必须"数据+判断"）**：
- 05 卡位窗口：15.7万 Star / 5 天 → 现象级开源，竞争者尚未卡位，现在是窗口期。
- 12 对比：Agent Loop 可替换 仅 dsh 支持 → 这是差异化护城河，决定我们能否不被锁定。
- 21 路线图：P0 仅 1–2 月、1–2 人 → 极低成本即可验证，风险可控。
- 23 能力差距：6–8 周补 4 块轻量能力 → 我不是从零开始，是补最后一块拼图。
