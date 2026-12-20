# 03 · 路线二：DeepSeek Harness 接入 DeepSeek

**DeepSeek Harness（缩写 dsh）** 是 DeepSeek 官方开源的 Agent 框架，带一个本地网页界面。适合不想敲命令、喜欢点鼠标的同学。

> 官方仓库：<https://github.com/deepseek-ai/deepseek-harness>
> 官方文档：<https://deepseek-harness.github.io/deepseek-harness/>
> 状态：开发者预览版，更新很快，界面和命令以后可能会变。

---

## 它和 Claude Code 的区别

| | Claude Code | DeepSeek Harness |
|---|---|---|
| 界面 | 终端命令行 | 浏览器网页（`http://127.0.0.1:3080`） |
| 操作方式 | 打字 + 快捷键 | 点按钮 + 打字 |
| 成熟度 | 更成熟 | 预览版，变化快 |
| 适合 | 写代码、批量任务、自动化 | 第一次接触 Agent，想先看看界面 |

两个可以同时装，不冲突。

---

## 前置条件

1. **Node.js 版本必须 ≥ 24.22.3**（或 ≥ 26.13.1）。版本低了 dsh 装不上。
   安装方法见 [02-claude-code-deepseek.md 第 2 步](02-claude-code-deepseek.md#第-2-步安装-nodejs)。
2. npm 已经换成国内镜像（见路线一第 3 步）：

```powershell
npm config set registry https://registry.npmmirror.com
```

3. 有 DeepSeek 的 API Key（见路线一第 5 步，<https://platform.deepseek.com/>）。

---

## 安装并启动

不需要单独「安装」，直接运行这一条命令，npx 会自动下载最新版并启动：

```powershell
npx @deepseek-ai/dsh web
```

说明：

- 第一次运行会下载不少东西，耐心等 1–3 分钟，看到进度条是正常的。
- 启动成功后，默认会自动打开浏览器，地址是 <http://127.0.0.1:3080>。
- 如果没自动打开，手动把 `http://127.0.0.1:3080` 输入浏览器。
- **这个 PowerShell 窗口不要关**。关了服务就停了；下次用还得重新运行这条命令。
- 只想开服务、不自动开浏览器：`npx @deepseek-ai/dsh web --no-open`。

> 想固定安装、以后直接敲 `dsh`：
> ```powershell
> npm install -g @deepseek-ai/dsh
> dsh web
> ```
> 不装全局也完全够用。

---

## 第一次配置（在网页里点）

### 1. 填 DeepSeek API Key

打开网页后，点 **设置（Settings）→ 模型（Models）**。

找到 DeepSeek 卡片，把 API Key 粘进去，点保存。

- 保存后不用重启服务，立刻生效。
- Key 是只写的，保存后页面不会明文显示，这是正常的。
- 它存在你用户目录下的 `.dsh` 相关配置文件里，不会传给别处。

### 2. 选工作区

点 **选择工作区（Choose workspace）**，添加你要让 Agent 干活的文件夹，比如 `D:\agent练习`，然后选中它。

> 没选工作区之前，输入框是不能用的，这是正常的。

### 3. 开始干活

新建一个会话，发一句试试：

```
帮我看看这个文件夹里有什么，然后说明每个文件是干什么的。
```

它会读文件、列目录，遇到需要审批的操作会在网页上弹确认框。看清内容再点同意。

---

## 网页里常用的地方

| 位置 | 作用 |
|---|---|
| 设置 → 模型 | 换 API Key、加其他模型/中转 |
| 选择工作区 | 切换 Agent 能看到的文件夹 |
| 会话输入框 | 提需求；需要审批的操作会弹窗 |
| 插件/市场（如果版本里有） | 安装 dsh 插件 |

dsh 的插件生态叫「一切皆插件」，以后想扩展可以看官方文档的插件索引页：
<https://deepseek-harness.github.io/deepseek-harness/guide/plugin-market>

> 初学阶段不用碰插件，先把基础对话和审批用熟。

---

## 和 Claude Code 共用一个 Key

可以。同一个 DeepSeek API Key 在两边都能用，费用合并算。不用重复注册。

---

## 常见问题

**报错 `Unsupported engine` / `EBADENGINE`，或者启动直接失败**
Node 版本太旧。运行 `node -v` 看是不是低于 24.22.3，是的话去装新版 Node（路线一第 2 步），装完重开 PowerShell。

**`npx` 卡住不动 / 下载很慢**
先确认 npm 镜像已设置：`npm config get registry` 应输出 `https://registry.npmmirror.com/`。还慢就关掉重试一次。

**浏览器打不开 `127.0.0.1:3080`**
确认运行 `npx @deepseek-ai/dsh web` 的窗口还开着，并且里面没有报错。如果提示端口被占用，关掉之前开的 dsh 窗口再试。

**页面里模型不可选 / 发消息报错**
设置 → 模型里 Key 没保存成功，或者 Key 没余额。回 DeepSeek 平台确认余额和 Key 状态。

**以后怎么升级**
直接重新运行 `npx @deepseek-ai/dsh web` 就会拉最新版（如果装的是全局版，运行 `npm install -g @deepseek-ai/dsh@latest`）。预览版更新快，升级后界面变了别慌，以官方文档为准。