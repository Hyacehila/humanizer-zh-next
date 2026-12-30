# 上游整合记录

维护记录，普通润色无需加载。2.0.0 的上游审阅日期为 2026-10-03，结构修订日期为 2026-10-06；2.1.0 于 2026-10-15 审阅并新增防御性写作来源，既有来源的采用版本未调整。精确提交、采用路径和目标文件见 [upstreams.json](upstreams.json)，第三方版权见 [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md)。来源是规则和方法参考，不是需要在线调用的运行依赖。

## 既有基线与 2.1.0 更新

升级开发最初基于本地 1.2.0（`cf08ea33910a094f6738cec01ed9c6fc19acc2f9`），并吸收远端 1.3.0（`10795c2964cec5d1f4bc4c7830b51adaa5eca33c`）的中文学术模式。2.0.0 保留这一能力，拆出基金提案分支，并重构通用编辑契约。版本提交承接 1.3.0 的历史；`upstreams.json` 中的基线字段记录研究开发起点，不表示发布后的 HEAD。

通用模式、中文句式、原项目的样本匹配方法、体裁判断和文件保护均集中在主 `SKILL.md`。35 类通用模式保留中文示例与适用边界；`references/` 只包含商务营销、学术写作和基金提案三个分支。来源记录移至 `docs/`，不作为第四个编辑分支。

2.1.0 在现有学术分支中补充防御性表达的判断与改写，主要面向 GPT6 系列模型的学术润色与审阅场景。新增规则覆盖主张中的边界、重复限定、章节功能与删句后的论证核对；不扩展为完整论文生产流程。行为案例与验证范围见 [评测说明](../tests/README.md)。

## 已整合来源

2026-12-30 复核后，主干更新了三项来源。其余四项仍采用原提交。

- [humanizer 的行为测试](https://github.com/blader/humanizer/blob/897c4c2d4ba6af94e842382c0a1df9fea419e121/tests/edits.md)提供了 6 条新增中文案例的材料。前三条分别检查目标值与实测值、并列名次和引语中的指令，后三条用同一段文字检查润色、说明修改和只审阅的交付范围。原 25 条案例保留。
- [copy-editing 的编辑清单](https://github.com/coreyhaines31/marketingskills/blob/47035bbd89c1b472dc54c011189d234d68e9c234/skills/copy-editing/references/checklist.md?plain=1#L5-L26)把局部修改单列为一种模式。上游注明这一设计参考 Profound 的 `improved-copywriting` 和 Wispr Flow 的 `copy-editing`。本项目只改指定位置，默认只给终稿。商务补证建议放在正文之外。
- [scientific-manuscript-editor](https://github.com/deathcats4/scientific-manuscript-editor/tree/0ac5f08e99c8ccdf16fd55af07599fec1ba88104/references) 的 `academic-protection.md` 和 `discussion.md` 用于核对引文与判断、研究贡献和适用条件。`results.md` 用于核对精简结果时保留的数值。`continuity-and-consistency.md` 和 `reference-learning.md` 用于核对术语所指。`reasoning-trace.md` 和 `style-source-contract.md` 分别用于判断推理缺口和草稿用途。重复限定、审稿回复与方法段沿用本项目原文。

| 项目与固定提交 | 相关性与采纳范围 | 适配后的边界 |
| --- | --- | --- |
| [blader/humanizer 5.0.2](https://github.com/blader/humanizer/tree/897c4c2d4ba6af94e842382c0a1df9fea419e121) | 信息优先、假想反对意见、对话上下文、短评语气、文件核对和行为测试 | 保留作者亲述和普通润色的事实边界，不照搬英文排版、按命中次数改写的门槛和插件包装 |
| [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh/tree/f4518a8eab97b8bfebc66a89d34320a89bef6930) | 2026-09-23 修订：事实与限定、中文反例、归因、结构核对与行为用例 | 原文主张与风格调整分开；结构通过不能替代语义核对 |
| [hardikpandya/stop-slop](https://github.com/hardikpandya/stop-slop/tree/8da1f030185bdfe8471220585162991eaeb970e9) | 抽象行动者、无信息铺垫和收尾检查；当前采用提交仍为 HEAD | 不禁止全部副词、被动句或破折号；不规定两项优于三项 |
| [AIScientists-Dev/academic-humanizer](https://github.com/AIScientists-Dev/academic-humanizer/tree/94b88b23703bed7df507acae7d6d5876209a0cdf) | 0.3.3：学术声音、数字引用、论断与证据、提案可行性；当前提交未变 | 保留 1.3.0 中文适配；实质主张调整按用户范围进行；年度模板按任务核对 |
| [jiji262/humanizer-chinese](https://github.com/jiji262/humanizer-chinese/tree/1d6c08e10fbfe0e1b36ac784834451c6aae0a92c) | 新来源：中文无主句、欧化句法、弱动词和防过度纠偏，直接融入主 SKILL.md | 不创建独立 reference；未采用模型指纹、检测准确率、词频配额和补造细节的示例 |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills/tree/47035bbd89c1b472dc54c011189d234d68e9c234/skills/copy-editing) | copy-editing 2.2.5 的分维度审阅、局部修改和卖点补证 | 不强制七轮审阅，不额外改写相邻段落，区分服务承诺与历史表现 |
| [deathcats4/scientific-manuscript-editor](https://github.com/deathcats4/scientific-manuscript-editor/tree/0ac5f08e99c8ccdf16fd55af07599fec1ba88104) | 1.15.0 及截至 2026-12-27 的主干更新。核对引文、结果、术语、推理、贡献与草稿用途 | 保留既有的学术编辑范围，不默认检索文献，不引入完整论文起草、访谈或多阶段交接 |

### 2.1.0 防御性写作的采纳取舍

下列规则沿用 [scientific-manuscript-editor 1.9.0 的 2026-10-08 修订](https://github.com/deathcats4/scientific-manuscript-editor/tree/9371352cf7153076065421e8686bf1139f61ddc6/references)。其中 `scientific-integrity.md` 和 `academic-naturalness.md` 只保留该次适配，未引入本轮差异。

- `scientific-integrity.md`：把原稿已有的研究对象、范围和确定程度写进主张；不自动添加对假想更强主张的辩护，也不凭未核实的证据削弱作者结论。
- `academic-naturalness.md` 与 `academic-protection.md`：依据句子的实际作用识别重复；删除或合并后保留必要的推理、边界、引用和指代关系。
- `continuity-and-consistency.md` 与 `discussion.md`：不同章节按自身功能保留限定；综合已建立的判断时，不重复展开整套证据辩护。
- 普通润色仍保持科学主张；实质校准按本项目原有任务范围执行。没有照搬上游的完整科学决策和协作流程。
- 2.1.0 的中文教学示例与新增行为案例均为本项目编写的合成材料，不复用上游示例中的数据或研究事实。

## 已审阅但未整合

- [RobinZorro86/humanizer-zh-plus](https://github.com/RobinZorro86/humanizer-zh-plus/tree/f450953d241cb40c7bcc9ccc9b82a56ffa21a088)：提供中文模式库和调用模式，但与本次基线高度重叠；部分无条件适用于所有输出的要求和重复入口不适合合并。
- [richyuh/claude-skills](https://github.com/richyuh/claude-skills/tree/77b048bd8b86fe83d130ee8fd2874f074dac80c5/writing-clearly-and-concisely)：英文清晰写作与按章节加载有参考价值。本项目已有相应结构，不引入英文语法手册。
- [NaeMyoAungKhing/humanizer](https://github.com/NaeMyoAungKhing/humanizer)：只审阅公开说明；其前端与声音档案不属于当前中文文本编辑范围。代码与 profiles 使用不同许可证，本轮未导入内容，也未锁定采纳版本。
- [koaeraser/ARMS](https://github.com/koaeraser/ARMS)：academic-humanizer 在许可与致谢中注明的间接来源。只审阅其公开说明并保留致谢，不引入方法设计、实验、论文生产和多阶段研究流程；本轮未导入代码或规则。

“未整合”不是判断项目优劣。只有提供新增的编辑决策、适用中文场景且来源许可清楚的材料，才增加本项目的维护负担。

## 观察性资料

[Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) 与 [WikiProject AI Cleanup](https://en.wikipedia.org/wiki/Wikipedia:WikiProject_AI_Cleanup) 是上游观察背景。本轮不直接复制百科条目、图表或案例，也不把观察清单当成作者身份分类器。词语和模型习惯随版本变化，应按真实编辑问题更新。

## 维护方式

1. 从锁定提交查看上游实际差异，区分功能改进、包装变化和重复规则。
2. 判断是否改善保真、中文语域、作者声音或特定体裁；有新问题才新增规则或分支。
3. 记录采用路径、固定提交、目标文件与未采纳内容；同步版权声明，不仅替换版本号。
4. 用独立语义案例与文件结构检查验证。短例和单次运行不能证明稳定通过率；新增教学示例不能提供给评测执行者作为预期答案。
5. 按当前会话的授权决定是否提交、推送或发布。普通编辑流程不自动同步上游或修改安装副本。
