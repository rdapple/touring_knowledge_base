---
title: "通过AI Skill实现影像下载自由"
source_type: wechat
media_id: wechatarticle_cls1_57e176ed273359c3b8c2292040465450_fcd7304f21ddb5b26c4e7d56410fa80d7449984765033866
ima_library: AI知识库
imported_at: 2026-10-15
tags: [ima-backup, AI知识库]
---

# 通过AI Skill实现影像下载自由

> 来源：微信公众号  |  知识库：AI知识库  |  备份于 2026-10-15
作者: GIS荟

发布时间: 2026年10月10日 14:59

发布地点: 四川

![图片](https://mmbiz.qpic.cn/sz_mmbiz_jpg/wgnTZn6SUacvBdEg3Flxrf8wibmibHL1qOibnkUyUpics17aT1ZhjNFbD7ibfumlHP589SIl5bBSzwUl21dVj1BEoJibdwUjFLMG1NZAeKiafDVeuw/640?wx_fmt=jpeg&amp;from=appmsg#imgIndex=0)

把重复步骤写进 Skill，换个区域也能复用；但数据源是否允许自动获取，必须先确认。

这篇文章来自 Codex 会话。我先询问能否按范围获取 Esri 影像，再让AI把步骤整理成 auto-imagery-download Skill，也分享给大家。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/wgnTZn6SUafDt2fEicwjxuMwvys7hvarlryfI1uJJgBUmfQyhQ6KxdYQuZhic24CymnQCbuhPyib7iaq5yU7ItKYdGHKFcmeLmtnLs41OyFVFwY/640?wx_fmt=png&amp;from=appmsg#imgIndex=1)

它读取参考 GeoTIFF 网格范围，分块获取在线图源影像，拼成对齐的 RGB Byte GeoTIFF，再核对坐标、仿射变换和 .tfw。

实际上根据我这里的提问，你自己就可以把 skill 给做出来，原理很简单，

它可以根据你给的范围从在线图片中下载对应的影像，支持哨兵2、Esri、bing等图源。

除此以外，你还可以配置天地图、谷歌影像等等的下载，不过有的图源需要你添加对应的API keys。

公众号后台回复 杂杂项 获得云盘链接，在 98.Skill分享\auto-imagery-download 中。

## 服务规则问题

不同的图源有明确的服务规则，

Esri 帮助明确禁止机器人、自动获取软件、批处理代码或无人值守方式访问其托管的 ArcGIS Online 地图，并要求在图像附近署名。Esri 访问与署名说明

本文分享的是 Skill 工作流案例；未经授权不要运行当前 Esri 自动分块脚本。换用其他影像源前，应核实许可、请求限制和署名要求。公开接口不等于批量下载或再分发许可。

如何用 QGIS 下载天地图影像直到服务器宕机，同时解决下载质量差的问题，不仅仅天地图哦！

替代谷歌影像的好选择-Esri

AI时代的必备技能：学会迭代Skill

你还在手动处理栅格、矢量数据？

#GIS #AI #Codex #Skill #Esri #GeoTIFF #遥感影像

![图片](https://mmbiz.qpic.cn/sz_mmbiz_jpg/OstETfueXWXWVL6hica0lG2UXibAOpVtWVO9MP58ibCBP7D67mianStZvhahzul2pyGpjm9vEYticwB1rds3aibBVSZA/640?wx_fmt=jpeg&amp;from=appmsg#imgIndex=2)

![图片](https://mmbiz.qpic.cn/sz_mmbiz_jpg/OstETfueXWVbEic0IESOjicjibSKV9niaictTibRqC5r96D3d1cSAWXeqMoFVF9icd2WcYxMPaBiaKsMA4wsJlgiaToDdZg/640?wx_fmt=jpeg&amp;from=appmsg#imgIndex=3)

立体影像；地图定制
