# 更新记录

## 7.2 — 2027-01-02

新增 K152、S201、E77、Q194；无修订或撤回，E77 未运行。

## 7.1 — 2027-01-01

新增 K151、S200、E76、Q193；无修订或撤回。E76 未运行。

## 7.0 — 2026-12-31

新增 K150、S199、E75、Q192；无修订或撤回。E75 未运行。

## 6.9 — 2026-12-30

新增 K149、S197–S198、E74、Q191；无修订或撤回。E74 未运行。

## 6.8 — 2026-12-29

新增 K148、S195–S196、E73、Q190；无修订或撤回。E73 未运行。

## 6.7 — 2026-12-26

新增 K147、S193–S194、E72、Q189；无修订或撤回。E72 未运行。

## 6.6 — 2026-12-25

新增 K146、S192、E71、Q188；区分 RPC 读取下限与历史快照。无修订或撤回；实验未执行。

## 6.5 — 2026-12-24

新增 K145、S190–S191、E70 和 Q187，聚焦 WSOL 余额与模拟退出。无修订、无撤回；E70 未运行。未调用链上 RPC 或执行交易。

## 6.4 — 2026-12-23

聚焦Solana交易元数据缺失语义与Token余额delta重建：新增K143/K144、S187–S189、E69（proposed_not_run/result=null）、Q184–Q186及M116–M118；无修订、撤回。明确pre/post token balances、inner instructions或logs为null/缺省不等于零变化或无CPI；v0余额accountIndex必须映射静态与ALT加载地址组成的完整键空间，金额以raw整数而非已弃用浮点uiAmount为准。

新增字段presence、完整keyspace、账户生命周期、角色分层和余额/费用闭合字段。未调用RPC、运行E69、修改本机程序、训练模型、请求私钥、签名、模拟、发送交易、启用实盘或验证盈利。另修复GitHub latest指针从v6.2安全切换到已完整发布的v6.3后，再发布本版本。

## 6.3 — 2026-12-22

聚焦Solana最终可写账户集合、账户锁冲突与局部优先费：新增K141/K142、S183–S186、E68（proposed_not_run/result=null）、Q181–Q183及M113–M115；无修订、撤回。明确费用查询必须绑定最终消息解析后的完整有效可写集合；无账户、漏账户或报价阶段旧集合不能直接代表目标路线。非必要writable会扩大锁冲突面，但也不能为降费盲目把可能修改的账户降为只读。

新增静态/ALT账户解析、权限依据、可写集合hash、费用样本时点、调度错误分类、消息重建和成本字段。未调用RPC、运行E68、修改本机程序、训练模型、改写已签名交易、请求私钥、签名、发送交易、启用实盘或验证盈利。

## 6.2 — 2026-12-21

聚焦Solana durable nonce失败消费与安全重试：新增K139/K140、S179–S182、E67（proposed_not_run/result=null）、Q178–Q180及M110–M112；无修订、撤回。明确nonce验证通过后即使业务指令失败，nonce仍推进且费用仍收取；前置验证失败、执行期失败、RPC未找到和超时必须分开，不能盲目原样重发或换nonce复用旧签名。

新增冻结消息、nonce账户状态、签名+nonce联合对账、同intent多attempt、节点上下文、恢复动作和费用/机会成本字段。未调用RPC、运行E67、修改本机程序、训练模型、创建/推进/关闭nonce账户、请求私钥、签名、发送交易、启用实盘或验证盈利。

## 6.1 — 2026-12-20

聚焦Solana Address Lookup Table生命周期与v0卖出消息失效：新增K137/K138、S174–S178、E66（proposed_not_run/result=null）、Q175–Q177及M107–M109；无修订、撤回。明确同slot新增ALT地址尚不可用，deactivating冷却与完全deactivated不可混同；旧v0消息必须绑定table状态、地址hash与index解析。SIMD-0741截至本次取阅仍未排期且无feature gate，只做v1回退准备，不提前禁用v0。

新增ALT metadata、SlotHashes状态、resolved keys、消息指纹、v0/v1能力、inline大小/账户限制、feature状态与失效/恢复字段。未调用RPC、运行E66、修改本机程序、训练模型、创建/extend/freeze/deactivate/close ALT、签名、发送交易、启用实盘或验证盈利。

## 6.0 — 2026-12-19

聚焦Solana loader-v4的retracted/deployed/finalized生命周期与退出路线可执行性：新增K135/K136、S170–S173、E65（proposed_not_run/result=null）、Q172–Q174及M104–M106；无修订、撤回。明确Program ID存在或历史调用成功不能证明当前可执行，retracted期间旧路线必须失效；redeploy后需按新status/slot/data hash重新解析、报价和模拟，finalized也不证明依赖安全。

新增loader-v4状态、authority或next-version、版本化cooldown、close/reuse、递归route fingerprint与失效/恢复字段。未调用RPC、运行E65、修改本机程序、训练模型、部署/retract/finalize/close程序、改变authority、签名、发送交易、启用实盘或验证盈利。

## 5.9 — 2026-12-18

聚焦Solana可升级程序对DEX/Transfer Hook退出路径的动态风险：新增K133/K134、S166–S169、E64（proposed_not_run/result=null）、Q169–Q171及M101–M103；无修订、撤回。明确loader-v3可在Program ID不变时替换ProgramData代码，升级后旧quote、resolver和模拟必须失效；upgrade authority存在不等于恶意，immutable也不证明现有代码或下游依赖安全。

新增ProgramData、authority类型、last deployed slot、code hash、递归CPI依赖、route fingerprint与缓存失效字段。未调用RPC、运行E64、修改本机程序、训练模型、部署/升级程序、变更authority、签名、发送交易、启用实盘或验证盈利。

## 5.8 — 2026-12-17

聚焦Token-2022 ConfidentialTransferFee的加密扣留、归集、提取与状态竞态：新增K131/K132、S162–S165、E63（proposed_not_run/result=null）、Q166–Q168及M98–M100；无修订、撤回。明确fee先在destination账户加密withheld，permissionless harvest只迁移到mint，authority withdraw成功后才算到账；账户直提proof会因新fee改变source状态而失效，先归集再提取只是待验证的竞态/成本权衡。

新增两类fee扩展、账户/mint密文、harvest开关、proof/state hash、source集合、CU/重试/锁定时间及最终delta字段。未调用RPC、运行E63、修改本机程序、训练模型、请求secret、生成真实proof、签名、harvest/withdraw、发送交易、启用实盘或验证盈利。

## 5.7 — 2026-12-16

聚焦Token-2022 Confidential账户关闭的组合条件：新增K129/K130、S158–S161、E62（proposed_not_run/result=null）、Q163–Q165及M95–M97；无修订、撤回。明确public/UI余额为零不足以关闭，pending须Apply、available须经零密文证明Empty；叠加ConfidentialTransferFee时还须清空withheld密文，退款进入CloseAccount指定destination而非自动返回payer。

新增proof/context、状态hash、并发失效、组合扩展closable、authority和退款分账字段。未调用RPC、运行E62、修改本机程序、训练模型、请求密钥、生成真实证明、签名、Apply/Empty/Harvest/Close、发送交易、启用实盘或验证盈利。

## 5.6 — 2026-12-15

聚焦Token-2022 Confidential Balances的pending/available状态转换与credit counter：新增K127/K128、S154–S157、E61（proposed_not_run/result=null）、Q160–Q162及M92–M94；无修订、撤回。明确Deposit和接收Transfer先进入pending，Apply后才成为可转出available；counter达到maximum会阻止下一次credit，Apply的expected/actual差异用于发现并发入账后的可解密余额不同步。

新增pending/available密文hash、四类counter、credits开关、Apply并发差异、动作级收款/转出可用性、版本与失败审计字段。未调用RPC、运行E61、修改本机程序、训练模型、请求/生成密钥或证明、解密无权数据、签名、发送交易、启用实盘或验证盈利。

## 5.5 — 2026-12-14

聚焦Token-2022 ImmutableOwner的精确权限边界：新增K125/K126、S151–S153、E60（proposed_not_run/result=null）、Q157–Q159及M89–M91；无修订、撤回。明确它是token-account级扩展，只阻止SetAuthority(AccountOwner)重分配；Token-2022 ATA自动初始化该扩展，但Approve/delegate、CloseAccount authority、freeze、PermanentDelegate及mint级权限仍须分别核验。

新增初始化顺序、ATA证据、程序/base owner分离、delegate/close/freeze/permanent delegate有效区间与动作级能力矩阵字段。未调用RPC、运行E60、修改本机程序、训练模型、请求密钥、授权delegate、变更authority、关闭账户、签名、发送交易、启用实盘或验证盈利。

## 5.4 — 2026-12-13

聚焦Token-2022 Memo Transfer的账户级入账门禁和精确sibling顺序：新增K123/K124、S146–S150、E59（proposed_not_run/result=null）、Q154–Q156及M86–M88；无修订、撤回。明确要求由具体destination token account启用；实现核验最近已处理sibling且只接受Memo v1/v3/v4。普通出账不因source要求Memo，但self-transfer在提前返回前仍检查；owner可启停，已有账户可扩容后新增，CPI路由需在相应调用流程先记录Memo。

新增账户状态有效区间、route逐腿destination、程序/实现版本、最近processed sibling、Memo程序/数据/签名者、direct/CPI与self-transfer、NoMemo失败和缓存失效字段。未调用RPC、运行E59、修改本机程序、训练模型、请求密钥、签名、启停扩展、发送交易、启用实盘或验证盈利。


## 5.3 — 2026-12-12

聚焦Token-2022 Group/Group Member身份可信度：新增K121/K122、S143–S145、E58（proposed_not_run/result=null）、Q151–Q153及M83–M85；无修订、撤回。明确pointer仅指向状态账户，需核验member/group状态、associated mint、program owner和双向关系；链上有效成员关系仍不等同链下项目官方背书。

新增pointer/authority有效区间、member/group四向关联、链上membership与链下official endorsement双层时间线字段。未调用RPC、运行E58、修改本机程序、训练模型、请求密钥、签名、建组、添加成员、发送交易、启用实盘或验证盈利。


## 5.2 — 2026-12-11

聚焦Token-2022 Transfer Fee与Transfer Hook组合顺序：新增K119/K120、S142、E57（proposed_not_run/result=null）、Q148–Q150及M80–M82；无修订、撤回。审阅spl-token-2022 12.0.0实现确认：普通非自转账先扣source gross、给destination增加gross-fee并累加withheld，再调用Hook；Hook读取末态但Execute amount仍为gross。自转账在余额变化和Hook前返回。

新增逐腿四层金额、程序/客户端版本、原子失败、自转账和多跳中间账户字段。未调用RPC、运行E57、修改本机程序、训练模型、请求密钥、签名、发送交易、启用实盘或验证盈利。

## 5.1 — 2026-12-10

聚焦Token-2022 Transfer Hook的动态额外账户解析与缓存失效：新增K117/K118、S139–S141、E56（proposed_not_run/result=null）、Q145–Q147及M77–M79；无修订、撤回。明确hook program与ExtraAccountMetaList可独立更新，meta还可依赖真实指令、前序账户和账户数据；跨交易流缓存、收币成功或报价存在均不能证明后续卖出可执行。

新增单次transfer flow、validation PDA/list hash、有序seed依赖、instruction/account-data绑定、先决账户/delegate、CU/延迟和严格失效字段。未调用RPC、运行E56、修改本机程序、训练模型、请求密钥或delegate授权、签名、发送交易、启用实盘或验证盈利。

## 5.0 — 2026-12-08

聚焦Token-2022 DefaultAccountState的账户创建与解冻时间线：新增K115/K116、S136–S138、E55（proposed_not_run/result=null）、Q142–Q144及M74–M76；无修订、撤回。明确default更新只影响未来新账户，既有账户保持实际状态；默认Frozen需要freeze authority，冻结账户的多类token动作会失败。

新增mint default时间线、账户created_slot/实际state、freeze/thaw、authority有效区间、route账户、新ATA和解冻依赖字段。未调用RPC、运行E55、修改本机程序、训练模型、请求密钥、签名、freeze/thaw、创建账户、发送交易或验证盈利。

## 4.9 — 2026-12-06

聚焦Token-2022 TransferFee逐跳净额与扣留生命周期：修订K003至v3，新增K114、S133–S135、E54（proposed_not_run/result=null）、Q139–Q141及M71–M73；无撤回。明确older/newer费率按epoch切换，SetTransferFee从两个epoch后生效；费用先扣留在destination账户，可直接提取或先harvest到mint。

新增逐跳pre/fee/post、maximum fee、报价含费、withheld位置、harvest/withdraw和关闭资格字段。未调用RPC、运行E54、修改本机程序、训练模型、请求密钥、签名、提取、harvest、关闭账户、发送交易或验证盈利。

## 4.8 — 2026-12-04

聚焦Token-2022 PermanentDelegate持仓控制权：修订K005至v2，新增K113、S130–S132、E53（proposed_not_run/result=null）、Q136–Q138及M68–M70；无撤回。明确全局代理可对任意该mint账户执行TransferChecked/BurnChecked，持有人不能撤销，当前delegate可轮换或清除；CPI Guard不构成对该全局代理的保护。

新增delegate有效区间、单签/多签/PDA、公开/机密/未知余额及代理动作字段。未调用RPC、运行E53、修改本机程序、训练模型、请求密钥、签名、转移、销毁、发送交易或验证盈利。

## 4.7 — 2026-12-03

聚焦Token-2022 token account Reallocate与账户级状态漂移：新增K111/K112、S127–S129、E52（proposed_not_run/result=null）、Q133–Q135及M65–M67；无知识卡修订或撤回。明确已初始化账户可由owner授权扩容、payer补足rent，以容纳账户级扩展；扩容只提供空间，不等于扩展已经初始化或启用，也不能给mint追加mint级扩展。

新增账户data_len/lamports、owner/多签/payer、扩容—初始化—启用三阶段及动态现金占用字段。未调用RPC、运行E52、修改本机程序、训练模型、签名、扩容、配置账户、生成证明、发送交易或验证盈利。

## 4.6 — 2026-12-02

聚焦Token-2022 ConfidentialMintBurn与机密总供应：新增K109/K110、S124–S126、E51（proposed_not_run/result=null）、Q130–Q132及M62–M64；无知识卡修订或撤回。明确该扩展把mint/burn数量和总供应加密、禁用公开deposit/withdraw，burn的pending与Apply阶段必须分开；公开supply、余额差、密文或缺失值不能当真实供应或0。

新增机密供应可见范围、supply key有效区间、pending burn、指令阶段和供应依赖特征自动降级字段。未调用RPC、运行E51、修改本机程序、训练模型、请求密钥、生成证明、签名、发送交易或验证盈利。

## 4.5 — 2026-12-01

聚焦Token-2022 Permissioned Burn与动作级可执行性：新增K107/K108、S121–S123、E50（proposed_not_run/result=null）、Q127–Q129及M59–M61；无知识卡修订或撤回。明确burn authority是与owner/delegate共同签名者，不可单方销毁；burn限制不能直接外推为普通transfer或DEX卖出失败，authority设为None后恢复标准burn。

新增authority时间线、专用burn指令、签名角色、客户端版本和swap/transfer/burn/close动作矩阵字段。未调用RPC、运行E50、修改本机程序、训练模型、请求私钥、签名、销毁、关闭账户、发送交易或验证盈利。

## 4.4 — 2026-11-28

聚焦Token-2022 Pausable持仓期切换：新增K105/K106、S118–S120、E49（proposed_not_run/result=null）、Q124–Q126及M56–M58；无知识卡修订或撤回。明确扩展存在不等于当前暂停，暂停会拒绝transfer/mint/burn且可恢复，因此风险必须进入持仓监控而非一次性过滤。

新增pause authority、Pause/Resume事件、blocked仓位、恢复重验、订阅补查和机会成本字段。未调用RPC、运行E49、修改本机程序、训练模型、触发Pause/Resume、签名/发送交易或验证盈利。

## 4.3 — 2026-11-27

聚焦Token-2022 MintCloseAuthority与资产生命周期：新增K103/K104、S115–S117、E48（proposed_not_run/result=null）、Q121–Q123及M53–M55；无知识卡修订或撤回。明确零供应只是关闭前提，关闭后残留空token accounts或旧池/元数据不能证明mint仍有效，单次RPC null也不能直接判关闭。

新增mint存在性快照、关闭事件、残留引用、跨RPC故障和首次可见时间字段。未调用RPC、运行E48、修改本机程序、训练模型、签名/关闭mint/发送交易或验证盈利。

## 4.2 — 2026-11-26

聚焦Token-2022 Confidential Balances的可观测缺口：新增K101/K102、S112–S114、E47（proposed_not_run/result=null）、Q118–Q120及M50–M52；无知识卡修订或撤回。明确地址关系公开不等于金额公开，公共余额为0不等于总持仓为0，后见withdraw不得回填历史机密流。

新增机密余额状态、可见范围、可证分母、auditor有效区间与unknown传播字段。未调用RPC、生成或索取秘密密钥、运行E47、修改本机程序、训练模型、签名/发送交易或验证盈利。

## 4.1 — 2026-11-25

聚焦Token-2022显示金额口径与历史回放：新增K099/K100、S109–S111、E46（proposed_not_run/result=null）、Q115–Q117及M47–M49；无知识卡修订或撤回。明确ScaledUiAmount和InterestBearingConfig可改变UI显示但不自动改变raw amount或supply，配置利率不等于实际收益到账，历史数量与价格必须同口径并使用当时已见配置。

新增raw/UI双口径、倍率/利率配置时间线、Clock、price basis、显示变化分类与舍入误差字段。未调用RPC、运行E46、修改本机程序、训练模型、签名/发送交易或验证盈利；只保存官方文档原创摘要与未执行实验设计。

## 4.0 — 2026-11-24

聚焦Token-2022账户级扩展与DEX退出可达性：新增K097/K098、S105–S108、E45（proposed_not_run/result=null）、Q112–Q114及M44–M46；无知识卡修订或撤回。明确NonTransferable是mint级硬限制，MemoTransfer和CpiGuard是账户/调用路径级机制，报价、池存在或普通direct transfer均不能替代实际DEX路径验证。

新增mint/account TLV、direct/CPI、authority、memo顺序、route/message绑定模拟和失败分账字段。未调用RPC模拟、运行E45、修改本机程序、训练模型、签名/发送交易或验证盈利；只保存官方文档原创摘要与未执行实验设计。

## 3.9 — 2026-11-19

聚焦Solana实时订阅断线、过滤范围和候选漏样本：新增K095/K096、S102–S104、E44（proposed_not_run/result=null）、Q109–Q111及M41–M43；复核并扩展S38，无知识卡修订或撤回。明确零通知不等于零事件、blockSubscribe能力和版本读取失败需显式记录，补回事件不得按较早blockTime伪装实时首见。

新增订阅会话、连续slot水位、HTTP补查、跨实时/回填幂等和覆盖率字段。未连接WebSocket/RPC、运行E44、修改本机程序、训练模型、签名/发送交易或验证盈利；只保存官方文档的原创摘要与未执行实验设计。

## 3.8 — 2026-11-15

聚焦blockhash过期、进程崩溃恢复和重签幂等：K065升级至v2并把v1存入历史，新增K094、S101、E43（proposed_not_run/result=null）、Q106–Q108及M40；扩展S40、S45、S51相关小节审阅，无撤回。明确同signature重广播与新signature重签不同；旧blockhash仍有效时重签可能双成交，过期后也需核对原signature、目标状态、钱包delta与业务幂等键。

未调用RPC、构建/签名/广播/发送交易、连接钱包、使用私钥、运行E43、修改本机程序或验证盈利。仅审阅Solana官方协议与工程文档相关小节并保存原创摘要。

## 3.7 — 2026-11-14

聚焦Solana CU上限、失败费用与本地优先费：新增K092/K093、S98–S100、E42（proposed_not_run/result=null）、Q103–Q105及M39；扩展S41和S85相关小节审阅，无知识卡修订或撤回。明确legacy/v0按请求CU上限而非实际使用量计优先费、失败仍可能收费，v1须独立处理；无账户近期零费不等于目标MEME交易可免费落块。

未调用RPC、模拟或发送交易，未连接钱包、签名、使用私钥、修改本机程序或验证盈利。仅审阅Solana官方协议与集成文档相关小节并保存原创摘要。

## 3.6 — 2026-11-10

聚焦Pump创建绑定初始买入与独立需求归因：新增K090/K091、S97、E41（proposed_not_run/result=null）、Q100–Q102及M38；扩展S73、S89和S92的相关小节审阅，无知识卡修订或撤回。明确creator、创建付款人/user和首位买家可以分离，创建流程中的初始买入应与后续独立需求分层，但不能机械删除。

未调用RPC、安装归档脚本、连接钱包、签名/发送交易、运行E41、修改本机程序或验证盈利。仅审阅官方协议与归档集成文档相关小节并保存原创摘要。

## 3.5 — 2026-11-09

聚焦FOMC分阶段事件时钟与MEME风险敞口：新增K088/K089、S94–S96、E40（proposed_not_run/result=null）、Q97–Q99及M37；扩展S17为相关小节审阅，无知识卡修订或撤回。明确日历、2:00声明、2:30新闻发布会、流式问答和三周后纪要必须按真实首次可见时间分开，禁止事后完整事件回填。

未购买新闻流、调用交易接口、签名/发送交易、运行E40、修改本机程序或验证盈利。仅审阅美联储官方日历、RSS说明、日程公告与会议归档相关小节并保存原创摘要。

## 3.4 — 2026-11-08

聚焦Pump Tokenized Agent回购销毁与资金真实性：新增K086/K087、S91–S93、E39（proposed_not_run/result=null）、Q94–Q96及M36；扩展S89的tokenized_agent_buyback_bps审阅范围，无知识卡修订或撤回。明确Tokenized Agent本身不是自主AI，启用标志、计划回购比例、实际存入、swap、Burn和创建者领取必须分开。

未调用API/RPC、安装SDK、付款、存入、触发回购、连接钱包、签名/发送交易、运行E39、修改本机程序或验证盈利。仅审阅官方披露与官方归档集成文档相关小节并保存原创摘要。

## 3.3 — 2026-11-07

聚焦Pump Mayhem Agent活动与自然需求归因：新增K084/K085、S88–S90、E38（proposed_not_run/result=null）、Q91–Q93及M35；无知识卡修订或撤回。明确Mayhem成交可混合协议Agent与真实用户，旧文档和当前Auto/Manual界面存在机制版本差异，原始放量、买卖比和聪明钱标签必须分层并保留unknown。

未调用RPC、连接钱包、触发Agent、创建代币、签名/发送交易、运行E38、修改本机程序或验证盈利。仅审阅官方文档、官方仓库和公开产品界面的相关小节并保存原创摘要。

## 3.2 — 2026-11-06

聚焦Pump创作者控制时间线与费用归因：新增K082/K083、S86/S87、E37（proposed_not_run/result=null）、Q88–Q90及M34；扩展S81/S83的CTO、费用产生与支付审阅范围，无知识卡修订或撤回。明确original creator、当前creator、sharing config、调用者、admin、shareholder和实际受益人必须分离，permissionless调用者不得自动标为项目方或收益人。

未调用RPC或费用领取/分配指令、连接钱包、签名/发送交易、运行E37、修改本机程序或验证盈利。仅审阅官方协议文档与条款相关小节并保存原创摘要。

## 3.1 — 2026-11-05

聚焦Solana MEME交易的MEV提交路线与DontFront边界：新增K080/K081、S84–S87、E36（proposed_not_run/result=null）、Q85–Q87及M33；无修订或撤回。明确DontFront只约束Jito Block Engine内的bundle前置顺序，需把skip_preflight、优先费、Jito tip、落链失败和最终成交质量联合评估。

未调用RPC/Jito端点、构建/签名/发送交易、运行E36、修改本机程序或验证盈利。仅审阅官方文档相关小节并保存原创摘要。

## 3.0 — 2026-11-04

聚焦Pump Holder Rewards净收益：新增K078/K079、S80–S83、E35（proposed_not_run/result=null）、Q82–Q84及M32；无修订或撤回。明确奖励仅重新分配交易产生的creator fee，需按资格、实际到账、全成本与quote资产波动分账。

未调用RPC、连接钱包、领取、签名/发送交易、运行E35、修改本机程序或验证盈利。仅审阅官方文档、费用页与相关条款并保存原创摘要。
## 2.9 — 2026-11-03

聚焦Pump非SOL报价链、多跳退出与有效储备：新增K076/K077、S76–S79、E34（proposed_not_run/result=null）、Q79–Q81及M31；无既有卡修订或撤回。明确目标币退出依赖整条quote链，raw quote vault可能包含待领取费用，报价需使用有符号virtual_quote_reserves计算effective reserves。

未调用RPC、安装SDK、连接钱包、签名/发送交易、运行E34、修改本机程序或验证盈利。仅审阅pump-fun官方仓库相关文档并保存原创摘要。
## 2.8 — 2026-11-01

聚焦Pump曲线完成、合成迁移与退出可执行性：新增K074/K075、S73–S75、E33（proposed_not_run/result=null）、Q76–Q78及M30；无既有卡修订或撤回。区分virtual/real reserves、complete、合成跨界、迁移间隙和PumpSwap池可用状态，明确v2/v3/Mayhem路径不能混用。

未调用RPC、安装SDK、连接钱包、签名/发送交易、运行E33、修改本机程序或验证盈利。仅审阅pump-fun官方仓库相关文档并保存原创摘要。
## 2.7 — 2026-10-31

聚焦供应量、销毁与未来稀释：K001升级至v2并保留旧版历史；新增K073、S69–S72、E32（proposed_not_run/result=null）、Q73–Q75及M29；无撤回。明确当前supply和Burn均是时点事实，只有同时核验决策时mint authority、程序与事件历史，才能描述当时的基础增发能力；禁止以今天撤权状态回填历史。

未调用RPC、连接钱包、签名/发送交易、运行E32、修改本机程序或验证盈利。仅审阅Solana官方机制文档相关小节并保存原创摘要。
## 2.6 — 2026-10-29

聚焦流动性锁定、可撤份额与退出容量：K014升级至v2并保留旧版历史；新增K072、S66–S68、E31（proposed_not_run/result=null）、Q70–Q72及M28；无撤回。明确Burn & Earn锁定对应LP本金但Fee Key仍可领取费用，且锁仓不等于全池、全区间或所有池的流动性安全。

未调用RPC/API实验、连接钱包、签名/发送交易、运行E31、修改本机程序或验证盈利。仅审阅官方文档仓库与官方公告相关小节并保存原创摘要。

## 2.5 — 2026-10-28

聚焦可变元数据与事件/KOL信号资产绑定：新增K070/K071、S63–S65、E30（proposed_not_run/result=null）、Q67–Q69及M27；无既有卡修订或撤回。明确名称、符号、URI、creator与Token-2022 metadata pointer可能变化，资产主键必须基于mint并保存决策时快照，禁止用今天的元数据回填历史。

未调用RPC、抓取受限社交数据、签名/发送交易、运行E30、修改本机程序或验证盈利。仅审阅官方机制文档相关小节并保存原创摘要。

## 2.4 — 2026-10-27

聚焦Token-2022控制扩展与退出可达性：新增K068/K069、S58–S62、E29（proposed_not_run/result=null）、Q64–Q66及M26；无既有卡修订或撤回。补充默认冻结、永久代理、全局暂停与Transfer Hook动态依赖，明确扩展存在不等于诈骗、买入成功不等于未来可卖。

未调用RPC、模拟、签名/发送交易、部署程序、运行E29、修改本机程序或验证盈利。仅审阅官方扩展及集成文档相关小节并保存原创摘要。

## 2.3 — 2026-10-26

聚焦交易模拟与真实执行的证据差异：新增K066/K067、S56/S57、E28（proposed_not_run/result=null）、Q61–Q63及M25；无既有卡修订或撤回。明确模拟不广播、可不验签/替换blockhash，以及真实交易仍需经历完整处理管线。

未调用RPC模拟、构建/签名/发送交易、运行E28、修改本机程序或验证盈利。仅审阅官方RPC与交易管线文档相关小节并保存原创摘要。

## 2.2 — 2026-10-25

聚焦交易提交歧义与安全重试：新增K064/K065、S51–S55、E27（proposed_not_run/result=null）、Q58–Q60及M24；无既有卡修订或撤回。区分RPC接收、processed/confirmed/finalized、链上失败、blockhash过期与unknown，并引入intent级幂等重试设计。

未调用RPC、构建/签名/重发/发送交易、运行E27、修改本机程序或验证盈利。仅审阅官方RPC文档相关小节并保存原创摘要。

## 2.1 — 2026-10-24

聚焦ATA首次创建、现金占用与关闭退款：新增K062/K063、S48–S50、E26（proposed_not_run/result=null）、Q55–Q57及M23；无既有卡修订或撤回。区分创建交易费、可回收存储余额、首次/复用账户、关闭资格与实际退款目标。

未调用RPC、创建或关闭账户、签名/发送交易、运行E26、修改本机程序或验证盈利。仅审阅官方协议文档相关小节并保存原创摘要；示例最低余额不作为固定参数。

## 2.0 — 2026-10-23

聚焦报价、滑点阈值与实际退出：新增K061、S47、E25（proposed_not_run/result=null）、Q52–Q54及M22；K007/K008升v2，旧版追加至history；无撤回。区分outAmount、otherAmountThreshold、slippageBps、priceImpactPct、费用包含关系及链上实际结果。

未调用Jupiter API、签名/发送交易、运行E25、修改本机程序或验证盈利。仅审阅官方仓库API规范相关小节并保存原创摘要，不打包第三方规范全文。

## 1.9 — 2026-10-22

聚焦历史候选回填完整性：新增K059/K060、S44–S46、E24（proposed_not_run/result=null）、Q49–Q51及M21；无既有卡修订或撤回，原ID与历史保持。区分地址索引口径、分页状态、节点保留边界、历史方法可用性与实时首次可见时间。

未调用RPC、运行E24、修改本机程序、签名发送交易或验证盈利。只审阅官方文档小节并保存原创摘要；历史完整性仍须后续探针和覆盖实验。

## 1.8 — 2026-10-21

聚焦Solana优先费、计算单元与Jito小费的模拟成本：新增K057/K058、S41–S43、E23（proposed_not_run/result=null）、Q46–Q48及M20；无既有卡修订或撤回，原ID与历史保持。区分基础费、优先费、Jito小费、滑点、接收回执和实际链上成交。

未调用RPC/Jito、发送或签名交易、运行E23、修改本机程序或验证盈利。仅审阅官方机制/提供者文档小节并保存原创摘要；Jito宣传和最低小费不当成独立效果证据。

## 1.7 — 2026-10-20

聚焦链上日志与真实成交证据：新增K055/K056、S37–S40、E22（proposed_not_run/result=null）、Q43–Q45及M19；无既有卡修订/撤回，原ID和历史保持。区分整体执行失败、日志匹配、RPC空值及确认状态，不引用固定延迟/分叉概率作本项目参数。

未订阅/查询实际行情、运行E22、签名发送交易或修改本机程序；仅知识研究与校验，没有盈利验证。只存原创摘要，不打包文档或代码全文。


## 1.6 — 2026-10-19

聚焦成交量与疑似刷量：新增K053/K054、S33–S36、E21（proposed_not_run/result=null）、Q40–Q42及M18，无既有卡修订或撤回。参考提供者启发式与2021年论文方法，区分疑似行为与操纵证明、订单簿对手与AMM池、特征首次可见时点。

新增公开代码/约3.2GB数据入口审阅记录和许可/资源待核队列。未下载数据、安装代码、独立复现或运行盈利实验，不声称具备实时检测能力。未使用付费工具、密钥或真实交易。仅原创摘要，不存版权全文/源代码。


## 1.5 — 2026-10-18

聚焦持仓集中度的数据口径：新增K051/K052、S30–S32、E20（proposed_not_run/result=null）、Q37–Q39与M17；无既有卡修订或撤回，所有ID及history保持。区分token account、数据owner权限、基础program owner与最终受益人，标明Top20截断和经证据核验的池vault分类。

仅审阅官方RPC/账户说明与Raydium协议账户例子；未查询持有人、运行E20或策略收益实验，未修改本机程序或交易安全规则。只存原创摘要，不打包第三方文档/代码全文。


## 1.4 — 2026-10-17

聚焦订单金额与退出容量：新增K049/K050、S27–S29、E19（proposed_not_run/result=null）、Q34–Q36与M16；K006升v2，旧v1存history；无撤回。记录官方恒定乘积公式实现与CLMM活跃区间说明，强调具体费率、整数舍入与池型适用边界。新增金额阶梯和流动性压力研究需求。

未执行E19或任何行情/策略实验，没有读取用户池状态、调用报价、真实交易或本机代码修改。离线检索/结构校验不是盈利验证。仅原创摘要与数学表达，不存第三方源代码或全文。


## 1.3 — 2026-10-16

聚焦成熟开源回测工具的假设与诊断边界：新增K047/K048、S25/S26，修订K023为v2且旧v1写入history；新增E17/E18（proposed_not_run/result=null）、Q31–Q33与M15。没有撤回卡。记录Freqtrade官方文档内容blob SHA，未审计执行代码或运行引擎。补充路径歧义与分支覆盖字段及复用评估。

所有策略和诊断实验均未执行，没有真实交易、收益验证、模型训练或本机开发。本包只存原创摘要，不打包版权全文或第三方代码。


## 1.2 — 2026-10-15

聚焦公开成交数据复用：新增K044–K046、S22–S24、E15/E16（均proposed_not_run/result=null）、Q28–Q30及M14。没有修改或撤回既有卡；原ID与history完整保留。区分池路径腿、Jupiter用户意图和首次可见时点，记录Dune提供者文档的新鲜度说明与适用范围。未取得或执行真实数据集、API查询、策略或模型实验；没有收益验证。只存原创摘要，不包含版权全文。

新增能力需求：双层成交存储、路由映射、免费数据许可登记、按received_at回放。公开文档不代表免费免密API。公开发布仅知识数据。

## 1.1 — 2026-10-14

聚焦Solana空税率与费用证据：新增K041–K043；K003升为v2（旧v1保存于history/card_versions.jsonl）；新增S19–S21相关小节/页面审阅；S03直读仍失败，不冒称全文读过。新增E13/E14（proposed_not_run/result=null）、Q25–Q27及M13隔离断言。费用字段契约补充unknown与读取时点。没有撤回既有卡，没有盈利晋级，没有运行交易实验或训练权重。

GMGN提供者样本观察不是全市场比例；Token-2022机制不证明某个币的实际费用。当前RPC读取不支撑历史配置。包内只含原创摘要，未存版权全文或用户原始候选记录。


## 1.0 — 2026-10-13

首版：40条卡、18条来源、12个未执行实验、12类断言隔离、24个问答。重点覆盖Solana权限、执行成本、操纵特征与反过拟合。

S03/S04官方检索正文已读，但直接页面超时；相关卡显式标注。另有1篇正文获取失败的预印本留在发现队列。未承认任何已验证的本项目盈利优势。没有具体X/YouTube策略被验证入库。

提供免费离线检索和一致性校验，提供接入现有Agent的规格；尚未接入现有软件、调用具体模型、执行E01–E12或训练模型权重。

首版交付前纳入用户新增范围：KOL、政策、政治言论、事件打新。新增能力清单与事件字段契约。所有实验仍未执行。
