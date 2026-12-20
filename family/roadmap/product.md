配套后端不用按“大系统”来建，按前面收敛出的主线——家庭共享事实 + 状态流 + 提醒——拆成几个薄模块就够了。尤其要围绕你那两张真实截图的坑来设计：群聊“OK/👌”不等于认领、红糖先口播后补拼多多截图、两个件都在港汇中心、上午门没开属于异常状态。

一、MVP 必须有的后端模块

1. 账号与家庭租户（轻量）

· 微信小程序登录，拿到 openid / unionid。
· 家庭圈（租户）创建、邀请码加入：咱们仨。
· 成员表：family_id、user_id、display_name（我/爸/妈）、role（只做 owner/member，不做复杂权限）。
· 数据隔离：所有包裹、位置、动态都挂 family_id。
· 你说已有账号系统，这里主要补一个 家庭租户字段 和成员关系即可。

2. 包裹条目与状态机

核心对象不是“快递单”，是家庭里的一个待办事实条目。建议抽象成 items，type=’parcel‘，以后医药、家务可以复用。

字段：

· 基础：id、family_id、type、title（古法红糖/极兔包裹）、recipient、source
· 取件：code（H-3-19004 / 16-5-0578）、tail（4974）、station、courier、tracking_no、delivered_at、area（港汇中心）
· 状态：status、claimed_by、picked_by、location、note
· 时间：created_at、updated_at、archived_at

状态机要严格：
waiting → claimed → picked → stored → archived
允许的旁路：

· waiting → picked（直接取）
· 任意未归档状态可追加异常备注，但不改变状态（比如门没开还是 waiting）
· 支持“撤销认领”回 waiting，防止我点了认领但去不了

3. 事件日志（家庭记忆的核心）

每次动作写一条 item_events，只追加不修改：

· 谁、什么时候、做了什么、补充了什么文本
· 来源类型：chat_paste、pdd_screenshot、jietu_sms、manual、system_reminder

这样详情页的“动态”就是真实时间线，也保留“我：OK（只是知道了，未认领）”这类上下文，而不是只存最终状态。

4. 多源录入与解析/合并（最值钱的部分）

真实输入很脏，后端要做三件事：

a) 原文留档

· 接收粘贴文本、截图 OCR 文本、语音转文字结果，先存 raw_inputs，再做解析。
· 截图走对象存储 + OCR，解析失败可人工改。

b) 规则解析器

· 极兔短信：【极兔速递】凭16-5-0578到港汇极兔专营形象店取尾号4974包裹 → 提取 courier/code/station/tail。
· 拼多多订单：取件码 H-3-19004、中通快递:79170109462716、今天14:18送达、兔喜快递超市代收点（港汇中心商业街菜鸟驿站-101）。
· 口语句：“红糖到了。去拿一下哦” → title=红糖，无 code，标记待补全。
· 异常句：“两个都没拿哦。红糖上午没拿到，门没开” → 作为异常备注，关联到待取条目。

c) 去重与合并（关键）
同一家庭、未归档条目中，满足任一条件就合并补全，而不是新建：

· 取件码相同
· 运单号相同
· 同驿站/同区域 + 标题相似 + 时间窗口内（如 24h）
· 已有“红糖”条目，再导入拼多多截图 → 补 code/station/courier/tracking_no

合并时只补空字段、追加事件，不覆盖已有人工确认的信息。

5. 协作动作与并发安全

接口化：

· claim：waiting → claimed，记录 claimed_by；若已被别人认领，返回当前状态并提示。
· pickup：→ picked，记录 picked_by；waiting 可直接跳。
· store：→ stored，必须选位置。
· archive：→ archived。
· addNote：追加异常/情况，不改状态。
· undo：撤销认领/取件（至少撤销认领）。

每个写操作带 Idempotency-Key，防止微信里连点造成重复事件。并发用版本号或条件更新（WHERE status=’waiting‘）。

6. 同区域/顺路聚合

· 驿站归一化：把“港汇中心商业街菜鸟驿站-101”和“港汇极兔专营形象店”归到 area=’港汇中心‘。
· 查询待取列表时，返回 same_area_count 和分组提示：“港汇中心有 2 件待取：红糖 + 极兔，可顺路一起拿”。
· 可以用简单映射表 + 关键词规则，不需要地图。

7. 提醒与通知

· 定时任务/延迟队列：
  1. 待取超过截止时间没人认领 → 提醒一次。
  2. 已取但 X 小时没选存放位置 → 提醒一次。
  3. 异常备注后（门没开）→ 次日或指定时间再提醒。
· 通知渠道：
  · 微信小程序订阅消息（需要用户授权）
  · 可选：企业微信/群机器人 webhook 同步一句人话，比如“妈，南门驿站那个件今天截止，谁顺路？”
· 提醒去重：同一条目同类型只发一次，除非状态变化或用户手动“再提醒”。

8. 家庭配置与字典

· 成员列表
· 常用存放位置：鞋柜、玄关、客厅、厨房、冰箱、阳台
· 常去驿站/区域映射：港汇中心 → 兔喜代收点/极兔形象店
· 提醒开关：remind_deadline、remind_location
· 这些就是“我的”页面数据来源。

9. 数据模型草案（够 MVP）

· families(id, name, created_at)
· family_members(family_id, user_id, display_name, role)
· items(id, family_id, type, title, recipient, code, tail, station, courier, tracking_no, delivered_at, area, status, note, claimed_by, picked_by, location, created_at, updated_at, archived_at, version)
· item_events(id, item_id, family_id, actor_id, event_type, text, source, created_at)
· raw_inputs(id, family_id, source, raw_text, image_url, parsed_json, item_id, created_at)
· storage_locations(id, family_id, name, sort)
· area_rules(id, family_id, keyword, area_name)（港汇中心）
· reminders(id, item_id, family_id, type, due_at, sent_at, status)

10. API 草案

· POST /auth/wx-login
· POST /family / POST /family/join
· GET /items?status=waiting|archived
· POST /items/parse（传文本/OCR结果，返回草稿，不落库）
· POST /items（落库或合并）
· POST /items/:id/claim|pickup|store|archive|note|undo
· GET /items/:id/events
· GET /config / PUT /config（位置、提醒开关、成员）
· POST /raw-inputs（上传截图/文本）

二、第一周可以砍掉或硬编码的

· 复杂 OCR 训练：先用现成 OCR + 正则，识别不准就人工补。
· 地图/路径规划：只用 area 分组提示。
· 复杂权限/审批：家庭三人不做 RBAC。
· 多维统计报表：不做。
· 三维收纳：不做。
· 财务：不做。

三、怎么接到你现有“量潮”体系

· 账号系统直接用现有的，补 family_id 租户。
· 组织管理不急着迁，只做轻量家庭成员表。
· items + events + reminders 做成通用“家庭记忆条目”底座，后面医药就是 type=’medicine‘，家务位置就是 type=’storage‘，拿快递是第一个验证场景。
· 小程序端直接调后端 API，跳过 App 打包，父母用微信授权即可。

一句话：后端最核心的不是 CRUD，而是原文留档 → 解析 → 合并去重 → 状态机 → 事件时间线 → 提醒。把这六件事做薄做稳，拿快递闭环就能跑；把这套抽象留住，医药和家务以后不用重写底座。
