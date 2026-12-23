# DeerFlow Collaborator 三个月执行计划

> 数据截至 2026-12-23，来自仓库提交历史和上游 GitHub 页面。上游变化很快，动手前请重新确认相关 issue 和 PR 的状态。

> **2026-12-24 评审补充** · [跳到第 10 节「Codex 评审意见」](#10-codex-评审意见)。第 1～9 节保留原计划。执行前建议先看第 10 节对认领范围、检索实验和前三个月安排的修订建议。

## 1. 结论

**在官方路线图里公开认领“memory 检索质量”，从评测做到改进再到长期维护，同时稳定 review 别人的 PR。**

- 只做评测不够：评测是切入点，自己动手改进检索才是关键。
- 零散修 memory 小 bug 不值得：人多，也很难形成个人标签。
- 上游没有公开的 Collaborator 标准，下面的可能性是主观估计，不是统计结果。

| 路线（约半年） | 成为 Collaborator 的可能性 |
|---|---|
| 只做评测 | 约 5% 或更少 |
| 评测 + 改进检索 + 长期维护 | 约 10%～20% |
| 上一条 + 稳定 review + 一个明确负责的领域 | 约 20%～35% |

## 2. 依据

**起点**

- 你已合并 2 个 PR：[#6828](https://github.com/bytedance/deer-flow/pull/6828)（图片上下文限制）和 [#6530](https://github.com/bytedance/deer-flow/pull/6530)（会话导出）。10 月 14 日之后没有新的合并。

**为什么选检索质量**

- 官方路线图 [#7884](https://github.com/bytedance/deer-flow/issues/7884) 公开寻找负责人，memory 部分单独征集检索方面的反馈。
- 已加载的评论里没人认领它，但有 5 条评论没加载出来，需要你确认。
- 现有评测覆盖淘汰策略、隔离性和上下文对比，没有找到检索召回评测。
- 相关性检索、去重、合并等功能默认关闭，评测数据可以帮维护者决定是否打开。

**别人是怎么走的**

| 贡献者 | 做了什么 | 总提交数 | 目前标签 |
|---|---|---|---|
| qingbo1011 | 只做了淘汰策略评测 | 1 | Contributor |
| Yakyou7 | memory 对比评测，少量功能和修复 | 4 | Contributor |
| PeaceMaker-best | 隔离性评测，加上多个模块的功能 | 28 | Contributor |
| Vanzeren | checkpoint 的功能和评测都做 | 48 | Collaborator |
| AnnaSuSu | 写了淘汰策略本身，还有大量其他功能 | 145 | Collaborator |
| hyeonsang010716 | 遍布各模块的修复 | 204 | Contributor |

- 我查的 6 位 Collaborator，前 60 天合并了 11～86 个提交。
- 样本很小，也看不到他们何时、因何获得身份，所以只能当参考。

## 3. 三个月计划

开始日期：`____-__-__`

### 第 1～2 周：恢复活跃

- [ ] 同步 fork，跑通本地环境和 memory 测试（命令见第 5 节）
- [ ] Review [#9574](https://github.com/bytedance/deer-flow/pull/9574)：它修图片跨轮次重复注入，和你的 #6828 直接相关
- [ ] 读完 #7884 的全部评论，确认检索质量没人认领
- [ ] 读 [#5378](https://github.com/bytedance/deer-flow/issues/5378)，和 AnnaSuSu 沟通，避免重复
- [ ] 在 #7884 下认领，写清范围、指标、交付时间
- [ ] 小 PR：更新 `backend/docs/MEMORY_IMPROVEMENTS.md`。它的状态停在 2026-03-10，仍把按相关性检索写成“计划中”

**完成标准：** 认领评论已发出，至少 1 个 PR 已提交，至少 2 次有实质内容的 review。

### 第 3～5 周：交付离线评测

- [ ] 按第 4 节的设计实现，第一个 PR 只交离线部分
- [ ] 第一版 50～100 题，中英文都有
- [ ] 报告里如实写出局限，不只展示好的结果

**完成标准：** 任何人不用 API key 就能复现结果，PR 已进入 review。

### 第 6 周：检查点

| 情况 | 怎么做 |
|---|---|
| 有维护者回应或正在 review | 继续第 6～10 周的计划 |
| 认领没人回应，评测 PR 也没人 review | 换到路线图的另一项，不要硬耗 |

### 第 6～10 周：用评测推动改进（最关键）

- [ ] 从评测结果里挑一个最明显的短板，例如换种说法就搜不到
- [ ] 改动较大时先开 issue 对齐方案，再写代码
- [ ] 提交改进 PR，附上改进前后的评测对比
- [ ] 数据足够时，提议调整默认配置
- [ ] 需要时再做一次端到端问答验证

**完成标准：** 至少 1 个由评测证明有效的检索改进已合并。

### 第 11～12 周：主动询问

- [ ] 整理成果：合并的 PR、做过的 review、评测被谁采用
- [ ] 直接问 WillemJiang：还差什么，才能成为 Collaborator？

## 4. 检索评测怎么设计

**评测对象**

| 路径 | 代码 | 默认 |
|---|---|---|
| FTS5/BM25 | `core/retrieval.py` | 开 |
| 相关性排序 | `core/relevance.py`，由 `retrieval_relevance_enabled` 控制 | 关 |

两个文件都在 `backend/packages/harness/deerflow/agents/memory/backends/deermem/deermem/` 下。两条路径都是本地算法，不调用 LLM，也不用 embedding。

**流程：** 准备事实 → 准备带标准答案的问题 → 检查正确事实是否排进前 k 条。

- **指标：** Recall@k、MRR、查询耗时，按语言和题型分组报告。
- **题型：** 字面匹配、换种说法、中文子短语、事实更新、多个相似事实干扰、没有正确答案。
- **数据：** 带标注的公开数据集 LongMemEval，加少量手写中文题。

**仓库对评测的硬性要求**（来自 `backend/scripts/benchmark/AGENTS.md` 和 `backend/tests/AGENTS.md`）

- 新建独立目录，例如 `backend/scripts/benchmark/deermem_retrieval/`，并写 README。不要往 `deermem_eviction` 里加策略。
- 直接导入生产代码，不要复制一份算法。
- 数据集固定版本和 SHA-256，由使用者传入路径，脚本不自动下载。
- 数据集原文和参考答案不提交，公开结果只放题目 ID、判定、分数等元数据。
- 手写或合成的题要标明。
- 使用固定时钟和确定的顺序，结果里记录配置、数据集和 git 版本。
- 测试放在 `backend/tests/test_bench_*.py`，模块级加 `pytest.mark.benchmark`，离线可跑。

**API 成本**

| 环节 | 需要 API 吗 |
|---|---|
| 召回率、排序、中英文对比、调参 | 不需要 |
| 准备数据 | 基本不需要，主要是人工标注 |
| 端到端问答验证（可选） | 需要，100 题对比两种策略约 200 次调用、22 万 token |
| 评测“从对话中抽取记忆”的质量 | 不在本计划范围内 |

22 万 token 是按仓库已有评测的用量推算的：90 次调用共约 9.9 万 token。

**避免偏向：** 题目不能照着某个算法的长处出。先定题目和指标，再看结果。

## 5. 本地命令

首次准备：

```bash
git clone https://github.com/stanGSA/deer-flow.git
```

```bash
cd deer-flow && git remote add upstream https://github.com/bytedance/deer-flow.git
```

每次开新分支前先同步上游：

```bash
git fetch upstream main && git switch -c feat/deermem-retrieval-benchmark upstream/main
```

安装后端依赖：

```bash
cd backend && make install
```

以下命令都在 `backend/` 下运行。memory 相关测试，在云端约 5 分钟，3402 个通过、65 个跳过：

```bash
uv run python -m pytest tests -q -k "memory or deermem or mem0 or honcho or openviking"
```

评测脚本的离线测试：

```bash
make test-benchmark
```

提交 PR 前：

```bash
make format && make lint && make test && make test-blocking-io
```

## 6. 每周固定动作

- [ ] 合并或推进 1～2 个 PR
- [ ] 认真 review 2～3 个 PR，优先看 memory 检索和图片上下文
- [ ] 回复自己 PR 下的所有评论
- [ ] 看一遍 #7884 和 #5378 有没有新动态

**Review 要做到：** 拉到本地实际运行，指出具体问题或说明验证了什么，不要只留“LGTM”。

## 7. 提交 PR 的要求

- 一个 PR 只解决一件事。
- 修 bug 要有“修复前失败、修复后通过”的测试，加进该模块已有的测试文件。
- 行为变化要在同一个 PR 里更新文档。
- 不要改 `CHANGELOG.md` 和 `CHANGELOG_zh.md`，由维护者在合并时添加。
- 完整填写 PR 模板，包括“AI assistance”一节。用了 AI 就如实写，并确认自己读懂了每一行。

## 8. 不要做的事

- 新的 memory 后端：项目要求新扩展放到独立仓库，[#9668](https://github.com/bytedance/deer-flow/pull/9668) 也在做后端扩展接口。
- 大而全的 PR，或没有先讨论的大改动。
- 为了凑数量提交零散小修复。
- 提交自己没读懂的 AI 代码。

## 9. 进度记录

| 周 | 合并的 PR | Review 的 PR | 维护者反馈 | 下周重点 |
|---|---|---|---|---|
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |
| 4 | | | | |
| 5 | | | | |
| 6（检查点） | | | | |
| 7 | | | | |
| 8 | | | | |
| 9 | | | | |
| 10 | | | | |
| 11 | | | | |
| 12 | | | | |

## 10. Codex 评审意见

评审日期为 2026-12-24，源码基线为上游 [`64c63b17d`](https://github.com/bytedance/deer-flow/tree/64c63b17dd4e060f3cb8dbc69d5476f9439329d1)。以下是对原计划的建议，尚待与上游确认。

建议继续做 DeerMem，第一次认领只回答一个问题。**给定同一组已存事实，开启相关性排序后，哪些查询找得更准，哪些查询会多返回无关记忆？**

第一份评测 PR 只交离线评测和复现方法，保留现有默认配置。第二周就拿具体案例征求反馈，同时参与相关修复和评审。

### 10.1 认领前需要澄清的两件事

**已有贡献覆盖到哪里？** 查阅 [路线图 #7884](https://github.com/bytedance/deer-flow/issues/7884) 的全部 22 条当前可见评论后，可以确认 Yakyou7 [提出过包含召回的记忆与项目上下文对比评测](https://github.com/bytedance/deer-flow/issues/7884#issuecomment-6635967383)，并已合入 [#8058](https://github.com/bytedance/deer-flow/pull/8058)。[现有评测](../../backend/scripts/benchmark/context_memory_comparison/README.md) 检查模型实际收到的内容、作用域、替换与删除、原线程与新线程差异及 Token 成本。[隔离评测](../../backend/scripts/benchmark/deermem_scope_isolation/README.md) 明确排除了检索排序质量。仓库还有[相关性功能测试](../../backend/tests/test_memory_relevance_retrieval.py)，但尚未找到用同一批标注事实系统比较两种搜索策略的基准。建议向 Yakyou7 核对这个范围，避免宣称整个检索方向无人认领。

**以前的检索评测为什么没有合入？** ShenAC-SAC 在 [RFC #1908](https://github.com/bytedance/deer-flow/issues/1908) 和 [Memory 路线图 #2450](https://github.com/bytedance/deer-flow/issues/2450) 中讨论过这项工作。[追踪 #1910](https://github.com/bytedance/deer-flow/pull/1910)、[指标 #2196](https://github.com/bytedance/deer-flow/pull/2196) 和 [离线回放 #2233](https://github.com/bytedance/deer-flow/pull/2233) 均已关闭且未合并。公开记录无法解释全部原因。建议先向 ShenAC-SAC 了解当时的限制，再与 [#5251](https://github.com/bytedance/deer-flow/pull/5251) 作者 pwd11 核对排序预期。AnnaSuSu 的 [#5378](https://github.com/bytedance/deer-flow/issues/5378) 主要研究同一父任务经过多次压缩后如何找回历史证据，可作为相邻工作的参考。

### 10.2 一组能区分两种策略的实验

[DeerMem.search()](../../backend/packages/harness/deerflow/agents/memory/backends/deermem/deer_mem.py#L350) 默认先走 FTS5，按 BM25、时间衰减和置信度综合排序，无结果时还会尝试子串匹配。开启 `retrieval_relevance_enabled` 后，搜索绕过 FTS5，对作用域和类别允许的全部事实排序。默认词汇相关性和置信度各占一半，MMR 多样性惩罚为零。两条路径的候选集就已经不同。

用以下三条合成事实做了小实验，时间戳统一为 2026-12-22 UTC 零点。

| ID | 事实原文 | 置信度 |
|---|---|---:|
| A | 用户喜欢喝黑咖啡 | 0.95 |
| B | 用户的开发环境是 Windows | 0.80 |
| C | Alembic manages databases and migrations | 0.75 |

未安装 jieba，使用内存 SQLite，直接调用 [FTS5Retrieval.search](../../backend/packages/harness/deerflow/agents/memory/backends/deermem/deermem/core/retrieval.py#L407) 和 [order_facts_for_query](../../backend/packages/harness/deerflow/agents/memory/backends/deermem/deermem/core/relevance.py#L256)。后者用三条事实共同计算 IDF。两边都只取第一条。

| 查询 | 人工标注 | FTS5 | 相关性排序 | 观察 |
|---|---|---|---|---|
| 黑咖啡 | A | A | A | 字面匹配均命中 |
| database migration | C | 空 | C | 词形变化时，前缀匹配找回了 C |
| 操作系统 | B | 空 | A | 两边都没有把“操作系统”和 Windows 联系起来 |
| 护照到期日 | 空 | 空 | A | 没有答案时，最高置信度的无关事实排在第一 |

最后两题的三条事实词汇相关性均为零。若直接过滤零分结果，可以避免返回咖啡偏好，却仍然找不回 Windows。**需要分别衡量漏召回和误召回。** 当前实现允许所有候选参与排序，是否应返回空结果需要先讨论。以上实验只验证底层算法，未经过完整搜索回退、Gateway 或模型，不能据此判定整体优劣或修改默认值。

### 10.3 评测设计建议

| 阶段 | 验证方式 | 结果如何报告 |
|---|---|---|
| 1. 显式搜索 | 对同一事实集调用生产入口 `DeerMem.search()`，比较开关前后结果 | 有答案题报 Recall@K、Precision@K、MRR。无答案题单列非空返回比例。按语言、题型和候选规模报告样本数及 P50、P95 耗时 |
| 2. 自动注入 | 在默认 `middleware` 模式下调用 [get_context()](../../backend/packages/harness/deerflow/agents/memory/backends/deermem/deer_mem.py#L303)，固定 Token 预算，检查实际进入上下文的事实 | 报告正确事实覆盖率、过期事实出现率和实际占用预算。区分原线程和新线程，注明 Token 计数方式 |
| 3. 问答验证 | 固定模型、提示词和参数，用少量代表性案例验证回答 | 分开记录检索命中、回答正确和无答案时能否拒答。保留调用次数、用量和成本 |

- **先做 20～30 道可人工复核的中英文题。** 为每题固定可见事实、正确事实 ID、过期事实 ID 和干扰项。多证据题记录是否找齐全部证据，有分级相关性标注后再用 nDCG@K。保留独立验证题，避免用同一批样本调参和下结论。
- **再扩到 50～100 题。** [LongMemEval](https://github.com/xiaowu0162/LongMemEval) 的证据标注对应会话或对话轮次。先定义如何映射到 DeerMem 事实 ID。若沿用淘汰评测的 oracle 文件，需要另配干扰事实，因为该版本只包含证据会话。人工构造、改写和原始数据分别报告。
- **让结果可复现。** 遵循[仓库评测规范](../../backend/scripts/benchmark/AGENTS.md)，固定时钟、事实顺序和配置，记录分词器、索引状态及是否触发回退，分开报告冷启动和预热后耗时。离线测试使用合成数据。已有淘汰评测的 90 次调用共用 98,682 Token，第 4 节的 22 万 Token 仅作预算参考。

### 10.4 对贡献策略和成功标准的意见

**建议撤下第 1 节的晋升概率。** 未找到公开的 Collaborator 晋升标准。按已合并 PR 统计，[ShenAC-SAC 有 46 个](https://github.com/bytedance/deer-flow/pulls?q=is%3Apr+is%3Amerged+author%3AShenAC-SAC)，公开标签为 Collaborator。[hyeonsang010716 有 204 个](https://github.com/bytedance/deer-flow/pulls?q=is%3Apr+is%3Amerged+author%3Ahyeonsang010716)，公开标签仍为 Contributor。公开标签无法说明邀请时间、决策依据或私人沟通。比较贡献者时也要区分提交数和合并 PR 数。

**保留与检索主线相关的小修复。** 从 [2026-11-01 至 2026-12-16 创建的 PR](https://github.com/bytedance/deer-flow/pulls?q=is%3Apr+created%3A2026-11-01..2026-12-16+memory+in%3Atitle) 中，筛选标题以 `fix(memory):` 开头、查询时非草稿、作者标签为 CONTRIBUTOR 或 NONE 的记录，共 38 个。其中 25 个已合并、8 个仍开放、5 个关闭未合并。36 个收到其他参与者的正式评审，其中 29 个有 Collaborator 参与。这个样本说明同一模块的小修复有获得反馈的机会，不能外推个人合并率或晋升概率。

优先复核 [#9603 的混合语言检索回归](https://github.com/bytedance/deer-flow/pull/9603#discussion_r5013648078) 和[写入时错误去重](https://github.com/bytedance/deer-flow/pull/9603#discussion_r5013648074)，确认最新提交是否解决，再补充独立案例。随后可看 [#8145 过滤与 Top-K](https://github.com/bytedance/deer-flow/pull/8145)、[#8177 中文查询](https://github.com/bytedance/deer-flow/pull/8177)、[#9012 MMR 性能](https://github.com/bytedance/deer-flow/pull/9012) 和 [#8163 过期结果](https://github.com/bytedance/deer-flow/pull/8163)。[#9574](https://github.com/bytedance/deer-flow/pull/9574) 适合延续图片上下文方面的贡献。

### 10.5 建议的十二周安排

| 时间 | 行动 | 验收证据 |
|---|---|---|
| 第 1～2 周 | 复现真实回归，带着最小样例在 #7884 核对范围。同步做评审和小修复 | 2 次有复现记录的评审、一个明确的评测提案。有独立缺陷再提交修复 |
| 第 3～4 周 | 提交 20～30 题的离线搜索基准 | 无 API key 可运行，结果能区分漏召回与误召回 |
| 第 5～6 周 | 扩充样本，选一个稳定复现的失败类型 | 给出失败分组、改进前后对照和未解决问题。若无反馈，先缩小范围或改用已有 PR 验证需求 |
| 第 7～8 周 | 与维护者确认预期，提交排序或检索改进 | 有修复前失败、修复后通过的测试，并报告其他题型和延迟是否退化 |
| 第 9～10 周 | 验证有限预算下的记忆注入，必要时做问答验证 | 能解释事实在搜索、注入或回答的哪一步丢失 |
| 第 11～12 周 | 汇总采用记录和评审成果，讨论后续维护职责 | 向 WillemJiang 等实际评审者说明可长期承担的工作，询问还缺哪些证据 |

三个月可参考 8～12 个合并 PR、15～25 次实质评审、1 套可复用评测和 2～3 个有数据支持的改进。合并与邀请取决于上游。建议在第 9 节记录谁复用了评测、哪次评审推动了修改，以及是否有人主动邀请复核，这些证据比单纯计数更能反映协作进展。

### 10.6 执行前的核对项

- **文档 PR。** [旧改进文档](../../backend/docs/MEMORY_IMPROVEMENTS.md) 仍列着早期 TF-IDF 方案。[现行指南](../guide/memory.md#L150) 已记录实际实现的词汇相关性排序。建议区分旧提案与已发布功能，并链接现行指南。
- **本地远端。** 第 5 节假定从个人 fork 新克隆。已有工作区先用 `git remote -v` 核对远端。本次工作区的 `origin` 指向官方仓库，个人计划应推送到 `stanGSA/deer-flow`。
- **Windows 测试。** 若 PowerShell 找不到 `make`，可在 `backend/` 下用 `uv sync --locked` 安装依赖，再用 `uv run --locked python -m pytest -m "benchmark and not live" tests/ -q` 运行离线评测测试。
