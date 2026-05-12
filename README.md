# CHI 2026 Insight

中文 | [English](#english)

把 CHI 2026 的论文和 poster 转译成面向具体产品、功能、研究场景的设计行动方向。

本仓库提供 `chi2026-insight.zip`，这是一个可安装到 Claude Code 的 skill 包。它基于本地数据工作，不需要联网检索。你描述一个具体场景后，它会从 CHI 2026 的论文和 poster 数据中检索相关研究，并生成一份 HTML 报告。

## 它适合什么问题

适合这类输入：

- 我在做某个产品或功能，想知道 CHI 2026 有没有相关启发。
- 我在研究某类用户、工作流或交互问题，想从 HCI 研究里找设计机会。
- 我想把学术论文里的发现翻译成设计模式、验证方法、风险提醒或产品假设。

不适合这类输入：

- 只想泛泛浏览 CHI 2026 有什么有趣论文。
- 需要完整文献综述。
- 需要覆盖非 CHI 2026 的研究。

这个 skill 需要一个具体应用场景才能发挥作用。越明确的场景，报告越有用。

## 它会产出什么

运行后会生成一个独立 HTML 报告，通常包含 3 到 7 张行动卡片。每张卡片把论文发现转译成可执行的设计方向。

卡片类型包括：

- 设计模式：可以尝试的界面、交互或机制。
- 验证方法：可以如何测试、观察或度量。
- 思维洞察：帮助重新理解问题的心智模型。
- 风险警告：设计时需要避免的误区。
- 新兴方向：来自 poster 或 late-breaking work 的早期探索。

每张卡片采用三段结构：

- 痛点：这个研究对应到你的场景里，问题可能在哪里。
- 解法：论文或 poster 提供了什么思路。
- 落地：可以怎样转化成产品、研究或设计动作。

报告底部会保留支撑论文信息，包括标题、作者、DOI、ACM 链接、英文摘要和中文解释，方便继续追溯原文。

## 数据来源

skill 包内包含本地 JSON 数据：

- `chi2026_papers.json`：1690 篇 CHI 2026 full papers。
- `chi2026_posters.json`：1446 篇 CHI 2026 posters / late-breaking work。

每条记录包含标题、作者、DOI、摘要、ACM 链接、会议项目信息、session 和内容类型。

## 安装方式

1. 从本仓库下载 `chi2026-insight.zip`。
2. 解压 zip 文件。
3. 将解压后的 `chi2026-insight` 文件夹放到 Claude Code 的 skills 目录：

Windows:

```text
C:\Users\<你的用户名>\.claude\skills\
```

macOS / Linux:

```text
~/.claude/skills/
```

安装后的结构应类似：

```text
.claude/skills/
└── chi2026-insight/
    ├── SKILL.md
    ├── README.md
    ├── data/
    ├── scripts/
    ├── references/
    └── assets/
```

4. 重启 Claude Code。
5. 在 Claude Code 中询问是否可以使用 `chi2026-insight` skill。

## 使用示例

可以直接这样提问：

```text
我在做 AI 用户研究工具，想帮助研究员分析访谈和提炼洞察。CHI 2026 上有什么相关启发？
```

也可以更具体：

```text
我们在做开发者体验平台，目标用户是使用 AI 芯片训练模型的工程师。想优化报错诊断和问题定位流程，有哪些 CHI 2026 研究可以参考？
```

生成的报告会保存到 `output_chi2026_reports/` 目录，文件名类似：

```text
chi2026_insight_<scenario_slug>.html
```

双击 HTML 文件即可在浏览器中查看。

## 工作方式

skill 的流程分为 7 步：

1. 理解用户场景，确认应用领域、目标用户和核心问题。
2. 将中文或自然语言场景转成 4 到 6 组英文检索关键词。
3. 使用本地脚本在论文和 poster 摘要中做关键词过滤。
4. 阅读候选摘要，筛出真正相关或可类比迁移的研究。
5. 将研究精排成少量可行动方向。
6. 写成设计行动卡片。
7. 按内置 HTML 模板生成报告，并运行校验脚本检查结构和样式。

## 设计原则

这个 skill 的核心原则是：面向有 1 年以上经验的 UX 设计师，优先保证可读、可区分、可行动。

它不会只堆论文摘要。它会尽量回答：

- 这篇研究和我的场景有什么关系？
- 它能转化成什么设计动作？
- 如果是相邻领域研究，类比迁移路径是否说得通？
- 哪些结论来自完整论文，哪些只是早期 poster 探索？

## 限制

- 主要基于摘要工作，没有阅读全文。
- 不展示论文中的图片、流程图或实验材料。
- CHI 2026 不可能覆盖所有具体场景，窄场景可能只能得到相邻领域启发。
- 关键词检索依赖场景转译质量，可能漏掉同义表达。
- poster 和 late-breaking work 的置信度低于 full paper，报告中会单独标注。

正式用于产品决策前，建议打开 DOI 或 ACM 链接阅读原文。

## 仓库内容

```text
chi2026-insight.zip
examples/
└── chi2026_insight_chip-visualization.html
```

zip 内部包含：

```text
chi2026-insight/
├── SKILL.md
├── README.md
├── data/
│   ├── chi2026_papers.json
│   └── chi2026_posters.json
├── scripts/
│   ├── keyword_filter.py
│   └── validate_report.py
├── references/
│   ├── retrieval_strategy.md
│   ├── rerank_criteria.md
│   └── action_card_writing.md
├── assets/
│   ├── html_template_guide.md
│   └── template_styles.css
├── examples/
│   └── chi2026_insight_chip-visualization.html
└── output_chi2026_reports/
```

`examples/chi2026_insight_chip-visualization.html` 是一个真实生成案例，展示这个 skill 如何把芯片硬件架构和大模型计算图可视化场景，转译成 CHI 2026 研究支持的设计行动卡片。

## 反馈方向

如果你试用了这个 skill，最有价值的反馈包括：

- 行动卡片是否真的能转化成设计动作。
- 学术发现的中文解释是否自然。
- 类比启发是否牵强。
- HTML 报告是否容易浏览、定位和复用。

---

## English

CHI 2026 Insight translates CHI 2026 papers and posters into actionable design directions for a specific product, feature, or research scenario.

This repository provides `chi2026-insight.zip`, a Claude Code skill package. It works with local data and does not require web retrieval. After you describe a concrete scenario, the skill retrieves relevant CHI 2026 research and generates an HTML report.

## What It Is For

Use this skill when you want to ask questions such as:

- I am designing a product or feature. What can CHI 2026 teach me?
- I am studying a user group, workflow, or interaction problem. What HCI research can inspire design opportunities?
- I want to translate academic findings into design patterns, validation methods, risk warnings, or product hypotheses.

It is less suitable for:

- Browsing CHI 2026 papers without a specific application scenario.
- Producing a full literature review.
- Covering research outside CHI 2026.

The skill works best when the scenario is concrete.

## What It Produces

The skill generates a standalone HTML report with 3 to 7 action cards. Each card translates research findings into a concrete design direction.

Card types include:

- Design pattern: interface, interaction, or mechanism ideas.
- Validation method: ways to test, observe, or measure.
- Mental model: a new lens for understanding the problem.
- Risk warning: pitfalls to avoid.
- Emerging direction: early explorations from posters or late-breaking work.

Each card follows a three-part structure:

- Pain point: how the research maps to your scenario.
- Solution: what the paper or poster suggests.
- Implementation: how to turn the idea into product, research, or design actions.

The report also keeps supporting paper information, including title, authors, DOI, ACM link, English abstract, and Chinese explanation.

## Data Sources

The skill package includes local JSON data:

- `chi2026_papers.json`: 1690 CHI 2026 full papers.
- `chi2026_posters.json`: 1446 CHI 2026 posters and late-breaking work.

Each entry includes title, authors, DOI, abstract, ACM link, program URL, session information, and content type.

## Installation

1. Download `chi2026-insight.zip` from this repository.
2. Unzip the file.
3. Move the extracted `chi2026-insight` folder into your Claude Code skills directory.

Windows:

```text
C:\Users\<your-username>\.claude\skills\
```

macOS / Linux:

```text
~/.claude/skills/
```

The final structure should look like this:

```text
.claude/skills/
└── chi2026-insight/
    ├── SKILL.md
    ├── README.md
    ├── data/
    ├── scripts/
    ├── references/
    └── assets/
```

4. Restart Claude Code.
5. Ask Claude Code whether it can use the `chi2026-insight` skill.

## Example Prompts

```text
I am building an AI tool for UX researchers to analyze interviews and synthesize insights. What inspiration from CHI 2026 is relevant?
```

```text
We are designing a developer experience platform for engineers training models on AI chips. We want to improve error diagnosis and debugging. What CHI 2026 research can help?
```

Generated reports are saved to `output_chi2026_reports/` with filenames like:

```text
chi2026_insight_<scenario_slug>.html
```

Open the HTML file in a browser to read the report.

## How It Works

The skill follows a 7-step workflow:

1. Understand the scenario, including domain, user population, and core question.
2. Translate the scenario into 4 to 6 English keyword sets.
3. Run local keyword filtering over paper and poster abstracts.
4. Read candidate abstracts and shortlist direct or adjacent matches.
5. Rerank research into a small number of actionable directions.
6. Write design action cards.
7. Render the final HTML report with the built-in template and validate the output structure.

## Design Principles

The main principle is readability and actionability for UX designers with at least one year of experience.

The skill tries to answer:

- Why is this research relevant to my scenario?
- What design action can it support?
- If the research comes from an adjacent domain, is the analogy plausible?
- Which findings come from full papers, and which come from early poster work?

## Limitations

- The skill primarily works from abstracts, not full papers.
- It does not display paper figures, diagrams, or study materials.
- CHI 2026 cannot cover every narrow scenario. Some reports may rely on adjacent-domain inspiration.
- Keyword retrieval depends on scenario translation quality and may miss synonyms.
- Poster and late-breaking work have lower confidence than full papers and are marked accordingly.

Before using insights for formal product decisions, read the original paper through the DOI or ACM link.

## Repository Contents

```text
chi2026-insight.zip
examples/
└── chi2026_insight_chip-visualization.html
```

Inside the zip:

```text
chi2026-insight/
├── SKILL.md
├── README.md
├── data/
│   ├── chi2026_papers.json
│   └── chi2026_posters.json
├── scripts/
│   ├── keyword_filter.py
│   └── validate_report.py
├── references/
│   ├── retrieval_strategy.md
│   ├── rerank_criteria.md
│   └── action_card_writing.md
├── assets/
│   ├── html_template_guide.md
│   └── template_styles.css
├── examples/
│   └── chi2026_insight_chip-visualization.html
└── output_chi2026_reports/
```

`examples/chi2026_insight_chip-visualization.html` is a real generated case. It shows how the skill translates a chip hardware architecture and large-model computation graph visualization scenario into design action cards grounded in CHI 2026 research.

## Feedback

Useful feedback includes:

- Whether the action cards are specific enough to guide design work.
- Whether the plain-language explanations feel natural.
- Whether adjacent-domain analogies are convincing.
- Whether the HTML report is easy to browse, navigate, and reuse.
