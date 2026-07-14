# 拓扑图与大模型可解释性项目复盘档案

整理时间：2026-05-20  
整理范围：本地 `D:\Desktop\LLM` 文件夹内的周报、话术、论文目录、`Topology_of_Reasoning` 仓库、`Topology_of_Reasoning含代码版本` 快照、暂存结果和零散代码。  
重要限制：本地现在已有一份较完整的“代码 + 结果摘要 + 部分产物”快照，可以核验许多实验管线；但大量原始 GPU 生成结果、完整 parquet/jsonl/npy/pt artifact 和最终大规模运行仍在远程服务器 `/data6/cgk_lzq/Topology_of_Reasoning`，当前无法登录。本档案会区分“本地可核验”和“远程待补证”。

## 0. 一句话主线
、
这个项目从复现 `Topology of Reasoning` 出发，最初想用 hidden-state 聚类后的推理图解释大模型为什么会推理；随后逐步发现“环多不等于好、单个结构本身不稳定”，于是从全局拓扑指标转到实例级环质量、环内不确定性轨迹、同题多轨迹拓扑分叉、失败状态 basin、结构 steering，最后收束为当前最稳的主张：

> 推理图结构本身没有固定好坏。同样的 revisit / loop / confirmation，在承载计算推进、有效确认、真实纠错时可能是 productive；在承载错误确认、伪纠错、重复无进展时则可能变成 pathological trap。当前最安全的论文主线应是 functional topology，而不是“某个坏结构越少越好”。

## 1. 本地资料结构

### 1.1 顶层目录

- `论文/`：综述候选、`Topology of Reasoning` 锚点论文、Aha、Steering Vectors、RL/SFT、后续第十周论文等。
- `周报/`：从 `3.9周报.pdf` 到 `5.12周报.pdf`，记录方向变化最完整。
- `话术/`：第五周、第十周汇报口播稿。对“怎么跟老师讲”很有用。
- `图片/`：第五周、第六周、第九周图，例如熵轨迹原型、AUC、robustness 图。
- `Topology_of_Reasoning/`：原论文仓库、复现代码、局部输出和第六/七/八/九/十一周暂存结果。
- `Topology_of_Reasoning含代码版本/`：新增的较完整工作树快照，包含后续 `analysis/`、`quality_analysis/`、`scripts/`、`steering_topology_pilot_v0/` 等目录，是当前本地最重要的代码证据来源。

### 1.2 关键仓库事实

- `Topology_of_Reasoning/README.md` 是论文 `Topology of Reasoning: Understanding Large Reasoning Models through Reasoning Graph Properties` 的官方仓库说明。
- 主要流程：`scripts/eval.sh` 生成答案，`scripts/cluster_generated.sh` 提取 step hidden states、聚类、构图和可视化。
- 当前本地 `src/eval.py` 第 213 行仍然把 `tmp_correct` 写入 CSV，但 `tmp_correct` 没有被更新，因此本地 `DS14B满血版-gsm8k_test_cal=False_output.csv` 的 `correct` 全为 0。这对应周报里说的“原始正确率写入逻辑不可靠”。后续远程应该修过评分和答案抽取，但本地没有完整修复版代码。
- 本地 `cycle_instances.outer.summary.json` 显示：1000 条样本、2886 个 atomic cycles、4159 个 all cycles、778 个 outer cycles；outer 平均长度 8.62，atomic 平均长度 4.52，379 条样本含 outer cycles。
- 新增 `Topology_of_Reasoning含代码版本/` 中能确认更多后续事实：Idea1/Idea4 validation、phase organization、14B replication、graph metrics、functional topology、steering pilot 等脚本和 summary 均已在本地出现。细节见附录 A。

## 2. 时间线与方向演化

### 阶段 A：文献调研与锚点问题形成

时间：2026-03-02 到 2026-03-23  
主要证据：`周报/3.9周报.pdf`、`周报/3.16周报.pdf`、`周报/3.23周报.pdf`

最早的问题是：大模型可解释性里，能不能用内部表征解释推理能力。

读过和吸收的核心文献：

- `Explainability for Large Language Models: A Survey`：把 LLM 可解释性放到 fine-tuning / prompting、local / global、faithfulness / plausibility 的框架里。
- `Topology of Reasoning`：把每个 reasoning step 的 hidden state 聚类为节点，构成 reasoning graph，用 cyclicity、diameter、small-worldness 解释 reasoning model 和 base model 差异。
- `Why Think Step by Step?`：提供 locality of experience 视角，解释 step-by-step 为什么有效。
- `Aha Moments`：提示推理过程中存在 self-reflection / uncertainty adjustment / backtracking 等特殊阶段。
- `Steering Vectors`：说明 uncertainty、backtracking、example testing 等 thinking behaviors 可以用 activation direction 控制。
- `RL Squeezes, SFT Expands`：说明 RL/SFT 对 reasoning graph 的塑形方式不同。
- `What Characterizes Effective Reasoning?`：提醒长度、review、cycle 不是越多越好，failed branch fraction 更关键。

当时形成的初始 idea：

- 不要只数 cycle 数量，要区分 productive exploration 和 failed exploration。
- 需要桥接显式 CoT 行为和隐空间 reasoning graph。
- 如果行为 steering 可以改变 CoT 行为，那么是否能进一步改变 graph topology。
- 长远链路是：结构分析 -> 结构质量判别 -> 结构干预。

### 阶段 B：复现原论文，发现评分问题，转向结构实例质量

时间：2026-03-24 到 2026-04-02  
主要证据：`周报/3.30周报.pdf`、`周报/第四周周报2.pdf`、`Topology_of_Reasoning/src/eval.py`

做了什么：

- 跑通 `Topology of Reasoning` 主流程：生成答案、提取 hidden states、step-level 聚类、构造 reasoning graph、输出图指标。
- 使用 DeepSeek-R1-Distill-Qwen-14B / GSM8K 作为主要对象。
- 发现本地原始评分逻辑不可靠：输出 CSV 中 `correct` 没有正确计算。
- 重新理解原论文价值：它最重要的不是“强模型有更多环”，而是把 hidden-state trajectory 变成可分析的图结构对象。

关键转向：

- 从“统计某类结构出现多少次”转到“某个具体结构实例是好还是坏”。
- 不再从人工标注出发，而是先自动抽结构实例，再给实例打局部质量分数。

当时设计的四步 demo：

1. 只选一个结构对象：cycle。
2. 自动抽取 cycle 实例。
3. 给每个 cycle 打局部质量分数。
4. 比较高分/低分 cycle 的特征，再考虑结构 steering。

### 阶段 C：atomic cycle 质量打分与 support 控制

时间：2026-04-02 到 2026-04-06  
主要证据：`周报/4.6周报.pdf`、`话术/第五周.pdf`、`cycle_instances.outer.summary.json`

核心方法：

- 把原仓库 step-level 聚类结果重组为 sample-level trajectory。
- 在单条轨迹上压缩连续重复节点，抽取最近回返形成的最小闭合段，定义为 atomic cycle。
- 给每个 atomic cycle 打局部质量分数：比较环前局部模式和环后局部模式在全体轨迹库中的经验未来成功率。

重要数字：

- 1000 条样本中，847 条至少包含一个 atomic cycle。
- 共抽取 2886 个 atomic cycles。
- 2855 个 cycle 可打局部质量分数。
- 正分 478 个，负分 442 个，近零分 1935 个。
- outer cycles 778 个，平均每个 outer 包含 3.53 个 atomic。

support 控制：

- 先控制环前支持度、环后支持度、环前/环后匹配前缀长度。
- 正分/负分 atomic cycles 成功匹配 296 对，匹配率约 0.62。
- intrinsic-only OOF AUC 约 0.5426，permutation p 约 0.0729。
- 10 组 matching 参数中 9 组显示“弱但高于噪声”，intrinsic-only AUC 范围 0.5258 到 0.5915。

结论：

- 实例级环分析技术上可行。
- 控制 support 后仍有弱但真实的剩余结构差异。
- 但浅层结构特征效应太小，不能支撑“好环/坏环本征机制”或直接 steering。

为什么转向：

- 继续找“好环 vs 坏环”的浅层拓扑特征收益很低。
- 需要问：环的质量是否不在表层拓扑形态，而在其内部语义功能、表征变化或后续状态动力学。

### 阶段 D：五条 cycle 思路，只有环内熵轨迹比较稳

时间：2026-04-06 到 2026-04-21  
主要证据：`周报/4.13日周报.pdf`、`周报/4.21周报.pdf`、`周报/思路二补充说明.pdf`、`第六周暂存结果/results_summary_v3.md`

最初五条方向：

1. 研究环内部联系。
2. 研究环前后熵、困惑度、分布变化。
3. 把环细分成验证环、纠错环、原地踏步环。
4. 研究坏环后是否更容易走向低支持度 continuation。
5. 研究 outer-level 大结构中小环顺序是否影响整体成败。

方向二的做法：

- 第一版：只看环前/环后差值，例如 `delta_H`、`delta_p1`、`delta_mass5`、`js_div`。
- 结果：首尾差值太弱，主设定旧 AUC 约 0.5566。
- 第二版：看完整环内不确定性轨迹，提取 `H_start`、`H_end`、`H_max`、`H_min`、`amp`、峰值位置、recovery、前后半段斜率等。
- 把轨迹分成 `flat`、`monotonic_down`、`up_then_down`、`oscillatory`。

方向二主要结果：

- 14B_layer0.7_k100：轨迹 AUC 0.6128 > 差值 AUC 0.5334。
- 14B_layer0.9_k100：轨迹 AUC 0.5711 > 差值 AUC 0.5566。
- 14B_layer0.9_k200：轨迹 AUC 0.5773 > 差值 AUC 0.5346。
- `amp` 在三个 14B 设置中复现，p 值约 0.0005、0.0161、0.0115。
- `flat` 模式在三个设置里最终正确率最高，主设定约 0.8294。

当时能说的结论：

- 环内部轨迹比只看前后差值更有信息。
- 好的环不一定是剧烈纠错；很多时候平稳推进、不失稳更重要。
- 这是五条里唯一在 14B 三个设置中相对站住的方向。

其他方向结论：

- 方向一：没有形成独立结果，被吸收到环内轨迹分析。
- 方向三：轨迹模式可作为功能分类雏形，但不是完整“验证/纠错/原地踏步”功能语义分类。
- 方向四：h=3 后续路径支持度有短程弱信号，h=5 变弱，h=8 退化，不适合作主线。
- 方向五：整体顺序效应没站住，只在少数 monotonic_down / oscillatory mixed-family 中有局部信号，样本太小。

### 阶段 E：step-embedding geometry 重新验证五条思路，基本无强信号

时间：2026-04-29 到 2026-05-04  
主要证据：`周报/4.29_5.4周报.pdf`、`第八周暂存结果/结果/思路2/geometry_analysis/*`、`第八周暂存结果/结果/思路5/*`

为什么做：

- 读原论文源码后发现，step embedding vector 的几何距离是图边权、diameter、小世界指数的重要基础。
- 因此用 step-embedding geometry 重新验证五条 cycle 思路。

统一设置：

- DeepSeek-R1-Distill-Qwen-14B / GSM8K / layer0.9 / k100。
- 覆盖 1000 条样本、2993 个原子环、14804 个相邻步骤转移。

核心负结果：

- 思路二“环后几何跳跃变小就是好环”不成立。geometry-only AUC 0.4939，低于 controls-only 0.5228；熵+几何只比熵单独提升 0.0031。
- 思路三“熵轨迹 x 几何结构”有解释价值但不强。847 个可对齐环上，熵+几何 AUC 0.5912，略高于熵 0.5802；但 balanced accuracy 反而不如单独熵模型。
- 思路一“环内部几何结构区分对错”不成立。geometry-only AUC 0.5376，低于 controls-only 0.5632；sample-level 后下降到 0.5209。
- 思路四“低支持度 + 大几何跳跃”没有增强，甚至 h=5 方向相反。
- 思路五完整小环顺序效应仍没证明；第二版功能标签覆盖提升到 2987/2993 个原子环，但固定组成后的 permutation 不显著。

阶段结论：

- 几何特征可以做解释补充，但不能作为强预测主轴。
- 单个 atomic cycle 或单一几何指标很难解释最终正确性。
- 应该从单个局部结构转向整条轨迹状态路径。

### 阶段 F：同题多轨迹、共同节点空间、prototype-level topology divergence

时间：2026-05-04 到 2026-05-12  
主要证据：`周报/4.29_5.4周报.pdf`、`周报/5.12周报.pdf`、`第九周暂存结果/*`、`话术/第十周.pdf`

核心转向：

- 最终正确率评价局部结构太粗，会被前序错误、后续纠错、题目难度、推理长度混杂。
- 因此转向：
  - 从最终正确率到局部后果。
  - 从单个环到滑动窗口状态。
  - 从跨题比较到同题多轨迹。
  - 从人工假设坏结构到数据驱动发现。
  - 从分离 KMeans 节点空间到 q0-199 共同节点空间。

数据设计：

- GSM8K q0-99：100 题 x 每题 10 条轨迹，发现集。
- GSM8K q100-199：100 题 x 每题 10 条轨迹，验证集。
- q0-99 中 78 道题 mixed outcome，q100-199 中 80 道题 mixed outcome。
- 共同节点空间：q0-99 和 q100-199 的 step embeddings 一起无监督 KMeans，k=100。

局部窗口与状态轴：

- 使用 w=3、w=5、w=8 滑动窗口。
- w=3 有 13,804 个窗口，w=5 有 11,805 个窗口，w=8 有 8,824 个窗口，总计 34,433 个窗口。
- 构造不确定性、几何不稳定、拓扑扩展、回访循环、熵上升、几何上升等连续状态轴。
- 硬聚类 silhouette 约 0.2，不稳定，所以不把它写成固定阶段，而写成连续状态轴。

坏结构 taxonomy：

- 自动发现候选 22 个，其中验证集支持 8 个，核心候选 6 个，保留候选 2 个。
- 扩展局部图结构特征 38 个，新增 2 个验证支持的扩展图结构候选。
- 合并后得到 10 个坏结构标签、6 个坏结构族。
- 共同节点空间后结论收紧：旧 taxonomy 的 6 个 family 中，2 个独立支持、2 个变弱、2 个不可评估；重新冻结 v0 后只剩 3 个事件后果类 family，1 个独立支持、2 个变弱。

prototype-level topology divergence：

- 在共同节点空间下，271,886 个窗口聚成 20 个 prototype。
- q0-99 中识别出 4 个错误相关 prototype；q100-199 上 2 个独立支持，1 个变弱，1 个反转。
- q100-199 上正确/错误轨迹对比：
  - 失败原型占比：正确 0.1944，错误 0.2319。
  - 进入失败原型次数：正确 12.44，错误 19.46。
  - 失败原型平均停留：正确 2.736，错误 3.132。
  - 失败原型最长停留：正确 8.17，错误 13.32。
  - 后段失败原型占比：正确 0.2300，错误 0.2950。
  - 从失败原型退出率：正确 0.3823，错误 0.3413。

阶段结论：

- 错误轨迹不是简单多一个坏环，而是更容易进入失败原型、在失败原型里停留更久、后段更难摆脱。
- 正确轨迹更容易从失败原型退出。
- 这是当时最强的结构信号，比单个 taxonomy family 更适合作为主线。

### 阶段 G：结构 steering，从“坏结构抑制”到 productive revisit

时间：2026-05-10 到 2026-05-14  
主要证据：`周报/5.12周报.pdf`、`第九周暂存结果/result/*`、`第十一周暂存结果/result/5.14_method_draft_topological_steering_v0.md`

先做过的坏结构抑制：

- 第一版平均坏结构向量：30 题小规模生成完成，但坏结构率没有下降。
- 旧 family_0 steering：坏结构率 0.11235 -> 0.11564，准确率 0.0641 -> 0.0513，负结果。
- common-node state vector：离线 AUC 0.745，30 题生成完成，但没有最终结构复检，不能写成功。

productive revisit steering 的定义：

- 正样本：revisit 后逃离 failure basin，或有 gold candidate contact，且没有 tail lock。
- 负样本：revisit 伴随 tail lock 或当前 failure state，wrong-candidate lock >= 2，且没有 gold candidate contact。
- 从 q0-99 各采样最多 1200 个 positive / negative examples。
- layer 43 step embeddings，hidden dim 5120。
- 构造：`v_productive_revisit = mean(h_positive) - mean(h_negative)`。
- 在线生成时，在 decode token 阶段对 layer 43 加 `h_l <- h_l + alpha * v`，主强度 alpha=0.25。

5 题筛选：

- baseline bad_structure_rate 0.1852。
- alpha=0.25 bad_structure_rate 0.0863。
- 准确率 0.20 -> 0.20。

30 题扩展：

- baseline accuracy 5/30 = 0.1667。
- steering accuracy 6/30 = 0.2000。
- baseline bad_structure_rate 0.1673。
- steering bad_structure_rate 0.1447。
- 无 invalid、empty、重复失败明显增加。

200 题扩展：

- baseline accuracy 18/200 = 0.090。
- steering accuracy 21/200 = 0.105。
- generation errors 15 -> 14。
- invalid answers 15 -> 14。
- repeated_text_failure 1 -> 5。
- 固定 taxonomy bad-structure rate 没有下降：0.1522 -> 0.1635。

target-specific topology proxy：

- productive_proxy/sample：9.4595 -> 10.5806。
- unproductive_proxy/sample：8.2108 -> 8.0484。
- mean_post_revisit_after_revisit：0.5196 -> 0.4735。
- mean_post_unique_after_revisit：2.4804 -> 2.5265。
- q100 held-out 子集 accuracy_diff 约 +0.0562，productive_proxy_diff/sample 约 +1.1348。

能安全说的：

- productive-revisit steering vector 能把局部 revisit dynamics 往预期方向推：回访后更少继续陷入重复，更多展开新节点。
- 准确率有小幅正向信号，但还不能写成显著提升。

不能说的：

- 不能说 steering 已经显著提升 GSM8K 准确率。
- 不能说拓扑变化完整中介了正确率提升。
- 不能说所有 bad structure 都被减少，因为 200 题固定 taxonomy bad-structure rate 反而没有下降。

### 阶段 H：false confirmation 单行为向量，结果混合并促成主线重写

时间：2026-05-13 到 2026-05-18  
主要证据：

- `第十一周暂存结果/result/single_behavior_false_confirmation_steering_v1/*`
- `false_confirmation_strength_calibration_v1/*`
- `false_confirmation_matched_vector_diagnostics_v2/*`
- `posthoc_audit_v2/*`
- `topological_steering_mediation_robustness_v2/*`

为什么做：

- productive revisit 说明 steering 能改变局部拓扑，但 candidate-mediation 链条还没闭合。
- 于是进一步尝试更单一的 failure behavior：false confirmation。

single_behavior false_confirmation v1：

- D+：false_confirmation events 7014。
- D-：background non-false-confirmation events 7014。
- PCA hidden_count 140683。
- 推荐 remove_top1pc。
- 离线 projection 有区分力：remove_top1pc overall rank AUC 0.7314。
- 但在线结果负面或不稳定：
  - baseline false_confirmation_rate 0.0965。
  - negative_false_steering false_confirmation_rate 0.0000，但 parse failure 0.6333，accuracy 0。
  - positive_false_steering false_confirmation_rate 0.1064，重复失败 0.2333。
- verdict：`negative_or_unstable`。

lower-strength calibration：

- 用 `-v` 小强度降低 false_confirmation，选择 strength 0.05。
- main evaluation：
  - baseline false_confirmation_rate 0.0965，accuracy 0.0667。
  - minus_v 0.05 false_confirmation_rate 0.0708，accuracy 0.0333，repeated_text_failure 0.0333。
  - plus_v 0.05 false_confirmation_rate 0.0977，accuracy 0.0667。
- 说明低强度可减少 function-level false confirmation，但并不干净改善准确率。

matched-D- v2 offline：

- D+：primary false_confirmation 20262。
- D-：non-false 且 function_has_false_confirmation == 0，20262，按 split/event_type/tail/length 完全匹配。
- 离线 projection 仍为正，overall sample-balanced rank AUC 约 0.626，q100 rank AUC 约 0.633。
- verdict：`matched_vector_offline_positive`。
- 但这只是离线诊断，不是在线成功。

posthoc audit v2：

- `-v` 使 function false rate 下降的问题数：19/30。
- false count 下降：17/30。
- primary false count 下降：13/30。
- false rate 下降但事件数扩张：13/30。
- aggregate 中 function false rate 下降，但 primary false count 反而 +24。
- false 减少时常被 `unclear`、`calculation_progress`、`repetition_no_progress` 等替代。
- verdict：`mixed_function_false_down_primary_false_up`。

mediation robustness：

- q100 多种 candidate extraction conservative modes 下，gold contact 有正向，但改善只出现在 token-capped pairs。
- wrong_lock 在所有 conservative modes 中不够稳，有 reverse 风险。
- verdict：`candidate_mediation_not_robust_enough`。
- 安全解释：steering 改变了局部 topology，但 candidate mediation 仍未闭合。

这阶段带来的主线修正：

- false_confirmation steering 只能作为支持性 probe，不能作为论文主结果。
- 单独抑制一个 behavior label 可能只是把行为重分配到 unclear/repetition/fake correction/longer trace。
- 失败不是一个单标签，而是 coupled functional-topology basin。

### 阶段 I：当前最稳主线 functional topology

时间：2026-05-18 后  
主要证据：

- `第十一周暂存结果/result/latest_mainline_context_and_plan_v1.md`
- `functional_topology_mainline_reframe_v3/functional_topology_mainline_reframe_v3_summary.md`
- `functional_topology_mainline_reframe_v3/old_vs_new_mainline_difference_v3.md`
- `functional_semantic_labels_v2/*`
- `functional_semantic_validation_v3/*`

新问题：

> Function-conditioned topology 是否比 plain graph metrics 或 function labels alone 更可靠地解释 correct vs incorrect reasoning？

旧主线：

- 哪些结构是坏的？
- loop、revisit、tail lock、false confirmation 是否应被抑制？

新主线：

- 同一个结构什么时候 productive，什么时候 pathological？
- topology 的好坏取决于它承载的 semantic-geometric function。

functional semantic labels：

- 事件标签包括 calculation_progress、effective_confirmation、true_correction、true_verification、false_confirmation、fake_correction、fake_verification、repetition_no_progress、unclear。
- q0/q100 方向复现强：
  - calculation_progress 在 productive_like 中更高。
  - effective_confirmation 在 productive_like 中更高。
  - false_confirmation、repetition_no_progress、fake_verification 在 failure_like 中更高。
  - 8/8 核心 function labels 在 q0/q100 sample-balanced 方向一致。

v3 validation：

- function labels 比 surface tokens 更稳定。
- functional mechanism verdict：`functional_mechanism_partially_robust`。
- 注意：functional labels 是规则标签，不是人工真值；geometry 参与标签定义，所以不能把 geometry 差异当独立证据。

functional topology reframe v3：

- 当前最强 evidence 是 revisit-level：
  - q100 productive revisit correct-minus-incorrect：+0.0209。
  - q100 pathological revisit correct-minus-incorrect：-0.0135。
  - q100 separation：0.0344。
  - productive/pathological revisit mass separation：0.0402。
- loop evidence mixed，只能作为 caveat。
- confirmation/tail 结果是 supporting probe，用来解释 false-confirmation steering 局限。
- verdict：`ready_for_mainline_writeup`。

当前最安全表述：

- Lead with revisit functional topology。
- loop / tail 用来说明 plain bad-structure framing 太粗。
- false-confirmation steering 放在 motivation/probe，不作为主证据。
- diameter / small-worldness 可作为宏观背景，不作为当前中心。

## 3. 术语和方法索引

### reasoning graph

把每个 step 的 hidden state 表征聚类成节点，推理过程变成节点序列，节点之间按时间转移连边。原论文看全局 cyclicity、diameter、small-worldness；本项目进一步看局部结构实例和轨迹状态。

### step embedding

把某个 reasoning step 覆盖的 token hidden states 平均，得到 step-level 向量。当前主线多用 target_layer_ratio=0.9，即 DeepSeek-R1-Distill-Qwen-14B 的 layer 43。

### atomic cycle

在单条压缩后的 cluster trajectory 中，最近回返形成的最小局部闭合段。例如 `7 -> 19 -> 7`。它是早期“结构质量分析”的主单元。

### outer cycle

包含多个 atomic cycles 的更大回返结构。更像阶段容器，而非主质量单元。

### support / local quality score

support 是某个局部轨迹模式在经验库里可匹配到的程度。local quality score 是环后局部模式经验成功率减去环前局部模式经验成功率。它是 observational ranking signal，不是因果质量定义。

### entropy trajectory

一个环内部每一步输出分布不确定性的轨迹。核心发现是完整轨迹比首尾差值更有信息，`amp` 与 `flat` 比较稳。

### geometry features

相邻 step embedding 的 L2 距离、环内距离、闭合间隙、绕路比例、转向强度等。结果多为补充解释，不能作为强主线。

### state axis

把滑动窗口表示成连续状态轴，如不确定性、几何不稳定、拓扑扩展、回访循环，而不是硬阶段标签。

### prototype path / failure basin

窗口特征聚成 prototype；整条轨迹就是 prototype path。错误轨迹更容易进入 failure prototypes、停留更久、后段锁死，正确轨迹更容易退出。

### candidate-answer layer

从每一步文本抽取当前候选答案，事后与 gold answer 对齐。它用于诊断，不用于构造 topology features。关键发现是错误轨迹常围绕错误候选答案锁定。

### functional semantic labels

用规则把事件标成计算推进、有效确认、真实纠错、错误确认、伪纠错、重复无进展等功能标签。不是人工真值，但 q0/q100 方向较稳。

### steering vector

用正负样本 activation 均值差构造方向，例如 productive revisit vector 或 false confirmation vector。在线生成时在 decode token 阶段对某层 hidden state 加向量。

## 4. 能站住、不能站住、待补证

### 4.1 比较能站住

- 原论文 pipeline 可作为基础：step hidden states -> KMeans nodes -> reasoning graph。
- 单看全局 cycle 数量不够，结构质量/功能才是关键。
- atomic cycle 可稳定抽取和排序，但浅层结构信号弱。
- 环内熵轨迹比首尾差值更有信息；`amp` 和 `flat` 在 14B 三个设置较稳。
- 单题多轨迹 + 共同节点空间是合理转向，可减少题目难度混杂。
- prototype-level failure basin 是早期最强结构信号：错误轨迹更易进入、停留、后段锁死，正确轨迹更易退出。
- productive revisit steering 可以改变局部 revisit dynamics。
- function-conditioned topology 是当前最安全主线：同样 revisit 的作用取决于它承载 productive 还是 pathological function。

### 4.2 不能过度声称

- 不能说 cycle 越多越好。
- 不能说“好环/坏环”已有强本征拓扑判别器。
- 不能说几何收束或几何距离能稳定解释正确性。
- 不能说 outer-level 小环完整顺序决定正确性。
- 不能说低支持度 continuation 是主机制。
- 不能说 false_confirmation steering 成功提升准确率。
- 不能说 productive revisit steering 已经显著提升最终正确率。
- 不能说 topology change 已完整中介 correctness improvement。
- 不能说 functional labels 是人工真值或因果机制。

### 4.3 远程服务器待补证

优先补这些文件/目录：

- `outputs/multi_sample_generation_pilot_v0/`：q0/q100 同题多轨迹原始生成、manifest、step metadata、step embeddings。
- `outputs/joint_reasoning_graph_q0_199_v0/` 或相应 common KMeans：共同节点空间模型和 cluster assignments。
- `outputs/state_based_phase_labeling_v0/`：window features、state_axis_soft_scores。
- `outputs/prototype` 或周报中 prototype divergence 对应目录：20 prototype 的定义、q0/q100 支持情况、per-question atlas。
- `outputs/functional_semantic_labels_v2/` 和 `functional_semantic_validation_v3/`：事件级功能标签和验证结果。
- `outputs/functional_topology_mainline_triage_v1/`：如果后来跑了这个 triage，最重要。
- `outputs/topological_steering*`、`outputs/false_confirmation*`、`outputs/single_behavior_false_confirmation*`：steering 生成、向量、posthoc audit。
- 修复后的 `src/eval.py` 或评分脚本：本地版本仍显示旧 bug。

## 5. 面试/汇报版本建议

### 5.1 三分钟版本

我最开始复现的是 `Topology of Reasoning`：把模型每一步推理的 hidden state 聚类成节点，再构成 reasoning graph。原论文发现强推理模型有更多 cycle、更大 diameter 和 small-worldness。但我后面发现，结构数量本身不够解释推理质量，例如 cycle 并不天然是好结构。

所以我把问题从“结构数量”改成“结构质量”。先做了 atomic cycle 实例抽取和局部质量打分，证明环实例能被自动抽取、排序、对比；但控制 support 后，浅层拓扑特征只有弱信号。接着我尝试环内熵轨迹、step embedding geometry、outer-level 顺序等多条路线，只有环内熵轨迹比较稳定，几何和顺序都没有形成强主线。

后来我转到同题多轨迹：同一道题采样多条正确/错误轨迹，用共同节点空间和窗口 prototype 比较它们的状态路径。这里看到错误轨迹更容易进入 failure prototypes、停留更久、后段更难退出，正确轨迹更容易逃离失败状态。再进一步，我尝试用 activation steering 改变结构状态，productive revisit vector 能把局部 revisit 后的动力学往更 productive 的方向推，但最终准确率提升还只是 preliminary。

现在最稳的主线是 functional topology：同样的 revisit 或 loop 本身没有固定好坏，它取决于承载的功能。productive revisit 对应计算推进、有效确认、真实纠错；pathological revisit 对应错误确认、伪纠错、重复无进展。这个 framing 比“找坏结构并抑制它”更安全，也更符合实验结果。

### 5.2 你自己的贡献可以这样说

- 跑通并理解了 Topology of Reasoning 的 hidden-state graph pipeline。
- 发现并处理了原始输出 correctness 标注不可靠的问题。
- 从全局图统计转向实例级结构质量分析，设计了 atomic cycle 抽取、local quality score、support matching。
- 系统验证了五条 cycle 方向，保留环内熵轨迹，放弃/降级几何、continuation、outer sequence 等不稳方向。
- 设计同题多轨迹 + 共同节点空间 + window prototype，减少题目难度混杂，观察到 topology divergence。
- 尝试从观察性分析走向干预，构造 productive revisit / false confirmation 等 steering vectors。
- 最终把项目收束成 functional topology 主线，并明确哪些 claim 安全、哪些不能写。

### 5.3 最需要诚实承认的地方

- 很多结果由 AI 辅助和服务器脚本生成，当前本地只有 summaries，原始数据待补。
- 多次方向失败不是坏事，反而说明你做了边界验证。
- 当前没有强因果结论，最强的是结构/功能相关性和局部 topology steering effect。
- steering 到准确率的链条还没闭合。

## 6. 下一步建议

1. 先恢复服务器，复制或压缩导出核心 artifact，而不是重新跑全部实验。
2. 优先确认 `functional_topology_mainline_triage_v1` 是否已经跑完。如果没跑，按 `latest_mainline_context_and_plan_v1.md` 的计划跑 CPU-only triage。
3. 建一个 evidence matrix：每个 claim 对应本地 summary、远程原始表、是否 q100 复现、是否使用 correctness 构造 feature。
4. 把论文/汇报主线固定为 functional topology，不再回到“坏环/好环”或“坏结构抑制”这种过粗表述。
5. 如果要继续做实验，优先做两件事：
   - q100 held-out 或新题范围上重复 productive revisit steering。
   - 把 topology-only productive proxy 升级为 topology + candidate semantics 联合指标。

## 7. 最后判断

这个项目不是“一直没 work”。更准确地说，它经历了多次假设收缩：

- “cycle 多是否好”不够。
- “好环/坏环浅层拓扑”太弱。
- “几何距离”不够稳。
- “坏结构 taxonomy”解释面太窄。
- “单行为 false confirmation steering”容易替换和副作用。

最终保留下来的不是某个单指标，而是一套更成熟的问题表述：

> 大模型推理失败表现为带功能属性的拓扑状态动力学。结构 motif 本身没有固定好坏，关键是它在轨迹中承担什么功能，以及它之后是否帮助模型逃离失败状态、展开新状态、接触正确候选答案。

这就是目前最值得继续整理成科研经历的版本。

## 附录 A：2026-05-20 新增代码版目录增量复盘

本轮新增的 `Topology_of_Reasoning含代码版本/` 不是单纯的结果备份，而是一个更接近远程服务器工作目录的 repo 快照。它保留了官方 `Topology of Reasoning` 基础代码，同时补充了大量后续自写分析脚本、阶段性报告和部分本地结果。这个目录使前面文档里的若干判断从“周报/口述推断”升级为“本地代码与结果摘要可核验”。

### A.1 新增目录的证据价值

- `Topology_of_Reasoning含代码版本/README.md` 仍是官方仓库说明：`eval.sh` 生成答案，`cluster_generated.sh` 提取 step hidden states、聚类、构图和可视化。
- 新增目录包含 `.git/`、`src/`、`scripts/`、`analysis/`、`quality_analysis/`、`steering_topology_pilot_v0/`、`extract_steps/`、`eval_result/` 等目录，说明它不是零散文件，而是一份较完整的实验工作树。
- `analysis/idea1_idea4_cycle_validation/`、`analysis/phase_organization/`、`analysis/phase_organization_14b_replication/` 给出了可直接阅读的 summary、audit、CSV 和 parquet 文件。
- `scripts/` 里保留了大量后期脚本，例如 functional topology、semantic labels、false confirmation steering、graph metrics、outer functional geometry、topological steering mediation 等。即使远程服务器暂时进不去，本地也能恢复“后期到底写过哪些实验管线”。
- 重要限制仍然存在：很多 summary 内部记录的原始路径仍是 `/data6/cgk_lzq/Topology_of_Reasoning/...`，所以本地快照并不等于完整原始数据闭环。它更像“代码 + 结果摘要 + 部分产物”的证据层。

### A.2 对原文档需要修正的证据分层

原文档开头说“当前本地更多是 summaries，远程原始 parquet/jsonl/npy/pt 待补证”。这个判断现在应更细化：

- 早期复现、atomic cycle、entropy trajectory、geometry validation、phase organization 这些环节，现在有较强本地支撑，因为 `src/`、`analysis/` 和 `quality_analysis/` 中能看到对应脚本与结果摘要。
- 后期同题多轨迹 q0/q100、common-node prototype、functional semantic validation、productive revisit/false confirmation steering 仍需区分：本地能看到很多脚本名和部分 steering pilot 结果，但大规模原始 generation、window features、candidate answer traces、activation vectors 等仍主要依赖远程路径或周报摘要。
- 因此当前最准确的说法不是“本地只有零散材料”，而是：“本地已有一份后续代码版快照，可以核验主要实验管线和若干 summary；但大规模原始 artifact 与最终可复现实验闭环仍需服务器补证。”

### A.3 新增代码版确认的关键结果

**Idea 1 / Idea 4 validation**

证据位置：`Topology_of_Reasoning含代码版本/analysis/idea1_idea4_cycle_validation/idea1_idea4_validation_summary.md` 与 `provenance_audit.json`。

- 设置为 DeepSeek-R1-Distill-Qwen-14B / GSM8K / layer0.9 / k100。
- canonical atomic cycles 为 2993，覆盖 848 个含 cycle 的样本。
- original entropy-aligned V1 cycles 为 847，V2 entropy-available cycles 为 2987。
- Idea 1 中 geometry-only 效果仍弱：all-cycles grouped AUC 约 0.5376，sample-aggregated geometry AUC 约 0.5209。
- entropy-only 在 original entropy-aligned scope 中更强一些，AUC 约 0.5878；entropy + geometry 约 0.5803。
- Idea 4 的 continuation/support 信号存在但不稳：h=3 support-only AUC 约 0.5645，h=5 support-only AUC 约 0.5806，h=8 support degeneracy 非常严重。
- support degeneracy 明确：h=5 unique ratio 0.9329，singleton pattern ratio 0.9544；h=8 unique ratio 0.9958，singleton pattern ratio 0.9968。这支持原文档里“不适合作为主线”的判断。

**Phase organization**

证据位置：`Topology_of_Reasoning含代码版本/analysis/phase_organization/14B_layer0.9_k100/phase_organization_summary.md` 与 `IMPLEMENTATION_NOTES.md`。

- 使用 uncertainty-trajectory-derived cycle patterns 作为 phase proxy：`F=flat`、`M=monotonic_down`、`U=up_then_down`、`O=oscillatory`。
- 覆盖 1000 个样本，其中 848 个有 cycles，847 个有 stage sequences，episode rows 为 2191，late-stage 有效样本为 561。
- `M->O` normalized transition 在主设置下方向仍偏坏：correct 0.1156，incorrect 0.1493，diff=-0.0337，p=0.0772。
- late-stage persistence 指标方向符合直觉但不强：post_first_convergence_stable_fraction diff=+0.0310，post_first_convergence_unstable_fraction diff=-0.0299。
- 统一子集模型比较中，stage-transition features 在主设置 n=113 上 AUC 约 0.6260，高于 local-delta baseline 的 0.5259。
- 但 `phase_organization_14b_replication_summary.md` 显示 14B 内复制并不稳定：3 个设置里 `rate_M_to_O` 方向一致性为 false，baseline2 beats baseline1 的 2/3 条件也不满足，整体 verdict 是 `weak_and_unstable`。这意味着 phase organization 只能作为中间探索和 cautionary evidence，不能升级为最终主线。

**Steering topology pilot**

证据位置：`Topology_of_Reasoning含代码版本/steering_topology_pilot_v0/`。

- provenance audit 确认了 layer 映射：DeepSeek-R1-Distill-Qwen-14B 是 Qwen2 架构，48 层，hidden size 5120，`target_layer_ratio=0.9` 对应 layer index 43。
- audit 也确认 step embeddings 是 `outputs.hidden_states[43]` 上按 reasoning step token 平均得到的表示；它们可用于 anchor selection 和 vector construction，但不是原始逐 token activation，因此用于因果 steering 时需要谨慎。
- `step5_verdict_summary.md` 给出的最终 pilot verdict 是 `pilot_supported_proceed_more_samples`，但 scope 是 held-out 20 samples 的 smoke-test scale。
- atomic steering verdict 为 `atomic_mixed`，tail steering verdict 为 `tail_weak_supported`，cross-scale comparison 为 `tail_only_promising`。
- 这支持原文档的谨慎结论：steering 能给出局部拓扑方向信号，但还不能声称带来稳健 accuracy improvement 或完整因果中介闭环。

### A.4 代码入口索引

以后如果要回头复现实验，优先从这些入口读起：

- 原始生成与评测：`Topology_of_Reasoning含代码版本/src/eval.py`、`scripts/eval.sh`。
- step embedding、KMeans、reasoning graph：`src/cluster_steps_generated.py`、`src/load_data/build_graph.py`、`src/recompute_cluster_graph_from_cache.py`。
- atomic / outer cycle 抽取与质量分析：`src/extract_cycle_instances.py`、`src/analyze_atomic_cycle_features.py`、`src/score_cycle_quality.py`、`src/analyze_atomic_structure_after_support_matching.py`。
- entropy / uncertainty cycle pipeline：`src/cycle_uncertainty/`、`src/run_cycle_uncertainty_analysis.py`、`src/run_cycle_uncertainty_next_stage.py`。
- geometry validation：`src/run_build_geometry_features.py`、`src/run_geometry_contraction_validation.py`、`analysis/idea1_idea4_cycle_validation/`。
- phase organization：`src/cycle_uncertainty/phase_organization.py`、`src/run_phase_organization_analysis.py`、`src/run_phase_organization_14b_replication.py`。
- graph metrics：`scripts/run_graph_metrics_v1.py`。
- functional labels/topology：`scripts/run_functional_semantic_labels_v2.py`、`scripts/run_functional_semantic_validation_v3.py`、`scripts/run_functional_topology_mainline_reframe_v3.py`、`scripts/run_functional_topology_directional_replication_v2.py`。
- steering：`scripts/steering_topology_pilot/`、`scripts/run_functional_pairwise_steering_pilot_v0.py`、`scripts/run_false_confirmation_*`、`scripts/run_topological_steering_mediation_*`。

### A.5 当前主线结论是否变化

本轮新增代码没有推翻原来的主线，反而让它更清楚：

- “cycle 数量/几何距离/坏结构 taxonomy”这些方向确实反复出现弱信号，但复制性和解释闭环不足。
- “entropy trajectory / phase proxy”比纯拓扑形态更有信息，但 phase organization 的跨设置复现不够稳，适合作为过渡证据。
- “functional topology”仍是最安全主线：结构 motif 本身没有固定好坏，关键是它承载了 calculation progress、effective confirmation、true correction，还是 false confirmation、fake verification、repetition no progress。
- steering 目前应写成 feasibility + local topology shift，而不是 accuracy intervention success。

因此，当前项目叙事可以进一步收束为：

> 我复现并扩展了 hidden-state reasoning graph pipeline，发现单纯的全局拓扑或局部几何指标不足以解释推理成败；更稳定的解释单位是“带功能属性的拓扑动态”。同样的 revisit/loop 在不同语义功能下可能是 productive，也可能是 pathological。后续 steering pilot 说明这类功能化拓扑状态有被 activation direction 局部推动的可能，但最终 accuracy 因果链仍需更大规模验证。

### A.6 下一步补证清单更新

服务器恢复后，优先补的不是所有文件，而是能闭合主线 claim 的最小证据包：

1. `outputs/functional_topology_mainline_*`：确认 final mainline 的 q0/q100 输入、输出、summary、audit。
2. `outputs/functional_semantic_labels_v2/` 与 `outputs/functional_semantic_validation_v3/`：导出 functional label 的规则、样本级表、q0/q100 方向一致性。
3. `outputs/multi_sample_generation_pilot_v0/` 和 common-node KMeans/prototype 目录：补齐同题多轨迹的原始 generation、step metadata、window features、prototype assignments。
4. `outputs/geometry_feature_library/graph_metrics_v1/`：补齐 graph metrics summary 和 parquet，支撑 outer/tail topology 的描述。
5. `outputs/topological_steering*` 与 `steering_topology_pilot_v0/` 对应的大规模运行：导出 vectors、generation outputs、paired topology metrics、side-effect audit。
6. 修复或确认评测脚本版本：本地旧 `src/eval.py` 的 correctness 写入逻辑曾经不可靠，需要找到后来实际用于 summary 的 rescore/answer extraction 脚本。
