# 作品集

## 编号总览

**现役（6）**：G003 / G006 / G009 / G013 / G014 / G015
**SHELVED（9）**：G001 / G002 / G004 / G005 / G007 / G008 / G010 / G011 / G012

> **G 编号作品的标题与否决/搁置理由在 `capability/codex-game-pipeline/README.md`**（产线教训台账，按日期逐条记「试玩否决 → SHELVED」及源码级根因），单件工单与复盘在同目录 `specs/G0XX-*.md`（如 `G012-postmortem.md`、`G011-playtest2-notes.md`）。**`structured/game-design/` 里没有 G 编号条目**——它放的是不走该产线的手写单文件项目（一笔画塔防 / 余埠）与方法论。本表**只维护「现役 / 搁置」的取舍状态**，不复制内容。（2026-11-01 月度体检改正：此行原写「见 `structured/game-design/` 下对应目录」，对 G 编号作品不成立。）
> **台账缺口**：**G004《字》只有 TASKS.md 一行「实现风险大，视产线成熟度决定」，无任务书、无展开文档**（`specs/` 里没有 G004 文件），且 TASKS.md 本体已进归档包 `structured/archive/codex-game-pipeline-20261018.tar.gz`。「实现风险」具体指什么在库里无处可查——要重估须先重做一轮可行性分析。
> **SHELVED ≠ 废弃**：搁置理由会随时间过期。月度体检每月检查一次「当初否决的理由是否仍成立」。最近一次＝2026-11-01（结论见 `structured/notes/2026-11-体系体检.md`）：9 件中 6 件「仍成立」、2 件「已被吸收」（G001→G003、G010→一笔画塔防）、**1 件「前提已变，可重估」＝G004**（否决理由是产线能力而非设计缺陷，而 codex 工单产线已于 10-17 冻结、单体产线已验证 30–40 分钟交付）。
> **G002（灯灭之后）** 2026-10-23 移出作品集首页并转入 SHELVED，理由：创新点不足（`game-g002-design.html` 仍在部署副本内，只是不再陈列）。
> **《方言》** 2026-11-09 移出作品集首页、不再陈列：`dialect.html` 与 `dialect-design.html` 从部署树移入 `structured/game-design/dialect/` 归档。**这两份是该作品的唯一副本**（无源码仓、无异地备份），勿删。
> **首页陈列（2026-11-12 改版，11-14 加组）**：原「游戏策划案」与「试玩 Demo」合并为「游戏作品」，按设计方向分组：战斗设计 / 系统与数值 / 任务与关卡 / AI 与规则 / 玩法机制 / 互动叙事（置底）。组内可玩在前、纯文档在后；旧锚点 `#games`、`#demos` 保留。方向索引与卡片标签约定：品类用中性 chip，状态用 `在线试玩` / `Windows 下载` / `仅文档` / `开发中`。
> **11-14 二次改版（已发布 `262aeca`）**：删除「短篇小说」组，并把 `files/短篇小说/` 用 rsync exclude 移出部署树（`capability/github-mcp/publish.sh`；真相源 `portfolio/files/短篇小说/` 868K 不动，线上直接 URL 已 404）；新增「游戏拆解」组 `#analysis`，位置在「游戏作品」之后、「内容创作」之前；顶部统计第三格由「13+ 短篇小说」改为「2+ 游戏拆解」。拆解图纸从飞书画板导出为 **SVG 矢量图**（`files/analysis/img/`），说明页按原始比例显示、图框内拖动滚动——画板字号为 14 单位，缩放进容器会让文字糊到 3.6px，**不要改成 `width:100%`**。同时修复 `files/combat-model/design.html` 的两处返回链接（`../index.html` → `../../index.html`，原为 404）。
> **街霸 6 战斗系统拆解已入册（11-14）**：`files/analysis/street-fighter-6.html` + 两张画板 SVG（`sf6-loop.svg` 1344×936、`sf6-resources.svg` 983×690），置于 `#analysis` 组首位。四层框架与循环图口径见 `structured/game-design/sf6-combat/街霸6-战斗系统拆解.md`；**页面收录 26 条边表全列**，§4.5 的可复用检查表与向自己项目的迁移**不外发**。表格样式沿用 `files/combat-model/design.html` 的 `.table-wrap`＋`min-width:0` 移动端口径。
> **死亡细胞拆解已撤下（11-14）**：该画板标题为「死亡细胞拆解案例 副本HKD」，分支结构与 `structured/game-design-course/上学期/上学期14_死亡细胞拆解_笔记.md` 记录的课程案例重合，**署名归属无法确认**，说明页与 SVG 已删除，不再陈列。作品集里的拆解只放能确认是自己做的东西。
> **Brotato 页删节（11-14，已发布 `a5dc19e`）**：按凯迪要求移除「七、这次拆解留下的可复用件」一节，页面收在「六、交互逻辑」。拆解页只写对目标游戏的分析，**「可复用件／向自己项目的迁移」这类小节一律不外发**（街霸 6 同口径）。
> **拆解组的下一件**：影之刃零**单任务细拆**（不套用 Brotato 六层与街霸 6 四层——那是整款游戏的粒度）。框架＝**五段（触发／引导 G0–G4／推进／兑现／失效）＋ 双层账（同构·借皮·冲突）＋ 三问判据**；主拆对象＝**药师玉儿三段线**（双生血肉花→三种草药→解救 4 名飞贼）。原料、口径与待核实见 `structured/game-design/yzl-quest/PLAN.md`，正文 `影之刃零-单任务拆解-框架与玉儿线-20261114.md`。**证据口径：凯迪已完成实机验证，2026-11-16 定案保留入册。页面正文不标注来源级别，来源登记见 `structured/game-design/yzl-quest/PLAN.md`。**
> **《洛克王国：世界》PVP 系统拆解已入册（11-16）**：`files/analysis/luoke-pvp.html` ＋ 五张画板导出矢量图（`luoke-` 前缀的五张，存放于 `files/analysis/img/`），置于 `#analysis` 组**第二位**（街霸 6 之后，两件都是对战系统拆解，相邻阅读顺），顶部统计改「4+ 游戏拆解」。框架＝**从体验目标往下的推导链**（沙箱 → 体验目标 → 六条简化原则 → 博弈三角 → 换人与站位 → 轴体 → 战斗方式 → 精灵设计 → 队伍生态 → 参与阻力），与前三件的分层／视角集框架都不同。原料＝B 站同名系列七期的口播稿（`structured/content-ops/social-media-planning/`）＋两份自有手机笔记；§九「玩家为什么不进场」的四步推导与 §十「两条解法＋三处代价」由凯迪 11-16 口述成文。**代表设计只写类型不写名字**（摔炮型爆破精灵、强化推队手）；宠物名与数值按易碎事实处理，页面注明「截至 S4 赛季」。图源与脚本在 `diagrams/2026-11-16T1245/`（画板 token 清单见同目录 `boards.tsv`），口径见 `structured/game-design/luoke-pvp/PLAN.md`。
> **灰烬之王 · 类魂战斗模型** 2026-11-14 入册，居新增的「战斗设计」组首位：`files/combat-model/` 是 `projects/combat-model/`（v0.33）的发布固化副本（`index.html` + `src/*.js`，文件级相对引用），**不随本体改版自动跟进**；设计说明 `files/combat-model/design.html` 写六个对手的推导与迭代，不进冻结规则。
> **一笔画塔防 · 路线自测页（11-17）**：`files/one-stroke-route-audit.html`，入口挂在一笔画卡片的按钮组第二位（与「在线试玩」并列），**不进 `#analysis` 组**——那组是拆别家游戏，这份是自己作品的实测证据。内容＝在真实游戏循环上枚举同一波次的画线方案（8 种子 × 第 4/7/10/12 波 × 每格 40 条，共 640 条）；**自测与线上试玩同版（v6.13.1）**：11-17 同日把线上试玩从 v6.8.2 刷新到 v6.13.1，页面不再需要版本说明段。图纸 `files/analysis/img/one-stroke-cleanmatrix.svg`，图源与脚本 `diagrams/2026-11-17-route-audit/`；数据 `structured/game-design/numeric/audit/route-search-2026-11-17-s8-w4_7_10_12-c40.json`，报告 `structured/game-design/一笔画塔防-路线枚举审计-20261117.md`。
> **一笔画塔防** 2026-11-09 挂进首页，标注「开发中」（核心作品），现居「系统与数值」组首位。`files/one-stroke-td.html` 现＝`structured/game-design/versions/one-stroke-tower-defense-v7.8.1-lite-nobgm.html`（BUILD_ID `v7.8.1-help-20261130`）的逐字节副本；**12-01 凯迪定此版为本期定稿并主动要求刷新**：相较 v6.13.1，含遗物全量（96 件）、火圈 dps、移动端触摸（双指缩放/长按删线/删除模式）、点击音效、漏怪红闪、开波横幅、结算排版、玩法说明弹窗。**发布副本去内嵌双轨 BGM**（完整版 4.12MB → 轻量 0.27MB，BGM 静音、功能在），为控作品集体积与首屏加载。路线自测页 `one-stroke-route-audit.html` 数据仍是 v6.13.1 时点、已标「历史证据」。冻结规则不变：副本是发布固化，不随本体改版自动跟进，只在凯迪主动提出时重新复制。
> **谈薪模拟器** 2026-11-12 入册：`files/salary-battle.html` ＝ `projects/salary-battle/index.html` v3.0 的逐字节副本，**冻结规则同一笔画塔防，本体改版不自动跟进**。设计说明＝`files/salary-battle-design.html`，截图在 `files/salary-battle-shots/`；原 `劳资拉扯模拟器.pdf` 作为 2026-05 原始概念稿保留。
> **看海的猫** 2026-11-12 补开发存档试玩视频：https://www.bilibili.com/video/BV1LR4M6QERR/
> **G 编号只发给走 `codex-game-pipeline` 产线的项目。** 手写单文件 Demo 不进此表、不占编号（夜班电台 / 方言 / 心跳 / 声音回路 / 灯声回路 / 余埠 / 一笔画塔防）——给它们补编号只会让台账更假。

## 立项与验收教训

**规格全绿 ≠ 好玩。** 工单前三问：

1. 核心动作是**选择**还是操作？
2. 风险收益是否**同动作绑定**？
3. 去掉核心机制还剩什么动机？

已固化的立项标准见 `structured/game-design/` 的 ideas/ v3/v4：压迫感驱动 / 定价式暴露 / 层级可辨性。

## 部署

《复浪群岛》本地审阅版：放在「世界观」组《独雾屿》之后，入口 `files/fulang-archipelago.html`，完整设定 `files/fulang-archipelago-setting.pdf`。**2026-12-01 随一笔画塔防定稿一同发布上线**（页面含返回作品集与 PDF 入口；设定源 `structured/game-design/复浪群岛-世界观推演.md` ＋海图 SVG `复浪群岛-三岛海图.svg`）。

真相源 `portfolio/` → 部署副本 `portfolio-site/` → `capability/github-mcp/publish.sh`
GitHub Pages：`hukaidi1224-cloud.github.io/portfolio/`（主力渠道）
