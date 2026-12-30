# CHANGELOG

## v0.2.13 (2026-12-30)

- fix（askUserQuestion 通知仍延迟到回答后才弹出）：v0.2.12 关闭常驻模式后仍未解决。实测追踪（window.__dshNotifyTrace）发现：提问卡片出现时 uiSession.pendingInteractions.getSnapshot() 已经有 kind: "question"，但 uiSession.sessionStatus.getSnapshot() 的 pendingInteraction 仍为 undefined（DSH 0.3 状态表滞后于提问发布源）；而 readPendingMap() 优先读 sessionStatus 并直接返回，把提问吞掉，直到回答后状态表刷新才补发通知。改为以 uiSession.pendingInteractions（registerPendingInteraction 的发布源）为权威并与 sessionStatus 合并，同时订阅两个 store，任一变化即触发判定。
- chore: 版本 0.2.12 → 0.2.13。

## v0.2.12 (2026-12-29)

- fix（**askUserQuestion 通知不第一时间弹出，回答完才出现**）：ask_user_question 的「需要你的回答」通知确实在提问瞬间创建（localStorage 去重账本 recent:input:<sessionId> 的时间戳与提问时刻一致），但常驻模式 settings.persist 默认 true 会给该通知加 requireInteraction: true；在 Windows / 遨游 Maxthon 下这个常驻气泡不会第一时间弹出，往往要等焦点切换或回答完问题后才出现，而完成/出错通知（未设 requireInteraction）正常弹出。将 settings.persist 默认值改为 false，提问通知第一时间弹出；需要常驻仍可在「设置 → 任务通知」手动勾选（已显式保存过 persist: true 的用户保持原值）。
- chore: 版本 0.2.11 → 0.2.12。

## v0.2.11 (2026-12-16)

- fix（**一个会话结束弹出 2-3 次重复通知**）：同时打开多个 DSH 浏览器标签页 / 窗口时，每个标签页里的 notify 插件都会各自检测到同一次 running true→false 并调用 `new Notification()`，同一轮完成就会弹出 N 条一模一样的系统通知（N = 打开的 DSH 标签页数；DSH 重启后旧标签页重连会累积标签页）。发送层新增跨标签页去重：完成事件用 Host 已确认的完成轮次（`uiSession.sessionStatus.reading` 的 `completedTurn`，DSH ≥ 0.3）作事件 ID，待处理交互用 Host 的 `callId` 作事件 ID，经 localStorage 账本 + Web Locks（`navigator.locks`）协调，同一事件只让一个上下文发通知；旧版宿主 / 无 callId 退回 5 秒短时间窗（按类型 + sessionId）去重，localStorage / Web Locks 不可用时退回原行为不丢通知。
- fix（**DSH 0.3 兼容回归：需要输入 / 后台工作 / 完成轮次读取失效**）：Cordis 0.3 把 `uiSession.sessionStatus` 改成嵌套服务，从 `ctx.get('uiSession')` 返回的实例上直接读 `.sessionStatus` 会抛 "cannot get property ... without inject"（被 try/catch 静默吞掉），导致待处理交互订阅、等子代理判定与完成轮次读取全部拿不到数据。新增 `getSessionStatusStore()` 经 `ctx.get('uiSession.sessionStatus')` 直接解析（旧版保留属性回退），无需改动 inject 声明，保持对旧宿主兼容。
- debug: `window.__dshNotifyXc.probe()` 新增返回 `completedTurn`。
- test: Playwright 双标签页实测：0.2.9 同一轮完成两个标签页各弹 1 条（共 2 条）；0.2.11 只弹 1 条（另一标签页跳过）。单标签页仍为 1 条。
- chore: dsh-market 宿主版本依赖 `engines.dsh` 从 `>=0.1.2-alpha.4` 更新为 `^0.3.0-rc.2`，与 DSH 0.3.0-rc.2 适配版本对齐。
- chore: 版本 0.2.9 → 0.2.11。

## v0.2.9 (2026-11-11)

- feat: 设置页左侧菜单图标从默认齿轮改为**闹钟**图标（注册 `settings.section.icon`，id 与 `settings.section` 的 `notify-xc` 对齐；随分区卸载自动清理）。

## v0.2.8 (2026-10-22)

- fix（**DSH 0.2.0+ 兼容性回归，需要输入通知完全失效**）：待处理交互数据源从 `uiSession.pendingInteractions` 迁移到 `uiSession.sessionStatus`。DSH 0.2.0 删除了前者（0.1.5-rc.2 有、0.2.0-rc.2 起为 0 处），改为 `Map<sessionId, {running, pendingInteraction, completionUnread}>`；旧代码取不到 store 后仅打一条 warning 就关闭整条链路，导致 `askUserQuestion` / 审批 / 计划审阅不再弹通知且无任何报错。新实现按两条 API 自适应（优先 sessionStatus，旧 store 保留为 0.1.x 回退），kind 映射（question / approval / plan-review）与正文拼装逻辑不变。
- fix（**点击通知不再跳转会话**）：DSH 0.2.0 删除了 `sessions.open()`，改由 `uiWorkspace.openSession()` 切换主视图。点击处理改为优先调用新 API（经 `ctx.get` 可选探测，不新增硬 inject，避免旧版宿主卡住插件激活），旧 `sessions.open()` 保留为回退；两者都没有时只记日志。
- fix（**「等子代理 / 工作流时不通知」判定降级**）：DSH 0.2.0 起会话列表快照不再提供 `jobsBySession` / `subagentsByParent`。子代理运行态改从 `uiSession.sessionStatus` 补读（列表行 `running` 对未打开的子代理可能滞后），旧字段存在时仍按原逻辑生效；新增 `recheckHeldSessions()`，让「挂起的会话在等的那批活跑完」既由列表变化、也由运行态变化驱动复查，避免 0.2.x 下漏发完成通知。
- test: 用 Node 桩浏览器环境（window / React / Notification / localStorage）直接加载 `lib/client.js` 跑三组场景验证：新版 API 形态下「需要你的回答 / 需要你的批准 / 请审阅计划」各弹 1 条、点击调用 `uiWorkspace.openSession`、任务完成通知不受影响；旧版 API 形态（`pendingInteractions` + `sessions.open`）保持可用；后台子代理运行期间不误报完成、子代理结束后补发且仅发 1 条。
- docs: README / README_EN 兼容性小节更新为「0.1.2-alpha.4 ~ 0.2.1-rc.2 实测」并说明两代客户端 API 的自适应策略。
- chore: 版本 0.2.7 → 0.2.8。

## v0.2.7 (2026-09-28)

- ui: 一键清空浮动按钮文字改成「清空通知」（保留红色计数角标，仅调整文案，无行为变化）。

## v0.2.6 (2026-09-28)

- feat: 新增「一键清空通知」——本插件可清理的通知多于 3 条时，页面**右上角**出现带红色计数角标的「清空」浮动按钮，点击立即关闭全部本插件通知（无确认弹窗），清完后按钮自动消失。
- feat: 通知生命周期登记——`sendSystemNotification` 创建的每个 `Notification` 实例登记进 `liveNotifications` Set，`onclose`/`onerror`/`onclick` 自动摘除（防泄漏）；新增 `clearAllNotifications()` 遍历关闭全部并返回清理数量。
- feat: 调试钩子扩展——`window.__dshNotifyXc` 新增 `liveCount()`（当前可清理数）与 `clearAll()`（立即清空并返回数量）。
- fix: 浮动按钮不可点——宿主全屏覆盖层是 `pointer-events:none`（CSS 继承属性），按钮初版缺 `pointerEvents:"auto"` 导致点击永远无法到达；已补上并保持覆盖层不拦截按钮外的页面点击。
- fix: 计数刷新改用 functional updater，规避陈旧闭包导致 React bail-out；挂载失败时复位 root 引用，避免卸载目标悬空。
- tech: `require("react-dom/client")` 加 try/catch 守卫——极端情况下解析失败只禁用清空按钮，不拖垮整个插件。
- ui: 按钮右上角固定定位（top:76 right:16 zIndex:1500），避开右下角 Windows 系统通知 toast 区域，深浅色自适应。
- docs: README / README_EN 新增「一键清空通知」小节，说明触发阈值、点击行为与平台限制。
- chore: 版本 0.2.5 → 0.2.6。
# CHANGELOG

## v0.2.5 (2026-09-24)

- chore（工程化规范化，无运行时改动，npm 包内容不变）：
  - 补建 `src/` 目录：此前仓库**完全没有** `src/`，现以 `lib/` 为准建立同源镜像，`index.js` / `client.js` 与 `lib/` 逐字节一致。
  - `build.ps1` 升级为统一模板（此前只做 `npm pack`）：以 `lib/` 为准校验并同步 `src/`；`-NoSync` 只校验、发现漂移即报错退出；**只清理「当前版本」的同名 tgz**，历史版本一律保留 —— profile 的 `file:` 依赖可能正指向旧版本文件。
  - 新增 CI（`.github/workflows/ci.yml`，此前**没有** `.github/`）：`lib/` 产物存在性 + `src/` ↔ `lib/` 逐字节一致性门禁 + 单元测试步骤（无测试文件时自动跳过）；新增 `publish.yml`（release 触发的 npm 官方源发布）。
  - 补充 `CLAUDE.md`（此前缺失）与 `.gitignore` 的 `CLAUDE.md` 忽略规则。

## v0.2.4 (2026-09-11)

- fix: 运行出错通知失效——旧实现尝试从 `binding.session.getSnapshot().nodes` 读取 `turn-error` 节点，但 session snapshot 实际不包含 `nodes` 字段，导致永远检测不到错误，所有会话结束都发「任务完成」通知（包括 429 限流、认证失败等错误场景）。
- fix: 改用 `binding.session.getSnapshot().lastAgentError` 字段检测 session 级别的错误，现在 429 限流、API 错误等能正确触发「运行出错」通知。
- refactor: 新增 `getLastTurnEnd()` 函数统一获取 turn 结束信息，`lastTurnError()` 和 `fireCompletionNotice()` 均使用此函数。
- refactor: `lastAssistantText()` 暂时返回空字符串（当前 session snapshot 不包含聊天节点），未来可通过 projection 系统访问 `assistant-step` 节点时再实现。
- note: 当前仍无法区分「用户主动中断」和「正常完成」，因为 session snapshot 不包含 turn 结束原因的详细信息（`interrupted` / `aborted` 等）。未来可通过 projection 系统或事件窗口访问 `turn/end` 事件时再细化。

## v0.2.3 (2026-09-08)
 (2026-09-08)

- chore: package.json 新增 `engines.dsh: ">=0.1.2-alpha.4"`，供 dsh-market 展示宿主版本要求并参与兼容性过滤；无功能改动。

## v0.2.2 (2026-09-04)

- fix: 主会话派出后台子代理（或后台任务未跑完）时误报「任务完成」。根因：完成判定只看会话列表里 `running true->false` 边沿，而 agent 把活交给后台子代理后会**让出回合**等结果投递，此时 agent 驱动确实停了，会话却远没结束，于是弹出完成通知（还会连着弹子代理一条）。
- fix: 完成判定加两道闸（`waitForBackground`，默认开）：① `hasLiveBackgroundWork` —— 从会话列表快照自带的 `byId`(parentId/running) / `subagentsByParent`(activity running) / `jobsBySession` 三个映射递归判断该会话是否仍有在跑的子代理（含孙代理等更深层级）或未结束的**代理类**后台任务（kind ∈ subagent|agent|workflow|ralph|goal），有则挂起不通知，等工作全部结束后补判一次；② `DONE_GRACE_MS` 1.2s 宽限期 —— 到点重读快照，期间会话被结果唤醒重新 running 或又派了新活就不发（顺带躲开状态帧到达顺序造成的瞬时误报）。
- design: 后台 shell 任务（`pwsh` / `bash` run_in_background，含常驻 dev server）**不参与**压制定通知的判定 —— 这类任务可能一直 running，用它压通知会把「任务完成」永久吞掉；代理类任务跑完必结束，所以可以放心挂起。
- feat: 设置页新增「等子代理 / 工作流时不通知」开关（关掉即恢复旧行为）；「任务完成」与「运行出错」两类通知共用这套判定。
- chore: 调试钩子新增 `window.__dshNotifyXc.probe(sessionId)`，直接看某会话是否被判为「仍在等后台工作 / 已挂起 / 有未发出的定时器」，便于排查「为什么没弹通知」。

## v0.2.1 (2026-09-03)

- fix: 移动端权限误报「已拒绝」——iOS 16.4+ 普通 Safari/Chrome 标签页中 Notification API 虽存在但永远无法授权，Android WebView / 微信、QQ、钉钉、飞书等 App 内置浏览器通知权限被宿主强制禁用；旧实现只按 `'Notification' in window` 判断，这些环境会误显示「已拒绝」及桌面端无用指引。
- fix: 补全移动端能力检测——iOS 的系统通知仅有 Service Worker Web Push 一条路（需 HTTPS + 添加到主屏幕 + 网站注册 SW），本插件基于本地 new Notification() 未接入该机制，iOS 上一律弹不出；WebView / 微信、QQ 等内置浏览器同样不支持。全部按「不支持」置灰设置页并按环境分场景提示，不再误导用户去处理「已拒绝」。
- ui: 「权限被拒绝」指引改为跨浏览器通用文案（不再只有 Chrome 地址栏操作）。

## v0.2.0 (2026-09-02)

- feat: 新增「运行出错通知」——会话本轮以 turn-error 结束时弹通知，与任务完成互斥；工具级失败/用户中断不通知。
- feat: 通知类型可配置——任务完成 / 需要输入 / 运行出错 三类各自独立开关，共享发送模式。
- feat: 需要输入通知常驻（requireInteraction，可配置），通知带 DSH 官方图标（/favicon.svg）。
- feat: 通知显示工作区归属（[工作区名] 前缀，可配置）。
- feat: 移动浏览器不支持 Notification API 时，设置页置灰并提示不支持。
- chore: 设置模型升级 v2（v1 自动迁移）；移除 BUNDLE_VERSION。
- ui: 测试按钮移至标题栏右对齐；移除设置页底部摘要行。

## v0.1.1 (2026-09-02)

- docs: README 中英双份重写，对齐 xc 系列插件文档风格（徽章、核心特性、安装、配置、使用、兼容性章节）。

## v0.1.0 (2026-09-?)

- 全新插件：基于 dsh-agent-notify 1.0.0 面向新版 DSH（0.1.2-alpha.4）的兼容性重写。
- 修复 dsh-agent-notify 在新版 DSH 启动报错：
  - 移除不存在的 `@deepseek-ai/dsh-client-runtime` require 与其 inject 声明（bundle 物化时 require 命中模块表 throw 是启动失败的根因）。
  - `dsh.client.inject` 改为新版实际存在的 client bundle（dsh-client-connection / dsh-client-ui-slots / dsh-client-ui-session / dsh-api-session-controller）。
- 适配新版数据层：
  - 待处理交互改读 `ctx.uiSession.pendingInteractions`（Map store，kind ∈ approval|question|plan-review），替代已移除的 `summary.pendingInteraction`。
  - 设置页注册改为 `ctx.slots.inject("settings.section", ...)` 包裹，对齐新版 slot 契约（id/order/label）。
- 保留 dsh-agent-notify 全部行为：任务完成/需要输入系统通知、三种发送模式、子代理过滤、点击直达会话、自动授权、测试按钮、localStorage 设置、防误报基线。
- 目录结构与代码风格对齐 dsh-session-xc：package.json manifest（dsh.bundle.patch + dsh.client）、cordis.patch.yml、build.ps1、双语文档。
