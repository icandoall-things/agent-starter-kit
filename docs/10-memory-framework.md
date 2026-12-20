# 10 · 长期记忆框架：让规矩不用每次重讲

你已经会用 Agent 了，也慢慢在 `CLAUDE.md` 里攒了一些自己的规矩。接下来通常会遇到两个问题：

- 规矩越写越长，`CLAUDE.md` 变成一篇大杂烩，每次会话都全量加载，又贵又乱；
- 如果你有双系统（Windows + Ubuntu），或者同时用 Claude Code 和 Codex，每个地方的记忆互不相通，同一句规矩要教好几遍，还容易出现两边说法打架。

这篇介绍的 **「多系统 · 多模型 AI 记忆架构」** 就是解决这两个问题的。它是我自己在用的长期记忆框架，已经单独放在另一个公开仓库里：

> 仓库地址：<https://github.com/icandoall-things/ai-memory-framework>

这一页是它的「导读 + 目录索引」。真要部署时，请以那个仓库的 `README.md` 为准。

---

## 它在解决什么问题

| 没有框架时 | 有了框架之后 |
|---|---|
| 规矩全堆在 `CLAUDE.md`，每次会话全量加载 | 每层一个 `MEMORY.md` 索引，按需打开具体条目 |
| Windows 记过的规矩，重启进 Ubuntu 还得再教 | 记忆放在两边都能读的共享盘，各层按系统自动加载 |
| Claude 和 Codex 的记忆各写各的，版本漂移 | 通用规矩放共享层；只对某个模型成立的细节放模型专属层 |
| Agent 不知道一条规矩什么时候该读 | 每条索引都写「读：什么情况下打开」，Agent 按触发条件取用 |
| 聊天记录里的临时状态被当成长期规矩 | 索引分 A / B / C 三段，会过期的状态只放 C 段指针 |

它的核心思想只有一条：**记忆不是越堆越多，而是分层、索引、按需读取。**

---

## 核心设计（看懂这五点就懂了）

### 1. 按两条尺子分层

- **换到另一个系统，这条还成立吗？** 成立 → 通用层；不成立 → 对应系统层（Windows / Ubuntu）。
- **换到另一个模型，这条还成立、还有用吗？** 成立 → 留在共享层；只对某个模型或工具链成立 → 模型专属层（DSMEMORY / GPTMEMORY）。

一共五层，**用多少装多少**：

| 层 | 轴 | 什么时候装 |
|---|---|---|
| 通用MEMORY | 两条轴都成立 | 必装，所有系统、所有模型都加载 |
| WindowsMEMORY | 系统轴 | 用到 Windows 才装 |
| UbuntuMEMORY | 系统轴 | 用到 Ubuntu 才装 |
| DSMEMORY | 模型轴 | 用到 Claude / DeepSeek 才装 |
| GPTMEMORY | 模型轴 | 用到 GPT / Codex 才装 |

不用 Ubuntu 就不建 `UbuntuMEMORY`，不用 GPT 就不建 `GPTMEMORY`。

每个会话只自动加载「通用层 + 当前系统层 + 当前模型层」。Claude 不加载 `GPTMEMORY`，Codex 不加载 `DSMEMORY`。

### 2. 全局文件只写引入行

`CLAUDE.md` / `AGENTS.md` 里只留类似下面的几行，具体内容全部放在共享盘：

```markdown
@D:\AI-MEMORY\通用MEMORY\MEMORY.md
@D:\AI-MEMORY\WindowsMEMORY\MEMORY.md
@D:\AI-MEMORY\DSMEMORY\MEMORY.md
```

这样换系统、换模型、加一层，都只改引入行，不会出现「第二个版本」。

### 3. 每层一个索引，A / B / C 三段

每层根目录有一个 `MEMORY.md`，是这层唯一的入口：

| 段 | 放什么 | 会不会过期 |
|---|---|---|
| A | 长期成立的条目，一行一条，带触发条件 | 不会 |
| B | 域路由表：按任务关键词指向某个域的 `_INDEX-*.md` | 表本身不会 |
| C | 状态类快照的指针（会过期，必须标日期） | 会 |

索引行的写法是「链接 + 一句能判断要不要打开的话」：

```markdown
- [python-env-choice.md](本机Windows/python-env-choice.md) — 读：跑 Python 时；首选 D:\Python-env
```

### 4. 一条记忆一个文件，写「触发条件」

每条记忆只写一件长期成立的约束，写清原因和适用方式；会过期的进度、状态不放在通用层。这样改一条不用重读一整份文件。

### 5. 接任务先路由

每次接到任务，先做完四件事再动手：

1. 判断任务载体（本系统专属 / 另一个系统专属 / 跨系统 / 纯通用）
2. 说一句读了哪几层，比如「这是 Windows 任务，我读了通用 + Windows」
3. 判断该调哪个 skill，先说出来再调
4. 干完有新规矩，按两条尺子写回对应层，并在该层 `MEMORY.md` 加一行

---

## 仓库目录索引

| 路径 | 内容 |
|---|---|
| [README.md](https://github.com/icandoall-things/ai-memory-framework#readme) | 总说明、五层按需部署、按你的情况选层、**「让 AI 帮你接上」整段部署提示词**、边界 |
| [deploy.py](https://github.com/icandoall-things/ai-memory-framework/blob/main/deploy.py) | 按你选中的系统和模型只铺需要的层，并给当前侧写全局记忆文件（支持 `--dry-run` 先看计划） |
| [docs/01-问题与动机.md](https://github.com/icandoall-things/ai-memory-framework/blob/main/docs/01-问题与动机.md) | 为什么需要这套框架 |
| [docs/02-分层架构.md](https://github.com/icandoall-things/ai-memory-framework/blob/main/docs/02-分层架构.md) | 五层架构与两条分层判定尺子 |
| [docs/03-接任务先路由.md](https://github.com/icandoall-things/ai-memory-framework/blob/main/docs/03-接任务先路由.md) | 路由四步的细则 |
| [docs/04-索引骨架.md](https://github.com/icandoall-things/ai-memory-framework/blob/main/docs/04-索引骨架.md) | `MEMORY.md` 的 A / B / C 三段、域子目录、一条一主题 |
| [docs/05-写记忆的规矩.md](https://github.com/icandoall-things/ai-memory-framework/blob/main/docs/05-写记忆的规矩.md) | 一条记忆怎么写、什么该记什么不该记 |
| [docs/06-接线与坑.md](https://github.com/icandoall-things/ai-memory-framework/blob/main/docs/06-接线与坑.md) | `@引入`、目录联接、盘没挂载时怎么办 |
| [template/](https://github.com/icandoall-things/ai-memory-framework/tree/main/template) | 五个层的空骨架（`通用MEMORY`、`WindowsMEMORY`、`UbuntuMEMORY`、`DSMEMORY`、`GPTMEMORY`）加 `CLAUDE.md.example`、`AGENTS.md.example`，不含任何真实条目 |
| [assets/分层架构效果图.html](https://github.com/icandoall-things/ai-memory-framework/blob/main/assets/分层架构效果图.html) | 一页看完整套架构的交互式效果图：路由流程、五层各自装什么、判定演练、接线 |

---

## 怎么上手

### 先别急，什么时候才需要它

- 刚装好 Agent、只有几个简单规矩 → **只用 [07-prompting.md 第 7 节](07-prompting.md) 说的 `CLAUDE.md` 就够了**，别提前上重装备。
- 满足下面任意一条，再考虑这套框架：
  - `CLAUDE.md` 超过一百多行，开始塞不下；
  - 你有 Windows + Ubuntu 双系统；
  - 你同时用 Claude Code 和 Codex；
  - 你攒了很多长期规矩，想按「任务触发条件」按需读取。

### 上手步骤

1. 打开仓库 <https://github.com/icandoall-things/ai-memory-framework>，先读 `README.md`。
2. 想省事：把 README 里「**让 AI 帮你接上**」那段提示词整段复制给 Claude Code，它会先问清你的系统和模型，再只铺你需要的层。
3. 想自己跑脚本：把仓库下载到本地，在仓库目录运行：

```powershell
python deploy.py --root D:\AI-MEMORY --os windows --models claude
```

（`--os` 选 `windows` / `ubuntu` / `windows,ubuntu`；`--models` 选 `claude` / `gpt` / `claude,gpt`；不加参数会交互式提问，`--dry-run` 先看计划。）

4. 不想用脚本：按 README 的「手动」一节，把 `template/` 里**选中层**的目录复制到共享盘（比如 `D:\AI-MEMORY\`），没选中的层不要复制，再改全局 `CLAUDE.md` / `AGENTS.md` 的引入行。
5. 装完把框架的 `README` 和 `docs/` 留一份在本地，以后加记忆按 `docs/05-写记忆的规矩.md` 来。

> 第一次用建议先在 `D:\AI-MEMORY` 试装，确认能跑通再正式迁移你现有的 `CLAUDE.md` 内容。

---

## 一个最小例子

```text
D:\AI-MEMORY\
├── 通用MEMORY\
│   ├── MEMORY.md
│   └── communication-style.md
├── WindowsMEMORY\
│   ├── MEMORY.md
│   └── 本机Windows\
│       └── python-env-choice.md
├── UbuntuMEMORY\
│   ├── MEMORY.md
│   └── 装机\
│       └── apt-mirror.md
├── DSMEMORY\
│   └── MEMORY.md
└── GPTMEMORY\
    └── MEMORY.md
```

> 上面是为了展示结构把五层都画出来了。实际按需部署：只用 Windows + Claude Code 就只建「通用 + Windows + DSMEMORY」三层，其余目录不建、不引入、不进索引。

`通用MEMORY/MEMORY.md` 的 A 段大概长这样：

```markdown
### 怎么跟你干活
- [communication-style.md](communication-style.md) — 常驻；沟通用大白话，文件给完整路径
```

`CLAUDE.md` 里只有（假设是 Windows + Claude Code）：

```markdown
@D:\AI-MEMORY\通用MEMORY\MEMORY.md
@D:\AI-MEMORY\WindowsMEMORY\MEMORY.md
@D:\AI-MEMORY\DSMEMORY\MEMORY.md
```

用 GPT / Codex 的话，写的是 `AGENTS.md`，把第三行换成 `GPTMEMORY` 的索引路径。

Agent 接到任务后，只读索引，按触发条件打开需要的那一两条，不会把所有记忆整本灌进上下文。

---

## 它和前面几篇的关系

| 前面讲的 | 关系 |
|---|---|
| [07-prompting.md](07-prompting.md) 第 7 节的 `CLAUDE.md` | 那是**最小版长期记忆**，先用它；这套框架是它的进阶形态 |
| [06-skills.md](06-skills.md) 的 skill | skill 放「怎么做某类事的流程」，记忆框架放「长期成立的规矩和事实」，两者互补 |
| [deploy-kit/](../deploy-kit/README.md) 豆包部署包 | 部署包故意**不含**长期记忆和规则，装完基础环境后由你自己决定要不要上这套 |
| `CLAUDE.md`、`AGENTS.md` | 框架不替代它们，只把它们变成几行引入行，真正内容放到共享盘分层管理 |

---

## 边界

这套框架解决的是「多个系统、多个模型各记各的、规矩重复教」的问题；它不解决「一条记忆本身写得好不好」。所以它才单列了 `docs/05-写记忆的规矩.md`：一条只描述当前状态的记忆，放在哪一层都会过期。