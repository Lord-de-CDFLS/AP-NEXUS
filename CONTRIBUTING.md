# Contributing to Polymathy (`Polymathy_APLiteracyCourse`)

感谢参与 **Polymathy**（成外国际部 Polymath 导向素质课程）的课程研发与维护。为保证课程的严谨学术标准与清晰迭代脉络，请遵循以下协作规范。

---

## 1. 核心架构原则：双轨解耦

本仓库严格区分两类资产，请勿在同一次大改中混杂修改，以便各自独立演进：

1. **研发路线图（`roadmap/`）**：定义课程的调研方法论（如 AP 课程“神经末梢 → 主干”黑箱法逆向工程）、阶段规划与筛选机制。
2. **课程内容体系（`curriculum/`）**：定义《10 Essential Skills》技能库、教学机制、项目过程模板与 GPA 评估细则。

---

## 2. 分支与 Pull Request 流程

1. 从 `main` 拉取语义化特性分支：
   * `feat/skill-xx-...`：新增或深化某一项 Essential Skill
   * `research/ap-...`：提交 AP 科目黑箱逆向调研记录
   * `docs/meeting-YYYY-MM-DD`：归档讨论纪要
   * `chore/infra-...`：维护仓库基础设施、模板或 CI
2. 提交信息（Commit Message）建议使用 Conventional Commits 风格，例如：
   * `feat(skills): draft skill 06 experimental design`
   * `research(ap): reverse-engineer AP Seminar QUEST framework`
   * `docs(meetings): archive 2026-12-23 kickoff session`
3. 发起 Pull Request，按 PR 模板勾选自检项，由另一位核心成员 Review 后合入 `main`。

---

## 3. 技能提案与量化评审规范

所有拟进入《10 Essential Skills》的候选技能，统一通过 GitHub Issue 模板 **[Skill Proposal]** 提交，并按以下规则评审：

* **双人独立打分**：满分 10 分（1–10 分制），由赵文章与王越分别独立评分。
* **综合评分计算**：采用 **1:1 等权平均分**。
* **入列准入校验**：
  1. **防局部优化**：不能沦为单一工具的操作教程；
  2. **可项目落地**：必须能融入阶段化小组项目并支撑客观的 GPA 评分（Rubric）；
  3. **元认知映射**：需明确其如何反哺顶层**元认知（Metacognition）**主干。

---

## 4. 文件与命名规范

* 全部文档使用 UTF-8 编码的 Markdown（`.md`），代码块标明语言。
* **会议纪要**：统一存放在 `docs/meetings/`，以 `YYYY-MM-DD-<topic>.md` 命名，正文中必须记录完整日期、参会人、决策结论与待办事项。
* **历史 5 单元批次方案（`curriculum/essential-skills/history/`）**：
  * 批次目录：`batch-<NN>-<YYYY-MM-DD>/`（如 `batch-01-2026-12-23/`），两位补零批次号 + 归档日期；
  * 批次索引：目录下统一使用 `README.md`（可复制 `BATCH_TEMPLATE.md`）；
  * 单单元卡片：`<UU>-<kebab-case-slug>.md`（如 `01-ai-literacy-and-society.md`），使用**全局累计两位编号**（`01–05`、`06–10`、`11–15`……），确保全库 ID 唯一、文件名全小写英文 `kebab-case`。
* **总控与模板文件**：使用 `UPPER_SNAKE_CASE.md`（如 `SKILLS_MATRIX_v1.md`、`BATCH_TEMPLATE.md`）。
* 原始录音文件（`.m4a`/`.mp3`/`.wav` 等）请勿提交至 Git 仓库（已在 `.gitignore` 屏蔽），仅提交结构化整理后的文本资产。
