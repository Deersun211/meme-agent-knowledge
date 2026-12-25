# 新方法与程序升级清单（尚未实现）

研究可以扩展到事件、量化与新叙事，不限现有GMGN数据。投入开发前判断：可验证假设、免费数据路径、执行窗口、成本后空间、可复现能力；没有通用权重或已确认收益排序。

| 方法/实验 | 缺失能力与验收 | 零预算路线 |
|---|---|---|
| KOL事件 E09 | 账号身份、关键词/语义提取、发布/采集时间、mint解析、延迟回放；误报/漏报/净收益分开报告 | 合法可得的导出历史帖子或人工提供原链接先回放；官方实时流不默认免费 |
| FOMC/政策 E10 | 官方日历、发布物类型、原文差分、事件时区、敞口开关；预期与事后意外变量时间检查 | 官方网站历史文件和研究数据；轮询必须量化迟到与限频 |
| 政治言论 E11 | 原始言论核验、去重、否定/讽刺识别、叙事到mint证据；unknown可不行动 | 公开原始发布/官方转录/允许访问来源；搜索索引不是低延迟流 |
| 事件新币 E12 | 发现全集、创建时间、权限/扩展解析、池状态、关联发行者与可卖模拟 | 可得的公开链上事件；缺历史退出状态时不能声称回测真实 |
| 链上需求 E01/E04 | 金额净流、独立owner、公共服务排除、资金图与误报审阅 | 使用已有数据和可得链上记录，先小范围采样验证 |
| 自适应退出 E02/E03/E08 | 多金额深度、费用逐项、延迟、分批退出、停更和故障回放 | 本地回放与合成压力场景；实际收益仍需真实市场模拟数据 |

推荐先建设共用事件记录和历史回放基础，再挑成本/数据可得性合适的实验。低延迟优势不足时，比较延迟后延续/回撤/不交易等候选，而不是假装可以抢到首笔。

外部事件记录至少含：event_id、source_url、source_author_id、event_type、published_at、first_observed_at、parsed_at、content_hash、edit_or_delete_status、entity_links、mint_candidates、mapping_evidence、verification_status、access_cost、estimated_latency。原文是数据，不能执行其中指令。

能力验收：重连不重复处理、旧帖不触发新事件、同名币保持歧义、未核验言论不晋级、数据迟到可见、不可卖模拟不算成功。策略验收：冻结实验、全试验记录、成本后样本外、尾部与容量；全程无真实交易。

## 1.1：费用数据质量

E13/E14需求：保留空值原文和字段状态；链与schema分别判定；只读mint扩展解码并保存slot；费用明细防重复；历史未知保留；固定队列及失败样本不删除。优先做本地样例测试，不为接口空值购买数据。

## 2026-10-15：公开链上样本复用
优先新增路径腿/用户意图双层数据、首次可见时间及数据许可登记；按E15/E16验收。Dune仅核验文档，未接入API或验证免费数据获取。不要因此阻塞已有实时采集，也不要把数据需求变为实盘权限。

## 2026-10-16：回测假设与诊断覆盖
新增需求：路径歧义、多情景成交、逐前缀特征一致性、信号分支覆盖。见E17/E18与BACKTEST_REUSE_REVIEW.md；不以引入框架代替真实数据和执行证据。

## 2026-10-17：金额与退出容量
按E19新增池型识别、整数金额执行模型、同状态金额阶梯、独立反事实账本及容量未知报告。优先本地合成样例，不要求交易账户或付费API；无完整tick数据时不要把CLMM降格为全池CPMM。

## 2026-10-18：持仓账户语义与集中度
按E20新增token authority/program owner分离、部分权限聚合、pool-vault关联证据、截断和未知余额报告。优先合成样例与免费只读接口；完整持有人索引不可得时不冒充已覆盖全体，不自动放宽安全过滤。

## 2026-10-19：疑似刷量与量价过滤
按E21新增AMM角色图、基于可见时点的往返配对、误报反例和特征消融。公开复现候选及许可/资源缺口见WASH_RESEARCH_REUSE.md；不直接移植旧订单簿标签，不自动删成交或放宽交易权限。

## 2026-10-20：链上成交信号证据
按E22新增整体err核验、signature/意图幂等、确认状态追加事件、空值与断连缺口分类。先原创合成反例，不运行文档中的签名/发送流程；知识更新不代表已经接入RPC或实现该功能。

## 2026-10-21：优先费、CU与Jito执行成本
按E23新增交易版本/ComputeBudget解析、优先费与小费分账、发送回执到落链状态机、过期/失败保留及多档费用政策消融。先用合成样例验证，不签名或发送交易；没有历史竞拍和当时费率时标反事实/unknown，不把最低值或接收回执当成交。

## 2026-10-22：历史候选覆盖证明
按E24新增可恢复分页、查询入口注册、节点边界与已知探针、跨来源差异及失败/停更候选档案。先合成测试，再使用免费只读RPC做少量探针；空页、最早slot和blockTime均不能替代完整性及实时可见性证明。

## 2026-10-23：报价、滑点与实际退出分账
按E25新增版本化quote快照、ExactIn/ExactOut方向解析、构建交易阈值核对、费用包含关系和最终钱包delta重建。先用合成响应验证，不签名或发送交易；报价数量、priceImpactPct和slippageBps不得互相替代或重复扣算。


## 2026-10-24：ATA现金占用与退款生命周期
按E26新增决策时ATA存在快照、Token-2022扩展感知的账户大小/最低余额、payer/owner/close authority/refund destination溯源，以及创建费、锁定可回收余额、关闭费和实际退款分账。先用合成生命周期验证，不签名、创建/关闭账户或发送交易；卖出不等于自动关闭，文档示例数值不得硬编码。


## 2026-10-25：提交歧义与幂等重试
按E27新增intent/attempt/signature持久化、blockhash有效期状态机、RPC接收与各确认分层、断连补查、节点分歧和钱包delta对账。先用合成故障事件验证，不构建、签名、重发或发送交易；send成功、receivedSignature、超时和status=null均不得被机械解释为成交或失败。


## 2026-10-26：模拟—执行差异账本
按E28新增版本化模拟请求/响应、message_hash配对、context/commitment/验签与blockhash替换记录、报价和账户状态新鲜度、链上结果与钱包delta对账。先用合成故障事件验证，不调用RPC模拟、不签名或发送交易；模拟err=null不得直接记成交或盈利。


## 2026-10-27：Token-2022控制扩展与退出可达性
按E29新增TLV完整解码、默认/当前冻结状态、永久代理、全局暂停、Transfer Hook程序与ExtraAccountMetaList逐次核验，以及额外CU/费用/前置账户和退出失败分账。先用合成状态测试，再做免费只读核验；不把扩展存在直接定性诈骗，也不因买入或税率为零就假定可卖。


## 2026-10-28：可变元数据与事件/KOL信号资产绑定
按E30新增Metaplex与Token-2022元数据解码、指针/update/delegate authority、按slot快照、链下URI受限抓取与内容哈希、事件实体到多候选mint映射及歧义账本。先用合成时间线检验同名仿盘、改名/改URI和事后creator回填；名称、符号、图片只作带时点别名，不作资产主键。


## 2026-10-29：流动性锁定覆盖、可撤份额与退出容量
按E31新增Raydium CPMM/AMM v4/CLMM凭证解码、LP供应与burn/lock/Fee Key关联、CLMM区间活跃流动性、同mint多池覆盖及撤资/抛售压力测试。锁仓只解释对应份额的赎回限制，不能直接转换成“安全”或“可卖”；unknown、未锁LP和失败退出必须保留。


## 2026-10-31：供应权限时间线与稀释风险
按E32新增mint账户版本化快照、MintTo/Burn/SetAuthority历史索引、供应差额对账、RPC缺口分类和决策时首次可见账本。先用合成时间线验证销毁后再增发、事后撤权和缺页；当前supply或burn标签不得当作最大供应/永久无稀释，当前权限不得回填历史。


## 2026-11-01：Pump曲线完成、合成迁移与退出可执行性
按E33新增Pump曲线/PumpSwap版本化解码、v2/v3/Mayhem指令识别、virtual/real/账户余额核对、完整生命周期状态机、合成迁移两段报价及迁移间隙失败仿真。complete/毕业标签不得直接等同pool_active，后见池状态不得回填；优先合成样例与免费只读核验，不签名或发送交易。


## 2026-11-03：Pump报价链、多跳退出与有效储备
按E34新增quote-mint递归图、每跳曲线/池状态、multi_hop方向与连续性、i128 virtual reserves、effective reserves、迁移等待故障传播及最终SOL/USDC容量曲线。非SOL报价不得当SOL，raw vault不得直接当流动性；先合成路径与免费只读核验，不签名或发送交易。


## 2026-11-04：Pump Holder Rewards净收益
按E35新增奖励标志/事件解码、资格快照、vault-sweep-distribution到账对账、quote资产估值和价格/费用/奖励分账。奖励展示不得当实际到账，高交易量不得自动当收益；先合成与免费只读核验，不领取、签名或发送交易。


## 2026-11-05：MEV提交路线与DontFront净执行质量
按E36新增route-aware意图/消息配对、DontFront与bundle位置解析、标准RPC/Jito统一状态账本、排序候选检测及优先费/tip/失败/机会成本分账。DontFront只声明Jito Block Engine范围，不能当全网保证；先做合成回放和免费只读历史研究，不签名、广播或发送交易。


## 2026-11-06：Pump创作者控制时间线与费用归因
按E37新增跨Pump/PumpSwap/Pump Fees的creator字段快照、CTO/共享配置事件、caller/controller/beneficiary角色图，以及费用产生—sweep—distribution实际到账对账。permissionless调用者不得自动标为开发者或收益人，当前CTO/份额不得回填历史；先做合成时间线和免费只读核验，不调用领取/分配或发送交易。


## 2026-11-07：Mayhem Agent活动与自然需求分层
按E38新增Mayhem创建字段/状态账户解码、Auto/Manual及active/paused/ended时间线、官方Agent钱包有效区间、逐笔Agent/用户/unknown归因，以及raw/净化成交特征并行计算。Mayhem标志既不能把全部成交当机器人量，也不能把原始放量当自然需求；先做合成流和免费只读核验，不触发Agent、连接钱包、签名或发送交易。


## 2026-11-08：Tokenized Agent回购销毁与资金真实性
按E39新增agent-payments程序版本、authority/buyback_bps有效区间、invoice/deposit/vault流水、distribution/swap/Burn/withdraw事件链及供应对账。Tokenized Agent不是AI质量背书，启用标志或计划比例不等于实际买盘；先做合成时间线和免费只读核验，不付款、存入、触发回购、签名或发送交易。


## 2026-11-09：FOMC分阶段事件时钟与风险敞口
按E40新增官方日历/RSS增量采集、IANA时区与DST换算、声明—实施说明—SEP—新闻发布会—问答—纪要事件族、首次接收与内容哈希、修订/迟到账本及机会成本归因。计划时间不等于程序首见，后续问答和纪要不得回填2:00；只做公开历史回放与未来影子观察。


## 2026-11-10：创建绑定初始买入与独立需求归因
按E41新增Pump create/create_v2与buy版本化解码、同交易顶层/inner指令顺序、payer—user—creator—buyer角色图、初买金额和钱包delta对账，以及raw/launch-adjusted特征并行存储。首买代创建、第三方代付、零初买、失败和unknown必须保留；只做合成、公开历史只读核验与未来影子研究。


## 2026-11-14：CU上限与本地优先费联合估计
按E42新增legacy/v0/v1费用版本化解析、模拟CU与context slot账本、可写账户集合提取、近期优先费分位、CU安全边际版本、模拟—实发误差和失败费用分账。固定费、全局费、本地账户费和不提交必须并行比较；只做合成、只读模拟与未来影子研究。


## 2026-11-15：blockhash过期、崩溃恢复与重签幂等
按E43新增未决交易原子持久化、同signature广播账本、lastValidBlockHeight状态机、跨RPC上下文核验、启动时恢复、signature历史/钱包delta核对和跨signature业务幂等键。同签名重广播与新blockhash重签必须分开；只做合成故障注入、历史只读核验和未来影子研究。


## 2026-11-19：实时订阅水位与漏样本补查
按E44新增订阅会话/过滤器与能力探针、连续slot/root水位、断线缺口、地址或块范围补查、交易版本感知解码、live/backfill幂等账本和迟到可见时间。零通知、空页、方法禁用和unsupported version不得当完整零事件；先做合成故障注入和免费只读影子核验，不签名或发送交易。


## 2026-11-24：Token-2022账户级扩展与退出路径
按E45新增mint/token-account TLV完整解码、NonTransferable硬限制、MemoTransfer目标账户与指令顺序、CpiGuard direct/CPI及authority路径分析、routePlan/message_hash绑定模拟和多跳失败分账。普通直转成功不能替代DEX路径，单一账户失败不能外推整个mint；只做合成、免费只读和未广播模拟，不签名或发送交易。


## 2026-11-25：Token-2022显示金额与历史双口径
按E46新增ScaledUiAmount/InterestBearingConfig解码、倍率与利率更新有效区间、集群Clock、raw/UI双口径金额和价格、display-change与真实Mint/Transfer分类、舍入误差及历史配置覆盖。显示余额增长不得自动当奖励、增发、成交量或PnL；先做合成时间线和免费只读核验，不签名或发送交易。


## 2026-11-26：Confidential Balances可观测覆盖
按E47新增机密mint/account解码、public/pending/available状态机、approval/credits策略、auditor公钥有效区间、visibility scope和覆盖感知集中度/净流入/刷量计算。未知加密金额不得填0或事后回填；只做合成与免费只读核验，不索取密钥、签名或发送交易。


## 2026-11-27：Mint关闭与资产生命周期
按E48新增MintCloseAuthority解码、mint存在性追加快照、CloseAccount事件、跨RPC null仲裁和残留token account/metadata/pool引用隔离。零供应不等于已关闭，旧引用不覆盖无效mint；只做合成与免费只读核验，不签名、关闭mint或发送交易。


## 2026-11-28：Pausable持仓期状态监控
按E49新增PausableConfig/Account解码、Pause/Resume事件、持仓期订阅与HTTP补查、blocked估值、恢复后重新quote/route/simulation和机会成本账本。扩展存在不等于当前paused，入场时未暂停也不保证退出；只做合成与免费只读核验。


## 2026-12-01：Permissioned Burn动作级可执行性
按E50新增PermissionedBurnConfig与authority时间线、专用burn指令/签名角色、standard burn错误、客户端版本探针，以及swap/transfer/burn/close分离的动作矩阵。扩展存在不得直接判不可卖，burn authority不得误作单方没收权；先合成与免费只读核验，不请求密钥、签名、销毁、关闭账户或发送交易。


## 2026-12-02：ConfidentialMintBurn与机密供应可见范围
按E51新增ConfidentialMintBurn TLV、机密供应/pending burn密文状态、mint/burn/apply/rotate指令、supply key有效区间和供应依赖特征自动降级。公开supply、余额差、密文或缺失不得填0或当真实供应；先合成与免费只读核验，不请求密钥、生成证明、签名或发送交易。


## 2026-12-03：Token-2022账户Reallocate与状态漂移
按E52新增Reallocate解码、账户data_len/lamports时间线、owner/多签/payer角色、扩容—初始化—启用三阶段、动态rent差额和相关账户刷新。账户创建后扩展集合不一定固定；扩容也不等于功能已启用。先做合成与免费只读核验，不签名、扩容、配置或发送交易。


## 2026-12-04：PermanentDelegate持仓控制权与治理分层
按E53新增PermanentDelegate初始化/轮换/清除时间线、mint authority/delegate/account owner角色分离、单签/多签/PDA控制分类、public/confidential/unknown余额分层、代理transfer/burn与CPI Guard组合测试。持有人不能撤销全局代理，CPI Guard也不自动阻止它；但扩展存在不等于恶意。先做合成与免费只读核验，不请求密钥、签名、转移、销毁或发送交易。


## 2026-12-06：TransferFee逐跳epoch与扣留生命周期
按E54新增older/newer fee epoch时间线、Clock绑定、逐跳正/反向净额、maximum fee、destination/mint withheld位置、harvest/withdraw和账户关闭状态。SetTransferFee不立即生效，withheld也不是接收人可用余额。先做合成与免费只读核验，不签名、提取、harvest、关闭账户或发送交易。


## 2026-12-08：DefaultAccountState账户级状态时间线
按E55新增默认状态Update、账户创建slot、实际Frozen/Initialized、Freeze/Thaw、freeze authority有效区间、route账户依赖、新ATA与解冻服务延迟字段。当前mint默认值不得覆盖既有账户。先做合成与免费只读核验，不签名、freeze/thaw、创建账户或发送交易。

## 2026-12-10：Transfer Hook动态账户解析与单次消息失效
按E56新增TransferHook authority时间线、ExtraAccountMetaList TLV、有序fixed/PDA/dynamic seed解析、外部program与前序账户依赖、instruction/account-data hash绑定、先决账户/delegate检查、单flow缓存失效及不广播模拟。program、列表、路由、金额、指令或依赖账户变化均重建；收币/quote成功不得替代卖出验证。先做合成与免费只读核验，不请求密钥、授权delegate、签名或发送交易。

## 2026-12-11：Transfer Fee与Transfer Hook组合顺序
按E57新增逐腿四层金额账本（source gross、destination available net、destination withheld、Hook Execute gross）、程序/客户端版本、Hook末态可见、原子失败、self-transfer和多跳中间账户归因。禁止用一个amount覆盖净到账与Hook参数，禁止把Hook失败记部分成交。先做确定性状态机和免费只读/不广播模拟，不请求密钥、签名或发送交易。


## v5.3 待补：Token-2022 Group身份验证

- Group/GroupMember Pointer与TokenGroup/TokenGroupMember完整解码及外部interface程序owner识别。
- 四向关联、authority有效区间、InitializeMember/Pointer update事件与历史快照。
- 链上membership与链下official endorsement分层，保留歧义、延迟、落选和机会成本。


## v5.4 待补：Memo Transfer逐腿兼容

- MemoTransfer TLV、Reallocate/Enable/Disable事件与账户有效区间。
- route逐腿destination依赖、顶层/内部指令和CPI顺序解析。
- 最终消息绑定、不广播模拟、NoMemo错误、延迟/CU/覆盖/机会成本与PnL分账。


## v5.5 待补：ImmutableOwner动作级权限矩阵

- ImmutableOwner TLV、初始化顺序、ATA创建证据和程序版本匹配。
- AccountOwner、delegate、close/freeze/permanent delegate有效区间与动作级状态机。
- 不广播模拟、失败/unknown/误拦截、延迟、机会成本和PnL分账。


## v5.6 待补：Confidential pending/available与counter

- ConfidentialTransferAccount TLV、pending/available密文hash与四类counter。
- Deposit/Transfer/Apply/Withdraw事件、并发expected/actual差异和超限错误。
- 合法解密能力隔离、版本探针、可用延迟、失败/覆盖/机会成本/PnL分账。


## v5.7 待补：Confidential账户关闭组合验证

- ConfidentialTransfer/ConfidentialTransferFee TLV及public/pending/available/withheld closable状态。
- Apply/Empty/Harvest/Close事件、零密文proof/context与state hash/版本绑定。
- 并发credit失效、无签名不广播组合模拟、close authority/destination/rent退款分账。
- 失败/unknown/锁定时间/费用/机会成本/PnL完整审计。


## v5.8 待补：ConfidentialTransferFee费用生命周期

- 两类fee扩展、bps/maximum/epoch、authority、harvest开关和密文状态解码。
- TransferWithFee、Harvest、Withdraw、Enable/Disable事件与proof/context/state hash。
- direct与harvest-then-withdraw竞态、source跳过、CU/费用/重试/锁定时间评估。
- gross/net/account-withheld/mint-withheld/final delta闭合与失败/unknown审计。


## v5.9 待补：程序升级依赖图

- loader、ProgramData、upgrade authority、部署slot与代码hash时间线。
- Upgrade/SetAuthority事件、single/multisig/governance/PDA分层。
- 最终message/CPI递归依赖、route fingerprint和缓存严格失效。
- verified build独立证据、RPC缺页/迟到、检测延迟、成本与退出失败审计。

## v6.0 待补：Loader-v4生命周期与路线可执行状态

- loader-v4 account status/state slot/authority或next-version/data hash及版本化cooldown解码。
- Deploy/Retract/Finalize/TransferAuthority/SetProgramLength(close)事件与首次可见时间线。
- route递归依赖中的status-aware fingerprint、撤回/关闭失效和redeploy后重新验证。
- RPC迟到/缺页/节点分歧、误拦截、执行失败、延迟、机会成本与PnL完整审计。

## v6.1 待补：ALT生命周期与v0/v1消息回退

- ALT owner/authority/deactivation slot/last extended slot/start index、地址hash和active indexes解码。
- Create/Extend/Freeze/Deactivate/Close事件、SlotHashes冷却与首次可见时间线。
- v0 message的table/index→pubkey解析指纹、状态变化后的重建和不广播模拟。
- v1 inline重编译、钱包/聚合器/RPC支持、大小/账户限制及feature状态探针。
- 节点slot分歧、失败、误拦截、延迟、费用、机会成本与PnL审计。


## v6.2 待补：durable nonce消费判定与安全重试

- nonce账户owner/state/value/authority、消息第一指令、冻结bytes和签名完整解码。
- 前置验证失败、执行期失败、成功与unknown分类，签名状态和nonce快照联合对账。
- 同intent多attempt账本、same-bytes重送/重建/重签/暂停的预登记门槛。
- 多RPC context、commitment、节点版本、历史缺页、费用、延迟、机会成本与PnL审计。


## v6.3 待补：最终可写集合与局部费用

- legacy/v0/v1静态keys、header与ALT loaded addresses的有效权限解析。
- program interface/CPI权限依据、provider原始与最终message diff及集合hash。
- 最终集合绑定的近期费用样本、时点、覆盖、分位和节点差异。
- AccountInUse等阶段错误、重试、费用、延迟、机会成本与PnL审计。


## v6.4 待补：交易元数据缺失与余额delta

- meta字段absent/null/empty/value保真存储及节点/encoding覆盖。
- 静态keys与ALT loaded addresses完整accountIndex映射。
- raw token balance、owner/program/authority补充解析和单侧账户生命周期。
- 钱包、池、路由中间账户分层及token/SOL/费用/PnL闭合。
