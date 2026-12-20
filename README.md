# 工科生 AI Agent 入门包

写给刚考完研、还没真正用过 AI Agent 的工科同学。

目标很简单：用一台普通 Windows 电脑，不翻墙，半小时左右从零装好一个能读文档、能写代码、能跑脚本的 AI 助手，并且知道怎么安全地用它。

> 仓库地址：<https://github.com/icandoall-things/agent-starter-kit>
> 2026 年 12 月版。所有命令和下载链接都在 2026-12-20 实际核对过。

---

## 先说结论：三种 Agent 路线

| 路线 | 组成 | 适合什么时候用 | 要不要代理 |
|---|---|---|---|
| **路线一（先装这个）** | Claude Code + DeepSeek | 默认主路线，装完就能用，便宜，国内直连 | **不需要** |
| **路线二** | DeepSeek Harness + DeepSeek | 不想敲命令，想要网页界面 | 不需要 |
| **路线三** | Codex + ChatGPT | 你已经有 ChatGPT 付费账号，或者需要它做特定任务 | **需要** |

大多数人只装路线一就够了。路线二、三看需要再装。

---

## 推荐学习顺序

```
第 1 步  docs/01  先弄懂 Agent 是什么（5 分钟）
   ↓
第 2 步  docs/02  装好「Claude Code + DeepSeek」，学会基本操作（半小时）
   ↓
第 3 步  docs/05  学得差不多了，去领阿里云学生 300 元券，切到千问 AI 平台继续用
   ↓
第 4 步  docs/03  想换个界面 → DeepSeek Harness
         docs/04  有 ChatGPT 账号 → Codex
         docs/06  装几个好用的 skills
         docs/07  学高效提示词的写法
         docs/08  遇到报错先看这里
         docs/10  规矩攒多了、有双系统或多个 Agent → 长期记忆框架
```

**懒人路径**：不想自己照着敲命令，就打开 [`deploy-kit/doubao-prompt.md`](deploy-kit/doubao-prompt.md)，把整段提示词发给豆包，让豆包一步一步带你装。

---

## 目录

### docs/ · 主教程

| 文件 | 讲什么 |
|---|---|
| [00-roadmap.md](docs/00-roadmap.md) | 学习路线图，先看这个 |
| [01-what-is-agent.md](docs/01-what-is-agent.md) | 模型、Harness、工具、Skill 分别是什么 |
| [02-claude-code-deepseek.md](docs/02-claude-code-deepseek.md) | **路线一**：Claude Code 接入 DeepSeek（含无代理镜像源） |
| [03-deepseek-harness.md](docs/03-deepseek-harness.md) | **路线二**：DeepSeek Harness 接入 DeepSeek |
| [04-codex-chatgpt.md](docs/04-codex-chatgpt.md) | **路线三**：Codex 接入 ChatGPT |
| [05-qianwen-300.md](docs/05-qianwen-300.md) | 阿里云学生 300 元券 + 千问 AI 平台 + 我踩过的 400 坑 |
| [06-skills.md](docs/06-skills.md) | 8 个常用的 skill 和安装方法 |
| [07-prompting.md](docs/07-prompting.md) | 网上公认高效的提示词用法 + 工科场景模板 |
| [08-troubleshooting.md](docs/08-troubleshooting.md) | 常见报错和解决办法 |
| [09-github-guide.md](docs/09-github-guide.md) | GitHub 注册、下载本仓库、提问 |
| [10-memory-framework.md](docs/10-memory-framework.md) | 长期记忆框架「多系统 · 多模型 AI 记忆架构」导读与目录索引 |

### deploy-kit/ · 豆包一键部署包

| 文件 | 用途 |
|---|---|
| [deploy-kit/README.md](deploy-kit/README.md) | 部署包怎么用，三步走 |
| [deploy-kit/doubao-prompt.md](deploy-kit/doubao-prompt.md) | **直接复制给豆包的安装提示词** |
| [deploy-kit/mirrors-and-paths.md](deploy-kit/mirrors-and-paths.md) | 所有镜像源和安装路径的速查表 |
| [deploy-kit/checklist.md](deploy-kit/checklist.md) | 装完照着打勾的验收清单 |

### skills/ · 可以直接拷走的 skill

| 目录 | 说明 |
|---|---|
| [skills/README.md](skills/README.md) | skill 怎么装、放哪里 |
| `skills/markitdown/` | 读 PDF / Word / Excel / PPT 的 skill（精简通用版） |
| `skills/human-writing/` | 中文去 AI 味的写作 skill（MIT 协议，原样附带） |

---

## 三条底线

1. **API Key 只粘在自己的配置文件里。** 不要发到群里、不要贴给豆包、不要提交到 GitHub。泄漏了就去平台后台删掉重建。
2. **不要用「跳过所有确认」模式。** 让 Agent 每次改文件、跑命令前都问你一句，尤其是动作业、论文、比赛资料的时候。
3. **重要文件先备份。** 用 Agent 干活前，先把文件夹复制一份，或者 `git commit` 一下。

---

## 遇到问题

- 先查 [docs/08-troubleshooting.md](docs/08-troubleshooting.md)
- 还没有 GitHub 账号：看 [docs/09-github-guide.md](docs/09-github-guide.md)
- 仓库里的内容有问题：在 GitHub 上提 Issue