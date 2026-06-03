# Exam Distiller（考前精华提炼器）

> Turn long, messy exam-review materials into one self-contained "exam-ready" cheat sheet — every worked example and exercise included, none dropped.
>
> 把又长又乱的期末复习资料，提炼成一份"只看它就能上考场"的考前精华。

A skill following the open [Agent Skills](https://github.com/anthropics/skills) standard (`SKILL.md`). Works in Claude Code, Claude.ai, OpenAI Codex CLI, Gemini CLI, Cursor, and other skills-compatible tools.

**Language versions** | **语言版本**
- [`exam-distiller/`](./exam-distiller/) — 中文版
- [`exam-distiller-en/`](./exam-distiller-en/) — English version

Install whichever language you want (they are independent skill folders).

---

## English

### What it does

Feed it course-review materials (PDF / Word / images / phone photos / URLs — **multiple sources can be mixed**) and it produces a structured Markdown highlights file with:

- **A must-know formula quick-reference** — each formula labeled with "when to use + prerequisite + common pitfall".
- **Worked examples + exercises organized by question type** — each with its core principle, key formula, a full step-by-step solution and answer, plus a "when you see X, use Y" pattern note.
- **A high-frequency self-test** — multiple-choice and fill-in-the-blank questions drawn from the likely-tested points, with answers and explanations.
- **A confusable / error-prone points** summary.

### Key design: zero omission + full solution processes

- **Three safeguards guarantee no problem is dropped**: inventory and number every example/exercise → process each → a final "count verification" where the output count must strictly equal the inventory count. A "✅ Examples N/N, Exercises M/M" line is added at the top.
- **Every exercise must have "problem + detailed solution process + answer"**: if the source gives only an answer, the process is filled in; if no answer, it is derived and marked.
- **Smart multi-source merging**: deduplicate across sources, merge complementary content, flag answer conflicts.
- **Formula-dense material handled specially**: formula/figure-heavy PDFs are rendered to images and read visually to avoid garbled text extraction. Absolute values/norms use `\lvert\rvert` / `\lVert\rVert` (never bare `|`) so formulas render correctly even inside Markdown tables.

### Install

Drop the skill folder into your tool's skills directory:

- **Claude Code**: `~/.claude/skills/exam-distiller/` (personal) or `.claude/skills/exam-distiller/` (project).
- **Claude.ai / desktop**: upload a packaged `.skill` file under Settings → Capabilities/Skills (package the folder, e.g. with Anthropic's `skill-creator` `package_skill.py`, or just zip it).
- **OpenAI Codex CLI / Gemini CLI / others**: place it in that tool's skills directory (see their docs).

> Each tool may extend the standard (e.g. Codex's `openai.yaml` metadata); the core `SKILL.md` works across all of them.

### Use

Send your materials to the agent and say something like: *"Use exam-distiller to distill these into exam highlights."* Then attach the files / URLs. Multiple sources at once are supported.

### Scope

Built for formula/algorithm-heavy STEM courses (math, physics, data structures); also works for concept-memorization courses.

### Example

See [`examples/`](./examples/): feeding [`sample-input.md`](./examples/sample-input.md) (an original mini "geometric sequence" handout) yields a highlights file like [`sample-output.md`](./examples/sample-output.md).

---

## 中文

### 它能做什么

喂给它课程复习资料（PDF / Word / 图片 / 手机照片 / 网址，**可多个来源混合**），它会生成一份结构化的 Markdown 精华文件，包含：

- **必背公式速查表**——每条公式标明"何时用 + 前提条件 + 常错点"。
- **按题型组织的例题 + 习题**——每道题配核心原理、关键公式、完整解题过程与答案，以及"一看到 X 就用 Y"的套路提炼。
- **高频考点自测**——从易考知识点提炼的选择题与填空题，附答案和解析。
- **易混/易错点**汇总。

### 核心设计：零遗漏 + 习题全过程

- **三道防线保证一道题都不漏**：先清点编号每道例题/习题 → 逐道处理 → 生成后做"数量核对"，输出题数必须严格等于清单题数。文件顶部附「✅ 例题 N/N、习题 M/M」核对行。
- **习题必须"题目 + 详细解题过程 + 答案"三件齐全**：原件只给答案的会补全过程，没给答案的会自行推导并标注。
- **多来源智能合并**：跨来源去重、互补内容合并、答案冲突时标注待核对。
- **公式密集资料专门处理**：公式/图表密集的 PDF 会渲染成图片用视觉方式读，避免乱码；绝对值/范数用 `\lvert\rvert` / `\lVert\rVert`（不用裸 `|`），保证在 Markdown 表格里也能正常渲染。

### 安装

把对应语言的 skill 文件夹放进工具的 skills 目录：

- **Claude Code**：`~/.claude/skills/exam-distiller/`（个人）或项目内 `.claude/skills/exam-distiller/`。
- **Claude.ai / 桌面端**：在「设置 → Capabilities/Skills」上传打包好的 `.skill` 文件（用 `skill-creator` 的 `package_skill.py` 打包，或直接压缩文件夹）。
- **OpenAI Codex CLI / Gemini CLI / 其它**：放进对应工具的 skills 目录（参见各工具文档）。

### 使用

把复习资料发给 agent，说一句类似"用 exam-distiller 帮我把这些资料提炼成考前精华"，然后把文件/网址一起给它即可。支持一次给多个来源。

### 适用范围

为数学、物理、数据结构等公式/算法密集的理工科课程设计，也兼容偏概念背诵类课程。

---

## License | 许可证

[MIT](./LICENSE). The contents under `examples/` are original demo materials and contain no copyrighted course content. Please do not commit copyrighted third-party course materials to a public repository.

`examples/` 下均为原创演示材料，不含受版权保护的真实课程资料；使用时请勿将他人受版权保护的课程资料提交到公开仓库。
