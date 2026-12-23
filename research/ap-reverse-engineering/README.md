# AP 课程黑箱法（逆向工程）调研方法指南

> 对应 [ROADMAP.md](../../roadmap/ROADMAP.md) **阶段 2 · 路径 A**。

---

## 核心哲学：从“神经末梢”逆向反推“主干”

传统课程调研容易陷入“横向罗列知识点”的陷阱，最后把素质课变成学科补习班。**Polymathy** 采用**黑箱法（Reverse Engineering）**：

```mermaid
flowchart RL
    subgraph Endings["可观测的神经末梢（各门 AP 课程）"]
        A1["AP Seminar<br/>IRR / IWA / TMP"]
        A2["AP Research<br/>IPF / PREP / Paper / POD"]
        A3["AP History<br/>DBQ / LEQ / 史料分析"]
        A4["AP STEM / CS<br/>FRQ / 实验设计 / 抽象建模"]
    end

    subgraph BlackBox["黑箱逆向工程（剥离表层学科知识）"]
        B["追问：真正决定高分与深度理解的<br/>跨学科底层思维动作是什么？"]
    end

    subgraph Trunk["底层能力主干（反哺 Polymathy）"]
        T["10 Essential Skills<br/>+<br/>元认知（Metacognition）树干"]
    end

    Endings --> BlackBox --> Trunk
```

---

## 单科逆向剖析四步操作法

在调研每一门 AP 课程（建议使用 GitHub Issue 模板 `AP Reverse Engineering` 记录，成熟后沉淀为本目录下的独立 `.md` 报告）时，统一执行以下四步：

1. **收集黑箱输入/输出样本**：查阅 College Board 官方 CED（Course and Exam Description）、Scoring Guidelines、历年真题 FRQ/DBQ/PT 评分细则及高分范本。
2. **剥离学科表层记忆**：划掉“需要死记硬背的专有名词、公式与年代”，只保留**认知操作动词**（如：*Synthesize、Evaluate Credibility、Design Control Variable、Justify Trade-off、Contextualize*）。
3. **抽取底层主干技能**：将高频跨学科动作抽象为可迁移的通用技能（Trunk Skills）。
4. **回映 Polymathy 技能库**：
   * 若已被现有 Skill 01–05 覆盖 → 标注联动点，补充真实 AP 案例；
   * 若尚未覆盖且跨科高频出现 → 作为强候选技能补齐 **Skills 06–10**。

---

## 调研进度入口

请前往 [ap-subjects-index.md](ap-subjects-index.md) 查看与更新各门 AP 科目的逆向调研状态。
