# 05 · 学会之后：领阿里云 300 元学生券，切到千问 AI 平台

**建议先用路线一把基本操作用熟，再来做这一篇。** 第一次配置最容易出错，先用最简单的直连跑通，心里有底。

这一篇讲三件事：

1. 怎么领阿里云的学生 300 元券
2. 怎么把 Claude Code 切到千问 AI 平台（还是用 DeepSeek 模型）
3. 我踩过的坑，尤其是 **400 报错**

---

## 一、领 300 元券

1. 打开阿里云「云工开物」：<https://university.aliyun.com/>
2. 用阿里云账号登录，按页面提示完成**学生身份认证**（一般要学信网信息或学生证）。
3. 认证通过后领取 **300 元无门槛学生代金券**。

注意事项：

- 千问云高校计划 <https://university.qianwenai.com/> 和阿里云云工开物是**同一张券**，不要重复领，也不能领两次。
- **用领券的同一个阿里云账号**去登录和使用千问 AI 平台，券才能自动抵扣。
- 券有使用范围限制，具体能抵扣哪些产品以领取页面的规则为准。

---

## 二、在千问 AI 平台创建 API Key

1. 打开控制台：<https://platform.qianwenai.com/home>
2. 登录后进入 API Key 页面，创建一个新的 Key。
3. 千问平台的 Key 一般以 `sk-ws-` 开头，复制保存好，只显示一次。

> 用量在哪看：控制台 → **用量分析 → 按量付费**。这里能看到调用次数、Token 用量和每次请求的明细。
> 「账单」页在纯券抵扣、没有余额时可能显示 ¥0.00，这不代表没用量；券的扣减去阿里云「费用与成本 → 卡券」里看。

---

## 三、把 Claude Code 切到千问平台

还是改同一个文件：`C:\Users\<你的用户名>\.claude\settings.json`。

### 第 1 步：备份当前配置

```powershell
Copy-Item "$env:USERPROFILE\.claude\settings.json" "$env:USERPROFILE\.claude\settings.json.bak-deepseek" -Force
```

### 第 2 步：改 `env` 段

把 `env` 换成下面这样（Key 换成千问平台创建的 `sk-ws-...`）：

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://maas.qianwenaiapi.com/apps/anthropic",
    "ANTHROPIC_AUTH_TOKEN": "sk-ws-你的千问平台Key",
    "ANTHROPIC_MODEL": "deepseek-v4.1-flash-1214",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "deepseek-v4.1-flash-1214",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "deepseek-v4.1-flash-1214",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "deepseek-v4.1-flash-1214",
    "CLAUDE_CODE_MAX_CONTEXT_TOKENS": "1000000",
    "NO_PROXY": "maas.qianwenaiapi.com,api.deepseek.com,localhost,127.0.0.1",
    "no_proxy": "maas.qianwenaiapi.com,api.deepseek.com,localhost,127.0.0.1",
    "CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1"
  }
}
```

几个**必须一字不差**的地方：

| 项 | 必须是 | 容易写错成 |
|---|---|---|
| `ANTHROPIC_BASE_URL` | `https://maas.qianwenaiapi.com/apps/anthropic` | `/compatible-mode/v1`（那是 OpenAI 兼容地址）、末尾多一个 `/`、末尾多 `/v1` |
| 模型名 | `deepseek-v4.1-flash-1214` | 裸别名 `deepseek-v4.1-flash`（不在文档里）、加 `[1m]` 后缀（千问端点不认，会报 Model not exist） |
| 上下文变量 | `CLAUDE_CODE_MAX_CONTEXT_TOKENS` = `1000000` | 不设（Claude Code 会按 200k 提前压缩） |
| 代理排除 | `NO_PROXY` 里要有 `maas.qianwenaiapi.com` | 开着代理没排除，请求被代理拦截 |

> 官方文档里也可能写成 `https://cn-beijing.maas.qianwenaiapi.com/apps/anthropic`，带地域前缀。两个地址都是千问平台的，哪个通就用哪个；本教程用的是实测通过的 `https://maas.qianwenaiapi.com/apps/anthropic`。

### 第 3 步：验收

新开一个 PowerShell 窗口：

```powershell
claude -p "只回复两个字：成功"
```

返回「成功」就切换好了。进入 `claude` 后输入 `/status`，应该显示千问平台的接口。

### 第 4 步：想切回 DeepSeek 官方直连

把第 1 步备份的文件恢复回去：

```powershell
Copy-Item "$env:USERPROFILE\.claude\settings.json.bak-deepseek" "$env:USERPROFILE\.claude\settings.json" -Force
```

然后新开窗口验证。

---

## 四、我踩过的坑：400 报错

第一次配置的时候我遇到过 **400 error**，折腾了好一阵。后来总结出两条经验，你直接照做能省很多时间。

### 教训 1：不要正在用 Agent 的时候让它改自己的配置

比如你正在 Claude Code 会话里，让它去帮你改 `settings.json` 里的接口地址或 Key——它把配置一改，**当前这个会话的下一句话就会报 400**，因为连接本身断了。更麻烦的是，断了之后你没法继续在会话里让它改回来。

正确做法：

- 配置一律在**另一个窗口**里手动改，或者让**豆包**（另一个 AI，跟你当前 Agent 没关系）一步步指导你改；
- 改完新开一个终端窗口，用 `claude -p "只回复两个字：成功"` 验证；
- 改之前先备份 `settings.json`，改坏了直接恢复。

### 教训 2：用豆包来指导环境配置，实测有效

我自己配置环境的时候用的是豆包：把需求、镜像地址、报错原文发给它，让它告诉你下一步敲什么命令，比让正在运行的 Agent 自己改配置稳得多。

仓库里的 [deploy-kit/doubao-prompt.md](../deploy-kit/doubao-prompt.md) 就是按这个思路写的，直接可以发给豆包用。

### 400 报错的排查顺序

1. **地址**：是不是 `https://maas.qianwenaiapi.com/apps/anthropic`？结尾有没有多写 `/v1/` 或 `/`？是不是错用了 `/compatible-mode/v1`？
2. **模型名**：千问平台必须用 `deepseek-v4.1-flash-1214`，不能带 `[1m]`。
3. **Key**：是不是用了 DeepSeek 官方的 `sk-` Key 而不是千问的 `sk-ws-` Key？是不是有空格或换行？
4. **代理**：`NO_PROXY` 有没有包含 `maas.qianwenaiapi.com`？开着代理时有没有把它排除了？
5. **JSON 格式**：中文引号、多逗号、缺括号都会让配置读不出来。可以用在线 JSON 校验器或者 `node -e` 检查。
6. 还不行：把报错原文（不要带 Key）发给豆包，让它逐条对照。

---

## 五、费用参考（千问平台，2026-12 实测价，以官网为准）

`deepseek-v4.1-flash` 在千问平台的按量价格（单位：元 / 百万 tokens）：

| 时段 | 输入 | 缓存命中 | 输出 |
|---|---|---|---|
| 闲时 | 1 | 0.02 | 4 |
| 忙时 | 2 | 0.04 | 8 |

忙时指北京时间周一至周五 9:00–12:00、14:00–18:00；其余时间和周末、法定节假日都算闲时。

学生 300 元券按这个价格用很久。注意长对话会反复发送上下文，虽然大部分会命中缓存，但聊得越长越费，任务结束记得 `/clear`。

---

## 六、常见问题

**领券页面提示已经领过**
用同一个阿里云账号去千问云高校计划页面登录看看，券应该已经在账户里了。

**用量页有调用但账单是 ¥0.00**
正常。纯券抵扣、没有余额时账单页可能显示 ¥0。去阿里云「费用与成本 → 卡券」看抵扣记录。

**切换后很慢**
千问端点下模型思考 token 较多，单轮 10–30 秒是常见现象；同时确认代理没有把 `maas.qianwenaiapi.com` 拦进代理。可以把 `CLAUDE_CODE_EFFORT_LEVEL` 临时调低试试，但输出质量可能下降。

**切换后 Claude Code 的 `/status` 里模型名不认识**
正常，DeepSeek 模型名不是 Claude 系名字；只要 `claude -p` 能通就没问题。