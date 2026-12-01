---
title: "obsidian-skills 官方技能集完全指南：装 5 份说明书，AI 立刻懂 Obsidian"
source_type: wechat
media_id: wechatarticle_cls1_57e176ed273359c3b8c2292040465450_0ddddfcc0a9536a91f1a5728a7836ac27449984765033866
ima_library: AI知识库
imported_at: 2026-11-26
tags: [ima-backup, AI知识库]
---

# obsidian-skills 官方技能集完全指南：装 5 份说明书，AI 立刻懂 Obsidian

> 来源：微信公众号  |  知识库：AI知识库  |  备份于 2026-11-26
作者: 盍曰AI

发布时间: 2026年10月5日 19:32

发布地点: 黑龙江

AI 写的笔记全是普通 Markdown 链接、双链全断？kepano（Obsidian CEO）亲自维护的 obsidian-skills，5 个技能教会 Agent 写 wikilink、建 Bases、画 Canvas、用 CLI、抓网页。附安装三法、5 技能对照表和写库前的三条铁律。

obsidian-skills 官方技能集完全指南：装 5 份说明书，AI 立刻懂 Obsidian

先说我翻车的现场。

我让 Claude Code 帮我给 60 篇旧笔记批量补内链。它干得挺勤快，打开一看——写的全是 [标题](另一篇.md) 这种普通 Markdown 链接。链接本身能跳，但 Obsidian 的图谱不认、反链面板不认，等于白链。callout 更惨，> [!WARNING] 被它写成了一行普通引用。我提到 Bases，它直接反问我这是什么文件格式。

问题不在 AI 笨，在它没读过 Obsidian 的规矩。它眼里的库就是一堆 txt。

解法是官方出的：obsidian-skills，GitHub 上 kepano 维护的仓库。kepano 本名 Steph Ango，Obsidian 的 CEO，Minimal 主题作者。老板亲自给 AI 写说明书，这背书没得挑。

先纠正一个数字：这系列的提案草稿里写的是"7 个 Workflow"，我实际清点过仓库——现在是 5 个技能。写的过程中官方还在活跃更新，哪天变成 6 个 7 个也正常，装的时候自己数一遍为准。

obsidian-skills 不是一个你能从 Obsidian 第三方插件市场搜到的东西。它是一组 SKILL.md 纯文本文件，遵循开放的 Agent Skills 规范，装在 Agent 这一侧。Claude Code、Codex CLI、OpenCode 这些主流 Agent 都认。

一句话讲原理：Agent 干活前会先翻相关技能的说明书，照着规矩写文件。技能不改动 Obsidian 本身，连一行代码都不碰。

这也是它和社区插件的本质区别，别装错地方：

对比项

obsidian-skills

社区插件

装在哪

Agent 侧（.claude/skills/ 等目录）

Obsidian 内，第三方插件目录

改不改 Obsidian

不改，纯说明书

会注入代码、改 UI

怎么卸载

删文件夹

插件面板禁用/卸载

谁在用

Claude Code / Codex / OpenCode

Obsidian 本体

许可

MIT，全开放

各家不同

技能

管什么

典型场景

obsidian-markdown

Obsidian 风味 Markdown：wikilink、嵌入、callout、frontmatter 属性

让 AI 补内链、写日报，链接格式一次到位

obsidian-bases

.base

文件格式：视图、筛选、公式

让 AI 生成"按状态分组的项目库"

json-canvas

.canvas

的 JSON Canvas 规范：节点、连线、分组

让 AI 把会议纪要画成依赖图

obsidian-cli

官方 CLI 的 115 个命令怎么调

让 Agent 挪文件不断链（上一篇讲过）

defuddle

网页 → 干净 Markdown，去掉广告导航

让 AI 剪藏网页进库，省 token

我这台机器上装了其中三个：obsidian-markdown、obsidian-bases、json-canvas，都是我高频用的；obsidian-cli 和 defuddle 留着按需装。

装完最明显的变化：AI 写的内链全是 [[双链]]，frontmatter 的 tags 会写成数组让 Dataview 和 Bases 都能查，callout 语法不再写错。一句话，它开始像 Obsidian 用户一样写文件，而不是像程序员一样。

路线 A：Claude Code 插件市场（最省事）

在 Claude Code 里敲两条命令（注意是聊天框里，不是终端）：

/plugin marketplace add kepano/obsidian-skills
/plugin install obsidian@obsidian-skills

路线 B：npx 交互安装（任何 Agent 都行）

终端里跑：

npx skills add https://github.com/kepano/obsidian-skills

装到一半会问两件事：选哪些技能（空格勾选，我建议全选），装到哪些 Agent（列表里 73 个，Claude Code 在里面翻一翻）。

路线 C：手动拷文件（最透明）

把仓库里对应技能的文件夹，拷到 Agent 的技能目录：Claude Code 是项目的 .claude/skills/ 或全局 ~/.claude/skills/；Codex 是 ~/.codex/skills/；OpenCode 是 ~/.opencode/skills/，放进去自动识别。

装完不用配置。Agent Skills 规范有个"渐进披露"设计：技能文件平时不占上下文，你提到相关话题（比如"帮我建个 Base"）时 Agent 才去读对应的 SKILL.md。所以别问"它装上怎么没反应"——你不提需求，它不加载，这是特性。

现场 1：补内链（obsidian-markdown）

给《影响力》这篇的读书笔记里，把提到的人名补上双链，没有对应笔记的列出来。

装了技能后，它写出来的是 [[西奥迪尼]]，并附一句"这些双链目前没有目标笔记，建议后续创建"。断链可控，图谱还能长。

现场 2：生成数据库视图（obsidian-bases）

建一个 .base 文件，筛出 tags 含 project 且 status 不是 archived 的笔记，按 status 分组。

它直接吐出合法的 .base 文件，打开即用。没有这个技能，AI 连 .base 是什么都不知道。

现场 3：纪要变图（json-canvas）

读 [[Q1 规划]]，把各工作流的依赖关系画成 canvas。

产出带坐标、带连线、带卡片嵌入的 .canvas 文件，拖开就是一张流程图。

现场 4：剪藏网页（defuddle）

把这篇文章存进我的库，路径用 Research/2026-09-28-标题.md。

defuddle 会把页面剥到只剩正文再转 Markdown，广告、导航、cookie 横幅全剪掉。我的经验是比直接抓 HTML 省 70% 上下文。注意 .md 结尾的网址别用它——本来就是 Markdown，直接抓就行。

每个技能就是一个文件夹加一个 SKILL.md，frontmatter 里两个字段最关键：

---
name: daily-report
description: 生成每日工作日报。Use when the user asks for 日报/周报。
---
# 日报生成规范
- 路径固定为 报表/YYYY-MM-DD-日报.md
- frontmatter 必须含 date、tags: [日报]、mood
- 正文三段：今日完成、明日计划、阻塞项
- 用 wikilink 链接提到的项目笔记

存到 .claude/skills/daily-report/SKILL.md，完事。description 决定 Agent 什么时候想起来用它，写清楚触发词比写功能介绍重要。

我的"日报"技能就是这么做出来的：schema 先定死，AI 只往格子里填，再没出现过格式漂移。

技能给了 AI 写库的能力，能力越自动，翻车越整齐：

先拿沙箱库练手。 新装一个技能，先复制一个空 vault 试跑，验证它写的文件 Obsidian 打开不报错，再上正库。.base 写错一个逗号，视图就白屏。

写操作前备份。 和上一篇 CLI 同一条纪律：超过 10 个文件的写操作，先整个库 cp -r。技能只是说明书，执行写操作的 Agent 该有什么权限，得你自己管。

别混淆"官方"两个字。 obsidian-skills 是 Obsidian CEO 个人维护的官方仓库，但它不是 Obsidian 软件的一部分，也不在插件市场里——判断标准就一条：装没装进 Obsidian 的第三方插件面板。

这个系列写到这，Obsidian 和 AI 的三条通道都通了：MCP 是数据口（第 8 篇），CLI 是遥控器（第 9 篇），skills 是说明书（本篇）。

你的 Agent 写过最离谱的一次笔记是什么格式？评论区见。下一篇横向对比 OpenClaw、Hermes、WorkBuddy、Claude Code、Codex 五款 Agent，该给谁进你的库发工牌。

本篇是 Obsidian × AI 系列第 10 篇。仓库地址：github.com/kepano/obsidian-skills（MIT）。
