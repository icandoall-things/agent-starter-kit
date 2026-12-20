# 02 · 路线一：Claude Code 接入 DeepSeek（主推）

这是最推荐的第一套方案：**国内直连、不需要代理、便宜、够用**。

整套流程大约 30 分钟。下面的命令都按 **Windows 10/11** 写，全部核对过。

> 如果你不想自己一步步敲，可以直接用 [deploy-kit/doubao-prompt.md](../deploy-kit/doubao-prompt.md) 让豆包带着做，内容是一样的。

---

## 准备：认识两个窗口

- **PowerShell**：按 `Win` 键，输入 `powershell`，点「Windows PowerShell」。下面标 `PowerShell` 的命令都在这里敲。
- **CMD（命令提示符）**：按 `Win` 键，输入 `cmd`。只有个别地方会用到。

> 怎么区分？PowerShell 的提示符前面有 `PS`，比如 `PS C:\Users\你>`；CMD 没有。

---

## 第 1 步：安装 Git for Windows

Claude Code 在 Windows 上建议装 Git，这样它的 Bash 工具能正常工作。

**方法 A（推荐，国内镜像直接下载）**

把下面地址粘到浏览器打开，下载后双击安装，一路点「Next」保持默认即可：

```
https://registry.npmmirror.com/-/binary/git-for-windows/v2.56.1.windows.2/Git-2.56.1.2-64-bit.exe
```

**方法 B（用 winget）**

在 PowerShell 里：

```powershell
winget install --id Git.Git -e --source winget
```

装完**新开一个** PowerShell 窗口，验证：

```powershell
git --version
```

看到 `git version 2.xx.x` 就成功了。

---

## 第 2 步：安装 Node.js

DeepSeek Harness 要求 Node ≥ 24.22.3，Claude Code 要求 Node ≥ 18。统一下载 **24.22.3** 就行。

**方法 A（推荐，国内镜像）**

浏览器打开下载 `.msi`，双击安装，保持默认：

```
https://npmmirror.com/mirrors/node/v24.22.3/node-v24.22.3-x64.msi
```

**方法 B（winget）**

```powershell
winget install --id OpenJS.NodeJS.LTS -e
```

装完**新开一个** PowerShell 窗口，验证：

```powershell
node -v
npm -v
```

`node -v` 应该显示 `v24.22.3`（或更高的 24.x / 26.x LTS）。如果低于 24.22.3，之后用 DeepSeek Harness 会报错。

---

## 第 3 步：把 npm 换成国内镜像

以后所有 npm 安装都走这个源，不用代理也很快：

```powershell
npm config set registry https://registry.npmmirror.com
npm config get registry
```

第二条命令应该输出 `https://registry.npmmirror.com/`。

---

## 第 4 步：安装 Claude Code

```powershell
npm install -g @anthropic-ai/claude-code@latest
```

装完**新开一个** PowerShell 窗口，验证：

```powershell
claude --version
```

看到版本号（例如 `2.1.353 (Claude Code)`）就成功了。

> 如果提示 `claude : 无法将“claude”项识别为...`：
> 1. 先关掉窗口重开一次；
> 2. 还不行就运行 `npm config get prefix`，看看路径（通常是 `C:\Users\你的用户名\AppData\Roaming\npm`），把它加到系统环境变量 `Path` 里，再重开窗口；
> 3. 或者直接看 [08-troubleshooting.md](08-troubleshooting.md)。

---

## 第 5 步：注册 DeepSeek，拿 API Key

1. 打开 <https://platform.deepseek.com/>，用手机号注册/登录。
2. 左侧找到 **API Keys**（或「API 密钥」），点 **创建 API Key**。
3. 名字随便起，比如 `claude-code`。创建后**立刻复制**保存好——这个 key 只显示一次。
4. 左侧「充值」充一点，**10 元就够练很久**。没有余额 API 会报错。

Key 的格式一般长这样：`sk-xxxxxxxxxxxxxxxx`。

> **不要把 Key 发给任何人，也不要贴进豆包、群聊、GitHub。** 下面的配置文件里自己填。

---

## 第 6 步：写配置文件

Claude Code 的用户配置文件在：

```
C:\Users\<你的Windows用户名>\.claude\settings.json
```

> 如果不知道用户名，在 PowerShell 里运行 `echo $env:USERPROFILE`，输出的就是 `C:\Users\你的用户名`。

### 6.1 先备份（如果文件已经存在）

```powershell
$dir = "$env:USERPROFILE\.claude"
New-Item -ItemType Directory -Force $dir | Out-Null
$cfg = "$dir\settings.json"
if (Test-Path $cfg) { Copy-Item $cfg "$cfg.bak" -Force; Write-Host "已备份到 $cfg.bak" } else { Write-Host "还没有配置文件，下一步会新建" }
```

### 6.2 写入配置

用记事本打开（没有就新建）：

```powershell
notepad "$env:USERPROFILE\.claude\settings.json"
```

把下面整段粘进去，**把 `<你的DeepSeek API Key>` 换成第 5 步复制的 key**，然后保存（Ctrl+S）：

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.deepseek.com/anthropic",
    "ANTHROPIC_AUTH_TOKEN": "<你的DeepSeek API Key>",
    "ANTHROPIC_MODEL": "deepseek-flash[1m]",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "deepseek-flash[1m]",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "deepseek-flash[1m]",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "deepseek-flash",
    "CLAUDE_CODE_SUBAGENT_MODEL": "deepseek-flash",
    "CLAUDE_CODE_EFFORT_LEVEL": "max",
    "CLAUDE_CODE_AUTO_COMPACT_WINDOW": "786432",
    "CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1"
  }
}
```

几个容易写错的地方：

- URL 结尾必须是 `/anthropic`，不是 `/v1`。
- 模型名是 `deepseek-flash`，后面带 `[1m]` 表示启用 1M 上下文（DeepSeek 官方接口支持这个写法）。
- 文件必须是**纯文本 JSON**，不能有中文引号，最后不能多逗号。
- 如果原来的 `settings.json` 里已经有别的内容，不要整个覆盖，把 `"env": {...}` 这一段合并进去，保留其他字段。

> 为什么不用环境变量？写进 `settings.json` 更稳，重开窗口不会丢，Claude Code 也认。

---

## 第 7 步：验收

**新开一个** PowerShell 窗口（很重要，让新配置生效）：

```powershell
claude --version
```

```powershell
claude -p "只回复两个字：成功"
```

等几秒，如果输出「成功」，说明已经连通 DeepSeek。

如果报错，跳到 [08-troubleshooting.md](08-troubleshooting.md) 看错误码对应的处理。最常见的是 401（Key 错）、404（模型名或地址错）、400（配置格式或地址错）。

---

## 第 8 步：第一次正式使用

1. 建一个练习文件夹：

```powershell
mkdir D:\agent练习 -Force
cd D:\agent练习
```

2. 启动：

```powershell
claude
```

3. 第一次进某个文件夹会问你「是否信任这个文件夹」，选 **Yes, proceed**（只对你自己的练习文件夹选是）。

4. 在输入框里打字：

```
在当前目录写一个 hello.py，让它打印 Hello Agent，然后运行它给我看结果。
```

5. 它会先请求权限（要写文件、要运行命令），看清楚它要做什么，按回车同意。看到 `Hello Agent` 就成功了。

6. 输入 `/status` 可以看当前连接的接口和模型。输入 `/exit` 退出。

---

## 基本操作速查

| 操作 | 怎么用 |
|---|---|
| 发消息 | 直接打字，回车发送 |
| 换行不发送 | `Shift+Enter` 或 `Ctrl+J`（部分终端） |
| 贴截图 | **`Alt+V`**（Windows 上不是 Ctrl+V） |
| 中断它 | `Esc` |
| 退出 | `/exit` 或连按两次 `Ctrl+C` |
| 看状态（接口、模型、上下文） | `/status` |
| 清空当前对话 | `/clear` |
| 压缩上下文（聊太长了） | `/compact` |
| 切换权限模式 | `Shift+Tab` 循环 |
| 看帮助 | `/help` |
| 继续上一次对话 | 命令行运行 `claude -c` |
| 直接问一句就走 | `claude -p "你的问题"` |

### 权限模式怎么选

默认是 **Manual（手动）**：改文件、跑命令之前都会问你。初学阶段就保持这个，不要切到 `bypassPermissions`。

- 它弹框要改文件：先看路径对不对，再看改了什么。
- 它要跑删除、移动、覆盖之类的命令：看不懂就选 **No**，然后问它「你这条命令是干什么的」。
- 想让它先出方案再动手：按 `Shift+Tab` 切到 **Plan（计划）** 模式，它只读不写，讨论好方案再退出计划模式执行。

---

## 费用和用量

- DeepSeek 按 token 计费，价格以 <https://api-docs.deepseek.com/zh-cn/quick_start/pricing> 为准。
- 日常写脚本、读文档，一个月几块钱到十几块钱很常见；充 10 元先试。
- 在 DeepSeek 平台后台可以看用量。
- 聊得越长越费钱，任务做完记得 `/clear` 或开新窗口。

---

## 常见问题

完整列表在 [08-troubleshooting.md](08-troubleshooting.md)，这里列最常见的三个：

**`claude` 不是内部或外部命令**
新开一个窗口再试；还不行看第 4 步下面的 PATH 说明。

**401 / Authentication failed**
Key 填错了，或者前后多了空格。回第 6 步检查 `ANTHROPIC_AUTH_TOKEN` 的值。

**404 / Model not exist**
模型名或地址写错了。检查 `ANTHROPIC_BASE_URL` 是不是 `https://api.deepseek.com/anthropic`，模型名是不是 `deepseek-flash[1m]`。

---

## 下一步

- 想换界面 → [03-deepseek-harness.md](03-deepseek-harness.md)
- 想领学生券 → [05-qianwen-300.md](05-qianwen-300.md)
- 想装 skills → [06-skills.md](06-skills.md)
- 想学提示词 → [07-prompting.md](07-prompting.md)
- 想建长期记忆 → [10-memory-framework.md](10-memory-framework.md)