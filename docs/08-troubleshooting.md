# 08 · 常见问题与踩坑

按报错或现象查。大部分问题都在这一页。

---

## 安装阶段

### `claude` 不是内部或外部命令 / 无法将「claude」项识别

1. 先关掉 PowerShell 窗口，重新开一个再试（最常用）。
2. 还不行，查 npm 全局安装目录：

```powershell
npm config get prefix
```

它通常输出 `C:\Users\你的用户名\AppData\Roaming\npm`。把这一串加到系统环境变量：

- `Win` 键搜「编辑系统环境变量」→ 环境变量 → 用户变量里的 `Path` → 新建 → 粘贴上面的路径 → 一路确定。
- 关掉所有终端，重新打开，运行 `claude --version`。

3. 确认安装命令真的成功了：重新跑一次 `npm install -g @anthropic-ai/claude-code@latest`，看最后有没有报错。

### `npm install` 很慢、卡住或者超时

```powershell
npm config set registry https://registry.npmmirror.com
npm config get registry
```

确认输出是 `https://registry.npmmirror.com/`，然后重试。

### PowerShell 报「因为在此系统上禁止运行脚本」

这是 PowerShell 的执行策略。两个办法：

- 改用 CMD 运行命令（按 `Win` 搜 `cmd`）；
- 或者放开当前用户的策略：

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

### 下载 Git / Node 安装包很慢或打不开

用仓库 [deploy-kit/mirrors-and-paths.md](../deploy-kit/mirrors-and-paths.md) 里的国内镜像地址。还不行就换手机热点试试。

### `node -v` 版本太低

DeepSeek Harness 要求 Node ≥ 24.22.3。去路线一第 2 步重新装 Node 24.22.3；装完新开窗口确认 `node -v` 变了。

---

## 连接和报错

### 400 Bad Request

最常见，按顺序查：

1. **地址写错**：路线一必须是 `https://api.deepseek.com/anthropic`；千问平台必须是 `https://maas.qianwenaiapi.com/apps/anthropic`。结尾不要多 `/`、不要多 `/v1`，不要用 `/compatible-mode/v1`。
2. **模型名写错**：
   - DeepSeek 官方：`deepseek-flash[1m]`（Haiku 和子代理用 `deepseek-flash`）
   - 千问平台：`deepseek-v4.1-flash-1214`（**不能**带 `[1m]`，也不能用裸别名）
3. **Key 有空格或换行**：重新复制一遍，注意前后不要留空格。
4. **JSON 格式坏了**：中文引号、末尾多逗号、括号不配对。把 `settings.json` 内容贴到 JSON 校验工具里检查一下。
5. **代理拦截**：如果你开着代理，`NO_PROXY` 里要包含对应域名（`api.deepseek.com`、`maas.qianwenaiapi.com`）。

> **还有一种特殊情况**：你正在用 Claude Code 干活，却让它去改 Claude Code 自己的 `settings.json`。配置一改，当前会话下一句就会断掉报 400。
> 正确做法是：在别的窗口改，或者让豆包指导你改，改完新开窗口验证。详见 [05-qianwen-300.md](05-qianwen-300.md#四我踩过的坑400-报错)。

### 401 / Authentication failed / Invalid API key

- Key 填错了、复制漏了、或者已经删掉/过期了；
- 去平台后台重新创建一个 Key，替换 `ANTHROPIC_AUTH_TOKEN`；
- 平台账户没有余额：DeepSeek 平台充值，千问平台确认券还有效。

### 404 / Model not exist

- 模型名和平台不匹配。对照上面的表。
- 千问平台看到这个报错，多半是模型名后面带了 `[1m]`，或者用了不在文档里的名字。
- Base URL 不对也会 404。

### 403 / Forbidden

- 账号没权限或没实名/没领券；
- 代理出口 IP 被限制；
- 用了别人的 Key 或共享中转。

### 响应很慢

- 模型在思考（尤其是复杂任务），单轮 10–30 秒正常；
- 长上下文会更慢，任务做完 `/clear`；
- 千问平台忙时（工作日 9–12、14–18）价格高速度也可能慢，可以错峰用。

---

## 使用阶段

### 贴图没反应 / 贴成文字

Windows 上是 **`Alt+V`**，不是 `Ctrl+V`。

### 聊久了它开始忘事、答非所问

上下文太长了。按顺序试：

1. `/compact`（让它压缩总结当前会话）；
2. `/clear` 清空重开；
3. 重要进展先让它写成 `notes.md`，开新会话让它读这个文件接着干；
4. 用 `/handoff` skill 生成交接文档。

### Agent 要删除/移动我的文件

- 在确认框里看清楚路径和命令，看不懂就选 **No**，然后问它「你这条命令具体做什么，会不会删东西」。
- 重要文件夹先备份，或者放进 git 管理。
- 不要用 `bypassPermissions`（跳过所有确认）模式。

### 它写的东西不对 / 编造了不存在的函数

正常现象，模型会犯错。要求它跑一遍验证，或者自己核对文档。涉及数据、公式、结论务必自己检查。

### Codex 登录浏览器授权后终端不动

命令行没走代理。在同一个窗口设置：

```powershell
$env:HTTPS_PROXY = "http://127.0.0.1:你的代理端口"
$env:HTTP_PROXY  = "http://127.0.0.1:你的代理端口"
codex login
```

### DeepSeek Harness 打不开或报 Node 版本错误

- `node -v` 看是否 ≥ 24.22.3；
- 确认运行 dsh 的窗口没关；
- 端口 3080 被占就关掉之前开的 dsh 窗口重来。

### API Key 不小心发出去了

马上去平台后台删掉这个 Key，重新创建一个，改到 `settings.json` 里。不要侥幸继续用。

---

## 还是解决不了

把下面三样东西整理好（**不要带 API Key**），发给豆包或者提 Issue：

1. 你在做哪一步
2. 你敲的完整命令
3. 完整的报错原文（截图或复制文字）

不要只发「不行」「报错了」，别人没法判断。