# 一页纸验收清单

装完照着打勾。全勾上就算部署完成。

## 环境

- [ ] Windows 10 1809 及以上，64 位
- [ ] `git --version` 有输出
- [ ] `node -v` 显示 `v24.22.3` 或更高
- [ ] `npm -v` 有输出
- [ ] `npm config get registry` 输出 `https://registry.npmmirror.com/`

## Claude Code

- [ ] `claude --version` 显示版本号
- [ ] `C:\Users\<你的用户名>\.claude\settings.json` 存在且 JSON 格式正确
- [ ] 配置里的 `ANTHROPIC_BASE_URL` 是 `https://api.deepseek.com/anthropic`
- [ ] `ANTHROPIC_AUTH_TOKEN` 已填入自己的 DeepSeek Key（发截图/提问时记得遮住）
- [ ] DeepSeek 平台里有少量余额（比如 10 元）

## 连通性验收

- [ ] 新开 PowerShell，运行 `claude -p "只回复两个字：成功"`，输出「成功」
- [ ] 启动 `claude` 后输入 `/status`，显示的是 DeepSeek 接口

## 第一次使用

- [ ] 能在 `D:\agent练习` 里启动 `claude`
- [ ] 发出「写 hello.py 并运行」，同意权限后看到 `Hello Agent`
- [ ] 知道权限弹窗要看清楚再选，不使用「跳过所有确认」
- [ ] 知道贴图用 `Alt+V`
- [ ] 知道 `/clear`、`/exit`、`/status` 怎么用

## 安全

- [ ] API Key 没有发给任何人、没有贴到任何聊天里、没有上传 GitHub
- [ ] 重要资料有备份

## 可选加分项（不是必须）

- [ ] 看过 `docs/06-skills.md`，装了一两个用得上的 skill
- [ ] 看过 `docs/07-prompting.md`，知道怎么把需求说清楚
- [ ] 看过 `docs/05-qianwen-300.md`，领了学生券并切换验证通过

---

如果有一项没勾上，去 `docs/08-troubleshooting.md` 按现象找原因。