# 00 · 学习路线图

先花两分钟看完这一页，知道自己在哪、下一步去哪。

## 你现在的位置

大概率是：听说过 ChatGPT、豆包、DeepSeek，但没用过「能直接操作你电脑文件」的 Agent。

这类工具和网页聊天最大的区别是：**它能在你的电脑上读写文件、运行命令**。所以它既好用，也需要你盯着点。

## 三步走

### 第 1 步：认识它（5 分钟）

看 [01-what-is-agent.md](01-what-is-agent.md)。

记住四个词就够了：

- **模型**：大脑，负责思考和回答（DeepSeek、GPT、Claude 都是模型）
- **Harness**：手和眼睛，负责读文件、跑命令、管权限（Claude Code、DeepSeek Harness、Codex 都是）
- **工具**：真正干活的东西（Python、MATLAB、Git、Office）
- **Skill**：写给 Agent 的操作手册，让它按固定套路干某类活

### 第 2 步：装好第一个 Agent（半小时）

跟着 [02-claude-code-deepseek.md](02-claude-code-deepseek.md) 做：

1. 装 Git 和 Node.js（都用国内镜像，不需要代理）
2. 装 Claude Code
3. 注册 DeepSeek，拿一个 API Key
4. 写配置文件，连上 DeepSeek
5. 跑通第一句话，学会基本按键

装完能做的事：让它读你的代码、读数据手册、写 Python 脚本、改报错、整理实验数据。

### 第 3 步：学会基本使用后，再领券升级

用一两周，觉得顺手了，再去看 [05-qianwen-300.md](05-qianwen-300.md)：

- 在阿里云「云工开物」完成学生认证，领 300 元代金券
- 在千问 AI 平台创建 API Key
- 把 Claude Code 切到千问平台，继续用（模型还是 DeepSeek，只是付费渠道换了，走学生券）

> 为什么不一开始就领券？因为第一次配置最容易错，先用最简单的 DeepSeek 官方直连把流程跑通，再换平台，出问题也容易定位。

---

## 后面可以选的

| 想做什么 | 看哪篇 |
|---|---|
| 不想敲命令行，想要网页界面 | [03-deepseek-harness.md](03-deepseek-harness.md) |
| 有 ChatGPT 付费账号，想用 Codex | [04-codex-chatgpt.md](04-codex-chatgpt.md) |
| 让 Agent 更会读文档、写中文、查资料 | [06-skills.md](06-skills.md) |
| 说话更省 token、回答更准 | [07-prompting.md](07-prompting.md) |
| 报错了 | [08-troubleshooting.md](08-troubleshooting.md) |
| 不会用 GitHub | [09-github-guide.md](09-github-guide.md) |
| 规矩攒多了 / 双系统 / 同时用多个 Agent | [10-memory-framework.md](10-memory-framework.md) |

---

## 给工科同学的几个典型用法

装好之后可以先拿这些练手：

- **读数据手册 / 规格书**：把 PDF 丢给 Agent，让它提取引脚表、电气参数，整理成表格
- **写数据处理脚本**：给它一个 CSV 或 Excel，让它写 Python 读数据、画图、导出结果
- **改代码报错**：把报错原文贴进去，让它定位并修复
- **写实验报告**：提供实验数据和结论要点，让它帮忙整理结构和文字（数据一定要自己核对）
- **学新工具**：让它解释一段 Verilog / MATLAB / C 代码在干什么
- **整理文件**：让它按规则批量重命名、分类、生成清单（动之前先备份）