---
title: "GPT-6 + Zotero + Skill：每天自动筛选指定领域最新论文，查重入库并推送简读报告"
source_type: wechat
media_id: wechatarticle_cls1_57e176ed273359c3b8c2292040465450_ce8cd703b872cf91bc7fd9528e08aafc7449984765033866
ima_library: AI知识库
imported_at: 2026-10-30
tags: [ima-backup, AI知识库]
---

# GPT-6 + Zotero + Skill：每天自动筛选指定领域最新论文，查重入库并推送简读报告

> 来源：微信公众号  |  知识库：AI知识库  |  备份于 2026-10-30
作者: AI前沿速递

发布时间: 2026年10月12日 17:18

发布地点: 安徽

之前做了AI结合Zotero实现文献自动入库和文献综述：

GPT-6 + Zotero + Skill，全自动生成文献综述和文章精读报告

GPT-6 + Zotero + Skill ，全自动完成搜索文献和分类管理

后续考虑大家需要不间断去阅读每天新发布的好文章，索性开发了一个新的工作流

daily-paper-zotero Skill 与 Zotero MCP 插件结合，让 GPT-6 接着完成这些操作：

检索论文 → 筛选查重 → Zotero 入库 → 附件验收 → 中文简读。

配置后，还可以通过客户端自动化，每天 10:00 运行并推送日报。

GPT-6 负责筛选论文、调用工具和生成简读；Skill 规定检索、查重和入库规则；MCP 插件连接本机 Zotero。

Skill 会核验论文日期和版本，查询 Zotero 全库。已有条目优先复用，不重复创建，也不覆盖已有附件。

第一步：安装插件

在 Zotero 的“工具 → 插件／附加组件”中，选择从文件安装，载入：

zotero-mcp-plugin-1.6.0.1-direct-pdf.xpi

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/CxNRRq1sSELJnLdaicAPPcibbBpZD3oYkEHibdFEHwF5K195nXWj8NXGOWr8WpCiaaQVE5u7grt7bV7Bv9YAdvniacuz1KfrGsVnaicgPIeSKdVKE/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=0)

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/CxNRRq1sSELfWyhUDtt4MQ4KoFPrz11Fe2vjlI4VG7whVicpIg19MmnT6YXg2WCFvjuV9SSxDzu2OlFumzC141DyC4FSSlNrRjIUgkRPOBx0/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=1)

安装后重启。注意：.xpi 是 Zotero 插件，Skill 压缩包不能装在这里。

第二步：开启服务和写入

进入“设置／首选项 → Zotero MCP Plugin”，开启 Enable Server 和 Write Operations，端口保留 23120。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/CxNRRq1sSEKRN3pia2tSrNUr22kDSb0yib768CnqYEqaaWLKJTQtKdZctA605Su0RwwmdaZIYMs6qKQibC0oicl7VpzVN9PDKoDcZsE39eMW5Ps/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=2)

在个人库建立目标分类，例如“音频每日精选”。首次测试时，让 Zotero 保持打开。

第一步：连接 Zotero MCP

在支持本机 MCP 的GPT客户端中，打开 Settings → MCP servers → Add server，填写：

名称：zotero

连接方式：Streamable HTTP

地址：http://127.0.0.1:23120/mcp

![图片](https://mmbiz.qpic.cn/mmbiz_png/CxNRRq1sSELRibtPOKHdrgf7YOJvxcRSI17ywD3dAiaicGLa6Jsrn1JDcGM2zYQ2UHgbGyH55LASAHRrewKyLuMIQP9Nv7YKUDAR5RF2wc5ryI/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=3)

只授权本次需要的读取、查重和入库操作，不必开放删除、合并等权限。

第二步：安装 Skill

解压 Skill，将完整的 daily-paper-zotero 文件夹放入客户端的用户级 Skill 目录。

![图片](https://mmbiz.qpic.cn/mmbiz_png/CxNRRq1sSEJpotJDmWbiabJtj6oAkUHC3bMhWFQrbFLYKpNZQTkZiccj15CNgkGBBATT0BeYonTZLvhaUcDq11dkibiaVg0pQygrVUwdQtFJbHY/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=4)

安装后先做只读检查：文件是否完整、论文来源能否访问、MCP 能否读取 Zotero，以及查重、入库和正文读取工具是否可用。

以音频识别与分类为例，直接复制下面的指令：

使用 daily-paper-zotero，按北京时区检索近三天 arXiv 的 cs.SD、eess.AS 及可核实的相关正式论文。最多获取 60 篇候选，每天最多精选 1 篇，没有合格论文就返回 0 篇。

优先关注少样本学习、跨域泛化、方法设计和实验可复用性。先查 Zotero 全库重复，再将新论文加入“音频每日精选”。允许预印本，但要注明身份和版本。

读取实际正文，返回约 600 字中文简读，说明研究问题、创新点、方法、实验和局限。只有摘要时标为“摘要初筛”，不要补写实验细节。

![图片](https://mmbiz.qpic.cn/mmbiz_png/CxNRRq1sSEKBdhiaQciaZQQiauHWKIk5iaJllic1lUdQHhyEowdO8QiawkJecxWLKkibYkydU7xpZHNp6DrZHQyKGv1AGtXNVviaABWeleYtLYC4sNo/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=5)

在支持自动化的客户端中，授权创建定时任务：

每天 10:00（北京时间）运行 daily-paper-zotero，按现有配置检索、查重、入库并推送日报。

![图片](https://mmbiz.qpic.cn/mmbiz_png/CxNRRq1sSEIekpDpnuz3OBF2ubwIN8DaNVYdChR4YULh1l6eGdNicboGUundBzQHbRaK14EanzkgicImRJCpgCKqnr3WwotI7OZj0egWWW8FA/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=6)

任务会沿用已配置的研究方向、目标分类和每日上限。

定时由客户端管理，Skill 无需本地常驻。运行时仍需 Zotero 和 MCP 可用；换电脑或账号后，需要重新配置连接和定时任务。

不要只看 AI 说“已完成”，还要确认：

检索与入库：检索是否成功、日期是否合规，条目是新增还是复用，分类是否正确。

全文与阅读：PDF 是否实际保存、正文能否读取，简读依据是否只是摘要。

失败与待办：哪些论文缺少全文，哪些步骤被阻断。

全文获取仍受开放获取状态、机构权限、网络和本地设置影响。书目入库，不等于全文下载成功。

本文相关的MCP插件和Skill安装包、使用手册已经整理好，后台回复【B909】，免费领取。

想要更多AI使用技巧？回复关键词

B778：ChatGPT + Origin 绘制可编辑实验图教程

B795：可编辑 PPT 生成系统安装包和使用手册

B804：LaTex 自动排版 skill：Adapt-journal-latex

B805：设置 arxiv 每日最新论文推送教程

B814：ChatGPT 安装包、使用教程视频

科研小白需安装的 11 个 SKills

科研写作与绘图 Skills 汇总

B819：WorkBuddy 安装配置教程 + nature skill 调用提示词

B830：Academic-Research-Skills 论文写作指南

B852：nature skill 论文写作指南

B857：Codex + Zotero + obsidian 文献阅读和知识库构建教程

B861：英文降 AI 率教程与自查清单

B685：创新点设计与可证伪性检验Skill安装包：paper-novelty-design

B754：drawio绘图软件、skill、插件安装包和使用

往期文章推荐：

GPT-6 + Zotero + Skill ，全自动完成搜索文献和分类管理

GPT-6 + Zotero + Skill，全自动生成文献综述和文章精读报告

GPT-6 Astra超省Token实战教程：让你的API成本降低70%

GPT-6/GPT5.6 + Skill实测：帮你做可编辑的组会PPT

GPT6+“科研博士导师”Skill：从文献调研到投稿，覆盖科研全流程审察

实测 GPT-6 和 GPT-5.6 复刻科研插图，终于能 1:1 变成可编辑图了

从选题到论文写作，6 个科研必备 Skills：适配 ChatGPT-6

20分钟，写出一篇接近投稿标准的文献综述？我用这个 Skill 跑了一遍

保姆级文献管理教程：Zotero + Obsidian + ChatGPT 批量精读论文，搭建个人科研知识库

WorkBuddy + Zotero 教程：用 AI 精读论文并同步研究笔记，构建长期科研知识库

系统管理文献！Codex+Zotero，一个skill把 Zotero 里的论文和阅读笔记串起来

把 ChatGPT（Codex）变成科研执行助手：配置、插件、Skill 和工作流

爆火的 6 个开源 SCI 绘图 Skills 实测：功能有何区别，科研绘图该怎么选？

2026 ChatGPT（Codex）保姆级安装配置教程（含桌面版和网页版）

参考文献核验，Reference Checker Skill 帮你逐条检查引用问题

30 分钟快速出图：用 ChatGPT + draw.io 制作可编辑的论文插图
