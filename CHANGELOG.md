# Changelog

- `fiction/2026-11-17.md` 迁出至 quanttide-create 领域仓 `data/journal/`

- `create/` 分区迁出至 quanttide-create：`journal/2026-11-20.md` 入该域 journal 仓 `default/`，`profile/`（images、videos）入该域 profile 仓 `quanttide-founder/` 租户目录

## [Unreleased]

### Removed

- `default/roadmap/index.md`、`default/roadmap/wecom.md` 迁出至 quanttide-roadmap-of-founder：`default/index.md`、`default/wecom.md`；`devops/roadmap/index.md`（空文件）、`devops/roadmap/qtclass.md` 迁至 `data/roadmap/devops/`，原文未改
- `default/profile/product.md` → quanttide-profile-of-founder `product/qtfounder.md`；`default/profile/agent.md` 原文追加进 `think/ai-integration.md`；`default/profile/execute.md` 原文追加进 `execute/index.md` 待办清单
- `family/platform/provider.go`、`family/platform/lite.html` 迁出至 quanttide-founder-lab 仓 `examples/family/`，原文未改，空源目录删除
- `family/profile/product.md` → quanttide-profile-of-founder `product/family.md`，原文未改，空源目录删除
- `default/profile/meta.md` → quanttide-specification-of-founder `meta/layer.md`（分层与等级），原文未改，源目录清空保留
- `default/specification/pay.md` → quanttide-specification-of-founder `product/pay.md`（支付领域分解框架，product/ 为新开区），原文未改，源目录清空保留

### Removed

- 11 篇隔天日志迁出至 quanttide-journal-of-founder：`default/journal/2026-12-21.md`、`2026-12-23.md`、`2026-12-25.md`、`2026-12-26.md`、`2026-12-27.md`、`2026-12-28.md`、`2026-12-29.md`、`2026-12-30.md` → `data/journal/default/2026-12/`；`devops/journal/2026-12-25.md`、`2026-12-27.md` → `data/journal/devops/2026-12/`；`family/journal/2026-12-25.md` → `data/journal/family/2026-12/`；当天 2026-12-31 日志留守

### Removed

- `operation/` 整片迁出至 quanttide-context-of-product-operation（产品运营领域语境仓）：`journal/2026-12-12.md`、`profile/qtclass.md`、`platform/{lite,studio}.md`、`roadmap/index.md`，创始人与产品运营的上下文自此分离

### Removed

- **归位改手工**：`qtfounder asset maintain` 已下线（2026-12-11）。`AGENTS.md`／`README.md`／`CONTRIBUTING.md`／`default/README.md` 去掉该命令与参数说明，改为「隔天手工搬、先查同名冲突、源侧不留复制件」；规则源仍指资产契约，路径由过时的 `src/meta/default-contract.toml` 更正为 `apps/qtfounder/src/cli/src/asset/default-contract.toml`

### Removed

- `fiction/` 迁至 quanttide-context-of-fiction-production（美学风格、镜头语言、创作现场日志）

### Removed

- 12 件隔天内容经 `qtfounder asset maintain` 按资产契约迁出：default 集 insight、journal（11-22 至 12-02 共 8 天）与 game 集 report、journal、credit 集 roadmap、journal，分别进 `data/insight/default/`、`data/journal/{default,game,credit}/`、`data/report/game/`、`data/roadmap/credit/`；当天日志 2026-12-03 留守；3 件无法归位（ROADMAP.md、market、fiction 集）留置
- `default/history/ai-collbration.md`（《垦庄》三幕叙事稿）迁出至 quanttide-history-of-game-development 的 `ai-collbration/index.md`——研发历程叙事归 game 领域历史仓
- game 集根三件处置：`asset-checklist.html` 经 `game/gallery/` 布局迁入 `docs/gallery/game/`；`qtgame-love.md`（《手写的从前》游戏企划）与 `TODO.md` 删除，企划不再推进
- 15 件隔天内容经 `qtfounder asset maintain` 按资产契约迁出：default 集 roadmap、library、tutorial、journal（11-09 至 11-20 共 11 天）进 `data/roadmap`、`data/library`、`docs/tutorial`、`data/journal`；math 集 gallery 判为外部信息，降级进 `data/library`；当天日志 2026-11-22 留守
- 21 件隔天内容经 `qtfounder asset maintain` 按资产契约迁出：default 集 essay、laboratory、insight、intention、journal 与 fiction 集 profile、insight、journal，分别进 `docs/essay`、`examples/quanttide-founder-lab`、`data/insight`、`data/intention`、`data/journal`、`data/profile`；当天日志 2026-11-06 留守

- `default/laboratory/` 四页门店中心 HTML（index、chuzhou、Sofa、sofa-faq，10-31 18:04–18:15 产出）迁出至 `quanttide/qtstore` 的 `examples/site/`；源目录保留

### Added

- `default/insight/reflection-quality.md`、`default/insight/self-reward-origin.md`：10-28、10-29 日志分诊出的两条假说级认知（反思质量决定整体质量；自我奖励是组织激励的起点），日志原文留在时间线；10-29 日志未动，继续录入

### Changed

- `AGENTS.md`：新增「规则源」节——归位规则唯一正本是 `qtfounder asset maintain` 的资产契约，本仓文档只作指针，文字与工具输出冲突时以契约为准并报告修文档；工作流插入第 2 步，动手前先跑 `asset maintain --check`
- `qtfounder asset maintain` 迁出 6 件到长期记忆仓：`default/insight/{math,meta}.md` 入 `data/insight/`，`agent/intention/roadmap-based-collaboration.md` 入 `data/intention/`，default、agent、code 三集 2026-10-29 日志入 `data/journal/`；当天（10-30）日志留在本仓
- `AGENTS.md`、`README.md`、`CONTRIBUTING.md`：规则源统一为 `qtfounder asset maintain` 的资产契约——删除「只保留 `default/` 一个集」「意图层仅 default 启用」等过时约束，记忆集表补上 `agent/`、`code/`，领域按需新增；删除 meta-classify 分诊工作流与 Skill 索引，工作流改为「写入 → maintain 搬运 → 提交」三步
- 三份规则文档对齐 `qtfounder asset maintain` 契约：README/CONTRIBUTING/AGENTS 的「当天集根日志」约定改为一律写 `journal/`（集根约定会被 maintain 误当新资产）；CONTRIBUTING 迁出节与 `default/README.md` 删除指向 `roadriver-tech`、`quanttide-work` 的旧去向表，去向以契约为准
- `qtfounder asset maintain` 迁出 6 件到长期记忆仓：3 条 insight、1 条 intention、2026-10-27/28 两篇日志；`create/2026-10-28.md` 随新建资产入 `data/create/`；当天（10-29）日志与 `agent/` 留在本仓
- `default/insight/治理机制.md` → `random-extraction-mechanism.md`：中文文件名改英文

### Removed

- `default/bylaw/media.md`：迁入法规仓 `docs/bylaw/legal/media.md` 并改为章程体，理顺主体资格、名义授权与责任下压三条线，重复段落去重
- `default/handbook/design.md`：迁入手册仓 `docs/handbook/design/layout.md`，补上做法与边界两节
- `default/intention/qtgame-war.md`：并入意图仓 `qtgame-war/index.md` 的「要什么」节——指挥官的爽感与难度定位
- `default/insight/design.md`：迁入论文仓 `docs/essay/design/design-os.md` 并整理成初稿
- `default/brochure/qtclass-course.md`：迁入宣传册仓 `qtclass/course.md`（quanttide-brochure-of-founder）并按对外宣传体例改写

## [1.5.2] - 2026-10-27

### Added

- `product/README.md`：集内结构与 code / product 的边界
- `product/intention/`：商务报价工具、人机协作的摩擦与意图校验两篇意图草稿，从 2026-10-27 工作日志提炼
- `game/roadmap/index.md`：数值参数的具体落地——按参数组列出单位、初值、写入位置与启用阶段，待取值回填

### Changed

- `product/README.md`、`product/TODO.md`：意图草稿迁出后同步目录与去处，code / product 边界指向 `README.md`
- `AGENTS.md`、`CONTRIBUTING.md`：分诊入口 Skill 的路径改为随 `qtfounder` 发布、装在 `~/.agents/skills/`
- `AGENTS.md`、`README.md`、`CONTRIBUTING.md`：分诊入口 Skill 改名 `meta-classify`，与主仓合并后的 `meta-domain`／`meta-category` 对齐
- `AGENTS.md`、`README.md`、`CONTRIBUTING.md`：三条蒸馏合并为一次分诊，统一走主仓的 `meta-category`；三个 `journal-to-*` Skill 已并入该 Skill，本仓只留一处入口
- `AGENTS.md`、`README.md`：移除 `journal-to-profile` 的触发规则与索引；该 Skill 已从主仓删除，蒸馏通道由四条改为三条
- `game/roadmap/迷雾中的司令部_开发路线图_v1.0_74636219-90F9-4902-97C4-34BC1DF8FA4F.md` → `game/roadmap/迷雾中的司令部_开发路线图.md`：去掉导出文件名中的任务 ID
- `game/insight/index.md` → `game/roadmap/架构设计说明书_v1.1_评审.md`：正文是对架构设计说明书 v1.1 的逐条评审，不是跨时间的机制洞察；补标题、评审对象与日期

### Removed

- `life/`、`work/`、`product/`：三个集清空后删除；`product/README.md` 的 code / product 边界规则并入 `data/profile/product/index.md`
- `fiction/journal/2026-10-27.md`、`life/journal/2026-10-27.md`、`work/journal/2026-10-27.md`：迁入日志仓 `data/journal/`（fiction 落 `write/`），正文未改
- `work/TODO.md`、`fiction/TODO.md`、`product/TODO.md`：任务项全部并入档案仓 `data/profile/execute/index.md`，来源侧不留副本
- `work/handbook/code-plan.md`：迁入手册仓 `docs/handbook/code/plan.md`，正文未改
- `work/toolkit/agent-skill-rust.md`：迁入教程仓 `docs/tutorial/agent/skill.md`，正文未改
- `work/profile/execute.md`：迁入档案仓 `data/profile/execute/execute.md`，正文未改
- `create/老街.md`：迁入档案仓 `data/profile/create/laojie.md`，正文未改
- `life/insight/pressure-and-decision.md`、`life/insight/work-life-balance.md`：提炼进洞察仓 `data/insight/life/`，按成篇体例改写，来源侧不留副本
- `game/insight/指挥官决心.md`、`game/intention/index.md`：迁入游戏仓 `assets/qtgame-war/docs/dev-guide/`（`yudong-sample.md`、`params.md`），正文未改
- `work/bylaw/founder-charter.md`：迁入章程仓 `docs/bylaw/intro/founder-charter.md`，正文未改，来源侧不留副本
- `work/handbook/mobile-workflow-handbook.md`、`work/handbook/roadmap-maintenance-handbook.md`：迁入手册仓 `docs/handbook/work/`（`mobile-workflow.md`、`roadmap-maintenance.md`），正文未改
- `work/library/AI 防御性对话.md`、`work/report/识别防御性表达的风格.md`：迁入素材库 `data/library/agent/`（`defensive-dialogue-sources.md`、`defensive-style-detection.md`），正文未改
- `life/essay/pressure.md`：迁入论文仓 `docs/essay/life/pressure.md`，正文未改
- `game/library/wargaming.md`、`game/insight/兵棋推演豫东战役.md`：迁入教程仓 `docs/tutorial/game/`（`wargaming-intro.md`、`yudong-campaign.md`），正文未改
- `product/intention/`：商务报价工具、人机协作的摩擦与意图校验两篇草稿迁入意图仓 `data/intention/` 的 `qtcloud-business/`、`qtcloud-agent/`，按意图仓体例改写，来源侧不留副本
- `default/insight/`：创始人角色、开源公司与复制组织、消除摩擦的平台三篇对话底稿提炼进洞察仓 `org/`，来源侧不留副本；`default/` 只留 `journal/` 与 `profile/`
- `game/roadmap/`：七篇路线图草稿按主题迁入路线图仓 `qtgame-war/code/`——系统契约、指挥部、验收系统、数值参数、架构检查各立一篇，开发顺序与全局前提并入 `index.md`，来源侧不留副本
- `game/intention/index.md`：玩法设想按资产归位，意图迁入 `quanttide-intention-of-founder` 的 `qtgame-war/`，对外说法迁入 `quanttide-brochure-of-founder` 的 `qtgame-war/`，来源侧不留副本
- `game/insight/`：目录清空，本仓不留空目录
- `default/insight/agent-harness.md`：对话底稿已成文于论文仓 `agent/agent-harness.md`，来源侧不留副本；`default/` 只留 `journal/`

## [1.5.1] - 2026-10-24

### Changed

- `work/bylaw/founder-charter.md`、`work/handbook/roadmap-maintenance-handbook.md`、`work/handbook/mobile-workflow-handbook.md`：三篇草稿由中文 UUID 文件名改为英文名，并补 YAML 前置元数据 `author: agent`、`status: draft`

### Removed

- `work/tutorial/`：AI 原生创意工作、创意工作入门两篇迁出至教程仓 `create/`，来源侧不留副本
- `work/roadmap/`：文档审计技术路线图迁入 `qtfounder` CLI 开发指南，来源侧不留副本
- `work/insight/`：人机协作的两笔账草稿已成文于论文仓 `meta/human-ai-collaboration.md`，来源侧不留副本

## [1.5.0] - 2026-10-24

### Added

- `work/report/work-spec-intent.md`：迁出至报告仓的 `specification/index.md`（来源侧不留副本，`work/report/` 目录一并去掉）

### Changed

- **章程与手册按加粗、分割线审计结果整理**：`work/bylaw/founder-charter.md` 删掉 7 条装饰分割线、每行并排的加粗减到一处、结尾两句去掉整句加粗；`work/handbook/roadmap-maintenance-handbook.md` 删掉 5 条分割线、加粗压到每千字十处以内。两篇复查均为 0
- **文档结构整理**：按 `qtfounder docs` 的审计结果清理——AGENTS.md 的记忆集表与目录表去掉排版表头「说明」「示例」，两张两列表改成列表，触发规则四条合成一段，两条超长规则压短；`default/README.md` 表头「内容」改「段落」；`work/handbook/roadmap-maintenance-handbook.md` 与 `work/bylaw/founder-charter.md` 的三段式列表改成散文。复查从 14 处降到 0
- **README.md 与 CONTRIBUTING.md 重写**：README 只讲定位、目录与数据流，补上 `life/` 与 `work/` 的集内结构；CONTRIBUTING 按记日志、蒸馏、迁出、提交、输出、文档维护六节重组，移除与本仓无关的内容与重复表格
- **AGENTS.md 与 CONTRIBUTING.md 分离**：工作原则、输出规范、Git 提交规范、Skill 维护迁入新建的 `CONTRIBUTING.md`；AGENTS.md 只留记忆集、分层边界、触发规则与 Skill 索引，并新增「相关文档」「如何维护 AGENTS.md」；README 相关文档表同步
- `media/profile/肆季味.md`：迁出至 `quanttide-library-of-founder` 的 `media/`
- `think/journal/`：2 篇日志（2026-10-17 ~ 2026-10-18）迁出至 `quanttide-journal-of-founder` 的 `think/<YYYY-MM>/`
- `work/roadmap/`：澄清意图三篇草稿整理后迁出至 `quanttide-roadmap-of-founder` 的 `work/`（`clarify-intent.md`、`clarify-intent-cli.md`、`clarify-intent-skill.md`）；命令行前缀修正为 `qtfounder work clarify`，命名统一为「澄清意图」；主仓挂载点 `data/roadmap`
- `README.md`、`.agents/skills/journal-to-roadmap/SKILL.md`：方向层路径由 `<集>/roadmap/` 改为 `data/roadmap/<集>/`
- `write/essay/`：三篇创作档案（创作动机 / 创作方法 / 创作困境）迁出至 `quanttide-handbook-of-founder` 的 `write/`
- `write/history/`：三篇作品历史与设定（职场言情 / 重生言情 / 三部曲世界观）迁出至 `quanttide-history-of-founder` 的 `write/`
- `work/laboratory/`：认知地图推理工具（cmap）迁出至 `quanttide-founder-lab` 的 `examples/cognitive-map/`
- `default/profile/`、`work/profile/`、`write/profile/`：三处档案迁出至新仓 `quanttide-profile-of-founder`，对应其 `default/`、`work/`、`write/`；主仓挂载点为 `data/profile`（映射：`data/context/<集>/profile/` → `data/profile/<集>/`）。档案仓随后按用途重组为 `think/`、`work/`、`write/`，分区不再与记忆集一一对应（见 profile 仓 CHANGELOG）
- `media/profile/`：当日随迁后迁回本仓（`肆季味.md`，媒体素材的对象档案与素材同住）

### Removed

- `.agents/skills/journal-to-{profile,roadmap,insight,intention}/`：四个蒸馏 Skill 迁出至主仓 `quanttide-founder` 的 `.agents/skills/`，本仓不再存放 Skill 文件；AGENTS.md 触发规则与 Skill 索引改为指向主仓，README 目录标注同步
- `write/`：写作主线记忆集清空后删除（日志已入 `quanttide-journal-of-founder` 的 `write/`，其余内容已迁 profile / roadmap / handbook / history）；README 与 AGENTS.md 记忆集列表同步
- `work/specification/`：删除任务蓝图、产物、产物契约三篇草案；相关讨论已成文于论文仓 `quanttide-essay-of-founder` 的 `work/`
- `work/gallery/implement.md`：整理为手册仓的 `work/background-implementation-delegation.md`，来源侧不留副本，`work/gallery/` 目录一并去掉
- `work/brochure/clarify-cli-and-skill.md`：整理为宣传册仓的 `code/clarify.md`，来源侧不留副本，`work/brochure/` 目录一并去掉

## [1.4.1] - 2026-10-13

### Changed

- `write/` 集档案重排：三轴档案（创作动机 / 创作方法 / 创作困境）由 `profile/` 移至 `essay/`；作品设定由 `library/<作品>/plot.md` 移至 `profile/<作品>.md`，`library/职场言情/女主.md` 移除

## [1.4.0] - 2026-10-13

### Changed

- 仓库更名为 `quanttide-context-of-founder`（原 `quanttide-memory-of-founder`，旧链接自动重定向）；主仓库子模块路径先后由 `assets/memory` → `assets/context` → `data/context`；README 目录树、`default/README.md` 与各集 `index.ttl` 前缀（`urn:quanttide-memory:` → `urn:quanttide-context:`）已同步
- `default/journal/`：23 篇原始日志（2026-09-20 ~ 2026-10-12）迁出至 `quanttide-journal-of-founder` 的 `default/<YYYY-MM>/`
- `fiction/journal/`：21 篇创作日志（2026-09-05 ~ 2026-10-11，含集根 `fiction/2026-10-11.md`）迁出至 `quanttide-journal-of-founder` 的 `write/<YYYY-MM>/`
- `work/journal/`：10 篇工作日志（2026-10-03 ~ 2026-10-12）迁出至 `quanttide-journal-of-founder` 的 `work/<YYYY-MM>/`
- **记忆集 `fiction/` 更名 `write/`**（内容逐字节不变，git rename）；AGENTS.md、README.md、`write/index.ttl` 前缀（`urn:quanttide-context:fiction:` → `urn:quanttide-context:write:`）与 `default/profile/expressions.md`、`.agents/skills/journal-to-profile` 引用同步

## [1.3.1] - 2026-09-27

### Added

- `default/README.md`：日志迁出规则（判定表 + 迁移方式）：滁州公司相关迁 `roadriver-tech` 仓库 `data/journal/`，工作想法与洞察迁 `quanttide-work` 仓库 `data/context/quanttide-founder/default/journal/`

### Changed

- `default/2026-09-27.md`：按迁出规则拆分，滁州段与工作段分别迁出，日志提纯为个人感受、收束语与日志管理元规则
- `game/` 记忆集整体迁出至 `quanttide-work` 仓库 `data/context/quanttide-founder/game/`（含 2026-09-26 日志与蒸馏后的设计观 / 制作方法档案）；路径映射：`game/**` → `quanttide-work` 仓库 `data/context/quanttide-founder/game/**`
- AGENTS.md、README.md：记忆集表与目录树回到 `default`、`fiction` 两集
- 全部已知读者（本仓库文档、`journal-to-*` skill 通用表述）已同步

## [1.3.0] - 2026-09-27

`write/` 记忆集整体更名为 `fiction/`（内容逐字节不变的纯路径迁移，git rename），并新增 `game/` 记忆集与 `default/report/` 报告层；全部已知读者已在本次发布内同步改完。

### 路径映射

| 旧路径 | 新路径 |
|--------|--------|
| `write/README.md` | `fiction/README.md` |
| `write/journal/*.md` | `fiction/journal/*.md` |
| `write/profile/*.md` | `fiction/profile/*.md` |
| `write/insight/*.md` | `fiction/insight/*.md` |
| `write/roadmap/*.md` | `fiction/roadmap/*.md` |

归档站存量分类目录 `assets/archive/journal/write/` 为 `fiction/` 前身，目录更名另行处理。

### Added

- `game/`：游戏主线记忆集，journal 层起步
- `default/report/`：报告层（专题输出与实现状态沉淀），首个文件 `vibe-coding-methods.md`
- `default/`：2026-09-27 当天日志；2026-09-26 归档入 `default/journal/`
- `default/intention/platform.md`：新增归档站治理意图一条（过滤无价值 AI 信息、保留人类产出）

### Changed

- AGENTS.md、README.md：记忆集表与目录树改为 `fiction/`，补 `game/` 与 `report/`
- `journal-to-{profile,roadmap,insight,intention}` skill：移除集名、主题文件名、集根日期等易变的硬编码示例，改为「与同集其他层对齐」「集根 `YYYY-MM-DD.md`」等结构化表述；档案轴以各集 AGENTS.md 定义为准
- 主仓库 `journal-to-archive` skill：记忆集名同步（`default`、`fiction`、`game`，`write/` 标注为前身）

## [1.2.2] - 2026-09-26

### Added

- `.agents/skills/journal-to-intention/SKILL.md`「自查」节：忠实度、约束完整、张力标注、跨层去重、格式与分类、覆盖度六项标准，附反例

### Fixed

- `default/intention/business.md`：发布分流移除与 roadmap 重复的「交给团队」；规模化培养补回「不等单个人成长」约束并标注与「带人须有收益」的解耦条件
- `default/intention/ai.md`：提问先行降格为「鼓励提问」；上下文条目明确「事实与约束给全」，修剪条目标注「去噪而非删事实」
- `default/intention/creative.md`：与 `insight/creative.md` 同源条目改为互链，保留指令形式

## [1.2.1] - 2026-09-26

### Added

- `.agents/skills/journal-to-intention/`：从日志提取人类意图写入 `<集>/intention/`，收录 AI 提问时人类的回答与交互摩擦处的主动澄清，用于对齐人机协作信息
- `default/intention/`：`default/` 记忆集的对齐层，按主题分文件与 insight/roadmap 对齐，首发 `ai` / `business` / `creative` / `platform` 四个主题文件共 11 条意图（`write/` 集暂不启用）
- AGENTS.md、README.md：目录边界、边界规则、数据流与触发规则登记 `intention/` 层及 `journal-to-intention` skill

## [1.2.0] - 2026-09-26

**定位说明**：记忆仓库由「单记忆集四层平铺」改为「多记忆集」架构。顶层按主题域划分为记忆集，每个记忆集内保持 `journal/ profile/ insight/ roadmap/` 同构四层；蒸馏在同一集内闭环，不跨集搬运。同时从 `assets/fiction` 收编创作记忆，建立 `write/` 记忆集。

### 破坏性变更与迁移指南

所有原有路径整体下沉一层，原根级四层目录即 `default/` 记忆集；原 `journal/default/` 中间层被摊平进 `default/journal/`。按旧路径读取或写入会落空，需按下表迁移：

| 旧路径 | 新路径 |
|--------|--------|
| `journal/YYYY-MM-DD.md` | `default/YYYY-MM-DD.md`（集根，当天） |
| `journal/default/YYYY-MM-DD.md` | `default/journal/YYYY-MM-DD.md`（历史） |
| `profile/{emotions,values,triggers,methods,expressions}.md` | `default/profile/` 同名 |
| `insight/{business,platform,ai,creative}.md` | `default/insight/` 同名 |
| `roadmap/{business,platform,creative}.md` | `default/roadmap/` 同名 |
| `assets/fiction/创作谈/**` | `write/**`（跨子模块） |

AGENTS.md、README.md 与 `journal-to-*` 三个 skill 已同步改为 `<集>/` 前缀写法，并新增分集规则：写入前判定主题域，两集都像时归 `default/`；蒸馏不跨集。

### Added

- `write/`：写作记忆集，收录创作日志（2026-09-05 ~ 2026-09-25）、创作档案（创作动机 / 创作方法 / 创作困境）、创作认知洞察与作品路线图（三部曲世界观 / 职场言情 / 重生言情），迁自 `assets/fiction/创作谈/`
- AGENTS.md「记忆集」节：分集表、分集规则与四层同构约定

### Changed

- 顶层结构：根级 `journal/ profile/ insight/ roadmap/` 下沉为 `default/` 记忆集
- `journal/`：取消按来源的 `default/` 中间层；当天日志置于集根，历史日志平铺于 `<集>/journal/`
- AGENTS.md 新增「日志落位」规则：当天日志放集根便于手机端直接写入，更早日志归 `<集>/journal/`
- AGENTS.md、README.md：目录边界、数据流与触发规则改为 `<集>/` 前缀，触发规则明确蒸馏限同一记忆集内
- `.agents/skills/journal-to-{profile,roadmap,insight}/SKILL.md`：扫描范围改为本集全部日志且不读其他集，输出路径改为 `<集>/` 前缀，按集举例
- `.agents/skills/journal-to-profile/SKILL.md`：参照口吻的路径由 `../fiction/草稿箱/2_情绪日记/` 修正为 `../fiction/观察站/1_情绪日记/`

### Removed

- 根级 `journal/`、`profile/`、`insight/`、`roadmap/` 目录（迁入 `default/`，路径见上表）
- `journal/default/` 中间层（摊平进 `default/journal/`）

## [1.1.1] - 2026-09-26

认知洞察层：新增 journal-to-insight skill，日志经第三条蒸馏管线产出 `insight/` 认知洞察（已确认/假说分级），时间线 → 特征/认知/方向的分层成形。

### Added

- `insight/`：认知洞察首批（business / platform / ai / creative），8 条命题按已确认/假说分级
- `.agents/skills/journal-to-insight/`：日志提炼认知洞察 skill（三问过滤 + 命题判据 + 证据分级 + 跨层晋升规则）
- AGENTS.md 触发规则：日志更新后自动执行三蒸馏（档案 / 路线图 / 洞察）

### Changed

- AGENTS.md、README.md：目录边界与数据流补充认知层，Skill 索引登记 journal-to-insight
- `roadmap/creative.md`：新增待决策「memory→fiction 链路打通」（来自 09-26 日志蒸馏）
- `profile/expressions.md`：「从记忆到小说」机制命题移入 `insight/creative.md`，原处改留导引

## [1.1.0] - 2026-09-26

个人档案与双蒸馏管线：日志经显式提炼层蒸馏为个人档案（特征）与主题路线图（方向），两条蒸馏均由 skill 规范并挂载自动触发。

### Added

- `profile/`：五轴个人档案（emotions 情绪 / values 价值观 / triggers 触发点 / methods 方法论 / expressions 表达）
- `roadmap/`：主题路线图首批（business / platform / creative），章节序为目标（含元目标）→ 核心问题 → 已/待决策
- `.agents/skills/journal-to-profile/`：日志蒸馏个人档案 skill
- `.agents/skills/journal-to-roadmap/`：日志蒸馏方向路线图 skill
- AGENTS.md 触发规则：日志更新后自动执行双蒸馏
- `journal/`：2026-08-10 ~ 2026-09-25 日报

### Changed

- AGENTS.md：重组为目录边界 → 工作流 → 行为约束结构，Skill 索引与触发规则统一挂载
- README.md：重写，补充目录结构与双分支数据流

### Removed

- `roadmap/qtfounder.md`：迁移至 `apps/qtfounder/ROADMAP.md`（平台路线图归所属应用仓库）
- `journal/default/` 2026-07-29 ~ 2026-09-19 共 53 篇归档至 `assets/archive/journal/default/`
- `insight/`、`context/` 笔记迁出（分别至 quanttide-tech 与 laboratory docs）
- `intention/`、`report/` 过时文件，`handbook/` 部分文档移出，voice-input 与战棋推演文档清理

## [1.0.0] - 2026-08-10

首个正式发布（1.0.0）：report 与 roadmap 目录结构扁平化后趋于稳定，后续遵循语义化版本规范，破坏性变更将单独声明。

### Added

- journal/: 2026-06-28 ~ 2026-08-09 日报
- report/voice-input.md: 语音输入安装状态与硬件诊断报告
- roadmap/voice-input.md: 语音输入路线图
- roadmap/index.md: 路线图索引
- context/: ai-native-work.md、fiction.md、meta.md、qtgame-war.md 语境文档

### Changed

- report/game/ 与 roadmap/game/ 目录扁平化（破坏性变更）
  - report/game/qtgame-war.md → report/qtgame-war.md
  - report/game/qtgame-weiqi.md → report/qtgame-weiqi.md
  - roadmap/game/qtgame-war.md → roadmap/qtgame-war.md
  - roadmap/game/qtgame-weiqi.md → roadmap/qtgame-weiqi.md
- roadmap/qtgame-war.md: 路线图简化

### Removed

- roadmap/game/index.md

## [0.5.2] - 2026-06-28

### Removed

- `journal/default/`：27 篇 6 月日记归档至 `assets/archive/journal/default/`

### Added

- `journal/2026-06-28.md`：今日日记

## [0.5.1] - 2026-06-28

### Added

- `report/` 目录：存放项目状态报告（事实层），与 roadmap（方向层）分离
  - `report/game/qtgame-war.md`：战旗游戏状态报告
  - `report/game/qtgame-weiqi.md`：围棋游戏状态报告
  - `report/fiction.md`：小说创作状态报告（骨架）

### Changed

- `roadmap/game/qtgame-war.md`：移除当前状态，按方向/事实分层重构，新增已决策/待决策节
- `roadmap/game/qtgame-weiqi.md`：移除当前状态，引用 report
- `AGENTS.md`：新增文档结构划分规范（roadmap vs report）

## [0.5.0] - 2026-06-27

### Added

- `journal/default/` 子目录，按来源组织日报
- 6/19 ~ 6/27 日报
- `library/motif.md` 和 `library/motif-vs-style.md` 文库文档
- `context/write.md` 写作工作语境
- `roadmap/qtcloud-write.md` 写作云蓝图

### Changed

- journal 目录结构改为按来源子目录分类

## [0.4.3] - 2026-05-08

### Added

- journal/default/2026-05-06.md: 新增日报
- journal/default/2026-05-07.md: 新增日报
- journal/media/2026-05-06.md: 新增媒体日报
- journal/qtconsult/2026-05-07.md: 新增咨询日报
- index.md: 新增索引文档

## [0.4.2] - 2026-05-06

### Added

- journal/2026-05-06.md: 新增日报

### Removed

- journal/default/, journal/product/, journal/game/, journal/qtcloud/: 归档至 archive 子仓库

## [0.4.1] - 2026-05-06

### Added

- roadmap/: 新增书茂 App 评论视频蓝图
- journal/media/2026-05-06.md: 新增媒体日报

### Changed

- journal/2026-05-05.md → journal/default/2026-05-05.md: 日报移至 default 子目录

### Removed

- ROADMAP.md: 移除已完成项

## [0.4.0] - 2026-05-05

### Added

- report/: 新增 report/write/ 和 report/default/，存放写作日志和日报
- essay/agent/: 转移并整理 agent 相关文档
- essay/think/: 新增认知工程文档
- profile/write/: 新增写作风格文档
- profile/game/: 新增游戏相关个人资料

### Removed

- report/default/: 将日报归档至 docs/archive 子仓库
- report/write/2026-05-03.md: 归档写作日志
- example/trouble.html, gallery/README.md, platform/README.md: 清理过时文件
- bylaw/org.md: 移除组织章程
- story/content-recommendation-algorithm.md: 移除内容推荐算法文档
- roadmap/qtcloud/qtcloud-think.md: 蓝图移至 vision
- vision/asset/, vision/media/: 移除废弃愿景资产

### Changed

- report/write/qtclass-platform-essay.md → report/write/2026-05-03.md: 文件命名规范化
- roadmap/ → vision/: 蓝图内容迁移至愿景层
- tutorial/harness_engineering.md → essay/agent/harness_engineering.md
- tutorial/cognitive_engineering.md → essay/think/cogntive_engineering.md
- gallery/write/sdr-style.md → profile/write/style.md

### Daily

- journal/: 2026-04-29 ~ 2026-05-05 日报归档

## [0.3.1] - 2026-04-29

### Added

- vision/default/: 新增 vision 层基础文档
  - vision/default/index.md: 愿景总览
  - vision/default/media.md: 媒体愿景
  - vision/default/org.md: 组织愿景
  - vision/default/pr.md: PR 策略
  - vision/default/qtclass.md: QtClass 愿景
  - vision/default/strategy.md: 战略愿景

## [0.3.0] - 2026-04-29

### Added

- context/: 从 context 子仓库接收大量文档，集中存放语境层内容
  - context/acadmics/, context/agent/, context/brand/, context/code/, context/course/
  - context/fiction/, context/health/, context/hr/, context/infra/, context/knowl/
  - context/media/, context/mkt/, context/product/, context/qtclass/, context/think/, context/write/
- bylaw/org.md: 组织章程
- context/think/: 新增 mental-models.md, situation-awareness.md, situation-level.md, refactor.md, role.md
- context/write/: 新增 brochure-style.md, story-style.md（替换 style.md）
- context/health/shame.md: 羞耻感分析
- context/media/: 新增 content.md, growth.md, role.md, strategy.md, workflow.md
- gallery/sdr-write-style.md: SDR 写作风格
- profile/think_pattern.md: 思考模式文档

### Removed

- context/asset/category.md, context/asset/index.md
- context/qtcloud-think/ixd.md
- context/write/style.md（拆分为 brochure-style.md 和 story-style.md）
- example/qtcloud-think/cogitive_prism.html

### Changed

- AGENTS.md: 更新工作原则
- roadmap/qtcloud/qtcloud-think.md: 更新愿景与路线图

### Daily

- journal/: 2026-04-26 ~ 2026-04-29 日报归档

## [0.2.2] - 2026-04-26

### Changed

- qtcloud-think.md: 重构愿景和蓝图分离
  - vision/qtcloud/: 重构愿景层（default, qtadmin, qtcloud-* 系列）
  - roadmap/qtcloud/qtcloud-think.md: 核心功能、方法论、冷启动路径
  - tutorial/: 新增认知工程和驾驭工程教程
  - cognitive_engineering.md: 认知工程方法论
  - harness_engineering.md: 驾驭工程教程

### Structure

- Roadmap 结构调整: roadmap/ 目录结构优化
- Vision 结构调整: 愿景层与蓝图层分离

## [0.2.1] - 2026-04-25

### Changed

- qtcloud-think.md: 重构愿景和蓝图分离
  - vision/qtcloud/qtcloud-think.md: 定位、原则、哲学、交互设计、运行循环、独特价值、愿景
  - roadmap/qtcloud/qtcloud-think.md: 工作流、核心功能、方法论、冷启动路径

## [0.2.0] - 2026-04-25

### Added
- qtcloud-think.md: 整合思考云产品愿景（关联联想、高频问题、思考模型）
- visualization.md: 数据可视化方案
- sync.md: 协作同步机制
- internal-training.md: 内部培训蓝图
- contract.yaml: 契约配置文件

### Changed
- 重构分类理论文档：why_category_theory_work.md, category_theory_on_story.md
- 优化资产规范：asset.md → asset_spec.md
- 扩展写作风格指南：fiction_style.md, style.md
- 更新日报归档（2026-04-19 ~ 2026-04-25）

### Structure
- 新增蓝图层：roadmap/ 目录结构
- 重构语境层：context/data/, context/think/
- 优化愿景层：vision/qtcloud/

### Process
- 新增技能：逆向拆解代码生成文档 SKILL
- 完善工作流：workflow.md, delib.md
- 归档废弃文件：gallery.md, qtcloud-asset.md

## [0.1.0] - 2026-04-19

### Added
- asset-classify skill: 资产分类技能，包含 Type/Category 双轴治理模型
- CONTRIBUTING.md: 维护指南
- AGENTS.md: Agent 配置索引

### Changed
- 重构分类结构，日志/蓝图/语境/愿景/归档六类

### Structure
- .agents/skills/asset-classify/SKILL.md
- CONTRIBUTING.md
- AGENTS.md
