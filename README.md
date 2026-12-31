# Humanizer-zh-next

当前版本 **2.3.0**（2026-12-31） [版本历史](#版本历史)

Humanizer-zh-next 是一份中文编辑技能。它帮助 Agent 删去空话、重复和模板化表达，保留原意、事实、作者的语气和判断强度。普通润色不补写个人经历、情绪或事实。你可以指定要改的部分、修改深度和交付方式，也可以只要求审阅。

主文件 [SKILL.md](SKILL.md) 包含 35 类常见表达问题、中文示例和文件保护规则。商务营销、学术写作和基金提案按需加载专用分支。普通编辑无需 Python 或上游在线服务，维护用的检查脚本使用 Python 3.10+ 标准库。

在少量真实论文样本的**中国知网（CNKI）AI 率检测**中，AI 直接生成的初稿平均 AI 率约为 **30%**。结合语气克隆与学术写作模式进行精简润色后，知网复测的 AI 率降至约 **5%–10%**。

为获得更好的润色效果，建议先自行撰写几段具有个人表达特点的文字，作为语气克隆的写作样本。相比直接使用默认模式，提供写作样本更有利于保留个人的用词习惯、句式节奏和表达风格。

模型方面，建议优先使用 GPT 6.3 Astra、Opus 5.6、Gemini Neon 等旗舰模型。相比小参数模型，旗舰模型通常具有更好的指令遵循能力，能够更准确地识别和处理本技能中列出的各类 AI 写作特征，在复杂文本的润色中表现更好。

*受检测成本限制，目前尚未开展大规模测试。以上数据仅反映已有样本在中国知网的检测结果。欢迎有意贡献更多测试案例的用户联系作者或提交 [Issue](https://github.com/Hyacehila/humanizer-zh-next/issues)。*

## 适用场景

| 任务 | 处理方式 |
| --- | --- |
| 只改标题或一句话 | 读上下文核对事实与语气，只改指定部分。若相邻文字也需要调整，先说明原因。 |
| 润色聊天、短评和投诉 | 保留作者有意使用的缩写、断句和不满语气，区分作者亲述与替读者设想的反应。 |
| 编辑长文或多份文件 | 整篇编辑时重读当前文件，逐份说明核对范围和未读部分。保护代码、公式、数据和链接。无需改动的文件不写回。 |
| 审阅商务文案 | 区分服务承诺与历史表现。卖点缺少依据时，说明需要什么数据、按什么口径统计、可以查哪些记录。 |
| 精简论文 | 合并重复解释，保留必要限定、负结果和不确定性。合句后核对引文支持的判断，精简重复数据前核对图表、阈值和例外。 |
| 审阅术语和论证 | 按定义与计算口径核对术语。区分正文漏写的推理与材料缺少的证据，说明研究贡献成立的条件。 |
| 参考旧稿或初稿 | 分清哪些材料只提供内容和术语，哪些还可以作为写作风格样本。 |
| 审阅基金提案 | 核对目标、方法、前期基础和可行性，区分已完成的工作与拟开展的研究。 |

## 安装

在支持 Agent Skills 的环境中运行以下命令。

```bash
npx skills add https://github.com/Hyacehila/humanizer-zh-next
```

也可以直接把仓库克隆到目标环境的技能目录。

```bash
git clone https://github.com/Hyacehila/humanizer-zh-next <SKILLS_DIR>/humanizer-zh-next
```

请保留 `SKILL.md`、`references/` 下的三个文件、`LICENSE` 和 `THIRD_PARTY_NOTICES.md`。只复制主文件会丢失专用分支。`docs/`、`scripts/` 和 `tests/` 供维护时使用。

## 使用

### 普通润色

默认只返回终稿。

```text
请用 humanizer-zh-next 润色这段中文。减少空话和重复，保留原意、全部信息和语气。
……
```

可以指定轻度调整、标准去 AI 腔或深入重写。摘要、事实核查和补充论据需要单独提出。

### 局部修改

修改范围和回复范围可以分别指定。若只想看新标题，可以这样写。

```text
请结合正文核对事实，只改标题，回复里只给新标题。
标题：……
正文：……
```

### 同一段话，三种请求

以[中文对照案例](tests/behavior-cases.json)里的开店消息为例。

> 好问题！这家店周五开门。希望这对你有帮助！

| 请求 | 对应的回复 |
| --- | --- |
| 润色这段话。 | 这家店周五开门。 |
| 润色这段话，并说明改了什么。 | 这家店周五开门。<br>删去了开头和结尾的客套话，保留了开门时间。 |
| 只审阅，不改写。 | 首尾两句是客套话，建议删去，让开门时间更醒目。 |

### 写作样本

指定写作样本时，可以把语气和内容的来源分开说明。

```text
参考下面的写作样本，润色目标文本。不要把样本的经历和立场移入目标稿。
写作样本：……
目标文本：……
```

### 文件编辑

审阅文件时只给建议。需要直接修改文件时，请明确要求写回。

```text
审阅 docs/intro.md，指出表达问题，暂时不要修改文件。
```

```text
润色 docs/intro.md 和 docs/usage.md 并写回。保护代码、链接、标题和数据。
逐份说明读了哪些部分、哪些没有核对。不要提交。
```

### 学术写作与基金申请

如果旧稿只供核对术语，可以明确说明它的用途。

```text
润色这段论文摘要，保留全部数字、公式、引用、限定和主张。旧稿只用于核对术语。
```

精简讨论段时，可以说明哪些内容必须保留。

```text
请用 humanizer-zh-next 润色下面的讨论段，减少重复免责、过度限定和假想反驳。
保留主张强度、证据边界、负结果和引用，不补新的局限或竞争解释。只给修改稿。
……
```

摘要和图注需要独立阅读，精简时会分别保留必要的限定。需要校准主张或查证外部材料时，请说明核查范围。

审阅基金申请时，可以把需要补证的内容单列出来。

```text
审阅这段基金申请的论证，检查问题、目标、方法与前期基础的关系。不要补写数据和经历，缺少的依据列在正文之外。
```

## 文件与用途

普通文本直接使用主文件。专用分支按稿件类型选用。

| 文件 | 用途 |
| --- | --- |
| [SKILL.md](SKILL.md) | 公共约束、35 类通用模式、中文表达、体裁矩阵、作者声音、文件保护、流程与完整示例 |
| [commercial-editing.md](references/commercial-editing.md) | 商务文案的局部修改、分维度审阅与卖点补证 |
| [academic-writing.md](references/academic-writing.md) | 引文与数值、术语与语体、防御性表达、证据与贡献审阅 |
| [grant-proposals.md](references/grant-proposals.md) | 研究计划、基金模板和目标与可行性 |

基金材料涉及已有研究结果时，可同时参考学术分支。

以下文件供维护者核对来源、编辑范围和验证结果。

| 文件或目录 | 用途 |
| --- | --- |
| [docs/upstream-sources.md](docs/upstream-sources.md) | 来源相关性、固定提交和采纳取舍 |
| [docs/upstreams.json](docs/upstreams.json) | 可检查的上游版本、目标文件与分支记录 |
| [scripts/validate_package.py](scripts/validate_package.py) | 离线检查元数据、链接、三分支结构与来源归属 |
| [scripts/check_structure.py](scripts/check_structure.py) | 只读比较 Markdown 的受保护内容 |
| [tests/README.md](tests/README.md) | 结构检查和语义行为案例的执行方法 |

## 上游与采用范围

| 上游项目 | 在本项目中的用途 |
| --- | --- |
| [blader/humanizer](https://github.com/blader/humanizer/tree/897c4c2d4ba6af94e842382c0a1df9fea419e121) | 通用编辑模式、作者语气、文件核对和中文行为案例的原始材料 |
| [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh/tree/f4518a8eab97b8bfebc66a89d34320a89bef6930) | 中文语义、限定、归因、时间关系和结构检查 |
| [hardikpandya/stop-slop](https://github.com/hardikpandya/stop-slop/tree/8da1f030185bdfe8471220585162991eaeb970e9) | 识别无信息的铺垫、抽象行动者和重复收尾 |
| [AIScientists-Dev/academic-humanizer](https://github.com/AIScientists-Dev/academic-humanizer/tree/94b88b23703bed7df507acae7d6d5876209a0cdf) | 学术语体、数字与引用保护、论断与证据、提案可行性 |
| [jiji262/humanizer-chinese](https://github.com/jiji262/humanizer-chinese/tree/1d6c08e10fbfe0e1b36ac784834451c6aae0a92c) | 中文句法、无主句、弱动词和语域，避免刻意口语化 |
| [coreyhaines31/marketingskills 的 copy-editing](https://github.com/coreyhaines31/marketingskills/tree/47035bbd89c1b472dc54c011189d234d68e9c234/skills/copy-editing) | 商务文案的分维度审阅、局部修改和卖点补证 |
| [deathcats4/scientific-manuscript-editor](https://github.com/deathcats4/scientific-manuscript-editor/tree/0ac5f08e99c8ccdf16fd55af07599fec1ba88104) | 必要限定、引文与论点、结果数值、术语、研究贡献和草稿用途 |

上游规则按中文编辑场景选用。不照搬英语特有的语法规则，不按固定词频改写，也不凭空补充数字和承诺。具体取舍与来源版本见[上游整合记录](docs/upstream-sources.md)，版权与许可见[第三方声明](THIRD_PARTY_NOTICES.md)。

## 验证

[31 条行为案例](tests/behavior-cases.json)覆盖事实与语义、作者声音、编辑范围、学术限定和交付要求。行为评测需要实际执行请求并人工核对，方法见[评测说明](tests/README.md)，已执行的范围见[验证记录](tests/VALIDATION.md)。

维护者可在仓库根目录运行以下两项自动检查。

```bash
python scripts/validate_package.py
python -B -m unittest discover -s tests -p "test_*.py"
```

可用以下命令只读比较两份 Markdown 文件的受保护内容。

```bash
python scripts/check_structure.py original.md edited.md
```

结构检查不会判断原意和语气是否保留，也不能用来识别作者身份。

## 版本历史

- **2.3.0（2026-12-31）** 修订 [SKILL.md](SKILL.md) 中的 41 处说明和示例。将“改写并覆盖原意”改为“保留原意”，将“不补造具体性”改为“不编造细节”。第 16 条的示例不再假定改动已经完成。第 21 条保留“我们”，避免把手头缺少资料写成团队没有公布进展。
- **2.2.1（2026-12-30）** 补充中国知网（CNKI）AI 率的小样本测试结果，以及语气克隆和模型选择建议。
- **2.2.0（2026-12-30）** 细化局部修改、短评语气和多文件核对。商务审阅区分服务承诺与历史表现，学术审阅补充引文、数值、术语、论证和草稿用途检查。[更新 3 个上游来源](docs/upstream-sources.md#版本记录)，新增 6 条中文对照案例，案例总数由 25 条增至 31 条。
- **2.1.0（2026-10-15）**：重点优化学术表达中的防御性写作，主要适用于 GPT6 系列模型；补充主张内的边界表达、重复限定辨别、章节限定分布、删句后的论证核对与行为案例，新增 scientific-manuscript-editor 参考资料。
- **2.0.0（2026-10-07）**：完整通用模式与中文表达集中在主文件，只保留商务营销、学术写作、基金提案三个 reference；以英文 3.1.0 和中文 2026-09-23 修订更新规则，新增中文适配与商务审阅两项来源；收紧事实、主张和文件保护，将来源记录移至 docs，增加可执行检查。
- **1.3.0**：增加按需加载的中文学术写作 reference，覆盖论文、学位论文、审稿回复和中国基金申请；加入论断与证据、目标与可行性检查，保护数字、公式、结果和引用。
- **1.2.0**：增加体裁决策矩阵和事实新增边界；个人叙事新增内容逐项提示核实，专业体裁禁止补写事实；新增第三方版权声明并修正完整目录安装方式。2.0.0 进一步取消普通个人叙事补写细节的例外。
- **1.1.0**：对齐英文 2.8.2 的 33 类模式、声音护栏、误判保护和改写循环，扩写中文及百科式示例。
- **1.0.0**：以英文 2.8.2 和中文 `91f3d39` 为基线，适配中文规则并吸收 stop-slop 的结构检查思路。

## 许可

MIT，见 [LICENSE](LICENSE)。采用的固定版本、原始版权和许可文本见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
