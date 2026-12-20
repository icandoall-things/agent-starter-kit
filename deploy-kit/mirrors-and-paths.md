# 镜像源与安装路径速查

这张表是给「没有代理」的同学准备的。所有地址都在 2026-12-20 实测可访问。

## 一、基础软件（Windows）

| 软件 | 国内镜像下载地址 | 备选 | 装完验证 |
|---|---|---|---|
| Git for Windows | <https://registry.npmmirror.com/-/binary/git-for-windows/v2.56.1.windows.2/Git-2.56.1.2-64-bit.exe> | `winget install --id Git.Git -e --source winget` | `git --version` |
| Node.js 24.22.3（x64） | <https://npmmirror.com/mirrors/node/v24.22.3/node-v24.22.3-x64.msi> | `winget install --id OpenJS.NodeJS.LTS -e` | `node -v`、`npm -v` |

> 为什么推荐 24.22.3：DeepSeek Harness 要求 Node `^24.22.3 || >=26.13.1`，Claude Code 要求 Node ≥ 18，装 24.22.3 两个都能用。

## 二、npm 镜像和 Agent 包

```powershell
npm config set registry https://registry.npmmirror.com
npm config get registry
```

| 包 | 安装命令 | 当前镜像版本（2026-12-20） |
|---|---|---|
| Claude Code | `npm install -g @anthropic-ai/claude-code@latest` | 2.1.353 |
| Codex CLI | `npm install -g @openai/codex` | 0.179.0 |
| DeepSeek Harness | `npx @deepseek-ai/dsh web` 或 `npm install -g @deepseek-ai/dsh` | 0.3.0-rc.4 |

说明：

- Claude Code 的 npm 包会按平台自动装 `@anthropic-ai/claude-code-win32-x64`，npmmirror 上都有，不需要代理。
- Codex 装完后的**登录**要访问 OpenAI，需要代理，镜像只解决下载。
- DeepSeek Harness 版本更新很快，以实际 `npx` 拉到的为准。

## 三、其他常用镜像

| 用途 | 地址 |
|---|---|
| pip（Python 包） | `pip install -i https://pypi.tuna.tsinghua.edu.cn/simple <包名>` |
| skills CLI（`npx skills`） | 走 npm 源，设好上面的 npmmirror 即可 |
| OfficeCLI 安装脚本 | `irm https://d.officecli.ai/install.ps1 \| iex`（官方地址，国内实测可用） |

## 四、API 和平台地址

| 平台 | 地址 | 说明 |
|---|---|---|
| DeepSeek 开放平台 | <https://platform.deepseek.com/> | 注册、创建 API Key、充值、看用量 |
| DeepSeek Anthropic 兼容接口 | `https://api.deepseek.com/anthropic` | 填在 `ANTHROPIC_BASE_URL` |
| DeepSeek 官方接入文档 | <https://api-docs.deepseek.com/zh-cn/quick_start/agent_integrations/claude_code/> | 命令和模型名以这里为准 |
| 阿里云云工开物（学生 300 元券） | <https://university.aliyun.com/> | 学生认证后领券 |
| 千问云高校计划 | <https://university.qianwenai.com/> | 同一张券，别重复领 |
| 千问 AI 平台控制台 | <https://platform.qianwenai.com/home> | 创建 Key、看用量 |
| 千问平台 Anthropic 接口 | `https://maas.qianwenaiapi.com/apps/anthropic` | 填在 `ANTHROPIC_BASE_URL` |
| Claude Code 官方文档 | <https://code.claude.com/docs/> | 进阶查文档 |
| DeepSeek Harness 文档 | <https://deepseek-harness.github.io/deepseek-harness/> | 进阶查文档 |
| Codex 官方文档 | <https://developers.openai.com/codex> | 需要代理访问 |
| skills 市场 | <https://skills.sh/> | 找 skill |

## 五、本机关键路径（Windows）

| 东西 | 路径 |
|---|---|
| Claude Code 配置文件 | `C:\Users\<你的用户名>\.claude\settings.json` |
| Claude Code 用户级 skills | `C:\Users\<你的用户名>\.claude\skills\` |
| npm 全局安装目录 | 运行 `npm config get prefix` 查看，通常是 `C:\Users\<你的用户名>\AppData\Roaming\npm` |
| 练习文件夹（建议） | `D:\agent练习` |
| 本仓库解压位置（建议） | `D:\agent-starter-kit` |

## 六、不需要代理 / 需要代理

| 操作 | 是否需要代理 |
|---|---|
| 下载 Git、Node（用上面的镜像） | 不需要 |
| `npm install`（设好 npmmirror） | 不需要 |
| Claude Code 接 DeepSeek 官方接口 | 不需要 |
| DeepSeek Harness 接 DeepSeek | 不需要 |
| Claude Code 接千问 AI 平台 | 不需要 |
| 领阿里云学生券、注册千问平台 | 不需要 |
| Codex 登录 ChatGPT / 使用 OpenAI | **需要** |
| 访问 GitHub、skills.sh | 通常可以直连，慢的话换网络 |

> 配置里如果开着代理软件，记得把 `api.deepseek.com`、`maas.qianwenaiapi.com` 加进 `NO_PROXY`，否则请求可能被代理拦截报错。