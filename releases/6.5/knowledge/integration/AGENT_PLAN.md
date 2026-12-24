# 现有 Agent 的接入规格（尚未实施）

1. 加载知识卡：只接受schema和引用校验通过的active卡。将证据层与收益验证层分开。
2. 数据适配：GMGN、公开链上记录或已保存文件统一到feature_contract.json。字段语义与时间不能靠模型猜；来源冲突保留双方与裁决记录。
3. 研究提案：模型用少量相关卡生成实验JSON。确定性校验器拒绝缺字段、未来数据、无成本、无对照、未授权实盘等提案。
4. 提速路径：已有历史数据上并行候选回放，统一净收益、回撤、尾部、容量和失败退出；不改候选全集以挑赢家。合成故障只测鲁棒性。
5. 晋级：锁定参数后做时间外测试及影子前向模拟。结果不足保持inconclusive。知识库的证据标签不得直接晋级交易规则。
6. 模拟部署与回滚：新规则记录版本、知识ID、数据集hash、成本版本和全试验清单。原规则并行保留，按预先定义的退化标准回滚。全程模拟。
7. 可见性：界面显示研究开关、实际研究状态、最近实验、知识版本、候选/已验证规则、模拟净收益和失败原因。下载包与知识卡不能替代这些运行状态。

建议实验报告字段：experiment_id、knowledge_ids、data_hash、code_version、rule_version、train_window、test_window、feature_availability、cost_model_version、trial_count、baseline_metrics、candidate_metrics、uncertainty、failure_cases、decision、limitations。

当前资料包只包含知识和接入规格；没有修改你的GMGN程序，也没有运行候选回测或模型调用。


## Permissioned Burn接入边界（4.5）
读取K107/K108与E50。Agent须把swap/transfer、standard burn、permissioned burn、close account拆开判定，保存authority有效区间、双方签名角色、客户端/程序版本和首次可见时间；不得因burn受限直接标记卖出受限，也不得请求authority私钥或发送交易。


## ConfidentialMintBurn接入边界（4.6）
读取K109/K110与E51。Agent必须把普通ConfidentialTransferMint与加密总供应的ConfidentialMintBurn分开；遇到后者将真实供应、FDV、销毁率和集中度标为encrypted/unknown，保存事件类型与首次可见时间，但不得从密文、公钥或公开supply伪造数值。


## Reallocate接入边界（4.7）
读取K111/K112与E52。Agent须按token account追踪data_len、扩展集合、Reallocate和后续初始化/启用状态；在入账、路由、退出、关闭前刷新相关账户。payer补租与owner授权分开，新增lamports计锁定可回收余额，不得把扩容直接当功能启用。


## PermanentDelegate接入边界（4.8）
读取K005 v2、K113与E53。Agent须把mint authority、permanent delegate和account owner分开，维护delegate有效区间和控制类型；持仓期刷新权限。CPI Guard不得被当成对permanent delegate的保护，机密/未知余额不得补零。风险分层只进入影子实验，不自动定性诈骗或启用实盘。


## TransferFee接入边界（4.9）
读取K003 v3、K114与E54。Agent须按决策epoch选择older/newer配置，逐跳计算raw净额并绑定quote/message；区分已含费用、destination/mint withheld、接收人可用余额和账户关闭资格。E54未运行前只进入影子研究，不自动改实盘。


## DefaultAccountState接入边界（5.0）
读取K115/K116与E55。Agent须将mint默认状态时间线和每个route token account的实际状态分开；Default Update不追溯旧账户，新ATA必须按创建时默认值和实际状态验证。E55未运行前只进入合成/未来影子研究，不自动修改交易规则或实盘。

## Transfer Hook动态解析接入边界（5.1）
读取K117/K118与E56。Agent须按单次transfer flow重新读取hook program与ExtraAccountMetaList，按顺序解析fixed、hook/external PDA及instruction/account-data seeds，并把结果绑定quote/message、context slot和账户data hash。任一依赖变化即失效重建；收币、报价或旧模拟成功不能替代当前卖出路径。E56未运行前只进入合成/未来影子研究，不请求密钥或delegate授权，不签名、发送交易或启用实盘。

## Transfer Fee与Hook组合顺序接入边界（5.2）
读取K119/K120与E57。Agent须对每条route leg分别保存source gross debit、destination available credit、destination withheld fee和Hook Execute amount，并绑定epoch fee、hook/list、消息及程序版本。Hook收到gross但读取转账末态；Hook/fee校验失败必须记整腿失败，不能保留部分成交。自转账单列，不能替代卖出路径。E57未运行前只进入合成/未来影子研究，不签名、发送交易或启用实盘。


## v5.3 Token-2022组成员身份

将GroupPointer/GroupMemberPointer、TokenGroup/TokenGroupMember和链下官方背书拆为独立证据层。单一指针或同名不得加“官方系列”分；完整双向核验仍只代表链上关系。所有状态按slot/observed_at追加，后见建组或背书不得回填。E58保持proposed_not_run。


## v5.4 Memo Transfer路由验证

将MemoTransfer作为destination token account级动态门禁。每次最终message逐腿检查真实目标账户、紧邻Memo和CPI顺序；mint级扫描、旧模拟或任意位置Memo不得直接判可执行。E59保持proposed_not_run。


## v5.5 ImmutableOwner权限边界

读取K125/K126与E60。Agent须把program owner、token account base owner、mint authority、delegate、close authority、freeze authority和PermanentDelegate分开。ImmutableOwner只证明AccountOwner不能重分配，不能直接给余额安全或可卖加分。E60保持proposed_not_run。


## v5.6 Confidential pending/available状态机

读取K127/K128与E61。Agent须把机密入账pending与可转出available分开，追踪pending/max/expected/actual counter、credits开关和Apply事件。无合法密钥不输出金额；counter差异、超限、失败和缺页保持显式。E61保持proposed_not_run。


## v5.7 Confidential账户关闭组合状态机

读取K129/K130与E62。Agent须把public amount、pending/available密文、ConfidentialTransferFee withheld、proof/context、authority和退款destination分开，并按同一状态/版本重新验证。UI零余额、单次Apply或历史Empty成功都不能直接标closable。E62保持proposed_not_run；不请求密钥、生成真实证明、签名或关闭账户。


## v5.8 ConfidentialTransferFee生命周期

读取K131/K132与E63。Agent须把destination available净额、账户withheld、mint withheld、harvest和withdraw最终到账分开；密文不填0。direct-from-accounts proof绑定source状态，先harvest再从mint提取只作为待验证的竞态/成本权衡。E63保持proposed_not_run；不请求secret、生成真实proof、签名或移动费用。


## v5.9 可升级程序依赖与路由失效

读取K133/K134与E64。Agent须把Program ID与ProgramData代码版本分开，递归记录最终message/CPI依赖；任一升级或hash变化使旧quote、hook resolver和模拟失效。upgrade authority存在是动态控制能力，不自动定性诈骗；immutable也不证明代码无漏洞。E64保持proposed_not_run。

## v6.0 Loader-v4生命周期接入边界

读取K135/K136与E65。Agent须把Program ID存在、代码hash和当前可执行status分开；retracted或closed使相关route证据立即失效，redeployed后必须重新解析、报价、构建和模拟。finalized只固定当前程序账户，不证明现有代码、数据账户或依赖安全。E65保持proposed_not_run；不部署、retract、finalize、close、改变authority、签名、发送交易或启用实盘。

## v6.1 ALT生命周期与消息失效边界

读取K137/K138与E66。Agent须把ALT账户存在、索引位于数组和决策slot实际可用分开；同slot新增地址不可立即引用，deactivating与完全deactivated不可混同。v0消息绑定table元数据、地址hash和resolved keys，变化后重建并重模拟。截至2026-12-20，v0移除尚未排期且无feature gate：准备v1 inline回退但不提前禁用v0。E66保持proposed_not_run；不创建或修改ALT、不签名、发送交易或启用实盘。
