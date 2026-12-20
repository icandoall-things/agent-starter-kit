# skills 目录说明

这个目录里放的是可以直接拷进 Claude Code 用的 skill。详细原理和 8 个 skill 的介绍看 [../docs/06-skills.md](../docs/06-skills.md)。

## skill 放哪里

Windows 用户级目录：

```
C:\Users\<你的用户名>\.claude\skills\<skill名>\SKILL.md
```

在 PowerShell 里可以这样一次性建好目录：

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills" | Out-Null
```

## 本仓库直接附带的 3 个

把对应文件夹**整个复制**到 `%USERPROFILE%\.claude\skills\` 下：

| 文件夹 | 说明 | 额外依赖 |
|---|---|---|
| `markitdown/` | 读 PDF / Word / Excel / PPT（精简通用版） | `pip install "markitdown[all]" -i https://pypi.tuna.tsinghua.edu.cn/simple` |
| `human-writing/` | 中文去 AI 味写作（MIT 协议，原样附带） | 无 |
| `grill-me/` | grilling 的快捷别名 | 需要另外装 grilling |

复制示例（在 PowerShell 里，把路径换成你解压仓库的位置）：

```powershell
$src = "D:\agent-starter-kit\skills"
$dst = "$env:USERPROFILE\.claude\skills"
New-Item -ItemType Directory -Force $dst | Out-Null
Copy-Item "$src\markitdown"   $dst -Recurse -Force
Copy-Item "$src\human-writing" $dst -Recurse -Force
Copy-Item "$src\grill-me"      $dst -Recurse -Force
```

## 从 skills.sh 在线安装的 5 个

先确认 npm 已换国内镜像（`npm config get registry` 输出 `https://registry.npmmirror.com/`），然后在 PowerShell 里运行：

```powershell
npx skills add vercel-labs/skills@find-skills -g -y
npx skills add panniantong/agent-reach@agent-reach -g -y
npx skills add mattpocock/skills@grilling -g -y
npx skills add mattpocock/skills@handoff -g -y
npx skills add officecli/officecli@officecli -g -y
```

> `officecli` skill 还需要安装它的命令行工具：`irm https://d.officecli.ai/install.ps1 | iex`
>
> `agent-reach` 比较重，部分平台需要额外安装工具或登录，新手可以先不装。

## 装完怎么确认

在任意文件夹启动 `claude`，输入 `/` 看弹出列表里有没有对应的 skill 名称；或者直接输入 `/find-skills`、`/markitdown` 等试试。