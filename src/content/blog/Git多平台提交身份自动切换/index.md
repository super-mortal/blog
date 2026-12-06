---
title: '用 includeIf 让 Git 按文件夹自动切换提交身份'
slug: 'git-includeif-auto-switch-identity'
description: '我平时只用 GitHub，到学校工作后团队为方便国内服务器快速拉取代码，统一改用 GitCode。于是变成一台电脑往两个平台推，两边邮箱不一样，后推的那个总是不认提交。用 includeIf 按目录加载身份配置，一次设好永久生效，扩到三个平台也照抄。'
publishDate: 2026-12-06
tags:
  - Git
  - GitHub
language: '中文'
category: 教程
---

## 我的问题：全局配置只有一个值

我这台电脑要同时往两个平台推代码：个人的东西在 GitHub，学校团队的仓库在 GitCode。原因很实际——国内服务器从 GitCode 拉代码快，不用挂着干等。

一开始我担心的是密钥，后来发现密钥根本不是问题。卡住我的是提交邮箱：两个平台账号名可以一样，邮箱却得各用各的，而 `git config --global user.email` 只有一个坑位，填了就管全局。

Git 判断「这次提交是谁写的」，只看 commit 里那条 author email。跟你从哪台机器推、用哪把密钥推，一点关系都没有。

于是就出现一种很别扭的状态：推送成功，一个报错都没有，但平台不认这个邮箱。头像变成灰疙瘩，主页的贡献格子也不亮。你还不知道该从哪儿查起。

每次手动改也不是不行，问题是我会忘。

## 分清楚：署名和进门是两件事

我一开始把这两件事搅在一起，后来才发现它们完全独立：

| | **署名**（算不算你写的） | **进门**（能不能推上去） |
|---|---|---|
| 由什么决定 | `user.email` | SSH 密钥 / HTTPS 密码 |
| 配错了会怎样 | 静默不归属，**不报错** | 直接失败，**有报错** |
| 排查难度 | 高（没报错，只能看网页） | 低（报错信息明确） |
| 本文解决 | ✅ | ❌ 不涉及 |

> **小提示**：能推上去不代表署名对，署名对也不代表能推。遇到「提交不是我的」和「推不上去」，是两条完全不同的排查线。

下面只讲署名这一侧。密钥那边保持原样，不用碰。

## 一、每个平台认哪个邮箱

动手之前先确认一件事：每个平台到底认哪个邮箱。这个填错了，后面全白忙。

### 平台分配的隐私邮箱（noreply）

两家都能让提交记录里不露真实邮箱，但生成方式不一样：

```
GitHub：1234567+username@users.noreply.github.com
GitCode：username@noreply.gitcode.com
```

GitHub 这个得自己去开：Settings → Emails → 勾选「Keep my email addresses private」，之后提交邮箱就会被替换成上面那种形式。前面那串数字是账号 ID，不是随便编的编号，写错一位平台就不认。

GitCode 那边更像是默认就给了：平台直接用 `用户名@noreply.gitcode.com` 当你的提交身份。我在它的 CLA 校验提示里见过原话——「the email used in the commit is platform default email: \*\*\*@noreply.gitcode.com」，说的就是这个，不是某个开关的产物。

> **注意**：GitCode 这个默认邮箱是在你还没绑定提交邮箱时才生效的。一旦在「邮箱管理」里加了真实邮箱并设为提交邮箱，提交就该用你绑定的那个，否则贡献归属和 CLA 校验都可能对不上。这层行为以你账号当时的设置为准，我核对的时间是 2026-12-06。

### 也可以直接用真实邮箱

前提是这个邮箱已经在平台账号里添加并验证过。

怎么确认验证过？看历史提交最快。如果之前推过代码、网页上显示在你名下，说明邮箱早就绑好了。

我用的另一个办法是查 GitHub 的 API：

```bash
curl -s "https://api.github.com/repos/<用户名>/<仓库名>/commits?per_page=1"
```

返回的 JSON 里如果 `author.login` 是你的用户名，就说明这条提交的邮箱已经和账号关联上了。我查到自己历史提交里 `author.login` 正常返回用户名，才放心把这个邮箱继续用在 GitHub 侧。

> **注意**：查之前先确认这个仓库是公开的，私有仓库的 API 要带 Token。

## 二、一个身份一个文件

两个平台就建两个文件，都放在用户目录下：

```bash
# GitHub 身份
# 文件名：~/.gitconfig-github
[user]
	name = 你的用户名
	email = 你在 GitHub 用的邮箱
```

```bash
# GitCode 身份
# 文件名：~/.gitconfig-gitcode
[user]
	name = 你的用户名
	email = 你在 GitCode 用的邮箱
```

Windows 下 `~` 就是 `C:\Users\你的用户名\`。

> **小提示**：文件名随意，`includeIf` 里写对就行。我习惯用「平台名」做后缀，过半年再看也知道是干嘛的。

## 三、在全局配置里按目录挂规则

打开 `~/.gitconfig`，在末尾加上两段：

```ini
[includeIf "gitdir/i:F:/github/"]
	path = ~/.gitconfig-github

[includeIf "gitdir/i:F:/gitcode/"]
	path = ~/.gitconfig-gitcode
```

`includeIf` 字面意思就是「满足条件才加载」。这行语法第一次看挺别扭，拆开就明白了：

| 片段 | 含义 |
|---|---|
| `gitdir` | 判断依据是「仓库所在目录」，不是当前终端在哪 |
| `/i` | 忽略大小写，`F:` 和 `f:` 都算命中 |
| `F:/github/` | 目标路径，一律用正斜杠 |
| 末尾的 `/` | 这个文件夹**以及它下面所有子孙目录**都算命中 |
| `path` | 命中后加载哪个文件 |

关键是那个末尾的斜杠——漏了它只会匹配文件夹本身，里面的项目一个都不生效。

配置读取的顺序是这样的：

```
系统级配置 → 全局配置（含 includeIf 加载的内容）→ 仓库自己的 .git/config
```

后读到的盖掉先读到的。所以全局那个 `[user]` 是兜底，只有命中规则时才会被换掉。

## 四、把项目放对文件夹

这步没有任何命令，纯靠人：

```
F:\github\     ← 所有推 GitHub 的项目放这里
F:\gitcode\    ← 所有推 GitCode 的项目放这里
```

现有项目直接移过去就行，`git` 目录跟着走，远程地址不用改。

> **注意**：`git clone` 之前就得想好放哪。放错了不报错，只是署名悄悄变了——这是整套方案里唯一需要人工保证的事。

## 五、验证：问 Git 自己

配置文件写得再漂亮也没用，得看 Git 实际会拿谁去提交。有个命令专门查这个：

```bash
git var GIT_AUTHOR_IDENT
```

它输出下一次提交真正会写进去的作者信息，格式是「名字 <邮箱> 时间戳 时区」：

```
super-mortal <me@example.com> 1793535682 +0800
super-mortal <noreply@gitcode.example> 1793535682 +0800
```

上面两行是我在两个不同仓库里跑出来的（邮箱换成了占位符），一行一个平台。

我把几种场景都试了一遍：

| 场景 | 结果 |
|---|---|
| 已有的 GitHub 仓库 | 命中 GitHub 身份 ✅ |
| 已有的 GitCode 仓库 | 命中 GitCode 身份 ✅ |
| 项目里的**深层子目录**（如 `models/`、`src/`） | 和仓库根目录一致 ✅ |
| 全新 `git init` 的仓库 | 按所在文件夹命中 ✅ |
| 放在**其他盘**的仓库 | 回落到全局默认 ✅ |

最后一条最容易被忽略：没命中任何规则的仓库，用的还是全局那个默认值。全局配置别乱填，它是最后一道兜底。

想确认当前仓库用的是哪个身份，一行就够：

```bash
git config user.email
```

## 六、加到三个平台

三个怎么办？没有新东西，照着加一条。

假设第三个平台的项目放在 `F:\<平台名>\`：

```ini
[includeIf "gitdir/i:F:/github/"]
	path = ~/.gitconfig-github

[includeIf "gitdir/i:F:/gitcode/"]
	path = ~/.gitconfig-gitcode

[includeIf "gitdir/i:F:/<平台名>/"]
	path = ~/.gitconfig-<平台名>
```

再建第三个文件 `~/.gitconfig-<平台名>`：

```ini
[user]
	name = 你的用户名
	email = 你在该平台用的邮箱
```

第四个、第五个照样抄。`includeIf` 之间互不干扰，顺序也不影响结果，只要各自的路径范围不重叠。

配完之后，推送命令一个字都不用改：

```bash
cd F:\github\某个项目
git add .
git commit -m "xxx"
git push
```

在哪个文件夹里敲，用的就是那个身份。

> **小提示**：如果某个平台只有一个项目、也不打算再加，其实不用单独建文件夹，直接在那个项目的 `.git/config` 里写 `user.email` 更省事。文件夹方案适合「平台多、项目多、懒得每次想」的情况。

## 七、几个坑

### 坑 1：目录放错了，静默不归属

在 GitCode 的文件夹里 `git clone` 了一个 GitHub 仓库，推送完全成功，但提交写的是 GitCode 的邮箱，GitHub 那边就不认。

全程零报错，只有你去网页上看提交记录才会发现。推之前花三秒钟：

```bash
git config user.email
```

### 坑 2：仓库自己的配置优先级最高

如果某个仓库的 `.git/config` 里已经写死了 `user.email`，它会盖掉 `includeIf` 的结果。三层优先级是：

```
仓库 .git/config  >  includeIf 加载的  >  全局默认
```

排查时这么看：

```bash
git config --show-origin user.email
```

它会告诉你这个值来自哪个文件，一眼定位是谁在生效。

### 坑 3：已经推上去的历史不会变

改配置只影响之后的新提交。历史里那些写死的邮箱，除非用 `git filter-repo` 重写历史再强推，否则永远是原样。

我的判断是：为了一条提交记录去重写历史、还得通知所有协作者重新 clone，不值当。让它过去，从下一个提交开始干净就行。

### 坑 4：路径写法

- 一律用正斜杠（`F:/github/`），反斜杠在配置文件里是转义符
- 末尾的 `/` 不能省，省了就不匹配子目录
- 盘符大小写理论上敏感，加 `/i` 就免了这个纠结

### 坑 5：改完不用重启终端

Git 每次执行命令都会重新读配置，改完立刻生效。不用关终端，也不用重启电脑。
