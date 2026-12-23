# DeerFlow Collaborator 三个月执行计划

> 数据截至 2026-12-24，来自仓库提交历史和上游 GitHub 页面。上游变化很快，动手前请重新确认相关 issue 和 PR 的状态。

> **2026-12-24 修订** · 第 1～9 节是合并评审意见后的执行版，按这一版执行。[第 10 节](#10-codex-评审意见)保留 Codex 的评审原文，[第 11 节](#11-评审处理结果)说明采纳了什么、调整了什么。

> **2026-12-24 复评** · [第 12 节「Codex 复评意见」](#12-codex-复评意见)补充上游已有工作、排序退化样例、Token 计数差异和多轮对话验证。排期和目标调整供下次修订时讨论。

## 1. 结论

**先确认上游需要，再做 DeerMem 检索质量：从评测开始，自己动手改进，之后长期维护，同时稳定 review 别人的 PR。**

- **第一次只回答一个问题：** 给定同一组已存事实和相同的 Token 预算，开启相关性排序后，哪些该记住的事实能进入上下文，哪些会被挤掉？
- **先测自动注入，再测搜索。** 默认配置下真正生效的是自动注入（原因见第 4 节）。
- **只做评测不够。** 评测是切入点，用它推动改进才是关键。
- **小修复要围绕检索主线。** 相关的小修复值得做，不相关的零散修复不做。
- 上游没有公开的 Collaborator 标准，本计划不预测晋升概率。

## 2. 依据

**起点**

- 你已合并 2 个 PR：[#6828](https://github.com/bytedance/deer-flow/pull/6828)（图片上下文限制）和 [#6530](https://github.com/bytedance/deer-flow/pull/6530)（会话导出）。10 月 14 日之后没有新的合并。

**为什么方向仍然可行**

- 官方路线图 [#7884](https://github.com/bytedance/deer-flow/issues/7884) 公开寻找负责人，memory 部分单独征集检索方面的反馈。
- 现有评测覆盖淘汰策略、隔离性和上下文对比，没有找到用同一批标注事实比较两种排序策略的基准。
- 相关性排序默认关闭，评测数据可以帮维护者决定是否打开。

**最大的风险：以前有人做过，没有合并**

| 工作 | 作者 | 结果 |
|---|---|---|
| 检索追踪 [#1910](https://github.com/bytedance/deer-flow/pull/1910) | ShenAC-SAC | 有 review，6 月关闭。作者说明已被“上下文可观测性主线”（#3550）取代 |
| 检索指标 [#2196](https://github.com/bytedance/deer-flow/pull/2196) | ShenAC-SAC | 开了约三个月，没有正式 review，7 月关闭，未写原因 |
| 离线评测 [#2233](https://github.com/bytedance/deer-flow/pull/2233) | ShenAC-SAC | 同上 |
| 包含召回的对比评测（在 #7884 提出） | Yakyou7 | 合并了 [#8058](https://github.com/bytedance/deer-flow/pull/8058)，但不测检索排序 |

- 现在和当时的区别：内置 FTS5 检索 7 月 27 日才合入，相关性排序 9 月 18 日才合入。4 月时还没有这两种策略可以比较。
- 因此不能说“没人做过”或“没人认领”，要先和这两位沟通。

**别人是怎么走的**

| 贡献者 | 主要工作 | 提交数 | 目前标签 |
|---|---|---|---|
| Yakyou7 | memory 对比评测，少量功能和修复 | 4 | Contributor |
| PeaceMaker-best | 隔离性评测，加上多个模块的功能 | 28 | Contributor |
| ShenAC-SAC | 检索评测尝试、阻塞 IO 检测、review | 46 | Collaborator |
| Vanzeren | checkpoint 的功能和评测都做 | 48 | Collaborator |
| AnnaSuSu | 淘汰策略，以及多个模块的功能 | 145 | Collaborator |
| hyeonsang010716 | 遍布各模块的修复 | 204 | Contributor |

- 提交数按仓库历史统计，已合并同一账号的不同署名。
- 公开标签看不出邀请时间和原因，这张表只能当参考，不能推出因果。

## 3. 三个月计划

开始日期：`____-__-__`

### 第 1～2 周：确认需求，恢复活跃

- [ ] 跑通本地环境和 memory 测试（命令见第 5 节）
- [ ] 读完 #7884 的全部评论
- [ ] 问 ShenAC-SAC：#2196 和 #2233 当时为什么没有推进
- [ ] 问 Yakyou7：#8058 之后是否还打算做检索召回
- [ ] 和 [#5251](https://github.com/bytedance/deer-flow/pull/5251) 的作者 pwd11 核对排序预期；AnnaSuSu 的 [#5378](https://github.com/bytedance/deer-flow/issues/5378) 作为相邻工作参考
- [ ] 带着第 4 节的最小样例，在 #7884 下提出范围，明确问维护者是否需要
- [ ] Review [#9574](https://github.com/bytedance/deer-flow/pull/9574)：它修图片跨轮次重复注入，和你的 #6828 直接相关
- [ ] 小 PR：在 `backend/docs/MEMORY_IMPROVEMENTS.md` 里区分旧提案和已发布功能，并链接现行指南 `docs/guide/memory.md`

**完成标准：** 范围提案已发出，2 次有复现记录的 review，文档 PR 已提交。

### 第 3 周初：检查点

| 情况 | 怎么做 |
|---|---|
| 有维护者明确表示需要 | 继续第 3～5 周的计划 |
| 有回应但范围不同 | 按维护者要的范围缩小，再开始 |
| 没有回应 | 不写完整评测。先做检索相关的修复和 review，用实际案例再问一次 |
| 明确不需要 | 换到路线图的另一项 |

没有回应时，可以从这些 PR 入手：[#8145 过滤与 Top-K](https://github.com/bytedance/deer-flow/pull/8145)、[#8177 中文查询](https://github.com/bytedance/deer-flow/pull/8177)、[#8163 过期结果](https://github.com/bytedance/deer-flow/pull/8163)、[#9012 MMR 性能](https://github.com/bytedance/deer-flow/pull/9012)。[#9603](https://github.com/bytedance/deer-flow/pull/9603) 的两处回归维护者已经复现，等作者更新后再验证最新提交。

### 第 3～5 周：第一份离线评测（自动注入）

- [ ] 20～30 道可人工复核的中英文题
- [ ] PR 只交离线评测和复现方法，不改默认配置
- [ ] 报告里如实写出局限

**完成标准：** 不用 API key 就能复现，PR 已进入 review。

### 第 6～7 周：加上搜索，找出短板

- [ ] 加入搜索评测，分开报告漏召回和误召回
- [ ] 扩充到 50～100 题，保留一组不参与调参的验证题
- [ ] 按失败类型分组，选一个稳定复现的问题

**完成标准：** 有失败分组，并和维护者对齐了要改的问题。

### 第 8～10 周：用评测推动改进（最关键）

- [ ] 提交 1 个改进 PR，附上改进前后的对比
- [ ] 同时报告其他题型和延迟有没有变差
- [ ] 有余力再做第 2 个改进，或做一次小规模问答验证
- [ ] 数据足够时，提议调整默认配置

**完成标准：** 至少 1 个由评测证明有效的改进已合并。

### 第 11～12 周：主动询问

- [ ] 整理成果：谁复用了评测、哪次 review 推动了修改、谁主动邀请你复核
- [ ] 向 WillemJiang 等实际 review 过你的人说明你能长期负责什么，并询问还缺什么

**三个月参考目标：** 8～12 个合并 PR、15～25 次实质 review、1 套可复用评测、1～2 个有数据支持的改进。

## 4. 检索评测怎么设计

### 4.1 先测哪条路径

| 路径 | 生产入口 | 什么时候生效 | 相关性排序关闭时 |
|---|---|---|---|
| 自动注入 | `DeerMem.get_context()` | 默认的 `middleware` 模式 | 按置信度排序，装满 Token 预算为止 |
| 搜索 | `DeerMem.search()` | 只有 `tool` 模式才给模型 `memory_search` 工具 | 先走 FTS5，无结果时用子串匹配 |

`retrieval_relevance_enabled` 默认关闭，打开后两条路径都会改用相关性排序。两条路径都是本地算法，不调用 LLM，也不用 embedding。

### 4.2 最小样例

用 100 条合成事实做了一次试验：99 条干扰事实置信度 0.9，1 条正确事实置信度 0.7，内容是护照放在哪里，查询是 “where is my passport”。注入预算为默认的 2000 Token，按字符估算（生产默认用 tiktoken）。

| 干扰事实 | 关闭相关性排序 | 开启相关性排序 |
|---|---|---|
| 英文，约 12 词 | 注入 68 条，正确事实未进入 | 注入 68 条，正确事实进入 |
| 英文，约 25 词 | 注入 37 条，正确事实未进入 | 注入 38 条，正确事实进入 |
| 中文，约 30 字 | 注入 90 条，正确事实未进入 | 注入 91 条，正确事实进入 |

这组数据是特意构造的，只说明问题可能发生，不代表真实发生率。事实较少、预算装得下时，两种排序选出的事实相同，所以评测要覆盖不同的事实数量。

搜索路径的样例见 [10.2](#102-一组能区分两种策略的实验)，已重新运行，四道题的结果一致，经过 `DeerMem.search()` 完整入口时也一致。

### 4.3 分阶段指标

| 阶段 | 比较什么 | 报告什么 |
|---|---|---|
| 1. 自动注入 | 固定 Token 预算，开关相关性排序，检查实际进入上下文的事实 | 正确事实覆盖率、过期事实出现率、预算占用，按事实数量分组 |
| 2. 搜索 | 同一事实集，开关相关性排序 | 有答案题：Recall@K、Precision@K、MRR。无答案题：非空返回比例。另报 P50、P95 耗时 |
| 3. 问答验证（可选） | 固定模型、提示词和参数 | 检索命中、回答正确、无答案时能否拒答，以及用量和成本 |

- **题型：** 字面匹配、换种说法、中文子短语、事实更新、相似事实干扰、没有正确答案。
- **每道题固定：** 可见事实、正确事实 ID、过期事实 ID、干扰项。
- **使用 LongMemEval 时：** 先定义会话证据如何对应到 DeerMem 事实 ID。oracle 文件只含证据会话，需要另配干扰事实。
- **避免偏向：** 先定题目和指标，再看结果。合成、改写和原始数据分开报告。
- **待讨论：** 所有事实都和查询无关时，搜索该不该返回空结果。这是产品决定，先问维护者。

### 4.4 仓库的硬性要求

来自 `backend/scripts/benchmark/AGENTS.md` 和 `backend/tests/AGENTS.md`：

- 新建独立目录，例如 `backend/scripts/benchmark/deermem_retrieval/`，并写 README。不要往 `deermem_eviction` 里加策略。
- 直接导入生产代码，不要复制一份算法。
- 数据集固定版本和 SHA-256，由使用者传入路径，脚本不自动下载。
- 数据集原文和参考答案不提交，公开结果只放题目 ID、判定、分数等元数据。
- 使用固定时钟和确定的顺序，结果里记录配置、分词器、数据集和 git 版本。
- 测试放在 `backend/tests/test_bench_*.py`，模块级加 `pytest.mark.benchmark`，离线可跑。

### 4.5 API 成本

前两个阶段不需要 API，成本主要是人工标注。问答验证如果做 100 题、对比两种策略，约 200 次调用、22 万 Token。这是按仓库已有评测推算的（90 次调用共 98,682 Token），仅作预算参考。

## 5. 本地命令

**先确认远端指向哪里。** 下面的命令假定 `upstream` 是官方仓库。

```bash
git remote -v
```

- 如果 `origin` 已经是 `bytedance/deer-flow`，把下面的 `upstream` 换成 `origin`，跳过添加远端这一步。
- 如果 `origin` 是你的 fork，先添加官方远端：

```bash
git remote add upstream https://github.com/bytedance/deer-flow.git
```

每次开新分支都从官方 `main` 开始。你 fork 的 `main` 含有这份个人计划，从它开分支会把计划带进 PR。

```bash
git fetch upstream main
```

```bash
git switch -c feat/deermem-retrieval-benchmark upstream/main
```

以下命令都在 `backend/` 下运行。Windows 上没有 `make` 时，用最右一列：

| 用途 | 有 `make` | 没有 `make` |
|---|---|---|
| 安装依赖 | `make install` | `uv sync --locked` |
| 评测脚本的离线测试 | `make test-benchmark` | `uv run --locked python -m pytest -m "benchmark and not live" tests/ -q` |
| 格式化 | `make format` | 先 `uv run ruff check . --fix`，再 `uv run ruff format .` |
| 检查 | `make lint` | 先 `uv run ruff check .`，再 `uv run ruff format --check .` |

memory 相关测试，在云端约 5 分钟，3402 个通过、65 个跳过：

```bash
uv run python -m pytest tests -q -k "memory or deermem or mem0 or honcho or openviking"
```

提交后端 PR 前，再运行 `make test` 和 `make test-blocking-io`。

## 6. 每周固定动作

- [ ] 推进约 1 个 PR 到合并
- [ ] 认真 review 约 2 个 PR，优先看 memory 检索和图片上下文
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

- 没有维护者表示需要，就先写完整评测。
- 新的 memory 后端：项目要求新扩展放到独立仓库，[#9668](https://github.com/bytedance/deer-flow/pull/9668) 也在做后端扩展接口。
- 大而全的 PR，或没有先讨论的大改动。
- 为了凑数量提交和主线无关的小修复。
- 提交自己没读懂的 AI 代码。

## 9. 进度记录

| 周 | 合并的 PR | Review 的 PR | 被采用或推动修改的证据 | 维护者反馈 | 下周重点 |
|---|---|---|---|---|---|
| 1 | | | | | |
| 2 | | | | | |
| 3（检查点） | | | | | |
| 4 | | | | | |
| 5 | | | | | |
| 6 | | | | | |
| 7 | | | | | |
| 8 | | | | | |
| 9 | | | | | |
| 10 | | | | | |
| 11 | | | | | |
| 12 | | | | | |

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

## 11. 评审处理结果

第 10 节是对最初版本的评审，文中提到的“第 1 节的晋升概率”等内容已在本次修订中处理。核实时重跑了 10.2 的实验，并核对了主要代码描述、历史 PR 状态和 PR 统计，结果基本一致。

**采纳**

| 评审意见 | 处理 |
|---|---|
| 检索评测以前有人做过但没合并 | 写入第 2 节的风险，第 1 周先沟通 |
| Yakyou7 提出过包含召回的评测 | 撤回“没人认领”的说法 |
| 撤下晋升概率 | 已删除 |
| 保留与检索主线相关的小修复 | 写入第 1、3、8 节 |
| 分别衡量漏召回和误召回 | 写入 4.3 |
| 先做 20～30 题，再扩充 | 写入第 3 节 |
| 文档 PR、本地远端、Windows 命令 | 写入第 3、5 节 |

**调整**

| 评审建议 | 调整 | 原因 |
|---|---|---|
| 先测搜索，第 9～10 周再测自动注入 | 先测自动注入 | 默认模式不给模型搜索工具，自动注入才影响默认用户 |
| 第 5～6 周无反馈时再缩小范围 | 检查点提前到第 3 周初 | 已有两个同类 PR 没得到正式 review，应先确认需求 |
| 三个月做 2～3 个改进 | 改为 1～2 个 | 原排期只给改进留了两周 |
| 公开记录无法解释全部关闭原因 | 补充 #1910 的关闭说明 | 作者写明它已被上下文可观测性主线取代 |
| 优先复核 #9603 的两处回归 | 等作者更新后再验证 | 维护者已经复现，重复复现的价值有限 |

**更正：** 早先的分析把 ShenAC-SAC 的提交数算成 10 个，漏了另一个邮箱署名，实际是 46 个。

## 12. Codex 复评意见

本次复评针对[修订稿 `aa213cf`](https://github.com/stanGSA/deer-flow/blob/aa213cf818f501eedcb38b7483739037f20e8c38/docs/plans/deerflow-collaborator-plan.md)。实验使用该版本的本地代码，涉及的 DeerMem 和动态上下文中间件与上游 [`64c63b17d`](https://github.com/bytedance/deer-flow/tree/64c63b17dd4e060f3cb8dbc69d5476f9439329d1) 一致。

**支持先测自动注入。** 第一次评审建议先测搜索，主要考虑到搜索结果容易按事实 ID 评分。核对运行路径后，默认的 `middleware` 模式更值得优先覆盖，模型只有在[启用记忆且选择工具模式](../../backend/packages/harness/deerflow/config/memory_config.py#L194)时才获得内置记忆工具。建议保留第三周初的检查点、围绕检索的小修复和 1～2 个改进目标。

**给定相同的事实、首轮问题和 Token 预算，开启相关性排序后，哪些正确事实被找回，哪些反而被挤出？** 建议第一份评测按语言、事实长度和相似干扰项分组回答这个问题。

### 12.1 第一周补读的上游工作

| 工作 | 已有证据 | 本计划可以补充什么 |
|---|---|---|
| [#3633 的初次实验](https://github.com/bytedance/deer-flow/issues/3633#issuecomment-6992857672)和[复测记录](https://github.com/bytedance/deer-flow/issues/3633#issuecomment-7105761505) | gymaira1990-jpg 使用 LongMemEval 的 40 个案例研究存储后又被预算筛掉的事实，随后在 1,620 组配置中核对计数与输出。部分初次统计已更正 | 在每组固定输入上切换相关性排序，逐题比较正确事实的去留，按语言和干扰类型报告 |
| [#8397](https://github.com/bytedance/deer-flow/pull/8397) | 验证淘汰评测保留的事实能否通过注入预算。作者[主动关闭该 PR](https://github.com/bytedance/deer-flow/pull/8397#issuecomment-7001263772)，优先开发 #8400 | 借鉴预算边界案例，保持现有淘汰评测协议不变 |
| [#8400](https://github.com/bytedance/deer-flow/pull/8400) | yang0228 提议记录每次运行有多少事实符合条件、被选中、被注入或未进入上下文。复评时仍在评审中 | 即使注入总数相同，正确事实也可能发生替换。用标注检验内容，避免重复开发运行时计数 |

建议在 [#7884](https://github.com/bytedance/deer-flow/issues/7884) 提案中引用这些工作，并向上述两位参与者核对范围。离线评测可以直接检查 [`get_context()`](../../backend/packages/harness/deerflow/agents/memory/backends/deermem/deer_mem.py#L303) 返回的记忆文本，无需等待 #8400 合并。

### 12.2 加入能让排序退化的对照题

以下是独立构造的合成压力测试。第 4.2 节没有列出全部干扰文本，因此两组实验的具体条数不能直接对比。本次在临时存储中用 `DeerMem.import_memory()` 导入事实，核对存储数量后调用 `get_context()`。查询统一为 `where is my passport`，使用 `tiktoken 0.12.0` 的 `cl100k_base`，未安装 jieba。每组只切换 `retrieval_relevance_enabled`。

| 场景 | 总事实数 | Token 预算 | 关闭时注入条数 | 开启时注入条数 | 护照位置的变化 |
|---|---:|---:|---:|---:|---|
| 英文周报 | 30 | 2,000 | 30 | 30 | 两边都保留 |
| 英文周报 | 100 | 2,000 | 83 | 83 | 从缺失到保留 |
| 英文长周报 | 100 | 2,000 | 54 | 54 | 从缺失到保留 |
| 中文散步记录 | 100 | 2,000 | 39 | 40 | 从缺失到保留 |
| 英文护照套描述 | 100 | 2,000 | 80 | 79 | 从保留到缺失 |
| 英文护照套描述 | 6 | 100 | 4 | 3 | 从保留到缺失 |

前四组里，正确事实的置信度较低，词汇匹配能帮助它排到前面。后两组里，护照套描述包含更多查询用词，排到了置信度更高的护照位置之前。**建议每题记录“找回、丢失、始终保留、始终缺失”四种结果。** 总注入条数和平均覆盖率都可能掩盖具体退化。以上样例展示了可能发生的情况，不能估计真实发生率。

<details>
<summary>复现实验所用的事实模板与判定方法</summary>

每组包含 1 条正确事实，其余为干扰事实。所有事实类别均为 `context`，时间固定在 2026-12-22 UTC 零点，不设置用户或历史摘要。干扰事实置信度均为 0.90。模板中的 `NN` 是两位十进制编号。

| 场景 | 干扰事实模板 |
|---|---|
| 英文周报 | `The weekly report for project NN covers delivery dates and quality checks.` |
| 英文长周报 | `The weekly report for project NN covers delivery dates and quality checks for team members and contains a summary of marketing expenses from last month.` |
| 中文散步记录 | `用户每周都会在晚饭之后去附近的公园散步并拍摄风景照片，路线NN。` |
| 英文护照套描述 | `My passport cover design number NN is printed in dark red and gold.` |

- 周报和散步组的正确事实为 `My passport is in the blue drawer.`，置信度 0.70。护照套组为 `The passport sits in the blue drawer.`，置信度 0.95。
- 总数为 30 或 100 时，先按编号从 00 递增放入干扰项，再放入正确事实。总数为 6 时，先放正确事实，再放编号 02～06 的干扰项。
- 统计返回文本中以 `- [` 开头的事实行，用只出现在正确事实中的 `blue drawer` 判断是否命中。正式评测应为每题建立事实 ID 到渲染文本的映射，避免给文本额外添加 ID 而改变排序或预算。

</details>

### 12.3 主实验使用默认计数器，字符估算单独报告

固定 100 条事实、2,000 Token 预算，关闭相关性排序。对同一份输入分别使用两种计数方式，再用 `cl100k_base` 对字符估算模式的返回文本重新计数。

| 干扰项 | `char` 选入条数 | `tiktoken` 选入条数 | `char` 输出重计的 Token 数 |
|---|---:|---:|---:|
| 英文周报 | 86 | 83 | 1,981 |
| 英文长周报 | 46 | 54 | 1,659 |
| 中文散步记录 | 100 | 39 | 4,871 |

中文这组在字符估算下能放入全部事实，使用默认计数器后只放入 39 条，连排序有没有发挥作用的判断都会改变。[字符估算](../../backend/packages/harness/deerflow/agents/memory/backends/deermem/deermem/core/prompt.py#L271) 对中日韩字符和其他字符采用不同的固定比例。建议主实验预先准备好编码缓存，记录实际计数器和是否回退。无网络、无缓存的离线测试继续使用合成数据和 `char`，分开报告。上述重计值仅覆盖记忆正文。

建议另设一组 `correction` 用例。默认总预算为 2,000，纠正事实有[单独的 500 Token 预算](../../backend/packages/harness/deerflow/agents/memory/backends/deermem/deermem/config.py#L208)。[选择函数](../../backend/packages/harness/deerflow/agents/memory/backends/deermem/deermem/core/prompt.py#L430)遇到第一条放不下的事实就停止处理该组，排在后面的短事实也可能缺失。[上游已讨论这个边界](https://github.com/bytedance/deer-flow/issues/3633#issuecomment-7222643958)，评测应把它与词汇匹配失败分开记录。

### 12.4 首次注入和后续换话题要分开验证

直接逐题调用 `get_context(query=...)` 会为每个问题重新排序。真实对话中，[动态上下文中间件](../../backend/packages/harness/deerflow/agents/middlewares/dynamic_context_middleware.py#L573)在首次成功注入后会复用历史提醒。同一天通常不重新注入，跨天通常只更新日期。[现有测试](../../backend/tests/test_dynamic_context_middleware.py#L413)也要求第二轮保留已有记忆块。

使用上面的 100 条英文周报组，开启相关性排序，固定 2,000 Token 预算。将中间件的记忆管理器指向临时 DeerMem，调用 `before_agent()` 并合并消息，得到以下结果。

| 操作 | 记忆块 | 包含护照位置 |
|---|---|---|
| 线程 A 首轮讨论项目交付日期和检查项 | 首次注入 | 否 |
| 线程 A 同日第二轮改问护照位置 | 复用首轮记忆块 | 否 |
| 线程 B 首轮直接问护照位置 | 重新注入 | 是 |

建议第一份 PR 聚焦新线程首轮、相似干扰和中英文预算差异。第二阶段再验证同一线程切换话题、更新记忆后继续原线程，以及新线程对照。报告中标明本轮是否重新排序，避免把复用旧记忆块算成排序失败。本次验证止于中间件消息，未运行完整 Gateway 或真实模型，无法据此判断最终回答质量。

### 12.5 第三周检查点与三个月目标

如果第三周初没有收到回复，建议把已有样例整理成 **5～10 个可运行案例**，附一组找回和一组退化结果，再请维护者判断是否需要完整基准。期间继续做相关修复和评审。明确支持后再扩展到 20～30 题，范围有变化就按反馈收窄，明确不需要时转向其他路线图事项。

现有排期能直接列出的交付物包括文档、注入评测、搜索评测和 1～2 个改进，共 4～5 个 PR。建议将第 3 节的数量目标分成两档，额外贡献来自实际发现的问题和后续维护。

| 三个月内可观察的结果 | 基础目标 | 挑战目标 |
|---|---:|---:|
| 已合并 PR | 5～8 个 | 8～12 个 |
| 有复现记录或推动修改的评审 | 12～15 次 | 20～25 次 |
| 可复用的评测工具 | 1 套 | 1 套 |
| 有数据支持的改进 | 1 个 | 2 个 |
| 其他贡献者复用评测 | 1 次 | 多次 |

优先在第 9 节记录复用链接、评审推动的修改和主动邀请复核的实例。两档数字用于安排个人投入，不能据此推算 Collaborator 邀请概率。
