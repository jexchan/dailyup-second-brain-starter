---
name: card-creator
description: >
  Create knowledge cards from user input. Automatically detects card type if
  not specified, then fills in the appropriate template and saves to
  04_Knowledge/00_Cards/. Use this whenever the user wants to create a
  knowledge card, note, or atomic piece of content for their knowledge
  base, even if they don't explicitly mention "cards" or "templates".
  Keywords: create card, new card, add note, save to cards, knowledge card,
  card from.
---

# Card Creator

> 根据用户输入创建原子化知识卡片，保存到 `04_Knowledge/00_Cards/` 目录

## 文件操作方式

- 默认直接读取和写入本地 Vault 文件；创建或修改卡片不要求用户额外调用 `@Obsidian` 插件，也不以 Obsidian 正在运行为前提。
- 重命名或移动已有笔记时，优先使用可用的 Obsidian CLI，以利用应用的内链更新机制；是否自动更新取决于 Obsidian 设置。CLI 不可用时，不要直接改名或移动后留下失效引用，应同时检查并更新受影响的链接。
- 涉及当前打开的笔记、应用命令或运行状态时，使用可用的 Obsidian 能力；使用 CLI 前先查看其技能说明与 `obsidian help`。
- 写入前检查同名文件及目标区块，保留已有正文、字段和人工关联，不覆盖整份已有卡片。写入后检查 YAML、内链、重复链接和实际差异；在 Git 仓库中运行 `git diff --check`，新建文件也需检查内容。

## 工作流程

### 0. 检查内容范围（原子化原则）

> **原子化原则**：一张卡片只讲一件事、一个观点、一个概念

在创建卡片前，先检查用户提供的内容是否符合原子化原则。

> 例外：`learning`（持续演化的主题学习过程卡）与 `ideabox`（灵感收集池）是原子化原则的明确例外，一个主题或一个池子集中记在一张卡里。

**需要拆分的信号**：
- 内容包含多个独立的观点或概念
- 有明显不同的主题（用"###"、"---"、分段标题分隔）
- 包含"另外"、"此外"、"再者"等连接多个话题的词
- 内容长度超过 300 字
- 一个主题下有多个并列的子观点

**拆分流程**：
1. 识别内容中的独立主题/观点
2. 为每个主题确定最合适的卡片类型
3. 询问用户确认拆分方案
4. 按确认后的方案创建多张卡片
5. 在卡片的 `related` 字段中建立关联

**示例**：
```
用户输入包含多个观点的内容
→ 识别为 3 个独立观点
→ 询问：这包含 3 个观点，建议拆分为 3 张观点卡片，是否同意？
→ 用户确认后创建 3 张卡片，并通过 related 字段关联
```

### 1. 确定卡片类型

**如果用户明确指定了类型**：直接使用指定的类型

**如果用户没有指定**：根据内容特征自动判断

| 类型 | 触发关键词/特征 |
|------|-----------------|
| `learning` | 主题学习、学习过程、开始学习某个主题、持续记录学习 |
| `book` | 书籍档案、整本书信息、豆瓣链接 |
| `book-note` | 提到"书"、书名、作者、章节、页码 |
| `movie` | 电影、纪录片、值得记录的剧集单季（作品档案：导演、年份、评分、金句时间点） |
| `quote` | 引用号、引号、"xx说"、名言、金句 |
| `insight` | 观点、想法、我认为、我的理解、领悟 |
| `counterintuitive` | 反常识、意外、没想到、相反、颠覆认知 |
| `paradox` | 悖论、矛盾、看似...其实... |
| `story` | 故事、例子、经历（偏叙事启发） |
| `case-study` | 案例研究、案例分析、案例复盘、Case Study、商业案例、实践案例、真实案例（结构化分析背景-行动-结果-启示，区别于叙事性 `story`） |
| `event` | 会议、历史节点、产品发布、项目里程碑、某年某月发生的关键事件 |
| `question` | 问题、疑问、困惑、思考、为什么 |
| `person` | 人物、作者、创始人、科学家 |
| `term` | 术语、概念、定义、什么意思 |
| `tool` | 工具、软件、App、开发工具、AI工具 |
| `oj` | Online Judge、OJ、在线评测、题库、刷题平台、算法训练平台、Kattis、Codeforces、AtCoder、洛谷、USACO、LeetCode |
| `opensource` | 开源项目、GitHub、Repo、库、框架 |
| `course` | 课程、学习视频、训练营、在线课、教程、讲师 |
| `mentalmodel` | 思维模型、心智模型、查理芒格、决策框架、第一性原理 |
| `resource` | 博客、YouTube、Newsletter、Podcast、网站、资源推荐 |
| `subscription` | 订阅、会员、SaaS、付费工具、ChatGPT、Cursor |
| `moc` | MOC、Map of Content、内容地图、索引笔记、主题导航、知识地图 |
| `ideabox` | 灵感池、灵感收集、想法暂存、随时记录产品/工具/内容想法、持续累积的想法清单 |
| `skill` | Agent Skill、技能、Claude Code Skill、自定义技能、技能集合（记录技能本体：触发场景/工作流/适用 harness/版本记录） |
| `prompt` | 提示词、Prompt、AI 指令、提示词模板 |

### 2. 收集/补全内容

根据卡片类型，提取用户提供的核心信息，并补全模板中必要的字段：

**必填字段**：
- `created`: 当前日期 (YYYY-MM-DD)
- `source`: 信息来源（必须提供）
- `type`: 卡片类型
- `card_type`: 具体类型

> ⚠️ **日期必须核对**：写入 `created` 或正文中的任何日期前，先执行 `date` 命令核对系统当前日期；不得凭记忆、对话上下文或已有卡片的日期推断。

**类型特有字段**：
- `book`: book, author, douban_url, cover
- `book-note`: book, author
- `movie`: title, director, year, genre, douban_url, my_rating
- `quote`: 引用内容、作者/出处
- `person`: 姓名、领域
- `event`: 事件名称、发生时间、地点、关键人物、领域
- `case-study`: 案例标题、来源、case_scope（personal/external）、evidence_level（primary/secondary/anecdotal）
- `tool`: 工具名称、类型、网址、定价、平台
- `oj`: OJ 名称、网址、语言、题目方向、难度范围、适合对象
- `opensource`: 项目名称、作者/组织、网址、语言、许可证、Stars
- `course`: 课程名称、讲师/机构、平台、难度级别、时长、价格
- `mentalmodel`: 模型名称、提出者、学科领域、来源
- `resource`: 资源名称、类型（博客/YouTube/Newsletter/Podcast/网站）、语言、更新频率
- `subscription`: 服务名称、套餐、价格、周期、续费日期
- `moc`: MOC 名称、类型（主题/项目/人物/概念/时间）、主题描述

**辅助补全**：
- 根据用户输入，补充模板中 `{{}}` 占位符的内容
- 保持用户的原话和表达风格
- 不确定的信息留空或用 `{{待补充}}` 标记

### 3. 生成内容主题标签

创建卡片前，必须读取 [`references/topic-tags.md`](references/topic-tags.md)，再生成 `tags` 字段。

#### 区分标签类型

- **结构标签**：表示知识库结构或卡片类型，例如 `card`、`insight`、`book-note`、`quote`。结构标签不计入内容主题标签上限。
- **内容主题标签**：描述卡片实际讨论的主题，例如 `learning-science`、`knowledge-management`、`deep-work`。标签参考文件只维护此类标签。

#### 内容主题标签规则

1. 只添加与卡片核心内容直接相关的主题标签，不使用仅描述卡片形式、来源或宽泛类别的标签。
2. 每张卡片默认添加 1–3 个内容主题标签，最多 3 个。
3. 内容信息不足、无法可靠判断主题时，可以不添加内容主题标签；不要猜测，并在创建结果中向用户说明。
4. 内容主题标签全部使用英文小写 `kebab-case`，必须匹配：
   ```regex
   ^[a-z][a-z0-9]*(?:-[a-z0-9]+)*$
   ```
5. 禁止空格、下划线、中文、连续连字符、首尾连字符和纯数字标签。
6. 写入 YAML `tags` 字段时不加 `#`；标签参考文件中的登记格式带 `#`。

#### 复用与新增流程

1. 从卡片内容提取 1–3 个最核心的主题概念。
2. 在 `references/topic-tags.md` 中查找可复用标签。
3. 统一近义表达、单复数和缩写，含义接近时优先复用已有标签，避免建立平行标签。
4. 只有现有标签不能准确表达卡片主题时，才创建新的英文 `kebab-case` 标签。
5. 创建新标签前，按上述正则再次验证格式，并检查参考文件中不存在同名或近义标签。
6. 卡片成功创建后，将每个新标签追加到 `references/topic-tags.md`，一行一个，格式为：
   ```text
   #tag-name — 简洁说明该标签适用的内容主题
   ```
7. 不要把结构标签或卡片类型标签写入标签参考文件；不要重复登记已有标签。

### 4. 生成文件名

格式：`{类型}_{卡片标题}.md`

- 类型使用小写，用连字符连接：`book-note`, `counterintuitive` 等
- 标题从用户输入中提取，或根据内容生成
- 去除特殊字符，保持简洁

**特殊规则：Skills 项目命名**

当创建名为 "Skills" 的项目时，使用格式：`opensource_Skills_{项目名}`

示例：
```
opensource_Skills_MinimalistEntrepreneur.md  # The Minimalist Entrepreneur
opensource_Skills_Principles.md              # 《原则》
opensource_Skills_Rails.md                   # Rails on Guides
```

**原因**：避免同名冲突（Skills 是常见的项目名），清晰标识具体项目

### 5. 查找相关卡片并建立双向链接

> 在创建新卡片前，检查已有卡片，建立知识网络

**查找相关卡片的依据**：
- 相同或相似的标签
- 相同的来源（如同一本书、同一个人）
- 内容中的关键词匹配
- 相同的主题或概念

**双向链接的建立方式**：

1. **读取已有卡片**：扫描 `04_Knowledge/00_Cards/` 目录下所有 `.md` 文件
2. **匹配相关卡片**：根据关键词、标签、内容匹配已有卡片
3. **新卡片的 related 字段**：只添加**一条**关联强度最高的卡片链接
4. **补充已有卡片的正文反向链接**：在新卡片创建后，保留相关卡片原有的 `related` 字段，在正文“关联卡片”区块添加指向新卡片的链接与简短关系说明；区块不存在时新建，链接已存在时不重复添加。不要为建立双向关联覆盖原有 `related`，也不要把它扩展成多条链接。

**frontmatter 中的 related 字段格式**：
```yaml
related: "[[insight_最相关的卡片]]"
```

**正文中"关联卡片"部分格式**：
```markdown
## 关联卡片
- [[insight_相关卡片]] — 简短说明
- [[quote_另一张卡片]] — 简短说明
```

**规则说明**：
- **frontmatter related**：只放一条链接，选关联强度最高的
- **正文关联卡片**：放所有相关卡片，每条附带简短说明
- 这样做的好处：frontmatter 简洁，正文完整

**示例**：
```
新卡片：insight_数量优于质量
已有卡片：insight_写作是思考过程、insight_刻意练习的适用边界

→ frontmatter related: [[insight_写作是思考过程]]  (只放最相关的一条)
→ 正文关联卡片：
  - [[insight_写作是思考过程]] — 数量带来质量突破
  - [[insight_刻意练习的适用边界]] — 质量与数量的关系
```

**注意事项**：
- 只创建真正有意义的关联，避免过度链接
- 正文关联数量建议控制在 3-5 个以内
- 如果相关卡片超过 10 个，考虑是否过于宽泛

### 6. 去除 AI 写作痕迹

完成卡片草稿后、写入文件前，必须读取并应用 `unslop` 技能，对卡片中的自然语言进行一次清理。

**处理范围**：
- 优化正文、摘要、观点说明和关联卡片说明
- 保留用户原有语气，不把内容统一改成固定风格
- 删除空话、套话、机械排比、过度结构化表达和常见 AI 用语

**不得修改**：
- YAML frontmatter 的字段名、字段值含义和格式
- 用户原话、直接引用和代码
- 事实、数据、来源和日期
- Obsidian 内链、标签及文件名
- 模板要求的固定结构

清理后进行一次自检："这张卡片里还有哪些表达一眼像 AI 生成？" 修正明显问题后再写入文件。若语言清理与事实准确性或原文保真冲突，以准确性和原文保真为先。

### 7. 创建文件

- 读取对应的模板文件：`04_Knowledge/00_Cards/.templates/{类型}_Card.md`
- 替换模板中的占位符
- 按“生成内容主题标签”的规则生成并校验 `tags` 字段
- 将文件写入 `04_Knowledge/00_Cards/` 目录
- 卡片成功创建后，把本次使用的全新内容主题标签追加到 `references/topic-tags.md`
- 告知用户文件已创建的路径

## 模板文件位置

> 所有卡片模板统一存放在 `04_Knowledge/00_Cards/.templates/` 目录

```
04_Knowledge/00_Cards/.templates/
├── Book_Card.md
├── Learning_Card.md
├── Book_Note_Card.md
├── Insight_Card.md
├── Quote_Card.md
├── Counterintuitive_Card.md
├── Paradox_Card.md
├── Story_Card.md
├── Case_Study_Card.md
├── Event_Card.md
├── Question_Card.md
├── Person_Card.md
├── Term_Card.md
├── Tool_Card.md
├── OJ_Card.md
├── Opensource_Card.md
├── Course_Card.md
├── Mental_Model_Card.md
├── Resource_Card.md
├── Subscription_Card.md
├── MOC_Card.md
├── Ideabox_Card.md
├── Movie_Card.md
├── Skill_Card.md
├── Checklist_Card.md
├── Tip_Card.md
├── Tech_Stack_Card.md
├── Atomic_Habit_Card.md
└── Prompt_Card.md
```

## 使用示例

**用户明确指定类型**：
```
创建一个观点卡片：数量优于质量
```

**用户不指定类型**：
```
从《原则》这本书中学到一个观点：痛苦+反思=进步
```
→ 自动识别为 `book-note` 类型

**金句识别**：
```
马斯克说过一句话让我印象深刻："数量自有质量的品味"
```
→ 自动识别为 `quote` 类型

**资源卡片识别**：
```
推荐一个很棒的博客：Paul Graham's Essays
```
→ 自动识别为 `resource` 类型

**OJ 卡片识别**：
```
记录一个 OJ：Kattis
把 Codeforces 做成题库卡片
洛谷是国内 OI 训练常用平台
推荐一个算法训练平台 AtCoder
```
→ 自动识别为 `oj` 类型

**事件卡片识别**：
```
达特茅斯会议是人工智能史上的关键事件
记录一下 1956 年 AI 元年这件事
把 WWDC 2024 这次发布会做成卡片
```
→ 自动识别为 `event` 类型

**课程卡片识别**：
```
推荐一门很棒的课程：Andrej Karpathy 的 Neural Networks: Zero to Hero
```
→ 自动识别为 `course` 类型

**思维模型卡片识别**：
```
查理芒格提到一个思维模型叫"逆向思维"
```
→ 自动识别为 `mentalmodel` 类型

**MOC 卡片识别**：
```
创建一个学习科学的 MOC
帮我做一个关于编程的知识地图
整理一下关于查理芒格的所有内容，做成 MOC
```
→ 自动识别为 `moc` 类型

**灵感池识别**：
```
帮我建一张卡片，随时记录产品想法
创建一个地方集中放工具灵感
把零散的产品点子收在一个池子里
```
→ 自动识别为 `ideabox` 类型

**技能识别**：
```
Impeccable 是面向 AI harness 的前端设计 skill
我做的口喷稿转初稿 skill 记录一下
Matt Pocock 的那组 Claude Code skills 很值得研究
```
→ 自动识别为 `skill` 类型

## YAML 引号规则

> 为确保 frontmatter 属性能被正确解析，包含特殊字符的值必须加双引号

### 需要加双引号的情况

| 字段 | 触发条件 | 示例 |
|------|----------|------|
| `book` | 中文书名 | `book: "认知天性"` |
| `author` | 包含 `[]` `（）` `、` | `author: "[美] Charles Petzold"` |
| `source` | 包含 `:` `,` `()` `中文` | `source: "Sweller, J. (1988)"` |
| `cover` | 包含 `[[ ]]` | `cover: "[[book.png]]"` |
| `douban_url` | URL（可选加引号） | `douban_url: "https://..."` |

### 不需要引号的情况

```yaml
tags: [card, book]              # 列表
created: 2026-04-11             # 纯数字/日期
related: []                     # 列表
```

### 示例对比

```yaml
# ❌ 错误 - 可能解析失败
book: 认知天性
author: [美] Peter C. Brown
source: Sweller, J. (1988). Title.

# ✅ 正确 - 加双引号
book: "认知天性"
author: "[美] Peter C. Brown"
source: "Sweller, J. (1988). Title."
```

## 注意事项

1. **原子化原则**：一张卡片只讲一件事，多观点内容必须拆分
2. **来源信息**：`source` 字段是必需的，如果用户没有提供，需要询问
3. **文件冲突**：如果同名文件已存在，询问用户是否覆盖
4. **内容保留**：尽量保留用户的原话，不要过度改写
5. **占位符处理**：用户没有提供的信息，用 `{{待补充}}` 标记
6. **related 字段规则**（重要）：
   - **frontmatter related**：只放**一条**链接，选关联强度最高的
   - **正文 关联卡片**：放所有相关卡片，每条附带简短说明
   - 这样做的好处：frontmatter 简洁，正文完整
7. **卡片关联**：
   - 拆分后的卡片通过 `related` 字段建立关联
   - **双向链接**：新卡片链接相关旧卡片，同时在旧卡片正文“关联卡片”区块补充反向链接；保留旧卡片原有的 `related` 字段和人工关联，避免重复链接
   - 链接格式使用 wikilink：`[[卡片文件名]]`
8. **关联数量**：建议控制在 3-5 个以内，避免过度链接
9. **MOC 特殊规则**：
   - MOC 是"内容地图"，不是知识单元，用于组织和导航其他卡片
   - MOC 命名格式：`moc_{主题名}.md`（如 `moc_学习科学.md`）
   - MOC 的 `source` 字段可以留空或填写"自己整理"
   - MOC 主要内容是 wikilink 列表，不需要大量正文
10. **主题学习过程卡特殊规则**：
   - `learning` 卡是原子化原则的明确例外，用一张持续更新的卡片记录一个学习主题
   - 命名格式：`learning_{主题名}.md`（如 `learning_Pi_Agent.md`）
   - 内容包括学习目标、待解问题、材料链接、当前理解、学习记录、实践验证与沉淀成果
   - 学习材料保留在原有资料位置，`learning` 卡只链接材料并记录自己的理解
   - 学习中形成的稳定知识，再沉淀为 `term_`、`insight_`、`checklist_`、`tutorial` 或 `moc_`
11. **内容主题标签**：
   - 创建卡片前必须读取 `references/topic-tags.md`
   - 默认添加 1–3 个、最多 3 个内容主题标签
   - 全部使用英文小写 `kebab-case`，优先复用已有标签
   - 新标签在卡片成功创建后自动登记到参考文件
12. **灵感池卡（`ideabox`）特殊规则**：
   - 用于持续累积的想法收集，跨项目、跨主题，是原子化原则的例外
   - 命名格式：`ideabox_{池子名称}.md`（如 `ideabox_一些新产品和工具的灵感.md`）
   - 必填字段：`created`、`source`、`status`（收集中/已归档）
   - 核心结构：使用规则、状态标记（🌱 原始 / 🔍 验证中 / 🚀 已转出 / 🗄 搁置）、灵感清单、已转出、整理节奏
   - 灵感清单每条带日期与状态标记，新的写在最上面，不要求措辞完整
   - 想法成熟后转出为 `insight_`、`tool_`、`question_` 或项目 `Project.md`，并在「已转出」留下记录
   - 模板：`.templates/Ideabox_Card.md`
