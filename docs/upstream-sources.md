# 上游整合记录

本项目从上游选用适合中文编辑的规则和案例。普通编辑无需访问上游仓库。固定提交、采用路径和目标文件见 [upstreams.json](upstreams.json)，版权与许可见 [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md)。各次采用的版本见[版本记录](#版本记录)。

## 已整合来源

| 来源 | 采用范围 | 适配方式 |
| --- | --- | --- |
| [blader/humanizer](https://github.com/blader/humanizer/tree/897c4c2d4ba6af94e842382c0a1df9fea419e121) | 信息保留、对话上下文、假想反对意见、短评语气、文件核对和行为测试 | 保留作者亲述，不凭常识补事实，不按命中次数改写。直接粘贴文本时默认只给终稿。 |
| [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh/tree/f4518a8eab97b8bfebc66a89d34320a89bef6930) | 事实与限定、中文反例、归因、结构核对与行为用例 | 分开处理原文主张和风格调整，结构检查之外还需核对语义。 |
| [hardikpandya/stop-slop](https://github.com/hardikpandya/stop-slop/tree/8da1f030185bdfe8471220585162991eaeb970e9) | 抽象行动者、无信息铺垫和重复收尾 | 按语境判断副词、被动句、破折号和列举，不设数量配额。 |
| [AIScientists-Dev/academic-humanizer](https://github.com/AIScientists-Dev/academic-humanizer/tree/94b88b23703bed7df507acae7d6d5876209a0cdf) | 学术语体、数字与引用、论断与证据、提案可行性 | 实质主张只按授权调整，申报要求按具体任务核对。 |
| [jiji262/humanizer-chinese](https://github.com/jiji262/humanizer-chinese/tree/1d6c08e10fbfe0e1b36ac784834451c6aae0a92c) | 中文无主句、欧化句法、弱动词和语域 | 融入主文件，不引入模型指纹、检测准确率、词频配额或补造细节的示例。 |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills/tree/47035bbd89c1b472dc54c011189d234d68e9c234/skills/copy-editing) | copy-editing 的分维度审阅、局部修改和卖点补证 | 只改指定部分，不强制七轮审阅。区分服务承诺和历史表现。 |
| [deathcats4/scientific-manuscript-editor](https://github.com/deathcats4/scientific-manuscript-editor/tree/0ac5f08e99c8ccdf16fd55af07599fec1ba88104) | 科学主张和必要限定、引文、结果、术语、论证和草稿用途 | 按任务范围审阅已有材料，不默认检索文献或起草整篇论文。 |

### 通用与商务编辑

[humanizer 的行为测试](https://github.com/blader/humanizer/blob/897c4c2d4ba6af94e842382c0a1df9fea419e121/tests/edits.md)是 6 条中文对照案例的来源。前三条检查目标值与实测值、并列名次和引语中的指令。后三条使用同一份材料，分别检查润色、说明修改和只审阅时的交付范围。执行方法见[评测说明](../tests/README.md)。

[copy-editing 的编辑清单](https://github.com/coreyhaines31/marketingskills/blob/47035bbd89c1b472dc54c011189d234d68e9c234/skills/copy-editing/references/checklist.md?plain=1#L5-L26)将局部修改列为独立模式。上游注明该设计参考 Profound 的 `improved-copywriting` 与 Wispr Flow 的 `copy-editing`。本项目在主文件中说明修改范围，在商务分支中说明卖点、条件和补证建议的处理方式。

### 学术编辑

- [科学主张与证据](https://github.com/deathcats4/scientific-manuscript-editor/blob/9371352cf7153076065421e8686bf1139f61ddc6/references/scientific-integrity.md)和[学术自然度](https://github.com/deathcats4/scientific-manuscript-editor/blob/9371352cf7153076065421e8686bf1139f61ddc6/references/academic-naturalness.md)用于区分必要限定和重复防御。把研究对象、条件和确定程度写进主张。保留负结果、对真实审稿意见的回应，以及摘要、图注等独立阅读单元需要的条件。
- [学术表达保护](https://github.com/deathcats4/scientific-manuscript-editor/blob/0ac5f08e99c8ccdf16fd55af07599fec1ba88104/references/academic-protection.md)和[讨论组织](https://github.com/deathcats4/scientific-manuscript-editor/blob/0ac5f08e99c8ccdf16fd55af07599fec1ba88104/references/discussion.md)用于核对删句或合句后的推理、引文、指代和研究贡献。
- [结果表达](https://github.com/deathcats4/scientific-manuscript-editor/blob/0ac5f08e99c8ccdf16fd55af07599fec1ba88104/references/results.md)用于核对获准精简的数值、基线与阈值。[全文一致性](https://github.com/deathcats4/scientific-manuscript-editor/blob/0ac5f08e99c8ccdf16fd55af07599fec1ba88104/references/continuity-and-consistency.md)和[术语使用](https://github.com/deathcats4/scientific-manuscript-editor/blob/0ac5f08e99c8ccdf16fd55af07599fec1ba88104/references/reference-learning.md)用于核对名称、定义与计算口径。
- [推理核对](https://github.com/deathcats4/scientific-manuscript-editor/blob/0ac5f08e99c8ccdf16fd55af07599fec1ba88104/references/reasoning-trace.md)用于区分解释缺失和证据不足。[写作样本用途](https://github.com/deathcats4/scientific-manuscript-editor/blob/0ac5f08e99c8ccdf16fd55af07599fec1ba88104/references/style-source-contract.md)用于区分内容底稿、术语参考和语体样本。

## 已审阅但未整合

- [RobinZorro86/humanizer-zh-plus](https://github.com/RobinZorro86/humanizer-zh-plus/tree/f450953d241cb40c7bcc9ccc9b82a56ffa21a088) 的中文模式库与现有规则高度重叠，部分通用限制和重复入口不适合合并。
- [richyuh/claude-skills](https://github.com/richyuh/claude-skills/tree/77b048bd8b86fe83d130ee8fd2874f074dac80c5/writing-clearly-and-concisely) 提供英文写作建议，按章节加载资料。本项目已有相应结构，不引入英文语法手册。
- 只审阅了 [NaeMyoAungKhing/humanizer](https://github.com/NaeMyoAungKhing/humanizer) 的公开说明。其前端与声音档案不属于中文文本编辑范围。代码与 profiles 使用不同许可证，未导入内容。
- [koaeraser/ARMS](https://github.com/koaeraser/ARMS) 是 academic-humanizer 在许可与致谢中注明的间接来源。只审阅其公开说明并保留致谢，不引入方法设计、实验、论文生产和多阶段研究流程。

选择来源时，核对它能解决哪些具体编辑问题、是否适合中文场景，以及授权范围是否清楚。

## 观察性资料

[Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) 与 [WikiProject AI Cleanup](https://en.wikipedia.org/wiki/Wikipedia:WikiProject_AI_Cleanup) 是上游观察背景。本项目不直接复制百科条目、图表或案例，也不把观察清单当成作者身份分类器。词语和模型习惯随版本变化，应按真实编辑问题更新。

## 维护方式

1. 从锁定提交查看上游实际差异，区分功能改进、包装变化和重复规则。
2. 判断是否改善保真、中文语域、作者声音或特定体裁；有新问题才新增规则或分支。
3. 记录采用路径、固定提交、目标文件与未采纳内容；同步版权声明，不仅替换版本号。
4. 用独立语义案例与文件结构检查验证。短例和单次运行不能证明稳定通过率；新增教学示例不能提供给评测执行者作为预期答案。
5. 按当前会话的授权决定是否提交、推送或发布。普通编辑流程不自动同步上游或修改安装副本。

## 版本记录

### 2.2.0（2026-12-30）

7 项来源中有 3 项调整了采用版本，其余 4 项的固定提交不变。通用规则、商务和学术分支按需吸收更新，行为案例由 25 条增至 31 条。

| 上游 | 2.1.0 采用 | 2.2.0 采用 | 变更范围 |
| --- | --- | --- | --- |
| blader/humanizer | [3.1.0](https://github.com/blader/humanizer/tree/225a6f39ac85f76ee48dbad772ea4abe4ed6c9d8) | [5.0.2](https://github.com/blader/humanizer/tree/897c4c2d4ba6af94e842382c0a1df9fea419e121) | 短评、作者亲述、文件读取和核对范围、6 条中文对照案例 |
| coreyhaines31/marketingskills 的 copy-editing | [2.1.0](https://github.com/coreyhaines31/marketingskills/tree/26f7342b26670e5581b48cd64e9dba3eb8a0c3aa/skills/copy-editing) | [2.2.5](https://github.com/coreyhaines31/marketingskills/tree/47035bbd89c1b472dc54c011189d234d68e9c234/skills/copy-editing) | 局部修改和商务补证 |
| deathcats4/scientific-manuscript-editor | [1.9.0 及 2026-10-08 修订](https://github.com/deathcats4/scientific-manuscript-editor/tree/9371352cf7153076065421e8686bf1139f61ddc6) | [1.15.0 及截至 2026-12-27 的主干更新](https://github.com/deathcats4/scientific-manuscript-editor/tree/0ac5f08e99c8ccdf16fd55af07599fec1ba88104) | 引文与判断、结果数值、术语定义、研究贡献、推断依据和草稿用途 |

`scientific-integrity.md` 和 `academic-naturalness.md` 仍按 1.9.0 的修订记录。重复限定、审稿回复和方法段未改动。未引入默认检索、作者访谈、跨会话文件或多阶段交接流程。

### 2.1.0（2026-10-15）

引入 [scientific-manuscript-editor 1.9.0](https://github.com/deathcats4/scientific-manuscript-editor/tree/9371352cf7153076065421e8686bf1139f61ddc6/references)，补充防御性写作、限定分布和删句后的论证核对，主要面向 GPT6 系列的学术润色与审阅。中文教学示例和 8 条行为案例由本项目编写，未复用上游示例的数据或研究事实。

### 2.0.0（2026-10-07）

2026-10-03 审阅上游，2026-10-06 调整目录结构。通用模式和中文表达集中到主文件，保留商务、学术和基金三个分支。blader/humanizer 从 [2.8.2](https://github.com/blader/humanizer/tree/1b48564898e999219882660237fde01bf4843a0f) 升到 [3.1.0](https://github.com/blader/humanizer/tree/225a6f39ac85f76ee48dbad772ea4abe4ed6c9d8)，op7418/Humanizer-zh 从[早期提交](https://github.com/op7418/Humanizer-zh/tree/91f3d394db8419c20d67ebe22a96cf8fee0a404b) 更新到 [2026-09-23 修订](https://github.com/op7418/Humanizer-zh/tree/f4518a8eab97b8bfebc66a89d34320a89bef6930)。加入 jiji262/humanizer-chinese 和 coreyhaines31/marketingskills 的 copy-editing。

开发起点为本地 1.2.0（`cf08ea33910a094f6738cec01ed9c6fc19acc2f9`），同时吸收远端 1.3.0（`10795c2964cec5d1f4bc4c7830b51adaa5eca33c`）中的学术与基金编辑方法。`upstreams.json` 的 `local_base` 和 `remote_base` 记录这两个起点。
