---
title: "MinerU：OpenDataLab 开源，把 PDF 和 Office 洗成知识库原料"
source_type: wechat
media_id: wechatarticle_57e176ed273359c3b8c2292040465450_4c27744bb8c350aeb63e15c2437805ac7449984765033866
ima_library: AI知识库
imported_at: 2026-10-15
tags: [ima-backup, AI知识库]
---

# MinerU：OpenDataLab 开源，把 PDF 和 Office 洗成知识库原料

> 来源：微信公众号  |  知识库：AI知识库  |  备份于 2026-10-15
作者: 开源星报

发布时间: 2026年5月23日 07:50

发布地点: 陕西

企业知识库、个人 RAG 笔记里，最难啃的往往不是「模型不够聪明」，而是 PDF 和 Office 原件：双栏排版、跨页表格、扫描件、公式和图表一坨，直接切块进向量库，问答就开始胡编。

MinerU（opendatalab/MinerU）是 OpenDataLab 社区维护的 文档解析引擎，面向 LLM · RAG · Agent 场景：把 PDF、图片以及 DOCX、PPTX、XLSX 等转成结构化 Markdown / JSON（公式→LaTeX、表格→HTML），并去掉页眉页脚、按阅读顺序重排。GitHub Star 约 6.4 万+（公开数据，2026 年 5 月）。3.1.0 起许可已从 AGPLv3 调整为基于 Apache 2.0 的 MinerU 开源许可证（含额外条款，商用须读 LICENSE 全文）。除本地 CLI/API 外，还提供 mineru.net 在线版、桌面客户端与开发者 API——是否登录、配额与付费以官网说明为准。

• 项目名称：MinerU

• GitHub：https://github.com/opendatalab/MinerU

• Star 数：公开数据显示约 6.4 万+ Star（文档解析 / RAG 上游方向，热度持续走高）

• 一句话定位：高精度 文档→Markdown/JSON 解析引擎，双引擎（VLM + OCR）、109 种语言，原生对接 Dify / RAGFlow / LangChain 与 MCP。

• 关键词：想把 PDF 转 Markdown 喂进 RAG、又怕表格公式乱掉时，很多人会找 开源文档解析 或 知识库清洗 方案，MinerU 支持本地 mineru -p 与在线体验，许可以仓库 LICENSE 为准。

1. 把「脏 PDF」变成可检索语料：自动识别扫描版并走 OCR，多栏、跨页表格合并、竖排与印章等复杂版面在 3.x 持续加强；输出按人类阅读顺序的 Markdown，并提取图、表、公式，适合直接进 AnythingLLM、RAGFlow、自建向量库，而不是手抄段落。

2. 格式覆盖比「只啃 PDF」更完整：除 PDF/图片外，3.1.0 已原生支持 PPTX、XLSX（并与 DOCX 等形成 Office 闭环）；做研报、课件、表格型材料的知识库时，少一道「先另存为 PDF 再解析」的损耗。

3. 三种接入深度任选：只想先试效果 → mineru.net 或 ModelScope/HuggingFace Demo；要私有化 → pip/uv 装 mineru[all]，命令行 mineru -p <输入> -o <输出>；要嵌进 Agent 工具链 → MCP Server（Cursor、Claude Desktop 等）以及 LangChain、Dify、FastGPT 等集成（以官方文档为准）。

4. 和账号近期写过的 PDF 工具错位：Marker、Docling、OpenDataLoader PDF、olmOCR 等偏「单点清洗」；MinerU 更像 可自部署的解析基座——带 pipeline / vlm / hybrid 多后端、mineru-api 异步任务与 mineru-router 多卡路由，适合你要 批量、长文档、高并发 洗库，而不是只转一两页。

• 做企业知识库、投研/法务文档入库的开发者：需要可控的 Markdown/JSON 输出与 API，愿意按 README 配环境（推荐 16GB+ 内存、SSD）。

• 已经在用 Dify / RAGFlow 的团队：MinerU 在生态里常被当作 摄取上游，可把解析节点接进现有工作流，减少「问答准、原料烂」。

• 有合规顾虑、希望先本地试：pipeline 后端支持 纯 CPU（mineru -p … -o … -b pipeline），GPU 路径则用 VLM/hybrid 换精度；国产算力适配列表见官方文档。

谁别急：只想 偶尔转 1 个纯文字 PDF、不愿装 20GB 级磁盘与依赖 的用户——直接用在线 Demo 或轻量 SaaS 可能更省事。需要 100% 版式还原进 Word 排版 的，Markdown 链路未必是终点。对 MinerU 开源许可证 附加条款敏感的商业场景，发布前务必法务过一遍 LICENSE，勿只看「Apache」三字。

上手门槛：偏高。官方推荐环境：Python 3.10～3.13（Windows 因依赖限制约至 3.12）、内存 16GB 起（推荐 32GB）、磁盘 20GB+；GPU 路径对显存有分级要求（纯 CPU 用 pipeline 可降低门槛）。典型本地路径：uv pip install -U "mineru[all]" 后执行 mineru -p <文件或目录> -o <输出目录>；无法访问 HuggingFace 时可 export MINERU_MODEL_SOURCE=modelscope 走国内源。首次运行会 下载模型，耗时取决于网络。

和 按页收费的云端 PDF 解析 API 比：MinerU 省的是 大批量、可私有化、可接 MCP/API 编排 的边际成本，不是「零算力」——本机 CPU/GPU 或自建 vLLM 仍要掏硬件或云主机。与 ChatPDF 类一键问答 比：MinerU 不包聊天 UI，它解决的是 原料清洗；问答层仍需你自选 RAG/Agent 产品。

最值得收藏的是：手里已经有一套 RAG/Agent，却被 PDF+表格+公式 卡在上游的人——MinerU 把「洗文档」做成可工程化流水线，且社区热度与集成面在中文圈已经验证过一轮。
建议先绕道：机器内存不到 16GB、又不想用在线版的人——硬上全套本地解析容易在模型下载或长 PDF 上挫败。与 05-15 Marker、05-01 Docling 等同题稿相比：不必二选一，可按 版式复杂度、是否要 Office 原生、是否要 router 多卡 做小样本对比，再定主力清洗器。边界一句：解析质量因文档而异，扫描糊图、极端排版请带样例走 GitHub Issue，勿期待万能 100%。

• 今天：打开 mineru.net 在线提取，上传一份 ≤15 页、含至少 1 个表格 的 PDF，下载 Markdown 看表头/单元格是否可读。

• 试多久：3 天（第 1 天在线验效果，第 2～3 天若有条件再试本地 mineru -p … -b pipeline 或 GPU 路径）。

• 算成功：同一份 PDF 里，表格在 Markdown 中结构清晰、正文顺序不乱、无大面积乱码；你能明确说「这份输出敢直接 chunk 进现有知识库」。

![图片](https://mmbiz.qpic.cn/mmbiz_gif/uZIe6tTj7fUgLJp7aoUoYbZCBhZialDO8JS1pVlFzmNh9lFcib6LDqO7BrLKfHniaLo6KJwegUA7acS6wyFNCicGv1miaia31BOAasXzcOy159Hvg/640?wx_fmt=gif&amp;from=appmsg#imgIndex=0)
