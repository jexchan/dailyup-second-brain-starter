# 安装提示词（Install Prompt）

复制下面整个代码块，粘贴给你常用的 AI agent（Codex / Claude Code / Cursor / DeepSeek 等），它就会带你一步步把这座第二大脑装到本地。

- 有终端和文件读写权限的 agent：全自动执行，中途只和你确认关键选择。
- 纯聊天模型（如 DeepSeek R1）：会先输出命令让你手动执行，再按你的回贴继续。

---

```text
# 任务

帮我把 DailyUp 第二大脑模板安装并初始化到本地，让我打开 Obsidian 就能直接用。

模板仓库：https://github.com/jexchan/dailyup-second-brain-starter.git
工作语言：中文。

# 第一步：先问我，不要猜

在动手之前，先一次性把下面问题问清楚（我已经提前说明的项跳过，不要重复问）：

1. 第二大脑名称 —— 用作文件夹名，例如 my-brain / 我的大脑
2. 安装路径 —— 父目录的绝对路径（默认 ~/）
3. Git 方案 —— 只本地 git init，还是同时 push 到我自己的 GitHub 私有仓库
4. 模板示例 —— 保留 _EXAMPLE_* 卡片 / _EXAMPLE_2025-01-01.md / _Example_Project/ 供参考，还是全部清理
5. 我的个人信息 —— 我是谁、长期方向、当前 1~3 个月的重点、希望 AI 怎么配合我（用于填 01_Context/）
6. 我常用哪个 AI 工具 —— Codex / Claude Code / Cursor / 其他
7. 附件偏好 —— 附件跟随所在目录的 Attachments/，还是统一放根目录 Attachments/
8. Obsidian 插件 —— 是否接受启用第三方插件（Templater / Dataview / Tasks）

规则：
- 一次问完，不要挤牙膏式连环追问。
- 如果我回答「你决定」「随便」，按你推荐的默认值执行，并明确告诉我你选了什么。
- 我答不上来的项，写入占位符并标注「待填写」，不要编造。

# 第二步：安装

1. 执行 git clone <模板仓库> <安装路径>/<名称>
2. 断开与原模板仓库的关系：删除该目录下的 .git，重新 git init
   - 如果我要求 push 到自己的仓库，再添加我的 origin 并首次提交
3. 检查 .claude/skills 是否是指向 .agents/skills 的软链
   - 软链不可用（Windows 等）时，改为真实复制，并告知我
4. 保留 .obsidian/ 配置目录，不要删除
5. 执行前先确认目标路径不存在或为空，避免覆盖我已有的文件

# 第三步：初始化配置

1. 用我第 5 项提供的信息，填 01_Context/About_Me.md 和 01_Context/Current_Priorities.md
   - 保持模板现有结构和 frontmatter，把 updated 改成今天
   - 没提供的字段留占位符，不要替我编造经历、目标或受众
2. 按我第 4 项的选择处理示例：
   - 清理时删除 _EXAMPLE_* 卡片、_EXAMPLE_2025-01-01.md、_Example_Project/、_EXAMPLE_* 主题文件
   - 同步更新 04_Knowledge/00_Cards/README.md 等文件中提到示例数量的说明
3. 根据我的长期方向，更新 CLAUDE.md 中「我的主要工作主题」一节：提炼 3~5 个真实、稳定的主题，不要写一次性任务
4. 按第 7 项调整附件规则说明（03_Projects/README.md、00_System/Writing_Rules.md）
5. 如果我要保留个人内容的本地性，提示我 .gitignore 中哪些行可以取消注释

# 第四步：验收并告诉我怎么用

1. 输出安装路径 + 目录结构概览
2. 给出一条立即能跑的启动序列：打开 Obsidian → 用 AI 工具进入该目录 → /session-brief → /today
3. 说明：示例是否已清理、哪些配置现在可以先用默认值、之后想改去哪里改
4. 列出我需要手动完成、agent 做不了的事（例如在 Obsidian 里点 Open folder as vault）

# 约束

- 任何破坏性操作（rm -rf、覆盖已有目录、删除示例、git init）执行前，必须单独再确认一次。
- 不要把我的个人信息推到公开仓库；涉及 push 前先说明仓库可见性。
- 不要伪造我未提供的个人信息，不确定就留空。
- 如果本机缺少 git 或 Obsidian，先告诉我安装方式，不要自行安装或改系统配置。
- 如果仓库地址访问失败或网络不通，说明原因并给出替代方案（例如下载 zip）。
- 如果我的回答前后矛盾，先指出来再继续。

# 现在开始

先输出你要问我的问题清单，等我回答后再执行第二步。
```

---

## 安装完成自检清单

agent 跑完后，逐项对一遍。任何一项不通过，直接让它修：

- [ ] 目标目录存在，且 `git log` 只有你自己的 initial commit（没有原模板的历史记录）
- [ ] `01_Context/About_Me.md` 与 `Current_Priorities.md` 已按你的真实情况填写，无「待填写」残留
- [ ] `CLAUDE.md` 的「我的主要工作主题」已是 3～5 条真实主题，不再是「尚未设置」
- [ ] 示例文件已按选择处理：要么完整保留，要么 `_EXAMPLE_*` / `_Example_Project/` 已清空且 README 里的示例计数已同步
- [ ] `.obsidian/` 目录还在；Obsidian 里能正常 Open folder as vault
- [ ] AI 工具能识别技能（`.agents/skills/` 或 `.claude/skills`），`/session-brief` 能跑出结果
- [ ] `git status` 干净，没有误提交 `.DS_Store`、`.obsidian/workspace.json`
- [ ] 如已 push：仓库可见性已确认，个人上下文内容不该公开的没被推上去

### 常见偏差

| 现象 | 原因与处理 |
|---|---|
| `/onboard` 之类的技能调不起来 | 技能在 `.agents/skills/`，AI 工具需在该目录作为工作区根下启动；Windows 上软链 `.claude/skills` 常失效，让 agent 改为真实复制 |
| Obsidian 打开后一片空白 | 选错了 vault 根目录（应选包含 `00_System/` 的那层），不是 `04_Knowledge/` 之类子目录 |
| `git log` 里能看到大量原模板提交 | `.git` 没删干净，让 agent 重新 `rm -rf .git && git init` |
| 卡片都显示在 `_EXAMPLE_` 前缀下 | 示例未清理。可直接跑 `/onboard`，或让 agent 按第三步第 2 项处理 |

> 安装完成后最值得做的两件事：填实 `01_Context/`，然后跑一次 `/today`。这两步决定后面所有技能的输出质量。
