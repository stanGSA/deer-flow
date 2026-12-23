# DeerFlow Collaborator 三个月执行计划

> 数据截至 2026-12-23，来自仓库提交历史和上游 GitHub 页面。上游变化很快，动手前请重新确认相关 issue 和 PR 的状态。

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
