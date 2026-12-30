# Third-Party Notices

Humanizer-zh-next 选择性翻译、改编以下 MIT 项目的编辑规则、示例组织和方法。本文件记录本轮采用的固定提交及原始版权；整合范围与取舍见 [上游整合记录](docs/upstream-sources.md)。

## blader/humanizer

- Commit: `897c4c2d4ba6af94e842382c0a1df9fea419e121`（5.0.2）。上轮采用 `225a6f39ac85f76ee48dbad772ea4abe4ed6c9d8`（3.1.0）。
- 采用范围：通用编辑模式、示例组织、短评语气、文件模式和处理流程。另从 `tests/edits.md` 改编 6 条中文行为案例。更早的基线为 `1b48564898e999219882660237fde01bf4843a0f`（2.8.2）。
- Copyright (c) 2025 Siqi Chen

## op7418/Humanizer-zh

- Commit: `f4518a8eab97b8bfebc66a89d34320a89bef6930`
- 采用范围：中文语义与限定保护、反例、行为测试和结构检查的思路；旧基线为 `91f3d394db8419c20d67ebe22a96cf8fee0a404b`。本项目测试和辅助脚本重新实现。
- Copyright (c) 2026 歸藏

## hardikpandya/stop-slop

- Commit: `8da1f030185bdfe8471220585162991eaeb970e9`
- 采用范围：无信息铺垫、装饰性收尾和抽象行动者的检查。
- Copyright (c) 2025 Hardik Pandya

## AIScientists-Dev/academic-humanizer

- Commit: `94b88b23703bed7df507acae7d6d5876209a0cdf`（0.3.3）
- 采用范围：承接本项目 1.3.0 的中文学术适配，保留学术语体、数字引用、证据审阅和提案可行性；学术与基金分支重新组织。
- Copyright (c) 2026 AIScientists-Dev
- 保留上游原始致谢：This work builds on "humanizer" by blader (https://github.com/blader/humanizer, MIT) and adopts standards from "ARMS" (https://github.com/koaeraser/ARMS); see the Acknowledgments in README.md.

## jiji262/humanizer-chinese

- Commit: `1d6c08e10fbfe0e1b36ac784834451c6aae0a92c`（1.0.0）
- 采用范围：中文句法、弱动词、无主句、语域和防假口语，直接融入主 SKILL.md；未复制研究统计、模型指纹或未经材料支持的示例。
- Copyright (c) 2025 Siqi Chen
- Copyright (c) 2026 jiji262 (Chinese localization)

## coreyhaines31/marketingskills

- Commit: `47035bbd89c1b472dc54c011189d234d68e9c234`（copy-editing 2.2.5）。上轮采用 `26f7342b26670e5581b48cd64e9dba3eb8a0c3aa`（copy-editing 2.1.0）。
- 采用范围：`skills/copy-editing/` 的分维度审阅、局部修改和卖点补证方法，按本项目的编辑范围和保真要求改写。
- 上游[编辑清单](https://github.com/coreyhaines31/marketingskills/blob/47035bbd89c1b472dc54c011189d234d68e9c234/skills/copy-editing/references/checklist.md?plain=1#L26)注明，编辑模式改编自 Profound 的 `improved-copywriting` 与 Wispr Flow 的 `copy-editing`，见 [skills-marketing-library](https://github.com/retieedra-profound/skills-marketing-library/tree/0c52eaafdf001ff5f82f3194615d056c12260e49)（MIT，Copyright (c) 2026 Profound）。
- Copyright (c) 2025 Corey Haines

## deathcats4/scientific-manuscript-editor

- Commit: `0ac5f08e99c8ccdf16fd55af07599fec1ba88104`（元数据版本 1.15.0，含截至 2026-12-27 的主干更新）。本轮参考引文、结果、术语、论证和草稿用途的核对方法。
- 以下防御性写作规则仍按 `9371352cf7153076065421e8686bf1139f61ddc6`（1.9.0，含 2026-10-08 主分支更新）记录。
- 采用范围：科学主张与必要限定、重复防御、学术表达保护、章节限定分布及删句后的论证作用核对；按本项目中文编辑边界改写，教学示例与行为案例重新编写。
- Copyright (c) 2026 deathcats4

以上项目均以 MIT License 发布。未整合的候选和观察性网页不作为 MIT 内容纳入本项目。各项原始版权声明及以下许可文本随分发保留：

---

MIT License

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## academic-humanizer 的原始许可文本

该上游许可采用较短的免责声明，以下同时保留其原文：

MIT License

Copyright (c) 2026 AIScientists-Dev

This work builds on "humanizer" by blader (https://github.com/blader/humanizer, MIT) and adopts
standards from "ARMS" (https://github.com/koaeraser/ARMS); see the Acknowledgments in README.md.

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and
associated documentation files (the "Software"), to deal in the Software without restriction,
including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense,
and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so,
subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial
portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED.
