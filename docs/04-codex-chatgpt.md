# 04 · 路线三：Codex 接入 ChatGPT

Codex 是 OpenAI 的本地编程 Agent。它最大的门槛不是安装，而是**登录**：需要访问 OpenAI 的服务器，国内直连通常不通。

所以先把话说在前面：

- **有代理（梯子）** + ChatGPT 账号：可以按这篇装。
- **没有代理**：装上也登录不了，先老老实实用路线一或路线二。不要去买来源不明的「共享号」「免费中转」，容易泄露账号和聊天内容。
- **只有 API Key、没有 ChatGPT 付费订阅**：也能用，但还是要能连上 OpenAI 的接口。

> 官方仓库：<https://github.com/openai/codex>
> 官方文档：<https://developers.openai.com/codex>

---

## 前置条件

1. 已经装好 Node.js（路线一第 2 步）和 npm 国内镜像（路线一第 3 步）。
2. 一个 ChatGPT 账号，并且订阅了 **Plus / Pro / Business / Edu / Enterprise** 之一（免费账号一般不能直接用 Codex 的订阅额度）。
3. 电脑能访问 `chatgpt.com` 和 `openai.com`（需要代理）。

---

## 安装

在 PowerShell 里：

```powershell
npm install -g @openai/codex
```

验证：

```powershell
codex --version
```

看到版本号即可。

> 官方还提供 PowerShell 安装脚本：
> `powershell -ExecutionPolicy ByPass -c "irm https://chatgpt.com/codex/install.ps1 | iex"`
> 这个脚本要访问 chatgpt.com，没有代理会失败，所以国内优先用上面的 npm 镜像安装。

---

## 登录

```powershell
codex login
```

它会打开浏览器，用你的 ChatGPT 账号登录并授权。浏览器里点同意后，回到终端看到登录成功即可。

**如果卡住不动、浏览器授权完终端也没反应**：

1. 先确认代理软件开着；
2. Codex 是 Node 程序，认的是环境变量代理。在**同一个 PowerShell 窗口**里先设置再登录：

```powershell
$env:HTTPS_PROXY = "http://127.0.0.1:你的代理端口"
$env:HTTP_PROXY  = "http://127.0.0.1:你的代理端口"
codex login
```

把 `7892` 换成你自己代理软件的 HTTP 端口（Clash 常见 7890/7897，v2rayN 常见 10809，按你软件里显示的填）。

> 如果代理只开了「系统代理」模式，命令行程序往往读不到，必须像上面这样显式设置环境变量。

---

## 第一次使用

1. 进入一个练习文件夹：

```powershell
mkdir D:\agent练习 -Force
cd D:\agent练习
```

2. 启动：

```powershell
codex
```

3. 第一次会问你是否信任这个文件夹，选信任（只对自己的练习文件夹选）。
4. 直接输入任务，比如：

```
在当前目录写一个 hello.py，打印 Hello Codex，然后运行它。
```

5. 它会请求批准执行命令或改文件。初学阶段**选择每次确认**的审批模式，不要一上来开完全自动。

常用操作：

| 操作 | 怎么用 |
|---|---|
| 中断当前输出 | `Esc` 或 `Ctrl+C` |
| 退出 | `/exit` 或 `Ctrl+C` |
| 看帮助 | `codex --help`；会话里输入 `/help` |
| 继续上次会话 | `codex resume`（以 `codex --help` 显示为准） |

> Codex 不同版本的界面和斜杠命令会有差异，拿不准就在会话里输入 `/help` 看它自己的说明。

---

## 常见问题

**`codex login` 浏览器登录成功但终端一直转圈**
代理没传给命令行。按上面「登录」一节设置 `$env:HTTPS_PROXY` / `$env:HTTP_PROXY` 后重试。

**登录提示账号没有权限 / 需要升级订阅**
Codex 的订阅额度需要 ChatGPT 付费计划。可以改用 API Key 方式（在 OpenAI 平台充值），但同样需要能访问 OpenAI，而且费用按量计。

**公司/学校网络拦截**
换手机热点试试；确认代理模式是全局或 TUN 模式，不只是浏览器代理。

**Windows 上命令行为什么和教程不一样**
确认你是在 PowerShell 还是 WSL 里。本教程默认原生 Windows + PowerShell。如果之前装过 WSL 版 Codex，两个版本的配置和登录状态不互通，`where.exe codex` 可以看到当前调用的是哪一个。

---

## 没有代理怎么办

直接用路线一（Claude Code + DeepSeek）或者路线二（DeepSeek Harness + DeepSeek）。这两套国内直连，效果对日常学习和写代码完全够用。等以后有稳定代理了再装 Codex 不迟。