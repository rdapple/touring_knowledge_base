---
title: "给 AI 装上 GIS 大脑：11 个 Skill 与 7 个 MCP 完整盘点"
source_type: wechat
media_id: wechatarticle_cls1_57e176ed273359c3b8c2292040465450_b80cd4f747593015a21505527679f9937449984765033866
ima_library: AI知识库
imported_at: 2026-11-26
tags: [ima-backup, AI知识库]
---

# 给 AI 装上 GIS 大脑：11 个 Skill 与 7 个 MCP 完整盘点

> 来源：微信公众号  |  知识库：AI知识库  |  备份于 2026-11-26
作者: 博文测绘GIS服务中心

发布时间: 2026年11月8日 10:00

发布地点: 河南

地理空间 Agent 生态 2026 秋季快照 · 全部数据来自 GitHub API

GIS 里最费时间的从来不是跑算法，而是把方法论补齐：坐标系对不对、面积该在什么投影下算、栅格重采样用哪种方法、图斑叠加前的拓扑检查做没做。更麻烦的是另一类错误——命令跑通了，日志全绿，结论却是错的。这类静默失败不报错，也不会在出图时提醒你。

过去一年，这些原本只存在老手脑子里和零散文档里的判断，开始被写成 SKILL.md：一份 AI 按需读取的 Markdown。与此同时，一批 MCP 服务器把 QGIS、ArcGIS Pro、GDAL 真正接到了 Agent 手上。这篇把目前值得一看的都拆开讲一遍：各自管什么、功能细节、优点在哪、怎么装，最后给几套可以直接抄的组合。

这是最容易混、也最影响选型的前提。Agent Skill 是一份知识文件，写的不是代码，而是「什么时候该用我、按什么顺序做、哪些坑不能踩」；它平时不加载，只有描述与任务匹配时才被读取，这叫渐进式披露，所以装一堆也不会撑爆上下文。MCP 是一套协议，让 AI 客户端连上你本机的 QGIS、ArcGIS Pro 或 GDAL 进程，真正去加图层、跑工具、渲染出图。

对比项

Agent Skill

MCP 服务器

本质

一份 Markdown

本地进程 + 通信协议

写的是什么

前置条件、步骤、反模式、证据要求

工具清单、参数、执行入口

加载方式

按需读取，用不到不占上下文

客户端启动时连接，工具常驻

决定

会不会做

能不能动手

一句话记住：想少查文档、少踩参数坑，先装技能包；想让 AI 替你点鼠标、跑工具，再接 MCP。两者各用各的也能工作，配在一起才完整。

先给一个判断：纯 GIS 方向的 Skill 仓库星数普遍只有十几到几百，因为整个生态是 2026 年才长出来的；真正的高星选手是通用科学技能合集。星数在这里不是质量指标，覆盖面和写法才是。下面这张表按星数排序，后面按定位分组详解。

仓库（github.com/…）

⭐

核心能力

K-Dense-AI/scientific-agent-skills

5.6万

177 个科学技能，含 Geomaster 测绘遥感分册

dekart-xyz/geosql

684

空间 SQL + 地图回环，四大平台通吃

CesiumGS/cesiumjs-skills

194

CesiumJS 官方 Agent 技能，三维地球代码生成

limi124/remote-sensing-research-radar

149

遥感 / GeoAI 论文与项目雷达

isaaccorley/geospatial-skills

81

20+ 云原生技能：GDAL、GeoZarr、PMTiles、STAC

jaakla/openmapstack-skills

78

project.yaml 驱动的可复现分析工程

muend/geoai-skills

43

18 个方法论技能，专门拦截「静默失败」

maptiler/maptiler-skills

41

MapTiler 全平台地图开发代码生成

Impertio-Studio/QGIS-Claude-Skill-Package

39

19 个确定性 PyQGIS 技能，附反模式清单

opengeos/geoai-skills

35

Claude Code 插件：查数据、下影像、跑检测

phuismann/geoskills

13

7 个起始技能 + 可复用的技能模板

2.1 ｜ 全景手册型：先把知识索引立起来

① K-Dense-AI/scientific-agent-skills（5.6万⭐，MIT）　177 个科学技能的超大合集，地理空间部分即 Geomaster 分册，覆盖测绘遥感十来个方向、数百个库、上千条代码示例。优点是体量和覆盖面无人能及，适合当查询手册；缺点也来自体量——不适合精读，更不适合整包注入上下文。

2.2 ｜ 方法论守门型：让 AI 学会「不该答就别答」

② muend/geoai-skills（43⭐）　这批里最值得单独讲的一支。它不追求让 AI 多做，而是管住从用户请求到地理结论之间的方法论层：18 个技能按「获取数据 → 感知准备 → 建模检测 → 分析决策 → 交付运维」五段组织，覆盖遥感分析、LiDAR 点云、地形水文、时空统计、地统计插值、PostGIS 与制图；每条写清前置条件、必须跑的检查、必须报告的证据，以及什么时候数据根本撑不起这个结论。它明确不替代 GDAL、PostGIS、Earth Engine、ArcGIS、QGIS，只做「守门」。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/yIalXibmIOanOPUzxv6eOa90ib5NeMdziaMYfYoP2s8RM8n3KwHVezdicwMMC0DtFfjtAJDAhMU4bwstm8u0UKQjW9mf6sNx6pl9cqbEBUPJOcw/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=0)

优点：专门拦截不报错但结论无效的操作——在地理坐标系里算面积、给空间数据做随机切分、把未配准或分辨率不同的栅格直接相减。仓库自带路由与行为评测（README 报的路由精确率 99.17%、召回 96.77%，关键失败率 14.1% → 4.3%），并配套 ArcGIS Pro 的 arcgis-mcp-bridge。但作者自己写得很清楚：这些数据只针对 Claude Code 2.1.x + 单一模型的一个组合，行为结果由模型判定、未经人工校验，不是普适结论。这种把口径写明白的做法，比数字本身更有价值。

# 一次性装全部 18 个技能（Codex）
npx skills add muend/geoai-skills --skill '*'

③ phuismann/geoskills（13⭐）　只有 7 个起始技能，但每个都窄而具体：geodata-intake（新数据首检：格式、CRS、schema、范围、几何类型）、crs-and-reprojection（EPSG、基准面、单位混淆）、geodata-qaqc（成果交付前质检）、global-crs-selection（全球尺度投影选择，含反经线与极区边界）、geospatial-ml（空间特征工程、空间交叉验证、自相关导致的数据泄漏）、snowflake-geospatial、postgis-geospatial。还附一份 geo-skill-template 模板。优点是写法克制：description 写得具体，Agent 才能可靠命中；优先给检查清单和输出格式，而不是长篇散文；只有真需要时才放脚本和参考资产。想把 DEM 四边形化、图斑编号这类自家流程封装成 skill，从这里抄模板最省事。

④ jaakla/openmapstack-skills（78⭐）　定位不是「一次性分析」，而是给 Agent 一个定义良好的工作流工程：project.yaml 从权威数据发现开始，串起可复用的 pipeline.py，最后产出交互式 dashboard.html，并附带交付证据。仓库还带 NYC 与 Tartu 的独立 HTML / Observable 示例。优点是把「可复现」落到文件结构里，适合需要留痕、复核、交付的项目型工作，而不只是问答。

⑤ dekart-xyz/geosql（684⭐）　本清单里星数最高的 GIS 单技能，面向数据科学家与分析师，覆盖 PostGIS、BigQuery、Snowflake、Wherobots 的空间 SQL，支持 Claude Code、Codex、Copilot、OpenCode 等宿主，纯本地或自托管、不需要 SaaS 账号。特点是把地图放进分析回环——查完直接渲染地图，让空间分布参与判断。README 声称「有地图回环时地理空间任务表现提升 4 倍」。优点是场景闭环、安装器会自动识别当前 Agent 并拷贝技能；示例提示词很实：「找出西雅图最适合开体育用品店的前 10 个位置，基于 POI 共址与最近竞品距离，出图」。

2.3 ｜ 平台与工具专用型：把某个生态写透

⑥ isaaccorley/geospatial-skills（81⭐，Apache-2.0）　云原生方向最完整的一支，20 多个可单独安装的 SKILL.md：gdal（栅格矢量命令行）、geoparquet-validation、geozarr（地理参考 Zarr 元数据约定）、pmtiles-pipeline（栅格预测结果 → 全球 PMTiles）、parallel-geospatial（单机并行大陆尺度运算）、search-stac（Planetary Computer 影像检索下载）、overture-data、detect-objects，以及一整套 Portolan STAC 目录发布技能。优点是每个技能都能单装、来源与许可标注清楚（自研 / 从 portolan-skills 与 opengeos/geoai-skills 引入），支持 skills.sh、Claude Code 插件、直接拷贝三种装法；做大批量栅格与开放数据管线的人最有感觉。

# 整包装 / 只装一个技能
npx skills add isaaccorley/geospatial-skills
npx skills add isaaccorley/geospatial-skills/gdal

⑦ Impertio-Studio/QGIS-Claude-Skill-Package（39⭐，MIT）　原名 OpenAEC-Foundation/QGIS-Claude-Skill-Package，19 个技能专教 Agent 写正确的 PyQGIS：核心 3（架构、数据提供者与 URI、坐标系统）、语法 4（PyQGIS API、表达式、processing 脚本、插件结构）、实现 8（矢量分析、栅格与 DEM 分析、打印布局与地图集、PostGIS、WMS/WFS/WMTS、三维可视化、地理配准的 7 种变换、网络分析）、错误 2（投影问题诊断流程、数据加载失败）、编排 2（分析编排器、成图流水线）。优点是全部用「总是 / 绝不」的确定性措辞，每条都附反模式清单：错误写法、正确写法、为什么；目标版本锁定 QGIS 3.44 LTR 并附 4.0 Qt6 兼容说明。写 PyQGIS 的人最怕的就是那些「能跑但不该这么写」的代码，这包正是对症的。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/yIalXibmIOampnKAaib9bZXqTa9tXB62VHxyGIFRwUlI6yQTqGibWicE4JZVpkribNKhgUJjCHf0m4IDMeltxYpBnicoxxNvXRdOGUUSOHRFKZ7oc/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=1)

⑧ opengeos/geoai-skills（35⭐，MIT）　吴秋生（opengeos）维护的 Claude Code 插件，基于 geoai-py，四个技能很实用：inspect-geo（一个命令读出任意栅格/矢量的 CRS、范围、波段、分辨率、dtype、属性摘要与波段统计，支持 GeoTIFF / Shapefile / GeoJSON / GeoPackage / GeoParquet）、download-data（按 bbox 下 NAIP 航片）、search-stac（检索下载 Planetary Computer 影像）、detect-objects（预训练模型做影像目标检测）。优点是安装后以 /geoai-skills:技能名 直接调用，且能 inspect-geo dem.tif 这样把文件当参数；附带会话记忆。遥感与 GeoAI 场景开箱即用。

/plugin marketplace add opengeos/geoai-skills
/plugin install geoai-skills@geoai-skills
/geoai-skills:inspect-geo dem.tif
/geoai-skills:search-stac --bbox ... --time ...

⑨ maptiler/maptiler-skills（41⭐）　遵循 Agent Skills 开放标准，把 MapTiler 平台的开发上下文写进技能：Web 端（MapTiler SDK JS、Leaflet、OpenLayers）、框架（React、Svelte、Vue、Angular、Cesium、deck.gl）、移动端（Swift / Kotlin / Flutter / React Native）、私有化（Server / Engine），以及地理编码、气象、静态图、高程、瓦片、坐标转换等 Cloud REST API 的正确调用方式。优点是跨平台一致性——Agent 不再凭记忆拼 API，生成的代码直接可用于生产；同一份技能在 Claude Code、Gemini CLI、Cursor、Windsurf 通用。

![图片](https://mmbiz.qpic.cn/mmbiz_png/yIalXibmIOamqduGvf6gIdkPdC3PibsEicfCT6VgiaqtibWEZQNHOjOpDKjuJB4fADCBQgGG7EiaV30LNIngZ7jQXoApkibSHDtSnMmlEvo8bbiarF8/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=2)

⑩ CesiumGS/cesiumjs-skills（194⭐）　Cesium 官方的 CesiumJS 开发技能集，配套 cesiumjs-ai-starter-app 起步模板（内置 Viewer 工具、代码生成、外部 MCP 接入）。注意：常被引用的 CesiumGS/cesium-ai-integrations（94⭐）已在 README 明确标记 deprecated，原 WebSocket 桥接架构要求每人单跑一个本地服务、绑定单个浏览器标签、无法扩展到托管或多用户，官方建议迁移到上面两个新仓库。三维 Web GIS 项目别再照老教程接了。

![图片](https://mmbiz.qpic.cn/mmbiz_png/yIalXibmIOanFsQjwWDsnKTAOCRShfof1dLAwhRM9OuykMSsvr4gAJOsm6JtF7TPcn8aW4Heuc37XCRxXynoV1UGKCs71YGtdcz2fMJZswIU/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=3)

⑪ limi124/remote-sensing-research-radar（149⭐）　Codex 技能，专做科研情报：扫 arXiv、Papers with Code、GitHub、Hugging Face、会议与 benchmark 页面，筛出可迁移到遥感的光学 / CV 方法，按新颖性、证据、可复现性、契合度排序，生成日/周报、阅读队列、相关工作表、精读笔记与可发表选题。优点是默认排除 SAR、PolSAR、InSAR 等雷达-only 方向（除非显式要求），把噪声挡在外面；对要写文献综述、找选题、追 GeoAI 前沿的人，比通用检索省太多时间。

技能包解决「知道怎么做」，把活干完还得靠 MCP。按三个生态看，差别不在工具数量，而在开放了哪一类操作、有没有门控。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/yIalXibmIOanPp3mjFVcVDAjNMpxPs2EYopMQfYniaTuuePfGjAEyxiapAa4tlicqppPQwqRl1dfdbSprEUvYCtoJg1KGUJ7Mt5rLwO85AsCd6E/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=4)

仓库 / ⭐

规模与关键设计

jjsantos01/qgis_mcp
⭐ 1148

最早的一支，插件内 socket 服务 + 外部 MCP Server；建/存工程、加删图层、跑 Processing、执行任意 PyQGIS 代码

nkarasiak/qgis-mcp
⭐ 417

125 个工具，覆盖图层、要素编辑、样式标注、处理算法、布局与地图集、跨图层 SQL；QGIS 3.28–4.x，FastMCP + 非阻塞 TCP

Aaa2122/QGIS-MCP
⭐ 14

100+ 专家工具，但默认只加载 7 个发现工具；qgis_context 按字节预算组装项目状态；修订守卫、检查点、可视化复核

thaparSAAB14/ARCclaude
⭐ 1

常驻 ArcPy 会话，导入一次后续调用很快；Pro 甚至不必开着，结果直接落盘；不改动 arcgispro-py3 环境

zhaojj662/arcpy-mcp-server
⭐ 10

46 个工具箱、2500+ 工具（sa 355、ia 328、ddd 144、stats 44…）；零额外依赖、路径与工具白名单

muend/arcgis-mcp-bridge
⭐ 24

JordanGunn/gdal-mcp
⭐ 86

12 个 raster_* / vector_* 工具；反射中间件要求先写出方法论理由才放行；工作区白名单限定可访问目录

3.1 ｜ QGIS：从「能跑通」到「能进生产」

jjsantos01 版结构最简单：QGIS 插件在进程内起 socket 服务，外部 MCP Server 转发命令，五类能力覆盖工程、图层、Processing 与代码执行——能执行任意 Python 是它最强大也最危险的地方，适合先把流程跑通。nkarasiak 版是目前功能最完整的一支，125 个工具、插件市场直接搜索安装，架构是「Agent ↔ FastMCP Server ↔ TCP socket ↔ QGIS 插件(QTimer) ↔ PyQGIS」，QTimer 保证不阻塞 QGIS 事件循环，客户端从 Claude Code、Codex、Gemini CLI 到 Cursor、VS Code、Zed 都能接。

Aaa2122 版最值得单独提：它承认「工具越多越吃上下文」这个现实——默认只暴露 7 个核心/发现工具，需要时由 qgis_context 在严格字节预算下组装项目状态与可用能力；还带修订守卫、幂等、检查点、QGIS 重启后的恢复，以及 Agent 看渲染图 → 有限修正 → 再看一遍的可视化复核。安装也是最省事的：从 QGIS 插件库装 ZIP，点一下「Connect an AI client」自动写好配置，不用手改 JSON，迁移时还能自动备份并替换旧的 qgis 配置项。不开放任意 Python 执行 + 改动类操作带确认门控，这两点对生产环境比多几十个工具重要得多。

3.2 ｜ ArcGIS Pro：三种接法，都绕不开授权环境

ARCclaude 的思路最讨巧：把 ArcPy 会话常驻下来，导入一次，之后每次调用都很快；它刻意不去改 arcgispro-py3 环境，升级 Pro 不会把配置冲掉。它的心智模型也讲得很清楚——不是「Pro 里开了个聊天窗」，而是你在 AI 客户端里说话，AI 在后台驱动 Pro 的引擎，最后你在 Pro 里像平常一样 Add Data 看结果，Pro 甚至不用提前打开。arcpy-mcp-server 走另一条路：把 46 个工具箱、2500+ 工具按模块整体暴露，零额外依赖（用 Pro 自带 Python），配路径和工具白名单精确放权；仓库还把同一批能力打包成 arcgis-agent 技能，用 clawhub install arcgis-agent 一条命令装，支持 WorkBuddy、OpenClaw、Claude Code 等读 SKILL.md 的宿主——不想配 MCP 客户端时这是更轻的入口。

3.3 ｜ GDAL：一个「克制的」选择

gdal-mcp 只做栅格与矢量的基本功：raster_info / convert / reproject / stats / query，vector_info / convert / reproject / clip / buffer / simplify / query，加上 catalog、metadata、reference、query result 四类资源。它特别的地方是反射中间件：凡是方法论会影响结果的调用——重投影选哪个 CRS、重采样用哪种方法、查询范围怎么定——AI 必须先通过 justify_crs_selection 等提示写出结构化理由，否则工具直接拒绝执行。它不假设 AI 知道自己在对什么数据做什么事。再配 GDAL_MCP_WORKSPACES 把可访问目录限定死，是纯数据转换与批处理场景里最让人放心的一支。

# MCP 客户端配置示例（gdal-mcp）
{
"mcpServers": {
"gdal-mcp": {
"command": "uvx",
"args": [
"--from", "gdal-mcp",
"gdal", "--transport", "stdio"
],
"env": {
"GDAL_MCP_WORKSPACES":
"/data/gis/projects"
}
}
}
}
# 不设 WORKSPACES 则所有路径可访问（会告警）

场景

起手组合

QGIS 流程自动化、批量出图

nkarasiak/qgis-mcp ＋ QGIS-Claude-Skill-Package

ArcGIS Pro 生产环境（ArcPy / .pyt）

arcgis-mcp-bridge ＋ muend/geoai-skills；轻量场景换 arcgis-agent 技能

遥感 / 栅格批处理、开放数据管线

gdal-mcp ＋ isaaccorley/geospatial-skills ＋ geoskills 的 CRS 与质检技能

Web GIS / 三维可视化

maptiler-skills ＋ cesiumjs-skills（别再用已废弃的 cesium-ai-integrations）

沉淀自己的业务工作流

geoskills 的 geo-skill-template 模板（一个工具一份 SKILL.md）

选不准时一个简单的判断：先问自己要的是「少想」还是「少做」。要少查文档、少踩参数坑，先装技能包；要让 AI 替你点鼠标、跑工具，先接 MCP。数据在内网或涉密，一律走本地进程；要改数据，优先挑带确认门控的那一支。

① 安全边界要自己划。装上 MCP 后，AI 手上就有了本机文件读写与进程调用权限。三个基本动作：用环境变量把可访问的数据目录限定住（如 GDAL_MCP_WORKSPACES），别把整个盘暴露出去；数据库连接先用只读账号；改动类操作保留人工确认。GeoAI Skills 与 gdal-mcp 主动加沙箱、论证环节，原因就在这里。另外，凡是允许「执行任意 PyQGIS / Python 代码」的工具，务必只在可信环境使用。

② 地图合规不能省。凡公开使用的地图都涉及审图。自然资源部标准地图服务系统（bzdt.ch.mnr.gov.cn）可下载带审图号的标准地图，直接使用并标注原审图号即可；但只要对地图做了缩放、裁切、增删要素一类编辑，公开发布前仍需重新送审。AI 可以帮你更快出图，却不能替你承担这张图的责任。具体以主管部门最新规定为准。

③ 这是一份快速迭代的快照。本文工具数量、版本与功能均为 2026 年 11 月初核对，星数来自 GitHub API。生态里改名和迁移很常见：QGIS-Claude-Skill-Package 已从 OpenAEC-Foundation 迁到 Impertio-Studio，gdal-mcp 从 Wayfinder-Foundry 迁到 JordanGunn，cesium-ai-integrations 已废弃并拆成 cesiumjs-skills 与 cesiumjs-ai-starter-app。另外，各家 README 里的评测数字有各自的运行时、模型与判定口径（geoai-skills 就明确标注了「单一组合、模型判定、未人工校验」），横向比较时别把它们当成同一把尺子量出来的。落地前请回仓库看当前版本与许可。

这批工具真正改变的不是操作速度，而是知识的位置。以前「参数该怎么填」「这一步该不该先做」散在人身上，现在被写进文件，可以被检索、复用、版本管理，还能像代码一样评审。对常年维护工具箱、写批处理脚本的人来说，这大概是比「AI 帮我点按钮」更实在的一件事。

但有一条边界要守清楚：技能包固化的是方法，不是判断。它能帮 AI 少犯「在经纬度上算面积」这种低级错误，却不会替你决定这次分析该不该做、结论能不能对外发布。规范可以外包，判断不能。

资料来源：各仓库 README 与 GitHub API（星数、最近提交、许可，2026-11-06）；Agent Skills 规范 agentskills.io。文中仓库均为 github.com 下路径，可直接复制搜索。

说明：本文为独立盘点，与各项目维护方无利益关系；功能描述以官方 README 为准，评测数据均注明原始口径，未做独立复现。

— 完 —
