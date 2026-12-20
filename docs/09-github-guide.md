# 09 · GitHub 注册与使用简单教程

这篇给没碰过 GitHub 的同学。会注册、会下载本仓库、会提 Issues 就够了。

---

## 一、注册账号

1. 浏览器打开 <https://github.com>
2. 点右上角 **Sign up**。
3. 按提示填：
   - 邮箱（用学校邮箱或个人常用邮箱都行）
   - 密码（至少 8 位，建议字母+数字）
   - 用户名（英文、数字、连字符，设了以后改起来麻烦，想好再填；一般用拼音）
4. 完成人机验证，收邮箱里的验证码填进去。
5. 注册完成后登录，右上角头像可以改资料。

> 国内访问 GitHub 有时慢或打不开，换手机热点、刷新重试，或者稍后再试。不要用来路不明的「加速器/破解工具」。

---

## 二、找到并下载本仓库

仓库地址：<https://github.com/icandoall-things/agent-starter-kit>

### 方法 A：直接下载 ZIP（推荐，最简单）

1. 打开上面的网址。
2. 点页面右上方绿色的 **`<> Code`** 按钮。
3. 在弹出菜单里点 **Download ZIP**。
4. 下载完成后解压，放到 **`D:\agent-starter-kit`**（不要放桌面或 C 盘根目录）。
5. 打开解压后的文件夹，先看 `README.md`。

### 方法 B：用 git 命令克隆（装过 Git 之后）

在 PowerShell 里：

```powershell
cd D:\
git clone https://github.com/icandoall-things/agent-starter-kit.git
cd agent-starter-kit
```

以后仓库更新了，在这个文件夹里运行 `git pull` 就能拿到新版。

---

## 三、下载之后先看什么

1. `README.md` —— 总入口和目录
2. `docs/00-roadmap.md` —— 学习顺序
3. `docs/02-claude-code-deepseek.md` —— 先装这个
4. 不想自己敲命令：`deploy-kit/doubao-prompt.md`

---

## 四、GitHub 上常用的几个按钮

| 按钮 | 意思 |
|---|---|
| **Star** | 收藏，相当于点赞。右上角 Star 一下，方便以后在自己的 Star 列表里找到 |
| **Watch** | 关注仓库更新通知，初学可以选 Ignore 或只接重要通知 |
| **Fork** | 把别人的仓库复制一份到你自己的账号下，你可以随便改 |
| **Code → Download ZIP** | 下载整个仓库的压缩包 |
| **Issues** | 提问、报 bug、提建议的地方 |
| **Releases** | 有些项目在这里放打包好的版本 |

---

## 五、有问题怎么提 Issue

1. 打开仓库页面，点顶部的 **Issues**。
2. 点 **New issue**。
3. 标题写清楚问题，比如「Windows 11 安装 Claude Code 后提示 claude 不是内部或外部命令」。
4. 正文写：
   - 你做到哪一步（对应文档的文件名）
   - 你运行了什么命令
   - 完整的报错文字
   - 你的系统版本（比如 Windows 11）
   - **不要贴 API Key**
5. 提交后等回复。

---

## 六、把自己改的东西存到自己的 GitHub（选读）

如果你想把接好的笔记、自己写的代码传到 GitHub：

### 网页上传（最简单）

1. 右上角 `+` → **New repository**，起名字，选 Public 或 Private，点 Create。
2. 在新仓库页面点 **uploading an existing file**，把文件拖进去，点 **Commit changes**。

### 用 git 命令

第一次用先设置身份（只做一次）：

```powershell
git config --global user.name "你的名字或用户名"
git config --global user.email "你注册 GitHub 用的邮箱"
```

在项目文件夹里：

```powershell
git init
git add .
git commit -m "第一次提交"
git branch -M main
git remote add origin https://github.com/你的用户名/仓库名.git
git push -u origin main
```

推送时会要求登录。GitHub 现在不支持用密码推送，要在网页 **Settings → Developer settings → Personal access tokens** 里生成一个 token 当密码用；或者装 GitHub CLI 后用 `gh auth login` 登录。

> 提醒：上传前检查一下，别把 API Key、密码、个人隐私文件传上去。`settings.json` 里如果有 Key，千万不要提交。

---

## 七、常见问题

**打不开 github.com**
换网络（手机热点）再试；用浏览器的无痕模式排除缓存/插件干扰；确认不是校园网屏蔽。

**下载 ZIP 很慢**
文件不大，耐心等；或者用手机热点。也可以让已经下载好的同学通过 U 盘/网盘传给你。

**注册时收不到验证邮件**
看垃圾邮件箱；换一个邮箱；等几分钟重发。

**GitHub 界面是英文看不懂**
浏览器装翻译插件，或者右键「翻译成中文」。常用按钮就是上面那张表里的几个。