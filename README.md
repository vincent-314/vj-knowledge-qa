# 知识问答骨架重构（vj-knowledge-qa）

把一整块确定的知识（教材、专业书、课程大纲、技术文档、论文合集、工作笔记或完整学科模块）逆向编译为**“一阶→二阶→三阶”问题骨架驱动的“问题+条件化答案”学习体系**。

遵循 [Agent Skills](https://agentskills.io/specification) 开放格式，Claude Code、Antigravity、Codex、Cursor、GitHub Copilot、Gemini CLI、OpenCode、Trae、CodeBuddy 等 agent 均可直接使用。本仓库根目录就是技能目录，零外部依赖，单仓完整自包含。

## 核心思路

教材展示的是整理后的“答案陈列馆”，隐藏了逼出这些概念的原始问题。本技能把整块知识逆向编译回它的生成链：

> **现实约束与矛盾 → 绕不开的核心问题 → 不同条件下的解法空间 → 失效边界与反例 → 随时代演化的新答案**

- **黑箱定位（一阶）**：逼出总母问题 `Q0`、核心张力 `T1/T2` 与能力边界，避免滑向空泛大哲学；
- **六维挂槽（二阶）**：用“表示与度量、核心机制、权衡与流派、失效与反例、易变层、外部接口”六维扫描原材料并归并降维；
- **分形下钻（三阶）**：用“为什么难 → 有哪些解法 → 代价是什么”展开至**决策颗粒度**即停，把查字典级细节剥离到索引区；
- **答案条件化**：每个核心答案按“痛感锚点 + 本质机制 + 生效条件与切换路线 + 保质期标注”写成活映射；
- **三项压力测试**：去术语测试、反向挂载测试、未来变体测试，不通过则回炉修正。

## 安装

推荐用 skills CLI，它会自动放进各 agent 的技能目录：

```bash
npx skills add vincent-314/vj-knowledge-qa -g
```

以后更新：`npx skills update vj-knowledge-qa -g`。

手动安装：把本仓库克隆到对应 agent 的全局技能目录下，文件夹名保持为 `vj-knowledge-qa`。例如：

```bash
git clone https://github.com/vincent-314/vj-knowledge-qa.git ~/.agents/skills/vj-knowledge-qa
```

| Agent | 全局技能目录 |
|---|---|
| Claude Code | `~/.claude/skills/` |
| Antigravity | `~/.gemini/config/skills/`（及 `~/.gemini/antigravity/skills/`） |
| Codex、Cursor、GitHub Copilot、Cline、Warp、Zed | `~/.agents/skills/` |
| Gemini CLI | `~/.gemini/skills/` |
| OpenCode | `~/.config/opencode/skills/` |
| Trae | `~/.trae/skills/` |
| CodeBuddy | `~/.codebuddy/skills/` |

## 四种模式

| 模式 | 怎么说 | 得到什么 |
|---|---|---|
| **完整重构**（默认） | 提供一份材料或确定知识主题，让其重构为问答体系 | 第 0–5 步完整输出：一阶原点与张力、二阶六维承重骨架、三阶条件化活答案、剥离层与三项压力测试报告 |
| **纯骨架速览** | “只给问题骨架 / 先画问题地图” | 只输出一二三阶问题树和压力测试自检，确认骨架后再逐块展开 |
| **增量挂载** | “把这份新资料/新技术挂进已有骨架” | 定位既有二阶/三阶槽位，新增或更新条件化答案分支，检验骨架稳定性 |
| **分形展开** | “继续展开 Q2.1 / 往下拆这一支” | 沿既有编号往下拆解，直到触发决策颗粒度停止线 |

## 调用方式

- **自然语言触发**：直接说“把这本书/这份资料/这块知识重构为问题骨架和答案”“做成一阶二阶三阶问答”“用第一性原理问题拆解这套知识”。
- **点名调用**：Antigravity / Claude Code 中输入 `/vj-knowledge-qa`；Codex 中输入 `$vj-knowledge-qa`。

## 文件

| 文件 | 内容 |
|---|---|
| `SKILL.md` | 主流程：四种模式、五步编译工作流、硬约束与标准输出结构 |
| `references/concepts-and-checklist.md` | 认知原理、六维扫槽提问库、假问题反模式对照表、三项压力测试细则 |
| `references/example-financial-statements.md` | 端到端完整示范：将“企业财务报表（三大表）”重构为问题骨架问答体系 |
| `agents/openai.yaml` | Codex / ChatGPT 中显示的名称、简介与默认提示 |

## 版本

| 版本 | 日期 | 变更 |
|---|---|---|
| 1.0.0 | 2026-12-01 | 初版：完整重构/纯骨架速览/增量挂载/分形展开四模式、五步逆向编译工作流、六维扫槽检查表、条件化活答案与三项压力测试 |
