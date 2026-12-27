# 降低英文 AI 率 (`lower-english-ai-rate`)

> 🌐 **语言 / Languages**: **简体中文** | [English](./docs/i18n/README.en.md) | [日本語](./docs/i18n/README.ja.md) | [한국어](./docs/i18n/README.ko.md)

一个用于检查和改写英文文章、随笔论文（Essays）、脚本、邮件、简报（Newsletters）等文本的 **Codex Skill**。它着重处理空泛内容、机械句式、过度整齐的排版结构与缺少个人判断等问题，同时严格保留原意、客观事实、引文、专业术语和适合场景的文体。

> [!NOTE]
> “AI 率”是方便识别用途的名称；**本 Skill 不计算或捏造 AI 生成概率百分比，不认为检测器结果等同于作者身份，也不保证通过任何第三方 AI 检测器。**

---

## 核心特性

- **三种灵活工作模式**：
  - **仅诊断模式（只查不改）**：结合原文具体例句指出“AI 腔”来源，提供有据可依的审阅诊断，不直接改写正文。
  - **改写润色模式**：按修复优先级清理冗余套话、拆解机械句式并重塑自然节奏，保留核心论点与受众语体。
  - **锁定原文建议模式**：当原文措辞不可直接改动（如定稿脚本、固定引文等）时，完整保留原文并单独列出可执行的修改建议。
- **七层“去 AI 腔”诊断与修复框架**：内置深度英文写作指南 [*How to Stop Writing Like an AI: A Practical Guide*](references/article-en-dsv-v2.md)，突破过时的“禁用词表”思维，按投入产出比从 30 秒可清的表面残留一路深入到句法结构、作者声音与具体事实支撑。
- **严格的事实与文体护栏**：
  - **零事实编造**：绝不凭空捏造数据、人名、案例或引文；凡缺乏事实支撑的空泛论断，统一显式标记为 `[NEEDS: ...]`。
  - **保护专业表达**：完整保留领域专业术语（如统计学中的 *robust statistics*、安全领域的 *attack surface landscape*）、必要的正式语体、引文出处与功能性列表。
  - **拒绝“伪人类”伎俩**：绝不通过故意添加拼写错误、编造虚假个人轶事或刻板的长短句机械交替来伪装人类写作。

---

## 七层诊断与修复优先级框架

大多数人把精力花在逐词替换（L1）上，但只要模板化句法与空洞内容还在，“AI 味”就不会消失。本 Skill 按**修复投入产出比（优先级从第 1 步到第 7 步）**依次处理：

| 修复顺序 | 层级 | 一句话诊断 | 修复成本 | 本 Skill 的处理策略 |
| :---: | :--- | :--- | :---: | :--- |
| **第 1 步** | **L7 残留痕迹 (Residue)** | 本不该出现在成稿中的对话痕迹 | **最低** | 第一时间清理聊天客套话、提示词残留与多余的过渡寒暄。 |
| **第 2 步** | **L6 过度排版 (Formatting)** | 视觉上过度结构化 | 低 | 削减泛滥的小标题、机械的项目符号与装饰性分隔线，仅保留真正起作用的功能性列表。 |
| **第 3 步** | **L1 机器指纹词 (Vocabulary)** | 带有明显模型指纹的高频套话 | 低 | 用平实自然的词汇替换 Tier 1 必换词（`delve into`、`utilize`、`tapestry`、`testament` 等），打散段落内扎堆的 Tier 2 词（`robust`、`seamless`、`pivotal` 等），直接删去 Tier 3 零信息废话（`It's worth noting that…` 等）；拒绝同义词词典式机械替换，严格保留专业术语。 |
| **第 4 步** | **L2 模板句法 (Syntax)** | 套用固定模具拼出的句子 | 中等 | 拆解英文中最典型的否定排比（*"It isn't just X, it's Y"*）、句尾悬垂 `-ing` 分词拔高从句（*"…, highlighting its importance"*）、机械三连排比（Rule of three）、伪跨度范围（*"From X to Y"*）以及臃肿的被动语态与名词化。 |
| **第 5 步** | **L3 机械结构 (Structure)** | 段落骨架千篇一律 | 中高 | 打破高度对称、套路化的段落推进模具，让段落结构服务于真实论证逻辑。 |
| **第 6 步** | **L5 作者声音 (Voice)** | 文字背后看不到具体的人 | 高 | 根据目标读者与体裁恢复清晰的作者视角、分寸感与真实判断。 |
| **第 7 步** | **L4 空泛内容 (Content)** | 通篇缺乏落地的具体细节 | **最高（最关键）** | 用用户提供的具体名称、案例、机制、后果或明确判断替换空洞断言；缺失证据处标注 `[NEEDS: ...]`。 |

---

## 安装

把本仓库作为 Codex Skill 安装，或将仓库目录克隆/复制到 `~/.codex/skills/lower-english-ai-rate/`：

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/zhenghuiyu06/lower-english-ai-rate.git ~/.codex/skills/lower-english-ai-rate
```

入口文件是 [`SKILL.md`](SKILL.md)，完整的英文七层框架参考指南保存在 [`references/article-en-dsv-v2.md`](references/article-en-dsv-v2.md)。

---

## 使用示例

安装完成后，可在 Codex 中直接通过中文或英文自然语言指令调用：

- **仅诊断问题（不改写原文）**
  - “用降低英文ai率检查这段英文，只指出问题，不改写。”
  - `"Use lower-english-ai-rate to review this English draft—only point out the issues with examples, do not rewrite."`
- **改写润色（保留事实与引文）**
  - “用降低英文ai率改写这篇英文文章，保留事实和引文。”
  - `"Use lower-english-ai-rate to revise this English article while preserving all facts, technical terms, and quotes."`
- **原文锁定（仅列出修改建议）**
  - “这份英文视频脚本不能改动原文，请列出修改建议。”
  - `"The wording of this English video script is locked—please list specific revision suggestions separately."`

> [!TIP]
> 提问时附上文章的**目标读者**、**体裁场景**（如学术评论、产品博客、视频口播稿、商务邮件）以及**必须保留的专有名词或引文**，能让改写结果一次到位。

---

## 目录结构

```text
lower-english-ai-rate/
├── README.md                        # 简体中文主文档
├── SKILL.md                         # Codex Skill 入口定义、工作流与边界规范
├── references/
│   └── article-en-dsv-v2.md         # 英文深度指南《How to Stop Writing Like an AI: A Practical Guide》
└── docs/
    └── i18n/
        ├── README.en.md             # 英文文档 (English)
        ├── README.ja.md             # 日文文档 (日本語)
        └── README.ko.md             # 韩文文档 (한국어)
```

---

## 限制与说明

- **关于 AI 检测器**：本 Skill 不会输出任何虚构的“AI 百分比”，不会暗示检测器分数能够认定真实作者身份，也不承诺降低检测器分数。若用户附带了检测器结果，本 Skill 仅将其视作一项辅助文体反馈，并简要说明检测器的不确定性。
- **关于参考文章核实**：本仓库中的参考文章（[`references/article-en-dsv-v2.md`](references/article-en-dsv-v2.md)）是用户提供的原稿；其中的研究、数据和外部链接应在正式引用前自行核实。
