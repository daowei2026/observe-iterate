# G1-A｜原方向动力衰退：初始分层叙事基线 V0.2

整理日期：2026-12-07。状态：Owner确认可提交的初始基线。基线时点：2026-12-04首次真实样本分析以前。

**版本边界**：本文将阶段一原始模糊叙事与阶段二第一部分第1步的V0.2分层叙事合并整理，保留原候选词汇、关系及叙事分支。不把后续真实数据研究发现倒填为原先已经存在的知识。后续真实数据研究提出的候选迭代不收录于本文，待Owner反馈后另行整理。

## 1. 业务目的及叙事范围

目标是在小尺度方向运动中形成关于原方向动力变化的认识，帮助区分真正方向转换、回撤后续行及普通延续。阶段一原先指定1分钟尺度拐点；实际上传的十图数据提供的是一分钟K线及中尺度转折M，二者不得等同。原始M标记是研究入口，不能直接将每个M当作独立真拐点。样本重分类、研究截止位置等见独立的《原图定位索引》。此口径补记不修改原始业务假设。

上层目标：在当时可知信息范围内，认识原方向持续能力是否发生实质变化；后继价格路径用于研究价值，不能用于构成当时的叙事判断。G1-A仅是一条候选路径，不要求覆盖所有转向。

## 2. 阶段一原始假设叙事（保留原意）

出处：[Colleague's Repository Analysis And Reuse.md，L517–527](https://github.com/daowei2026/observe-iterate/blob/feat/statistics-driven-feature-closure-v0.3-20261122/ai_chat/业务有效性/Colleague%27s%20Repository%20Analysis%20And%20Reuse.md#L517-L527)。以下为原文摘录（去掉外层引用格式）：

> **共用背景**：当前标的在 1 分钟尺度上正处于一段可辨识的方向运动（上涨或下跌）。对“活动是否偏重、推进是否变慢”的判断，都以该品种**此前自身常态**为参照；且原趋势本身的强弱背景（刚启动的强推进 vs 已走远/转弱的末端）可能改变局部衰退信号的含义（G1 原段 13、34）。
>
> **路径 A 核心模糊叙事（原方向动力衰退）**：
> 在原方向持续推进过程中，市场往往通过一阵或多阵较强的成交活动把价格不断往前推（有时表现为多轮“加速推进 → 小幅回落 → 再加速”）。当这段运动接近 1 分钟拐点时，**原方向的推进能力开始衰退**——具体可能表现为：
> 1. **量价推进钝化**：仍有不低的成交/活动强度，但换来的净价格推进明显变小（“用力了却推不动”）；
> 2. **多轮减速**：相比前几轮顺势推进，新一轮推进虽然仍有活动，却失去了加速能力（从加速退化为匀速或滞涨，对应 G1 原段 04 铜的观察）；
> 3. **活动退去后守不住位置**：一阵较重活动回落后，价格不再像此前强趋势中那样稳住或继续顺势走，而是明显回吐此前推进的位移（对应 G1 原段 03“量回去后价续走 vs 价回去”）。
>
> *说明：以上三条是**候选表现方向**，不是写死的规则；它们之间哪些真正管用、分别怎么度量、是否需要同时满足，以及背后是否伴随盘口承接阻滞，全部留待真实数据检验与修正。*

原始业务知识来源（G1原段）：[03 量回落时价格续走或返回](https://github.com/daowei2026/ontology-driven-narrative-research/blob/main/context/ontology/knowledge/generated/g1-turn.md#L1368-L1377)、[13 同样扰动面对强弱趋势](https://github.com/daowei2026/ontology-driven-narrative-research/blob/main/context/ontology/knowledge/generated/g1-turn.md#L1379-L1388)、[04 多轮加速后变为匀速](https://github.com/daowei2026/ontology-driven-narrative-research/blob/main/context/ontology/knowledge/generated/g1-turn.md#L1477-L1483)、[34 相对于自身前史的异常](https://github.com/daowei2026/ontology-driven-narrative-research/blob/main/context/ontology/knowledge/generated/g1-turn.md#L1701-L1710)。这些是原始假设的依据，不是本轮已经验证的结论。

## 3. pre-L0：基础业务词汇

本层准备价格运动和成交活动两侧的材料。这些是V0.2提出的候选语义，不声称平台已经实现同名特征。

| 词汇 | 业务含义 |
|---|---|
| `Price.Advance` | 相对于指定原方向，持续取得新的价格空间的运动段 |
| `Price.Pullback` | 相对于原方向的逆向回撤段 |
| `Price.Acceleration` | 运动过程中单位时间的同向位移逐渐增加 |
| `Price.Deceleration` | 仍同向运动，但单位时间位移逐渐减少 |
| `Price.Stagnation` | 净价格进展不明显，内部可以往复 |
| `Flow.HeavyActivity` | 相对于此前可比状态的重活动段 |
| `Flow.LightActivity` | 相对于此前可比状态的轻活动段 |
| `Flow.Intensification` | 轻活动向重活动发展的过程 |
| `Flow.Relaxation` | 重活动逐渐退去的过程 |
| `Flow.DirectionalDominance` | 有方向数据支持时某一方向的成交活动相对占优 |
| `Flow.BilateralActivity` | 两个方向都存在一定强度的活动 |

候选材料：已有价格、尺度转折/Zig、成交量、大单、Dense、Fight及其他高频特征。活动大小与方向性质分开。具体分段、参照、方向判定和是否需要Tick/盘口，仍待细化。

用这些词汇可以讲出基础过程：一阵 `Flow.HeavyActivity` 伴随 `Price.Acceleration`；随后 `Flow.Relaxation`，价格出现 `Price.Pullback`；新一轮 `Flow.Intensification → Flow.HeavyActivity` 再次伴随 `Price.Advance`，但也可能转入 `Price.Deceleration` 或 `Price.Stagnation`。此处不作动力衰退结论。

## 4. L0：结构对象及关系事实

### 4.1 结构对象

| 对象 | 引用下层词汇 | 业务内容 |
|---|---|---|
| `Seg.DirectionalRun` | `Price.Advance`、`Price.Pullback` | 当前原方向运动，由一次或多次推进、回撤、再推进组成。运行中不能用未来转向结果确定终点。 |
| `Seg.AdvanceEpisode` | `Price.Advance`、`Flow.HeavyActivity`、`Flow.LightActivity`、`Price.Acceleration`、`Price.Deceleration`、`Price.Stagnation`、`Flow.Intensification`、`Flow.Relaxation`、方向活动属性 | 一轮顺向价格推进及与其对应的活动过程，保留活动与价格阶段的时间、方向、位置关系；二者起止不必一致。 |
| `Seg.PostActivity` | `Flow.Relaxation`及活动退去后的价格运动 | 一次较重活动退去后，与前一推进相关的后继过程。只在后继已发生的范围内表达。 |

### 4.2 候选事实关系

| L0词汇 | 涉及对象 | 预期事实 |
|---|---|---|
| `Rel.ActivityMaintained_ProgressReduced` | 同一`DirectionalRun`内可比较的两个`AdvanceEpisode` | 后一轮成交活动未明显下降甚至增强，但顺向价格净进展减少。保留位移、速度、持续时间、往复、活动方向等属性，暂不限定度量。 |
| `Rel.SuccessiveAdvance_Deceleration` | 多个`AdvanceEpisode` | 前几轮重活动反复伴随加速推进，后来重活动仍在，但价格不再出现此前相应的加速过程，变为匀速、减速或停滞。净位移未必同步下降。 |
| `Rel.PostActivity_Continue` | `PostActivity`及此前`AdvanceEpisode` | 活动退去后价格仍继续沿原方向推进。 |
| `Rel.PostActivity_Retain` | 同上 | 活动退去后价格基本保持此前取得的位置。 |
| `Rel.PostActivity_Giveback` | 同上 | 活动退去后价格回吐此前推进的空间。 |
| `Rel.SuccessiveRetention_Reduced` | 多轮`PostActivity` | 此前同类过程在活动退去后仍能继续推进或保持位置，而当前一轮转为明显回吐。 |

### 4.3 完整L0叙事

在一个 `Seg.DirectionalRun` 中，先后形成若干 `Seg.AdvanceEpisode`。此前推进中的 `Flow.HeavyActivity` 多次伴随 `Price.Acceleration`，活动退去后出现 `Rel.PostActivity_Continue` 或 `Rel.PostActivity_Retain`。

新的推进过程与此前过程之间可能出现 `Rel.ActivityMaintained_ProgressReduced`，也可能出现 `Rel.SuccessiveAdvance_Deceleration`。部分情况下，随后的 `Seg.PostActivity` 由此前继续推进或位置保持转为 `Rel.PostActivity_Giveback`，形成 `Rel.SuccessiveRetention_Reduced`。

上述关系可能只在一轮出现，也可能在多个过程中演化；新推进还可能恢复此前的量价关系。L0不直接解释为力竭或动力衰退。此前研究使用的F1/F2/F3速记依次指活动维持但进展减少、活动退去后保持减弱、多轮失去加速；F0为原方向运动及可比较前史。F2/F3编号以真实数据研究口径为准，语义以这里的完整词汇为准。

## 5. L1：业务解释和征据

| 征据 | 引用的L0关系 | 业务解释 |
|---|---|---|
| `Evidence.PropulsionWeakening` | `Rel.ActivityMaintained_ProgressReduced`；参考活动方向性质 | 原方向活动取得价格空间的作用可能减弱。若总体活动增加来自反方向或双边活动增强，则不能直接作同样解释。 |
| `Evidence.LossOfAcceleration` | `Rel.SuccessiveAdvance_Deceleration` | 此前反复形成的重活动伴随加速推进的作用开始丧失，即使价格还在原方向运动。不同于整体进展减少。 |
| `Evidence.RetentionWeakening` | `Rel.PostActivity_Giveback`、`Rel.SuccessiveRetention_Reduced` | 已取得的方向运动成果比此前更难保持。 |
| `Evidence.RetentionSupport` | `Rel.PostActivity_Continue`等相反的保持事实 | 活动退去后价格仍能保持或继续推进，提供原方向持续依据。 |
| `Evidence.PropulsionRecovery` | 新`AdvanceEpisode`恢复此前活动—价格关系 | 原先的推进作用出现恢复，可能修正此前的衰退征据。 |

### 5.1 完整L1叙事

在 `Seg.DirectionalRun` 的发展中，活动维持但价格进展减少、反复加速性质消失、活动退去后价格回吐，分别可能提供推进作用减弱、加速作用丧失和运动保持能力减弱的征据。三种征据可以同时出现，也可以各自出现。

但原方向也可能在新的活动到来后产生 `PropulsionRecovery`，或在活动退去后产生 `RetentionSupport`。因此支持和反对动力衰退的征据都会在不同时间出现、持续、增强或被新的认识修正。此处为业务解释假设，并不证明成交活动是价格变化的唯一原因。

## 6. L2：结合背景与征据形成候选叙事

### 6.1 S-Frame候选背景

| 词汇 | 候选含义 |
|---|---|
| `Scene.TrendExpansion` | 方向运动仍持续扩展价格空间，此前回撤多能被新推进恢复。 |
| `Scene.ExtendedTrend` | 方向运动已经较充分延伸、经历多轮推进，当前变化发生在较充分运动以后。 |

两种背景不是经过验证的分类规则，不直接把已延伸当成趋势末端。当前为单标的路径，暂不展开Y-Rel协同识别。

### 6.2 P-Primitives的三个候选组合

**A1 持续作用下的推进衰退**：在已经建立的方向运动中，出现`Evidence.PropulsionWeakening`，活动仍在但取得的价格进展减少；后续已经发生的新活动也未恢复原有推进作用。此时可以形成原方向动力衰退的候选认识。

**A2 多轮推进中的动力演化衰退**：此前重活动反复伴随加速推进，后来出现`Evidence.LossOfAcceleration`，可能同时有`Evidence.PropulsionWeakening`；新的推进未恢复此前的活动—响应关系。即使价格还沿原方向运动，也可能形成逐渐衰退的认识。

**A3 推进成果无法保持的动力衰退**：此前活动退去后仍能保持或继续推进，而当前出现`Evidence.RetentionWeakening`；接下来已经可知的过程也未恢复保持能力，可能形成不同于单纯减速的衰退认识。

三者可以组合，例如A2→A1→A3，也可以只出现某一种，不预设必须同时成立。具体组合关系和适用条件留待研究。

**竞争叙事 `Trend.TemporaryObstruction`（暂时受阻）**：即使出现`PropulsionWeakening`，若活动退去后形成`RetentionSupport`，或新推进形成`PropulsionRecovery`，则此前困难可能只是局部扰动，仍有原方向继续运动的依据。证据不足或冲突时允许未决。

### 6.3 串起完整的G1-A故事

市场在一个`Seg.DirectionalRun`中，通过多次`Seg.AdvanceEpisode`不断取得新的价格空间。此前重活动多次伴随价格加速，活动退去后仍能保持或继续推进。后来重活动仍在，但出现`SuccessiveAdvance_Deceleration`，形成`LossOfAcceleration`；如果新一轮取得的价格进展也减少，就进一步形成`PropulsionWeakening`；当这轮活动退去后价格又出现不同于此前的回吐，可能产生`RetentionWeakening`。结合此前运动背景，以上征据可能形成原方向动力衰退的综合认识。

相反，如果活动退去后仍能保持，或重新恢复活动与加速推进的关系，则新的`RetentionSupport`或`PropulsionRecovery`可能改变此前认识，使叙事转向`Trend.TemporaryObstruction`。最终研究这些叙事走向是否提供了区别于纯价格结构的有效信息，而非把叙事与实际拐点等同。

## 7. 初始叙事留下的开放内容

- 重/轻活动、推进段、可比过程、加速与保持究竟怎样表达；活动方向与价格响应是否需要新的底层材料。
- A1、A2、A3分别能处理哪些真实正反例，哪些组合有增量价值；何时能够获得判断。
- 哪些情况应保留原方向持续依据、未决或视为当前路径不适用。以真实样本研究决定，不用事后拐点补足前件。
- 第一部分先研究L0事实符合度、L2粗略区分能力；L1保留为解释桥梁，不要求单独在图上匹配。第二部分再由下往上细化、进行新的知识发现及实现。

## 整理及版本边界

本文依据12月4日阶段一原始叙事与第1步V0.2回答整理，候选英语命名来自当时的AI表达，并非已实现词汇。省略原回答的示意图及执行说明，保留完整业务对象、关系、解释和组合；表格化及当前尺度口径补记是本次编辑选择。Owner于2026-12-07确认可提交本初始基线；后续候选调整暂不收录，待Owner反馈后另行处理。
