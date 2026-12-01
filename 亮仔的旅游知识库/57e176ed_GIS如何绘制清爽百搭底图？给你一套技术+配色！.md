---
title: "GIS如何绘制清爽百搭底图？给你一套技术+配色！"
source_type: wechat
media_id: wechatarticle_57e176ed273359c3b8c2292040465450_c03231632c202a55360483f089d09f19
ima_library: 亮仔的旅游知识库
imported_at: 2026-10-15
tags: [ima-backup, 亮仔的旅游知识库]
---

# GIS如何绘制清爽百搭底图？给你一套技术+配色！

> 来源：微信公众号  |  知识库：亮仔的旅游知识库  |  备份于 2026-10-15
作者: ArcGIS带你飞

发布时间: 2026年8月18日 15:09

发布地点: 广东

图纸不够清爽美观？

图纸表达混乱，重点不够醒目？

图纸的颜色太难调了，怎么调都不满意？

......

俗话说，好的底图是图纸成功的关键！

绝大部分的图纸问题，都和底图有关！

那么，如何做一个所谓的“好”的底图呢？

其实，做底图也有规律，或者公式：

总体思想就是三个“轻”：

山体轻绿、路面轻淡、水色轻蓝！

套用我们本文的方法，

用ArcMap或ArcGIS Pro，

你可以在城区尺度上，

做出清爽又百搭的底图！

要想做出好的底图，你必须要认识底图有啥用！

第一，底图，不需要很酷炫，但要把区域范围内及区域周边的关系表达清楚、完整，常见的就是要表达地形、路网、水系、区划、建筑等要素。

第二，底图，不能抢风头。你可以把底图想象成为一个背景，你要在背景上凸显出图纸的重点，所以，最通用的办法就是——底图尽可能的清爽、淡雅、百搭（点、线、面要素的绝大多数的颜色都能和底图进行合适搭配）。

![图片](https://mmbiz.qpic.cn/mmbiz_png/jYicjbq67iaQnA8Dxicze2xsMibwibM5b3OIfylh9JHC2ggZwFibGQTYBtDXV2dkialUnMnMPB9icl0Zrh1g22dpHTXPrw/640?wx_fmt=png#imgIndex=0)

绘制完成的底图（1）

![图片](https://mmbiz.qpic.cn/mmbiz_png/jYicjbq67iaQnA8Dxicze2xsMibwibM5b3OIf256KYzvJiaJ9kBYYwmmicHRPCDJX1Ib1gaVXnwfxfnZGF84Wer06RFVA/640?wx_fmt=png#imgIndex=1)

绘制完成的底图（2）

![图片](https://mmbiz.qpic.cn/mmbiz_png/jYicjbq67iaQnA8Dxicze2xsMibwibM5b3OIfOEmCLbf5u0sPVrYIp7joffsyI2WRqicOX0GibnDY4O9iaNG0BtlwHwGLg/640?wx_fmt=png#imgIndex=2)

绘制完成的底图（3）

![图片](https://mmbiz.qpic.cn/mmbiz_png/jYicjbq67iaQnA8Dxicze2xsMibwibM5b3OIf6bMhibicxGTeiaaLEwzq3SPVICic8Qg367jtPFUse19HMNo1lxE14mibUAw/640?wx_fmt=png#imgIndex=3)

底图要素叠加

最常用的底图元素，包括：地形、路网、水系、区划、建筑（建筑和表达的尺度有关，小尺度需要建筑要素）。

地形：DEM或等高线（高程点）数据，精度越高越好，提取出两套地形数据，分别是区域范围内的地形和背景地形数据——

![图片](https://mmbiz.qpic.cn/mmbiz_png/jYicjbq67iaQnA8Dxicze2xsMibwibM5b3OIfib00HQcIBWs5AP8AkwpbFljYv3pAHibJejNjrIRKy4a8Q3sTqk3ywpoQ/640?wx_fmt=png#imgIndex=4)

区域范围内的DEM数据

![图片](https://mmbiz.qpic.cn/mmbiz_png/jYicjbq67iaQnA8Dxicze2xsMibwibM5b3OIfdBFhlPpqwhO5a0xMyLow83FjHNtCPsGCiaSaWDWcH4c8icuBH7WaiaKzw/640?wx_fmt=png#imgIndex=5)

背景DEM数据

DEM数据创建山体阴影，等高线和高程点数据创建TIN表面，然后调成淡淡的灰色或者灰绿色，总之，调到一种你认为清淡的颜色——

![图片](https://mmbiz.qpic.cn/mmbiz_png/jYicjbq67iaQnA8Dxicze2xsMibwibM5b3OIfskYFcJx88nqyPKtn4vmJT0tF1hAthb0wJofAhqcapFCaU44pMBEEzg/640?wx_fmt=png#imgIndex=6)

如果你觉得调色实在麻烦，那还有一种更简单的办法，就是直接调用在线的地形底图，也是很可以的哦！

然后，将DEM数据放到地形底图之上，根据区域的高程将颜色分类为2级，本例中以“80”为阈值进行分级，80米以下的是地面，80米以上的是山地，接下来对地面和山地的配色就很关键了，配色原则就是：山体轻绿，路面轻淡。

这里直接给出两种配色建议，大家可以直接使用：

地面配色：R：246，G：248，B：220-241。（或者地面用纯白色也可以，RGB：255,255,255）

山体配色：R：199，G：215，B：120-160。（数据可以略微有所浮动）

![图片](https://mmbiz.qpic.cn/mmbiz_png/jYicjbq67iaQmKDKKtyydibcBHhtGndZdKnfDJWGgqIfHBBr1X6iav1Irht2g3zejtYKSTdTWWeOwbqdxObOKdrxsw/640?wx_fmt=png#imgIndex=7)

![图片](https://mmbiz.qpic.cn/mmbiz_png/jYicjbq67iaQnA8Dxicze2xsMibwibM5b3OIfib86j89ibY57RLZibSZCcOJP6yZvNj9Wj8lkrCInHng8A6dlibh4d3Xw5g/640?wx_fmt=png#imgIndex=8)

路网：路网的表达和出图尺度有关，拿到道路数据后，尽可能的用双线路网进行表达，创建双线路网表达的技巧在《ArcGIS可以这样表达线状路网》的文章中有讲，感兴趣的同学可以翻翻。

路网边界记得选灰色系的颜色，路面选白色或淡灰色，总之不要比路网边界颜色深，这个在ArcGIS Pro中就很方便，有现成的符号。

还有一个细节，一定要记得设置路网的连接，这样可以把多级路网的交叉口连接起来——

![图片](https://mmbiz.qpic.cn/mmbiz_png/jYicjbq67iaQnA8Dxicze2xsMibwibM5b3OIfVOmeqUbl5bWiak25jkbCdWca7ic7fQZA0fZfRmV7EzJkSsGQSuO9qcbg/640?wx_fmt=png#imgIndex=9)

![图片](https://mmbiz.qpic.cn/mmbiz_png/jYicjbq67iaQnA8Dxicze2xsMibwibM5b3OIf0zKka1AdTicOAQwDTCxXWQRzbfE5IudOeZdJZEZjOTlAVISicKricB42A/640?wx_fmt=png#imgIndex=10)

水系：水系最好是面状的数据，直接调色即可，调色的原则就是“水色轻蓝”，直接给出一组配色，供参考：

清浅的蓝色：R：190，G：232，B：255。

![图片](https://mmbiz.qpic.cn/mmbiz_png/jYicjbq67iaQnA8Dxicze2xsMibwibM5b3OIfPr5SiaEzhKPecWPPwz93icbQ3uAy4OrXcqPyQ7L0ENl4YR0n4zde4r3w/640?wx_fmt=png#imgIndex=11)

至于区划和建筑，可以根据表达需要进行调色，叠加显示即可，

最后呢，可以为背景蒙上一层蒙版，使得表达的区域更加鲜明；另外，还可以为区域范围做一个立体边界，看起来更有质感，这些操作技巧大家可以翻翻我们之前的文章——《不做出来你不信，ArcGIS实现立体边界》，里面都有详细讲解哦！

![图片](https://mmbiz.qpic.cn/mmbiz_png/jYicjbq67iaQnA8Dxicze2xsMibwibM5b3OIf256KYzvJiaJ9kBYYwmmicHRPCDJX1Ib1gaVXnwfxfnZGF84Wer06RFVA/640?wx_fmt=png#imgIndex=12)

![图片](https://mmbiz.qpic.cn/mmbiz_png/jYicjbq67iaQnA8Dxicze2xsMibwibM5b3OIfylh9JHC2ggZwFibGQTYBtDXV2dkialUnMnMPB9icl0Zrh1g22dpHTXPrw/640?wx_fmt=png#imgIndex=13)

至此，百搭的底图大功告成，在城市或区县的尺度上，你可以像文章开头那样，放心大胆的叠加上你需要表达的内容或符号！

如果你想系统学习更多的

ArcGIS Pro高级制图技术

可以看下我们这套教程

↓ ↓ ↓

ArcGIS Pro

多源综合高级制图

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/eZ0fESeNCbnica6cMLMwjsSFhPwYIced0ibTkLFA3T1hEMQceBcibhicBLKictIoWg9mYibDj7XE3CjIol5bacu60aDaUc9tPYzJvIUIDWCq3SA0E/640?wx_fmt=png&amp;from=appmsg#imgIndex=14)

（识别二维码直达）

20多种高级制图技法，

让你的图纸更惊艳！

课程配套提供——

全国路网、水系、绿地、建筑等公开制图数据，

全国地形地貌图源、影像图源等公开制图图源，

系统学习更多的GIS实用内容，

点击“阅读原文”或识别下方二维码，

进入学院，成为老铁会员，

数百节实用课程免费畅学！

![图片](https://mmbiz.qpic.cn/mmbiz_jpg/jYicjbq67iaQl7aTt8aQiaPa2DwhdoXTq36gdWdWRQKIGPUDSmmMSoHBYbFAIRG1nGzk00CN6YnOvUzu9dsU4icO3w/640?wx_fmt=jpeg&amp;from=appmsg&amp;wxfrom=5&amp;wx_lazy=1&amp;tp=webp#imgIndex=22)

![图片](https://mmbiz.qpic.cn/mmbiz_jpg/jYicjbq67iaQk7p624N5gPVpIyOtGdyZHwSjk1ibJZ6hdZzwLiaAn3FKic6muDvgJUWGQPoqOxPAbvicbOmxicC7TcBRQ/640?wx_fmt=jpeg&amp;wxfrom=5&amp;wx_lazy=1&amp;tp=webp#imgIndex=23)

![图片](https://mmbiz.qpic.cn/mmbiz_gif/jYicjbq67iaQniceicDclSSNP78Sc0ic7DktbWSiaNTJY013mg6PNd7EQPHHC1S2u74gnU2VFp0icxlxUDhouoMqV6zCA/640?wx_fmt=gif&amp;wxfrom=5&amp;wx_lazy=1#imgIndex=17)

如果觉得有用

请分享给身边的朋友
