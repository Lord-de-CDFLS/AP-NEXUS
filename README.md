# Polymathy

**Polymath-Oriented Course for CDFLS International Department (AP Program)**  
成外国际部 AP 体系 **Polymathy**（通才导向）项目制素质课程研发仓库（`Lord-de-CDFLS/Polymathy_APLiteracyCourse`）

> 面向 **AI 时代** 与 **元认知（Metacognition）** 能力重塑，由成外国际部学生主导发起、校方指导落地的硬核项目制素质课程体系。

---

## 课程定位与核心团队

| 维度 | 设定 |
| :--- | :--- |
| **开课院系与对象** | 成都外国语学校（成外）国际部 AP 体系 **高一、高二** 学生 |
| **课程属性与考核** | 素质选修课程，**无 AP 统考**；采用 **Project-Based（项目制）**，**有明确结课评分与学分，计入 GPA** |
| **准入机制** | 不设面试，采用**宣介期高强度预期管理（自筛选）**——明确告知高任务强度与严肃学术标准，营造类比北京顶尖学术共同体的浓厚氛围 |
| **学生研发团队** | **赵文章**（课程发起人，Lemma AI 创始人）· **王越**（课程 Partner） |
| **校方项目负责老师** | **黄老师**（项目总负责人，成外国际部 AP / A-Level 负责人，负责最终立项与落地决策）· **熊老师**（项目负责老师与最初倡议人，因高度欣赏赵文章与王越，率先提出“由学生开创课程”的构想并推动项目启动） |
| **核心愿景** | 立足 AI 时代，缩小地域信息与能力差，以 **10 Essential Skills** 夯实底座，以 **元认知** 贯穿树干，培养具备跨学科思辨与落地能力的 **Polymath（通才）** |

---

## 体系架构

> 在整体架构上，**Polymathy 与 AP 鼎石（AP Capstone）很像**，均以阶段化的探究项目、过程反思档案与严谨学术表达驱动高阶能力训练；在此基础上，Polymathy 立足 AI 时代与通才培养，构建了独立的技能底座与元认知闭环。

```mermaid
flowchart TB
    subgraph Foundation["底层输入：10 Essential Skills（AI 时代核心底座）"]
        S1["AI 原理与社会影响"]
        S2["信息源甄别<br/>Credibility Pyramid"]
        S3["结构化论文写作<br/>取舍与互评"]
        S4["广义审美与感受力"]
        S5["历史/元研究方法"]
        S6["Skills 06–10<br/>（研发中）"]
    end

    subgraph Engine["执行引擎：阶段化项目制（Staged Project）"]
        P0["前两周弹性导入<br/>摸底 + 人物画像"]
        P1["Stage 1–2 · Seminar 协作与开题<br/>刻意良性摩擦小组 · 调研与互评"]
        P2["Stage 3–4 · 深度执行与答辩<br/>开题 IPF · 过程反思 PREP · 结构化成果与答辩"]
        P0 --> P1 --> P2
    end

    subgraph FinalLoop["顶层树干与收官闭环"]
        M["元认知（Metacognition）理论单元<br/>培养 Polymath（通才）"]
    end

    Foundation --> Engine --> FinalLoop
```

详细课程架构请参阅：[curriculum/OVERVIEW.md](curriculum/OVERVIEW.md)

---

## 仓库导航（双轨解耦结构）

> 遵照核心研发约定，**研发路线图（`roadmap/`）** 与 **课程内容规划（`curriculum/`）** 完全分离，便于各自独立迭代。

| 目录 / 文件 | 用途说明 |
| :--- | :--- |
| [roadmap/ROADMAP.md](roadmap/ROADMAP.md) | **研发路线图（独立优化）**：零准备头脑风暴 → AP 课程“神经末梢→主干”黑箱逆向工程 + AI 视野拓展 → 定稿 |
| [curriculum/OVERVIEW.md](curriculum/OVERVIEW.md) | **课程总纲**：Polymathy 项目缘起、核心结构蓝图与教学原则 |
| [curriculum/essential-skills/SKILLS_MATRIX_v1.md](curriculum/essential-skills/SKILLS_MATRIX_v1.md) | **候选单元总池与终极名单**：汇总全部历史批次并用于最终筛选定稿 |
| [curriculum/essential-skills/history/](curriculum/essential-skills/history/README.md) | **5 单元历史方案归档库**：按 `batch-<NN>-<YYYY-MM-DD>/` 存放每组 5 个候选单元 |
| [curriculum/pedagogy/](curriculum/pedagogy/onboarding-and-grouping.md) | **教学与评估机制**：前两周人物画像、刻意“良性摩擦”分组、阶段化项目与 GPA Rubric 框架 |
| [curriculum/templates/](curriculum/templates/inquiry-proposal-form.md) | **项目过程模板库**：开题提案（IPF）、过程与元认知反思档案（PREP）、小组取舍互评表 |
| [research/ap-reverse-engineering/](research/ap-reverse-engineering/README.md) | **阶段 2 调研基地**：AP 全科黑箱法（逆向工程）方法指南与科目追踪索引 |
| [syllabus/course-pitch-draft.md](syllabus/course-pitch-draft.md) | **课程宣介与自筛选文案初稿**：高强度学术定位宣讲框架 |
| [docs/meetings/](docs/meetings/2026-12-23-kickoff-and-skills-v1.md) | **会议纪要归档**：按日期记录的研发决策日志 |

---

## 当前研发进度

- [x] **2026-12-23** 完成课程顶层定位、方向收敛（10 Essential Skills + 元认知收官）与分组机制确立
- [x] **2026-12-23** 搭建仓库基础设施与标准化项目过程模板体系
- [x] **2026-12-23** 完成第一、二组 5 单元归档（`batch-01` 单元 `01–05`、`batch-02` 单元 `06–10`），启用 `history/` 分批筛选机制
- [ ] 持续扩充 **历史批次**（`batch-03` 起，每 5 个单元一组）并结合 AP 黑箱逆向工程 + AI Scope 拓展
- [ ] 从 `history/` 多批候选方案中筛选锁定**终极名单**
- [ ] 定稿学期大纲、GPA Rubric 评分细则与课程宣介材料，提交熊老师与黄老师审核

---

## 参与协作

请先阅读 [CONTRIBUTING.md](CONTRIBUTING.md) 与 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)，使用 GitHub Issues 提交新的技能提案（`Skill Proposal`）或 AP 科目逆向剖析报告（`AP Reverse Engineering`）。
