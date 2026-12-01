---
title: "扔掉印象笔记后，我用 Obsidian 搭了一套免费的第二大脑"
source_type: wechat
media_id: wechatarticle_57e176ed273359c3b8c2292040465450_b29cb6bd6224611674b6b86d41793c1e7449984765033866
ima_library: AI知识库
imported_at: 2026-10-15
tags: [ima-backup, AI知识库]
---

# 扔掉印象笔记后，我用 Obsidian 搭了一套免费的第二大脑

> 来源：微信公众号  |  知识库：AI知识库  |  备份于 2026-10-15
作者: 字节客栈

发布时间: 2026年4月24日 08:10

发布地点: 湖北

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/Lhx6rESmGxEO3ZnsicicKd5hslmU5F02vickibYozG18YRB3lrKAHbCHuxBW24Y3muA0rXNlYSo2zI8GCq9GYO5GS5t6LsKcciaAiayAj6oddibSJw/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=0)

最近干了一件很蠢的事。由于我的印象笔记软件到期，就不再想续费了，于是就全面转向 Obsidian 。以前我也尝试过 Obsidian ，但用起来很繁琐，就放弃了。借着这次机会，好好研究了一下 Obsidan ，把它的同步、美化、Ai 都浅尝辄止地体验了一番，感觉还蛮对我胃口的。

本来已经步入正轨了，昨天研究了一下印象笔记的导入，结果印象笔记太大，没做处理，上传到 gitee 迟迟上传不上去，于是把 git 签到一周前的分支，并且清理了 log 导致我近一周的笔记成果付诸东流，真真是气煞我也。

于是现在又需要重新来一遍，索性就把我这个过程记录下来并分享给大家。

注意：如果你不喜欢折腾，想上手就用一款笔记，那么 Obsidan 并不是适合你，这是一款非常极客的笔记软件，适合喜欢倒腾的朋友。一言蔽之，每一个 Obsidian 的用户，它的 Obsidan 都是都是不一样的。

2.1. 同步

要想玩转 Obsidian ，首先必须决定好同步方案。目前可选的同步方案有几种：官方、Git 、云盘、物理盘。

如果不想麻烦，就想上手即用，那么官方订阅服务是最佳方案，适用于所有不想折腾的用户，同步方案最佳、最安全、最简单。

如果有坚果云、百度云、苹果ICloud或微软 OneDrive，可以将整个 ObSidian 仓库用云盘同步。如果上述云盘服务也没有，最简便的办法就是带个 U 盘，随时随地将 Obsdian 放在你 U 盘里。

最后重点介绍一下 Git ，也是最折腾的白嫖方案。

1. 注册码云账号

码云 是中国最大的代码托管平台，在这里可以创建私有仓库，用于存放笔记。注册流程比较简单，这里不再赘述。

2. 创建私有仓库

登录码云后，点击右上角 + → 新建仓库，按以下方式填写：

仓库名称：随意，比如 KnowledgeBase（知识库）

路径：会自动生成，一般和仓库名一致

是否开源：选择 私有（笔记是个人隐私，千万不要选开源）

初始化仓库：不要勾选任何初始化选项（不要选 README、.gitignore、许可证），因为我们要把本地已有的 Obsidian 仓库推上去

点击「创建」，记下仓库的地址，有两种格式：

HTTPS：https://gitee.com/你的用户名/KnowledgeBase.git

SSH：git@gitee.com:你的用户名/KnowledgeBase.git

推荐使用 SSH 方式，配置好密钥后无需每次输入密码，体验更好。

3. 安装 Git

前往 Git 官网 下载并安装 Git。安装过程一路默认即可。

安装完成后，打开终端（Windows 上可以用 Win + R 输入 cmd），验证安装是否成功：

git --version

如果输出了版本号，说明安装成功。

4. 配置 Git 用户信息

首次使用 Git 需要配置你的身份信息，这两行命令只需要执行一次：

git config --global user.name "你的名字"
git config --global user.email "你的邮箱@example.com"

5. 配置 SSH 密钥

SSH 密钥相当于你和码云之间的"通行证"，配置好之后推送代码就不需要输入密码了。

第一步：生成 SSH 密钥

在终端中执行以下命令（把邮箱换成你自己的）：

ssh-keygen -t ed25519 -C "你的邮箱@example.com"

连续按 三次回车（使用默认路径、不设密码短语），密钥就生成好了。

第二步：查看公钥

cat ~/.ssh/id_ed25519.pub

会输出一段以 ssh-ed25519 开头的字符串，全选复制。

第三步：添加公钥到码云

打开码云 → 点击头像 → 设置 → 左侧菜单 SSH公钥 → 把复制的公钥粘贴进去 → 点击「确定」。

第四步：验证连接

ssh -T git@gitee.com

如果看到 Hi 用户名! You've successfully authenticated，说明 SSH 配置成功。

6. 初始化本地仓库并推送到码云

假设你的 Obsidian 笔记库位于 D:\Repo\Gitee\KnowledgeBase，在终端中进入该目录：

cd D:\Repo\Gitee\KnowledgeBase

然后依次执行：

# 初始化 Git 仓库
git init
# 创建 .gitignore 文件（下一节提供模板）
# 把后面的 .gitignore 内容写入仓库根目录
# 添加所有文件到暂存区
git add .
# 提交
git commit -m "初始提交：Obsidian 笔记库"
# 关联远程仓库（替换成你自己的 SSH 地址）
git remote add origin git@gitee.com:你的用户名/KnowledgeBase.git
# 推送到码云（首次推送，-u 设置上游分支）
git push -u origin master

⚠️ 重要提醒：如果你的笔记库中有大量文件（比如从印象笔记导入的大附件），首次推送可能会很慢甚至失败。码云免费版对单个文件有 100MB 的限制，仓库总大小建议不超过 500MB。如果有超大文件，建议先清理掉或放到其他地方。

推送成功后，打开码云仓库页面，你应该能看到你的笔记已经躺在那里了。

7. 安装 Obsidian Git 插件

手动执行 git push / git pull 当然可以，但每次都敲命令太麻烦了。Obsidian 的社区插件 Obsidian Git 可以帮你自动同步。

安装步骤：

打开 Obsidian → 左下角齿轮 设置 → 第三方插件 → 关闭 安全模式

点击 浏览，搜索 Obsidian Git，找到作者为 Vinzent03 的插件，点击 安装

安装完成后点击 启用

8. 配置 Obsidian Git 插件

启用插件后，进入 设置 → Obsidian Git，以下是我的推荐配置：

基础设置：

Vault backup interval（自动备份间隔）：设为 5 分钟（每 5 分钟自动 commit + push 一次）

Commit message（提交信息）：保持默认即可，也可以改成 vault backup: {{date}} 这样的模板

Auto pull on startup（启动时自动拉取）：✅ 开启（每次打开 Obsidian 先同步最新笔记）

Auto push after commit（提交后自动推送）：✅ 开启

可选设置：

Pull updates on startup：✅ 开启

Show status bar：✅ 开启（底部状态栏显示同步状态）

List modified files in commit message：按需开启，提交信息中会列出修改了哪些文件

配置好之后，插件就会自动帮你完成 add → commit → push 的全流程。你在 Obsidian 里写笔记，它在后台默默帮你同步到码云，几乎无感。

9. 第二台设备同步

当你换了另一台电脑或手机，想同步笔记时：

电脑端：

安装 Git 和 Obsidian

打开终端，克隆仓库到本地：

git clone git@gitee.com:你的用户名/KnowledgeBase.git D:\Repo\KnowledgeBase

用 Obsidian 打开克隆下来的文件夹作为仓库

安装并启用 Obsidian Git 插件，配置同上

开始愉快地写笔记，插件会自动处理后续同步

手机端（安卓/iOS）：

手机端相对麻烦一些：

安卓：可以使用 Termux + Git 的方式，或者使用第三方应用（如 Obsidian Git 的移动端方案）

iOS：由于系统限制，推荐使用 Working Copy（iOS 上的 Git 客户端）配合快捷指令来同步

手机端的 Git 同步体验不如电脑端丝滑，如果手机用得不多，建议以电脑为主，手机偶尔查看即可。

10. 配置 .gitignore

.gitignore 文件告诉 Git 哪些文件不需要同步。Obsidian 生成了很多缓存和工作区文件，这些文件如果同步了，不仅会增大仓库体积，还会导致多设备之间的冲突。

在你的仓库根目录创建 .gitignore 文件，内容如下：

# ==============================================
# 1. Obsidian 核心忽略（必加，防冲突+瘦身）
# ==============================================
# 工作区状态（打开的标签、面板布局，每台设备不同，必忽略）
.obsidian/workspace.json
.obsidian/workspace-mobile.json
.obsidian/app.json
# 缓存/索引（可重建，体积大、频繁变）
.obsidian/cache/
.obsidian/search.json
.obsidian/tags.json
.obsidian/starred.json
.obsidian/updates.json
# 插件相关（保留插件列表+manifest，忽略缓存/数据/安装包）
.obsidian/plugins/*/cache/
.obsidian/plugins/*/.cache/
.obsidian/plugins/*/node_modules/
.obsidian/plugins/*/dist/
.obsidian/plugins/*/*.log
.obsidian/plugins/*/*.tmp
# 保留插件清单与核心配置（不删这两行）
!.obsidian/community-plugins.json
!.obsidian/plugins/**/manifest.json
# 临时/回收站
.trash/
.obsidian/trash/
*.tmp
*.swp
*.swo
*~
# ==============================================
# 2. 系统/编辑器垃圾（跨平台通用）
# ==============================================
# macOS
.DS_Store
._*
.Spotlight-V100
.Trashes
# Windows
Thumbs.db
ehthumbs.db
Desktop.ini
# 编辑器/IDE
.vscode/
.idea/
*.code-workspace
# ==============================================
# 3. 常用插件专属忽略（按需加）
# ==============================================
# Dataview 缓存
.dataview/
# Excalidraw 临时/缓存
.excalidraw/
# Templater 临时
.templater.cache/
# Git 插件自身缓存
.obsidian/git/

2.2. 美化

Obsidian 原生的界面说不上丑，但也谈不上好看。好在 Obsidian 支持自定义主题，社区里有大量精美的主题可供选择。我最终选择了 AnuPpuccin，这是一个基于 Catppuccin 色彩体系的主题，颜值高、可定制性强，而且维护活跃。

1. 安装 AnuPpuccin 主题

打开 Obsidian → 左下角齿轮 设置 → 外观 → 找到 主题 一栏

点击 管理 按钮，在弹出的主题商店中搜索 AnuPpuccin

点击 使用，主题就会自动下载并激活

安装完成后，你的 Obsidian 瞬间就变好看了。AnuPpuccin 默认使用深色模式，整体配色柔和不刺眼，长时间写笔记也不会觉得累。

作者：AnubisNekhet，GitHub 主页

2. 安装 Style Settings 插件

AnuPpuccin 的强大之处在于它提供了海量的自定义选项，而这些选项需要通过一个社区插件 Style Settings 来调节。

设置 → 第三方插件 → 浏览 → 搜索 Style Settings

找到作者为 mgmeyers 的插件，点击 安装 → 启用

启用后，在设置页面中会出现 Style Settings 选项，里面包含了 AnuPpuccin 的所有可调参数。

3. 推荐配置

进入 设置 → Style Settings，你会看到 AnuPpuccin 的配置面板，展开后有很多选项。以下是我的推荐配置，你可以根据自己的喜好调整：

暗色主题扩展 → 启用开启后可以使用更多暗色主题的配色风味。

暗色主题风味 → DraculaAnuPpuccin 内置了多种风味可选，包括 Latte（浅色）、Frappe（冷色）、Macchiato（暖色）、Mocha（经典深色）等。我选的是 Dracula，紫绿配色非常酷。你也可以试试其他风味，比如 Nord、Gruvbox、Rosé Pine 等，总有一款适合你。

活动行样式 → 当前行边框编辑笔记时，当前光标所在行会用一条细边框高亮，比整行变色更清爽。

自定义复选框 → 启用开启后，Markdown 的复选框 - [ ] 和 - [x] 会显示为更好看的样式，有多种状态图标。

彩虹样式 → 全彩虹色标题（H1-H6）会显示为不同颜色的彩虹渐变效果，阅读长文档时层级分明，非常好看。

标题颜色 → 启用让各级标题拥有独立的颜色，增强视觉层次感。

文件图标 → 启用在文件列表中为不同类型的文件显示专属图标，比如 Markdown 文件、PDF、图片等，一目了然。

Callout 样式 → 按需选择 Callout 就是 Obsidian 中那种带颜色侧边框的引用块（> [!note] 等），可以调整它的样式风格。

4. 安装扩展配色方案（CSS Snippet）

AnuPpuccin 官方还提供了一个 Extended Color Schemes CSS 片段，额外提供了 20 多种配色风味，包括：

AMOLED Dark（纯黑背景，省电）

Atom

Biscuit

Coffee

Everforest

Flexoki

Kanagawa

Notion

Solarized

……等等

安装方法：

前往 AnuPpuccin 的 GitHub 仓库，在 README 中找到 Extended Color Schemes 的下载链接

下载 extended-colorschemes.css 文件

放到你的仓库下的 .obsidian/snippets/ 目录中

回到 Obsidian → 设置 → 外观 → CSS 代码片段，点击刷新按钮，启用 extended-colorschemes

启用后，在 Style Settings 的暗色主题风味选项中就能看到多出来的配色方案了。

5. 调整页面宽度

Obsidian 默认的编辑区域比较窄，对于宽屏用户来说浪费了很多空间。可以通过一个简单的 CSS 片段来扩展。

在 .obsidian/snippets/ 目录下新建一个 page-width.css 文件，内容如下：

body {
--file-line-width: 85rem;
}

默认值是 45rem，我改成了 85rem，你可以根据自己的屏幕大小调节。写好后同样在 设置 → 外观 → CSS 代码片段 中启用即可。

6. 快速切换主题风格

一个小技巧：在 Obsidian 中按 Ctrl + P（Mac 上是 Cmd + P）打开命令面板，输入 style，可以快速打开 Style Settings 的配置面板，随时随地调整主题风格，不用进设置页翻找。

总结：AnuPpuccin + Style Settings + Extended Color Schemes，这套组合拳打下来，你的 Obsidian 就从"能用"变成了"好用又好看"。颜值即正义，好看的界面会让写笔记这件事本身变得更愉快。

2.3. AI

AI 是 Obsidian 最让我兴奋的部分。市面上有很多 AI 笔记工具，但大多只是简单的对话问答。而 Claudian 不一样——它把 Claude Code（Anthropic 的编程智能体）直接嵌入到了 Obsidian 中，你的整个知识库就是 Claude 的工作目录。这意味着 Claude 不仅能聊天，还能直接读写你的笔记、搜索你的知识库、执行命令，是一个真正的 AI 协作者。

作者：Yishen Tu，GitHub 主页

1. 前置准备

在安装 Claudian 之前，你需要先准备好以下环境：

1. Claude Code CLI

Claudian 底层依赖 Claude Code CLI，所以需要先安装它。

打开终端，执行：

npm install -g @anthropic-ai/claude-code

安装完成后验证：

claude --version

2. 配置 API Key

Claudian 需要你的 Anthropic API Key 才能调用 Claude 模型。前往 Anthropic 控制台 创建一个 API Key。

注意：API 调用是按量计费的，建议在 Anthropic 控制台中设置用量上限，避免意外消费。

但是在国内我们基本上也告别 Anthropic 大模型了，可以选择国产的大模型，这里比较推荐 GLM、小米MiMo，这两个模型我都使用过，体验都很不错。GLM 注册后赠送 Token，有兴趣的朋友可以注册后自行体验。

我们以智谱 GLM 为例，介绍一下如何配置。所有的 API key 都需要使用配置环境变量，配置和切换都很麻烦，所以我们需要借助一个工具：CCSwitch 。登录 Github 下载适合自己版本，然后打开配置选择 Zhipu GLM，在智谱官网添加自己的 API Key 填入即可快速配置和切换大模型了。

![图片](https://mmbiz.qpic.cn/mmbiz_png/Lhx6rESmGxEjxKibcBuKVxKCCiaM3iaQX2RA4k59ia6lE1cvmjoCOfkF2UUKuFTbMicXwqGwuYicUoprWC4LjqoCIutua0YAq6HFKj74cHTGEEuAo/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=1)

image.png|577

2. 安装 Claudian

由于 Claudian 是一个比较新的社区插件，还没有上架 Obsidian 官方插件商店，需要手动安装：

前往 Claudian 的 GitHub Releases 页面，下载最新版本的 main.js、manifest.json、styles.css 三个文件

在你的 Obsidian 仓库中创建目录 .obsidian/plugins/claudian/

把下载的三个文件放入该目录

重启 Obsidian，进入 设置 → 第三方插件，在已安装插件列表中找到 Claudian，点击启用

启用后，Obsidian 左侧边栏会出现一个机器人图标 🤖，点击即可打开 Claudian 的聊天视图。现在你就可以和 Ai 聊天，让他给你干活了。

![图片](https://mmbiz.qpic.cn/mmbiz_png/Lhx6rESmGxEtAXf7Szfj8iaFmiaUrmBswHWc5tBGzqbDX0Vgl9GV99vxHW7Ahupygvuht6aYIk1tBIO9S6l9oyh8sLQWhKosibOcnuYZKnZAn0/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=2)

image.png

3. 基本使用

打开 Claudian 后，你会看到一个简洁的聊天界面，和使用 ChatGPT 类似，但能力远超普通的对话 AI。

聊天对话

直接在输入框中输入你的问题或指令，Claude 会基于你整个知识库来回答。它可以直接搜索你的笔记、读取文件内容，甚至帮你创建新的笔记。

内联编辑（Inline Edit）

这是 Claudian 最实用的功能之一。在编辑笔记时，选中一段文字，然后按 Ctrl + P 打开命令面板，输入 Inline edit，Claude 就会直接在你选中的位置修改文本，而不是在聊天窗口里给你一堆建议让你自己改。

你也可以直接在 Markdown 视图的光标位置让 Claude 帮你写作——光标放在哪里，Claude 就写到哪里。

命令面板命令

Claudian 注册了以下命令，都可以通过 Ctrl + P 命令面板调用：

命令

功能

Open chat view

打开 Claudian 聊天视图

Inline edit

内联编辑（选中文本或光标位置）

New tab

新建一个聊天标签页

New session

在当前标签页新建会话（清空上下文）

Close current tab

关闭当前标签页

建议：为 Open chat view 和 Inline edit 绑定快捷键，这样用起来更顺手。在 设置 → 快捷键 中搜索 claudian 即可找到这些命令。

多标签页

Claudian 支持同时打开最多 3 个标签页，每个标签页有独立的对话上下文。你可以一边让 Claude 帮你整理笔记，一边让它回答你的技术问题，互不干扰。

4. 窗口底部状态栏详解

打开 Claudian 聊天窗口后，在底部会看到一排状态指示器，这些是控制 Claude 行为的关键参数。以下逐一解释：

Model（模型）

当前使用的 Claude 模型。可选值包括：

模型

特点

haiku

最快、最便宜，适合简单问答和日常聊天

sonnet

平衡型，适合大多数任务

opus

最强，适合复杂推理和深度分析

我目前用的是 haiku，响应速度快，成本低。如果是处理复杂的笔记整理或深度分析任务，可以切换到 sonnet 或 opus。

Effort（努力级别）

控制 Claude 在回答前投入多少"思考精力"。可以理解为 Claude 的"认真程度"。

级别

说明

low

快速回答，不深入思考，适合简单问题

medium

适中的思考深度

high

深入思考，适合复杂任务，回答质量更高但速度更慢

我设置的是 high，因为我希望 Claude 认真对待每一次对话。如果只是问一些简单问题，可以临时调低以节省成本。

Thinking Budget（思维预算）

这是 Claude 的"深度思考"功能，类似于 OpenAI 的 o1 模型的推理模式。开启后，Claude 会在回答前先进行内部推理（"Think"），思考过程不会显示在最终回答中，但会让回答更准确。

选项

说明

off

关闭深度思考，直接回答

low

/ medium / high

不同程度的深度思考

深度思考会消耗更多的 token（= 更多钱），但对于复杂问题效果显著。日常使用可以保持 off，遇到难题时再开启。

Permission Mode（权限模式）

控制 Claudian 对你文件系统的操作权限。

模式

说明

yolo

完全信任模式，Claude 可以自由读写文件、执行命令，无需每次确认

acceptEdits

Claude 可以读取文件，但写入操作需要你确认

更严格模式

每次操作都需要手动确认

我用的是 yolo 模式，因为我信任 Claude 对我知识库的操作。如果你是初次使用，建议先从 acceptEdits 开始，熟悉之后再切换到 yolo。

5. 常用配置

Claudian 的配置文件位于 .claudian/claudian-settings.json，但大部分设置都可以在 Obsidian 的设置面板中完成。以下是几个值得关注的配置项：

自动标题生成 → 开启

开启后，每次新建对话，Claude 会根据对话内容自动生成一个标题，方便你回顾历史对话时快速定位。

最大标签页数 → 3

控制同时打开的标签页上限，默认 3 个。够用了，开太多反而容易混乱。

键盘导航

Claudian 内置了一套键盘快捷操作，在聊天窗口中（非编辑模式下）：

按键

功能

w

向上滚动聊天记录

s

向下滚动聊天记录

i

聚焦到输入框，开始输入

这套快捷键借鉴了 Vim 的风格，熟练之后可以完全脱离鼠标操作。

语言 → zh-CN

确保 Claudian 的界面语言为中文。

6. 使用技巧

让 Claude 帮你整理笔记

你可以对 Claude 说："帮我整理 01_工作笔记 文件夹下的所有笔记，按主题分类归档"。Claude 会扫描你的文件夹，读取每篇笔记的内容，然后帮你重新组织。

让 Claude 帮你写初稿

在任意位置打开 Inline Edit，告诉 Claude 你想写什么主题，它会帮你生成初稿，你可以直接在原地修改。

用 Claude 做知识问答

你积累了很多笔记，但找起来很麻烦？直接问 Claudian："我之前记录过哪些关于 Docker 部署的内容？"它会搜索你的知识库，把相关内容整理给你。

让 Claude 帮你执行命令

Claudian 可以执行终端命令，比如："帮我在当前目录创建一个 Python 虚拟环境并安装 requests 库"。它会直接帮你跑命令并返回结果。

总结：Claudian 把 Obsidian 从一个静态的笔记软件变成了一个有 AI 大脑的第二大脑。你负责积累知识，Claude 负责帮你整理、搜索、写作。这个组合，用过就回不去了。

(本文首发于微信公众号：字节客栈，未经授权，请勿转载。)
