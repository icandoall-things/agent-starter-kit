# 06 · 常用的 8 个 Skill

## Skill 是什么

Skill 就是一个文件夹，里面放一份 `SKILL.md`，写清楚「遇到什么情况、按什么步骤干活」。Claude Code 启动时会读每个 skill 的简介，觉得用得上就自动加载；你也可以输入 `/skill名` 手动调用。

它和 CLAUDE.md 的区别：CLAUDE.md 是每次都会加载的长期规则，所有内容都占上下文；skill 只在用到的时候才展开，所以可以写得很长。

**装到哪里：** `C:\Users\<你的用户名>\.claude\skills\<skill名>\SKILL.md`

**有两条安装路：**

1. 从仓库复制：把本仓库 `skills/` 里的文件夹整个复制到 `C:\Users\<你的用户名>\.claude\skills\` 下。
2. 从 skills.sh 在线装（需要先设置好 npm 镜像）：

```powershell
npx skills add <来源>@<skill名> -g -y
```

其中 `-g` 表示装到用户级（所有项目都能用），`-y` 跳过确认。

---

## 我常用的 8 个

### 1. markitdown —— 读 PDF / Word / Excel / PPT

**干什么**：把数据手册、规格书、论文、报告转成 Markdown 存到磁盘，再按关键词搜索、只读需要的段落。避免把几十页 PDF 整本塞进上下文，又贵又容易读乱。

**最适合工科的场景**：芯片数据手册查引脚和电气参数、论文找公式、Excel 说明书查表结构。

**安装**：先把本仓库的 `skills/markitdown` 复制到 `C:\Users\<你的用户名>\.claude\skills\markitdown`，再装 Python 依赖：

```powershell
pip install "markitdown[all]" -i https://pypi.tuna.tsinghua.edu.cn/simple
```

**使用**：直接说「帮我读 D:\xxx\datasheet.pdf，找出所有引脚的引脚号和功能」。

> 本仓库里的是精简通用版。如果你自己会调，也可以让 Agent 直接跑 `markitdown 文件.pdf -o 输出.md`。

### 2. human-writing —— 中文写作去 AI 味

**干什么**：写知乎回答、公众号、博客、教程、报告文字时，去掉「首先/其次/综上所述」「不是……而是……」这类一眼 AI 的腔调，写成正常中文。

**适合场景**：写社团推文、实验报告的文字部分、个人博客、给老师/学长的说明材料。

**（提醒：数据、结论、参考文献必须自己核对，不要让它编。）**

**安装**：把本仓库的 `skills/human-writing` 复制到 `C:\Users\<你的用户名>\.claude\skills\human-writing`（MIT 协议，完整附带）。

**使用**：`/human-writing 帮我写一篇 800 字的……` 或者直接说「用 human-writing 的风格改一下这段」。

### 3. find-skills —— 找新 skill

**干什么**：不知道有没有现成的 skill 能干某件事时，让它去 skills.sh 搜索并给出安装命令。

**安装**：

```powershell
npx skills add vercel-labs/skills@find-skills -g -y
```

**使用**：直接问「帮我找一个画图表的 skill」或者输入 `/find-skills`。

### 4. agent-reach —— 多平台联网调研

**干什么**：一个「互联网能力路由器」，能查网页、GitHub、RSS、V2EX、B 站、小红书、推特等 16 个平台。你让它「调研一下某某」，它自己选通道去搜。

**安装**：

```powershell
npx skills add panniantong/agent-reach@agent-reach -g -y
```

**说明**：这个 skill 比较重，部分平台要额外装命令行工具或登录。零配置可用的主要是网页搜索、GitHub、RSS、V2EX、B 站搜索。海外平台在国内需要代理，且 YouTube 容易触发风控。**新手先别折腾它**，等基础用熟了再说。

### 5. grilling —— 让 AI 反过来拷问你

**干什么**：写方案、做选择之前，让它像审稿人一样一轮一轮问你问题，把没想清楚的地方逼出来，每轮还附上它建议的答案。

**适合场景**：选题、定方案、写论文思路、准备答辩、纠结两条技术路线选哪条。

**安装**：

```powershell
npx skills add mattpocock/skills@grilling -g -y
```

**使用**：`/grilling 我打算做一个基于视觉的缺陷检测系统，帮我把方案问清楚`。

### 6. grill-me —— grilling 的快捷别名

**干什么**：和 grilling 是同一个东西，只是名字短一点。你装过 grilling 后，本仓库这个别名可以让你敲 `/grill-me` 直接触发。

**安装**：本仓库 `skills/grill-me` 已附带，复制到 skills 目录即可；或者直接用 `/grilling`，效果一样。

### 7. handoff —— 把当前对话打包交给下一个会话

**干什么**：聊了很久、上下文快满了，或者要换一个 Agent 继续干时，让它把当前进展总结成一份交接文档，新会话读一下就能接着干。

**安装**：

```powershell
npx skills add mattpocock/skills@handoff -g -y
```

**使用**：`/handoff 接下来要完成数据清洗和画图`，它会生成一份临时文件，把路径复制给新会话就行。

### 8. officecli —— 读写 Word / Excel / PPT

**干什么**：不打开 Office，直接用命令行创建、修改、检查 `.docx`、`.xlsx`、`.pptx`，适合批量处理文档、生成表格、检查格式。

**安装**（两步：先装命令行工具，再装 skill）：

```powershell
irm https://d.officecli.ai/install.ps1 | iex
npx skills add officecli/officecli@officecli -g -y
```

装完验证：

```powershell
officecli --version
```

**使用**：`用 officecli 把 D:\xxx\data.xlsx 里每个 sheet 的行数统计出来`。

---

## 不用安装就有的内置能力

Claude Code 自带一些常用 skill，直接在会话里输入 `/` 就能看到列表，常用的有：

| 命令 | 作用 |
|---|---|
| `/doctor` | 检查安装和配置有没有问题 |
| `/code-review` | 审查你刚改的代码 |
| `/debug` | 帮忙排查问题 |
| `/verify` | 运行项目验证改动是否生效 |
| `/run` | 启动你的程序看实际效果 |

初学时可以先试试 `/doctor`。

---

## 装太多会怎样

每个 skill 的简介都会进入上下文，装几十个会白白占 token，而且 Agent 可能选错。建议**先装 2–4 个真用得上的**，用熟一个再加下一个。

推荐新手先装：**markitdown、human-writing、find-skills**。有需要再加。

---

## 怎么自己写一个 skill

如果你发现某件事你反复给 Agent 讲同一套步骤，就值得写个 skill。最简单的格式：

```markdown
---
name: my-skill
description: 一句话说清楚什么时候用它（Agent 靠这句话决定调不调用）
---

# 标题

## 步骤
1. ...
2. ...
```

放到 `C:\Users\<你的用户名>\.claude\skills\my-skill\SKILL.md`，新开会话就能用 `/my-skill` 调用了。

---

## 和「长期记忆」有什么区别

- **skill**：放「某类事怎么做的流程」，用到时才加载，适合写成操作手册。
- **长期记忆**：放「长期成立的规矩和事实」，每次会话都会加载索引。最简单的形式是 `CLAUDE.md`；更完整的系统看 [10-memory-framework.md](10-memory-framework.md)。