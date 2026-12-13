# 配置说明（v0.3.0 起新增的字段）

原版字段（`dsh.*`、`snowluma.*`、`allow/deny`、`social*`、`slang` 等）的说明见 [../../README.md](../../README.md)「安装与配置」，含义未变。
本文只列 v0.3.0 起新增的配置段、工具开关和状态文件。所有字段都可省略，省略即取下表默认值；**默认值都是安全的**。
修改 `config.json` 后需要重启桥接；修改 `socialV2.tools.*` 还需要重启 DSH（MCP 工具清单在 DSH 启动时读取）。

## `continuity` —— 人际连续性

| 字段 | 默认 | 说明 |
| --- | --- | --- |
| `enabled` | `true` | 总开关。关闭后不记录人物、不处理成员事件、不注入【在场人物】 |
| `sharePolicy` | `"identity"` | `none` / `identity` / `shared`，见 [CONTINUITY.md](CONTINUITY.md) §4；非法值按 identity 处理 |
| `injectPeople` | `true` | 是否在二代唤醒提示词里注入【在场人物】 |
| `injectMaxPeople` | `8` | 每次最多注入几个人 |
| `injectMaxChars` | `1500` | 【在场人物】小节的字数上限（成本护栏） |
| `reconcileOnConnect` | `true` | 连上 SnowLuma 后拉成员名单对账（首次部署建档 / 补记漏掉的入退群） |
| `joinEvents.wake` | `true` | 入群事件是否唤醒二代会话 |
| `joinEvents.wakeOn` | `["stranger","knownElsewhere","returning"]` | 哪些入群分类会唤醒 |
| `leaveEvents.wake` | `false` | 退群事件是否唤醒 |
| `dedupeWindowMs` | `600000` | 入/退群事件去重窗口 |
| `pruneListedAfterDays` | `0`（关） | 保留策略：删除这么多天未出现、无记忆、未被管理员设定的 `listed` 记录 |
| `groups.<群号>.label` | `""` | 群标签。在 `identity`/`shared` 策略下，别的群里会显示「也在『标签』见过」；不设则只显示「另外 N 个群」 |
| `groups.<群号>.sharePolicy` | 继承 | 只能比全局更严 |
| `groups.<群号>.recordable` | `true` | `false`：该群不写人物库、不被其它群看见、AI 不能在该群记人 |

> `config.example.json` 里的 `groups` 用的是**示例群号 10001 / 20002**，部署时请删除或改成真实群号。

## `admin` —— owner 私聊管理通道

| 字段 | 默认 | 说明 |
| --- | --- | --- |
| `enabled` | `true` | 关闭后 owner 私聊不再处理管理命令；模式/权限类斜杠命令仍被拦截，不会透传 |
| `naturalLanguage` | `true` | 是否识别「切换到 agent 模式」等固定句式（正则，不经过模型） |
| `safeMode` | `"reserved2"` | 降级、紧急关闭、自动回落的目标（`chat` / `reserved` / `reserved2`） |
| `defaultAgentLevel` | `"L1"` | `/mode agent` 不带级别时的默认级别。控制台未指定时用 L2 |
| `confirmCodeDigits` | `4` | 确认码位数（4~8） |
| `requestTtlMs` | `120000` | 确认码有效期 |
| `maxConfirmAttempts` | `3` | 每个申请最多尝试次数 |
| `maxPendingRequests` | `3` | 同时待确认的申请上限 |
| `idleTimeoutMs` | `1800000` | 高权限闲置自动回落；`0` = 关闭（不建议） |
| `maxElevatedMs` | `{ "L1": 14400000, "L2": 7200000, "L3": 3600000 }` | 各级别最长持续时间 |
| `hibernateChatSessions` | `true` | 进 agent 时聊天会话休眠、回落后原样复用（v1.0.3）；`false` = 切换即归档（旧行为） |
| `dormantMaxMs` | `86400000` | 休眠会话最长保留多久，超过归档 |
| `handover` | `true` | 记录 owner 私聊往来，并在 owner 会话因切换换新 / 恢复时注入交接（只含 owner 私聊、已脱敏）；`false` = 不记录不注入 |
| `totpMaxFailures` | `5` | TOTP 连续失败多少次锁定 |
| `totpLockMs` | `900000` | 锁定时长 |
| `allowL3` | `true` | `false` = 任何入口都不能开 L3。未配置 TOTP 时 L3 本来就不可用 |
| `externalEscalation` | `"revert"` | 发现外部把模式改成 closed-agent 时：`revert` 回退并告警；`alert` 只告警 |
| `showPrivateNotes` | `false` | 管理通道 `/whois` 是否显示私聊来源记忆的原文（默认只显示条数） |
| `pinChatReadOnly` | `true` | 群友会话建好后顺手钉 `read-only` 权限预设（纵深防御，失败不影响聊天） |
| `approvalArgsMaxChars` | `600` | 审批消息里参数展示的字数上限 |
| `consoleEscalationCooldownMs` | `600000` | 高权限回落后多久内控制台不能提权（高权限期间控制台一律不能提权）；QQ 管理通道的申请+确认不受影响 |
| `allowCustomAgentPreset` | `false` | `true` 时 L2/L3 改用控制台「封闭 Agent 使用的 DSH 预设」里选的 preset —— **那样没有桥接的审批闸门**，不建议 |

TOTP 秘密**不在** `config.json` 里：用 `npm run admin:totp-setup` 写入 `state/admin/totp.json`，或设置环境变量 `QQ_BRIDGE_TOTP_SECRET`。

## `crossGroup` —— 跨群受控查询

| 字段 | 默认 | 说明 |
| --- | --- | --- |
| `enabled` | `false` | 总开关 |
| `links` | `[]` | 有向链接：`{ "from": "<群号>", "to": "<群号>", "allow": ["presence", "activity"] }`。模板里的链接是示例 |

## `socialV2.tools` 新增开关（默认都是 `true`）

| 开关 | 工具 | 说明 |
| --- | --- | --- |
| `personProfile` | `qq_get_person` / `qq_note_person` | 按 QQ 号查看/记录人物（按可见范围过滤；只能写当前会话作用域） |
| `requestMode` | `qq_request_mode_change` | 只在 owner 私聊会话里登记申请；不能执行、不能确认 |
| `crossGroup` | `qq_cross_group_query` | 还需要 `crossGroup.enabled` 与链接授权 |
| `schedule`（v1.1.0） | `qq_schedule_create / list / update / delete` | AI 在管理员私聊里登记定时任务（定时任务的总开关在控制台「定时任务」页面，和这个工具开关是两回事）。见 [SCHEDULER.md](SCHEDULER.md) |
| `webImage`（v1.1.1，**默认 `false`**） | `qq_search_images` / `qq_preview_image` / `qq_send_web_image` | 管理员私聊里搜图并发送：只能发搜到且看过的候选，图片由桥接安全下载；搜索词会发给 Bing。必须显式设为 `true`，改后重启 DSH |
| `handoverMemory`（v1.1.0） | —（不是工具） | 切到 agent 时，把二代仿真里 AI 在管理员私聊记下的长期记忆（最多 1500 字，只取管理员私聊）一起交接；`false` = 只交接最近的私聊往来 |

## `socialV2.compact` —— 会话太长时自动压缩（v1.1.1）

| 字段 | 默认 | 说明 |
| --- | --- | --- |
| `enabled` | `true` | 桥接提前压缩的总开关；`false` = 交给 DSH 自己压缩（deepseek-flash 窗口 100 万，DSH 约 80 万时压） |
| `thresholdTokens` | `300000` | 某个二代会话最近一步读的 token 超过它，就在这一轮结束、会话空闲后执行一次 DSH 的 `/compact`（范围 5 万～80 万；再往上 DSH 自己会先压） |
| `cooldownMinutes` | `120` | 同一个会话两次自动压缩的最小间隔（失败也算） |

控制台「令牌与花费 → 上下文压缩」可以直接改：选「提前压缩」并填几万 token（5～80），或选「交给 DSH 自己压缩」；卡片里还列出每个会话上一步读了多少。

压缩只把较早的历史换成摘要，桥接自己的记忆（群规则、话题、印象）不受影响；压缩后下一次唤醒会重新完整给黑话表、表情块和角色卡。

## 定时任务与定时静默（v1.1.0）

这两项的设置**不在 `config.json` 里**，在桥接控制台改（「定时任务」页面；「运行总览 → 静默开关」），保存在 `state/scheduler.json` 与 `state/silence-schedule.json`，改完立即生效、不用重启。
说明见 [SCHEDULER.md](SCHEDULER.md)、[SILENCE.md](SILENCE.md)。

## 管理员私聊托付群会话（v0.4.2，默认关闭）

每个 QQ 会话（群、私聊）在 DSH 里是独立的 AI 会话，会话令牌只能发到自己的会话。所以你在私聊里说「去 X 群说两句」，
私聊里的 AI 发不出去（以前会回答「令牌不对」）。打开这个工具后，私聊里的 AI 可以把这件事**托付**给 X 群**自己的**会话：
桥接把托付交过去并唤醒它，由群会话看着群里的上下文自己组织语言、用自己的令牌发言。会话之间的隔离不变。

| 配置 | 默认 | 说明 |
| --- | --- | --- |
| `socialV2.tools.ownerRelay` | `false` | 开关，对应工具 `qq_ask_group_session`。必须显式设为 `true`；改动后重启 DSH 才会出现在工具列表里 |
| `socialV2.ownerRelay.maxPerHour` | `10` | 每小时最多托付次数（全部群合计） |
| `socialV2.ownerRelay.maxPerTargetPerHour` | `5` | 同一个群每小时最多托付次数 |
| `socialV2.ownerRelay.maxChars` | `300` | 托付内容最长字数 |
| `socialV2.ownerRelay.ttlMs` | `1800000` | 托付等待群会话处理的最长时间（30 分钟），过期丢弃 |
| `socialV2.ownerRelay.notifyOwner` | `true` | 每次托付后桥接私聊告诉你转交了什么 |

限制：只在二代仿真（reserved2）下可用；只有你本人私聊（`private:<ownerQQ>`）的会话能托付；目标只能是白名单里的群；
目标群开着静默模式时拒绝；托付内容会过敏感信息过滤，只保存在内存里（不落盘）；每次托付或被拒都记入管理审计（`/audit`）。
群会话按群里的情况决定怎么说；明显不合适的托付（比如会泄露私聊内容）它可以不做。

## 管理员私聊跨群查看与群长期规则（默认关闭）

会话之间默认互相隔离：私聊里的 AI 看不到群里的消息，它记下的东西也只存在私聊会话自己的记忆里，所以你在私聊里说「群里以后要这样」，群里的 AI 是看不到的。打开这个开关后，**只有你本人的私聊**会话多两个工具：

| 工具 | 作用 |
| --- | --- |
| `qq_owner_peek_group` | 只读查看某个白名单群最近的消息（≤50 条）、该群会话的记忆摘要和长期规则。不会标记那个群的已读，也不能在那个群发言 |
| `qq_owner_group_rule` | 给白名单群增删「长期规则」（每群 ≤10 条，每条 ≤200 字）。规则由**桥接**写进那个群会话的记忆，之后每次唤醒都注入【管理员为本群设定的长期规则】；群会话自己的记忆工具改不动、清不掉 |

| 配置 | 默认 | 说明 |
| --- | --- | --- |
| `socialV2.tools.ownerGroupAccess` | `false` | 开关。必须显式设为 `true`；改动后重启桥接，并重启 DSH 才会出现在工具列表里 |

不变的边界：在群里说话仍然只能走托付（`qq_ask_group_session`），私聊的令牌依旧不能直接往群里发；规则只用于说话习惯，不能改模式、权限或安全设置（那些只能用管理通道命令）；查看与增删规则都记入管理审计，增删规则会私聊通知你。

## 撤回、账号门面操作、云语音（PR #4，全部默认关闭）

来自 PR #4（qjjer），按项目的安全约定重做。开关都在 `socialV2.tools`，必须显式设为 `true`；改动后重启桥接，并重启 DSH 才会出现在工具列表里。控制台「二代仿真 → 工具开关」可以直接勾。

| 开关 | 工具 | 说明 |
| --- | --- | --- |
| `recall` | `qq_recall` | 撤回 AI 自己发的消息。只认本会话里它自己发出去的消息 ID，撤不了别人的；QQ 约 2 分钟内才能撤 |
| `qzonePost` | `qq_qzone_post` / `qq_qzone_delete` | 发说说 / 删说说 |
| `qzoneComment` | `qq_qzone_comment` | 评论说说。⚠️ 空间评论发出后没有接口能删 |
| `qzoneLike` | `qq_qzone_like` | 点赞 / 取消赞 |
| `qzoneRead` | `qq_qzone_list` / `qq_qzone_feeds` / `qq_my_profile` | 只读 |
| `setSignature` / `setNickname` | `qq_set_signature` / `qq_set_nickname` | 改签名 / 昵称；改之前存下旧值，控制台可一键改回。⚠️ 改签名时 QQ 会把新签名**自动同步成一条好友可见的说说**（QQ 自己的行为，接口关不掉，改回签名也不会删掉它）；确认预览里会提示，不想要就去空间手动删 |
| `setOnlineStatus` / `setInputStatus` | `qq_set_online_status` / `qq_set_input_status` | 在线状态 / 「正在输入」（只对管理员显示） |
| `speak` | `qq_speak` | 云语音（Edge TTS）。⚠️ 要念的文字会发给微软的服务器；需要本机 `python -m pip install --upgrade edge-tts`（≥ 7.3，旧版会一直 403）。可用 `socialV2.voice.ttsVoice` 设默认音色、`EDGE_TTS_CMD` 指定命令 |

除 `recall` 和 `speak` 外，这些操作**只在管理员本人的私聊里**能用：桥接按会话令牌认人，群里谁叫 AI 做都会被拒，这一条没有开关。这些是 NapCat 的扩展接口（已对照 NapCat 源码核对动作名和参数）：发说说、删说说、签名、昵称、在线状态、正在输入在 NapCat 4.18.38 上就有；**读说说 / 读动态 / 点赞 / 评论要 NapCat 4.18.42 或更新**（4.18.38 还没有，调用会报「不支持」；4.18.42 已在 macOS 上实测）。SnowLuma（v2.3.4 起）这些接口和参数都对得上（已对照源码，尚未实测）。

`socialV2.account`（控制台「二代仿真 → 账号门面操作」可改）：

| 配置 | 默认 | 说明 |
| --- | --- | --- |
| `confirm.<操作>.owner` | `true` | 你在私聊里发消息叫它做时，要不要先发预览、等你回复「确认 6 位码」。操作：`post` / `deletePost` / `comment` / `signature` / `nickname` |
| `confirm.<操作>.proactive` | `true` | 它自己主动做时（定时、主动冒泡、补收消息等）要不要确认。「你叫的」还是「它主动的」由桥接判断，AI 改不了 |
| `persona` | `follow` | 说说、评论、签名、昵称用哪个人格写：`follow` 跟私聊的人格卡；`global` 跟全局默认；或写一张人格卡的名字。和私聊不同时，先由专用的写作会话按那张卡改写，确认预览里同时列出原稿 |
| `limits` | 说说 3、删说说 10、评论 5、点赞 30、签名 5、昵称 3 | 每天最多几次（按定时任务设置的时区算日期；0 = 不允许） |
| `commentDelaySeconds` | `120` | 评论确认（或免确认）后再等多少秒才真正发出，期间回复「撤销 6 位码」可拦下；0 = 不等 |
| `confirmTtlSeconds` | `600` | 确认码有效期 |
| `allowPublic` / `defaultUgcRight` | `true` / `4` | 能不能发「所有人可见」的说说；默认可见范围（1 所有人 / 4 好友 / 64 仅自己）。AI 还可以选 16（只给指定的人看）或 128（**不给**指定的人看，注意不是「指定人可见」） |

管理员回复的「确认 / 取消 / 撤销 6 位码」由桥接在交给 AI 之前截下，AI 看不到也替你确认不了；待确认的操作只在内存里，桥接重启后作废。

## `socialV2.sticker.maxBytes` —— 表情单张大小上限（默认 `10485760`，即 10MB）

AI **收藏**群友的表情、**发送**收藏表情时，桥接会先自己下载并校验图片（DNS 固定、逐跳校验、限制大小），再以 base64 交给网关；超过这个上限就拒绝。

- 取值范围 256KB ～ 40MB，超出按边界处理，非法值回到 10MB。上界是给传输留的余量：base64 会膨胀约 1/3，40MB 编码后约 54MB，仍在接口平台单条消息 64MB 的上限内。
- **不影响图片识别**：把聊天图片 / 表情图交给模型看（含 `qq_get_sticker_image`）用的是另一个配置 `socialV2.media.maxBytes`（上游 r4 引入，默认 8MB，范围 256KB～20MB；同组还有 `maxPixels` 默认 64MP、`maxCount` 默认 5 张）。
- 直连 SnowLuma（不经接口平台）时，SnowLuma 自身对单条消息的大小限制没有实测过；遇到发送失败可以先调小这个值。

## `socialV2.sticker.collect.tempDir` —— NapCat 收藏表情用的临时目录（默认留空）

只在网关是 NapCat 时用到：NapCat 的 `add_custom_face` 只接受本地文件路径，桥接会把已校验的表情字节写成一个随机名、权限 0600 的临时文件交给它，调用结束立即删除。
留空时：macOS 用 QQ 沙盒容器里的 `~/Library/Containers/com.tencent.qq/Data/tmp`（App Store 版 QQ 读不到系统临时目录），其它系统用系统临时目录。SnowLuma 不用这个目录。

## `dsh.provider` / `dsh.model` / `dsh.reasoningEffort` / `dsh.vision` —— 模型选择（v1.0.2 起可在控制台改）

推荐在桥接控制台「运行总览 → DSH 模型与思考强度」里选：提供方、模型、思考强度三个下拉联动，选项全部来自 DSH 的模型目录（`session.modelCatalog`），
保存后对已有会话的下一条消息生效，不用重启桥接。手改 `config.json` 也可以，重启桥接后生效。

| 字段 | 默认 | 说明 |
| --- | --- | --- |
| `dsh.provider` | `deepseek-official` | 提供方。DSH 桌面版 0.2.1 起 DeepSeek 自家的提供方叫 `deepseek-account`。其它提供方是第三方：QQ 里的聊天内容会发给它们，控制台会提示隐私并在保存前再确认一次 |
| `dsh.model` | `deepseek-flash` | 模型 id（DeepSeek-V4.1-Flash，能看图） |
| `dsh.reasoningEffort` | `max` | 思考档位：`off` / `minimal` / `low` / `medium` / `high` / `xhigh` / `max`，具体模型支持哪些以 DSH 目录为准；留空 = 用模型默认。`off` 是关闭思考，回复更快但工具调用和人格一致性可能变差。模型没有思考档位时自动不带这个参数 |
| `dsh.vision` | `auto` | 看图能力：`auto` = 只有核实过能看图的模型（目前是 DeepSeek 的 `deepseek-flash`）才把 QQ 图片交给它，其余模型把图片、表情改成文字占位（避免整条消息被拒）；`yes` / `no` = 手动指定 |

- 控制台保存时由服务端按目录硬校验：提供方 / 模型不在目录里、档位不在该模型的列表里都会拒绝；目录读不到时**不保存**（返回 503），聊天照常按原配置进行。
- 价格表（`src/model-prices.js`）只收录 DeepSeek 自家的价目；换到其它模型后，「令牌与花费」的金额按 DeepSeek-V4.1-Flash 估算并标「估算」。
- 只有控制台能改模型：AI 的令牌调不了这些接口，QQ 私聊管理通道也没有改模型的命令。
- 和思考强度一样，切换会同时写入 DSH 的全局默认（`~/.dsh/settings.yaml` 的 `agent-default-model`），Web GUI 里新建会话的默认模型也会跟着变。

## `dsh.baseUrl` —— DSH 地址（默认留空 = 自动识别）

留空时按顺序识别：桌面版固定端口 19387 / 命令行版 3080 → 都连不上时查 DSH 桌面版进程正在监听的回环端口（DSH 桌面版 0.2.1 起每次启动换随机端口），
并用未登录请求的 401 提示文字确认确实是 DSH。DSH 不可用期间桥接每 10 秒重新识别一次，DSH 重启换端口后会自动跟上。
显式填写时一律照用、不做发现（DSH 跑在别处或别的端口时才需要填）。

## `snowluma.viaPlatform` —— 经接口平台连接（默认 `false`）

为 `true` 时，`snowluma.wsUrl` / `httpUrl` / `accessToken` 指向接口平台（与桥接平行的 `interface-platform/`）的 OneBot 兼容入口，令牌是平台的数据令牌：

- token 自愈不再扫描 SnowLuma 目录（`homeDir` / `launcherPath` / `SNOWLUMA_HOME` 一律忽略），也不跟随发现到的端点 —— 否则会拿到 SnowLuma 的真实地址、绕过平台直连；
- 等同于强制 `followDiscoveredEndpoint: false`。

一般不用手改：在控制中心「接口平台 → 设置」点「接入桥接」，会写好这几个字段并把原值备份到 `state/platform-link-backup.json`，「恢复直连」可还原。「接入桥接」时数据令牌和地址由平台经管理接口交给控制中心，控制中心不读平台的文件，所以平台必须正在运行。详见同级目录的 `interface-platform/README.md`。

## `snowluma.backfill` —— 断线期间错过的消息，恢复后补收（v1.1.2）

电脑睡眠（比如 Mac 合盖）、NapCat 重启、桥接停过的时候，这段时间群里和私聊的消息不会作为事件推给桥接，AI 也就不知道有人 @ 过它。
桥接发现两次事件包隔得太久，就在连接恢复后用 `get_group_msg_history` / `get_friend_msg_history` 把这段时间的消息补收进未读。

| 字段 | 默认 | 说明 |
| --- | --- | --- |
| `enabled` | `true` | 总开关 |
| `gapMs` | `120000` | 两次事件包隔了这么久就认为断过（心跳 30 秒一次；范围 1～60 分钟） |
| `settleMs` | `10000` | 恢复后等多久再补收 |
| `maxAgeMinutes` | `360` | 比这更早的消息只记下，不唤醒 AI |
| `maxPerConversation` | `50` | 每个会话最多补几条 |
| `lookbackMs` | `60000` | 从断线前最后一个事件包再往前多看一点，防止边界上的消息漏掉（重复的按消息 ID 去掉） |

- 只在二代仿真里补收（其它模式会把旧消息逐条交给模型回复），其它模式只在活动记录里提醒「可能错过了」。
- 补收的消息带 `backfill: true` 和原始发送时间；有 @ / 私聊等直接找 AI 的，照常排唤醒，唤醒提示最前面会说明这是补收的。
- **补收的消息不执行任何命令、审批、确认码、角色切换**；管理员私聊里补收到的命令只私聊提醒你「没有执行，需要的话重发」。
- 补不回来的：拍一拍、入群等通知事件；断线期间被撤回的消息。

## 状态文件（`state/`，不入库）

| 文件 | 内容 |
| --- | --- |
| `state/social/people.json`（+ `backups/`） | 人物库 |
| `state/admin/control.json`（+ `backups/`） | 当前模式/级别、申请记录、TOTP 防重放计数、审批编号 |
| `state/admin/audit.jsonl`（滚动 `.1`~`.5`） | 管理审计（哈希链） |
| `state/admin/totp.json` | TOTP 秘密（如果用文件方式） |
| `state/mode.json` | 原版的模式兜底文件，v0.3.0 额外写入 `level` |
| `state/admin/owner-transcript.json` | （v1.0.3）owner 私聊往来记录，切换模式时交接用；脱敏、限长，0600 |
| `state/scheduler.json` | （v1.1.0）定时任务：总开关、默认时区、安全限制、任务列表、执行记录；0600 |
| `state/silence-schedule.json` | （v1.1.0）定时静默：时间段、时区、静默期间的行为选项；0600 |
| `state/sticker-describe-session.json` | （v1.1.1）一键补表情说明用的专用看图会话 ID 与 preset；删掉会在下次使用时重建 |
| `state/account-writer-session.json` | 账号门面人格改写用的专用写作会话 ID 与 preset；删掉会在下次使用时重建 |
| `state/account-quota.json` | 账号门面操作当天已用的次数 |
| `state/account-history.json` | 账号门面操作记录（最近 200 条：发了什么、改之前是什么）；删掉就没有记录，也不能再一键改回 |
| `state/prompt-blocks.json` | （v1.1.1）各会话上次完整拿到的黑话表 / 表情块指纹（只存指纹）；删掉只会让下一次唤醒重新完整给 |
| `state/role-backups/` | （v1.1.1）「恢复默认人格」时，改过的那份角色卡先备份到这里（每个人格最多 10 份，0600）；可以随时删 |
| `state/upstream-seen.json` | （v1.1.2）最后一次收到 QQ 事件包的时间（每分钟最多写一次），桥接停过之后用来发现断档、补收错过的消息；可以随时删 |
| `state/current-role.json` | 当前人格与手动静默：`{ role, mode }`；（v1.1.2）可选的 `byKey` 按会话单独设置人格卡，值为人格名或 `null`（这个会话不挂卡），不在里面的会话用全局 `role`。读的时候人格名和会话 key 都重新校验；建议在控制台「人格与角色 → 按会话设置人格」里改 |
| `state/role-seen.json` | （v1.1.0）每个会话读到的角色卡版本（只存会话 ID 与指纹，不存内容）；删掉只会让各会话下一次唤醒再收到一次当前角色卡；0600 |
