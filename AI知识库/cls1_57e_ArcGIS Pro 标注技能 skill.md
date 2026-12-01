---
title: "ArcGIS Pro 标注技能 skill"
source_type: wechat
media_id: wechatarticle_cls1_57e176ed273359c3b8c2292040465450_23dce351faa85d78e6de84db95b3b2be7449984765033866
ima_library: AI知识库
imported_at: 2026-11-26
tags: [ima-backup, AI知识库]
---

# ArcGIS Pro 标注技能 skill

> 来源：微信公众号  |  知识库：AI知识库  |  备份于 2026-11-26
作者: GISAI

发布时间: 2026年11月25日 17:01

发布地点: 云南

ArcGIS Pro 标注技能使用说明书

从 6 个真实工程包、39 个标注类提炼的标注配方库，覆盖分式、九宫格、牵引线、等高线与林业标注。表达式由字段参数化函数生成，字体样式固化为 22 份 .lyrx 模板，套用时图层符号化不变。解压到 C:\Users\yl\.workbuddy\skills\arcgispro-labeling\，重启后即可调用。

层

CIM 位置

管什么

典型症状

表达式

labelClasses[].expression

显示文字

内容错、字段空

放置参数

maplexLabelPlacementProperties

位置与避让

被压掉、位置乱

引出框

textSymbol.symbol.callout

牵引线与分区

分区无效

🔵 信息：PART 分区须配 CIMCompositeCallout；等高线开关是 lineFeatureType=Contour。写入用 D:\ArcGIS\Pro\bin\Python\envs\arcgispro-py3\python.exe，解包用普通 Python 加 py7zr。

python scripts/apply_label_style.py --list
python scripts/expression_factory.py --selftest
python scripts/expression_factory.py --kind 四分式 --fields 省,省级码,省类型,OBJECTID
python scripts/apply_label_style.py --aprx 工程.aprx --layer 图层名 \
--template 各种分式标注__T2024年省级后三分式__059ab2cd.lyrx \
--kind back3 --fields 权利人,身份证,电话 --force-show

版式

函数

字段顺序

二分式

fraction_two(top, bottom)

分子 / 分母

前三分式

fraction_front3(top, bottom, front)

分子 / 分母 / 横线前

后三分式

fraction_back3(top, bottom, back)

分子 / 分母 / 横线后

四分式

fraction_four(top, bottom, front, back)

分子 / 分母 / 前 / 后

九宫格

nine_grid(c0..c8)

行优先 9 字段，可重复

二分式 method 四种流派：chr（横线居中，默认）、und（下划线）、pad（补宽）、part（PART 分区，须配 callout）。宽度算法 ord / cjk / ratio 三选一，中文不可用 len() 计算。调用：make("后三分式", ["权利人","身份证","电话"]) 或 build(kind, fields)。

🔴 警告：模板里的源表达式只是字段样例。字段不同的图层必须传 --kind --fields 重新生成，否则标注引用不存在的字段。

22 份模板按样式指纹去重，覆盖 SimSun 7/12/14/16pt、Corbel 12pt 及三类 callout。套用只复制 labelClasses 与 labelVisibility，renderer、数据源、几何一概不碰，前后用 renderer_fingerprint() 对比。

参数

作用

--template / --class

模板文件名；只套用指定标注类，可重复

--dry-run / --force-show

先验不写盘；强制显示（neverRemoveLabel=true、canRemoveOverlappingLabel=false、labelPriority=1000）

非 CURRENT 工程写入前自动备份到 bak/YYYYMMDD-HHMM-工程名.aprx。

🟢 建议：宗地等密集面要素先加 --force-show；仍放不下时换 12pt 的 九宫格注记__后三分式__9a90a495.lyrx。

目标：MyProject3.aprx 的 zd 图层，分子=权利人，分母=身份证，横线后=电话。用 各种分式标注__T2024年省级后三分式__059ab2cd.lyrx（SimSun 14pt、Python 引擎），3 条真实记录验证：三行输出、横线 18 字符、标签闭合，符号化与备份逐键一致。

症状

原因

处理

标注全空

引擎与语法不匹配

Python/VBScript 用 [字段]，Arcade 用 $feature.字段

横线不对

中文按 len() 计算

用 cjk 或 ratio 宽度算法

PART 无效

callout 类型不对

换 CIMCompositeCallout

引出线不见

描边 alpha 为 0

color.values[3] 改 100

标注被压掉

允许移除重叠

加 --force-show

🟦 强调：横线补宽必须用不换行空格，普通空格会被 Maplex 的 removeExtraWhiteSpace 折叠。

arcgispro-labeling.zip 提交 WorkBuddy 开放平台：第一层为 arcgispro-labeling/，内含 SKILL.md；已排除 bak 与缓存；138 KB，低于 3 MB。frontmatter 补齐平台必填 8 项：name、display_name、display_name_en、description、description_zh、description_en、version、author。上传后补服务类目与 512×512 头像，审核通过后点「发布」进入市场。

![图片](https://mmbiz.qpic.cn/mmbiz_png/geoAn1hTTTLhCpdILdseeTTI7IhQDK2YFdPnDvvDJqMeuZp9ACYhl4JkYqkkzHvtWicrohxm3K0uvMJGNib6fsszh24vc9EABwMZ7eia1ZYQIs/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=0)

https://www.workbuddy.cn/share/asset?shareCode=eR1izh1QlNansthYIZ49gB&sig=1XKN8ae9t3RhDrut

![图片](https://mmbiz.qpic.cn/mmbiz_png/geoAn1hTTTJVIPUltWQY0q9V8GDibrCRoq6PrPEeFYxCCPILFZBPTYk1hoMNZuSR36N5sJvNfEXfT9sXtTcyzaHJV70y5TiaiaUdxsXfOjmbpY/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=1)
