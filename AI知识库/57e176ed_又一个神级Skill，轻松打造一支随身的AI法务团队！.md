---
title: "又一个神级Skill，轻松打造一支随身的AI法务团队！"
source_type: wechat
media_id: wechatarticle_57e176ed273359c3b8c2292040465450_eae69b58ba5b1147657af7222365ee187449984765033866
ima_library: AI知识库
imported_at: 2026-10-15
tags: [ima-backup, AI知识库]
---

# 又一个神级Skill，轻松打造一支随身的AI法务团队！

> 来源：微信公众号  |  知识库：AI知识库  |  备份于 2026-10-15
作者: 极客之家

发布时间: 2026年7月11日 14:43

发布地点: 山西

之前我就看到过 Anthropic 发布的一个叫 claude-for-legal 的 skill，是一个喂进去各种律法的插件，让我们的AI秒变资深律师，生活中遇到点问题谁不想问一下律师呢？当时感觉非常有用，准备装的时候发现它是整理的漂亮国法律...，那对我一点用没有，就扔掉了。

然后，前两天无意中刷到了 claude-for-legal-ZH，还没点进去就猜到应该是有人把 claude-for-legal 那套针对国内法律做配套了。果不其然，有人把整个框架翻了过来，民法典、劳动合同法、公司法2024修订版、个人信息保护法，全塞进去了。

还接上了元典、北大法宝、威科先行这些国内检索工具，这下真有用了，必须介绍给大家！

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/38IO1MnhnayPJO09OKRQdfL6d3xIibN9rVHDADhibbsNiaozyQicgDLjFctsuxhMX2iaP337ricVj6MYY1Kypc7LTKs9jYBq2QzoUkoLYNIRCz6ia4/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=0)

Anthropic原版claude-for-legal针对美国法律实务，Delaware公司法、FRCP诉讼程序、Westlaw检索，全套美国法逻辑。

claude-for-legal-ZH的作者把这套东西逐条对照，换成了民法典合同编、劳动合同法、民事诉讼法、个保法、数据安全法、网络安全法。连合同管理工具都从Ironclad换成了e签宝和法大大。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/38IO1MnhnayHE5BKb6R1wMcwBGMK1smFy7RlckeU0jCiaYVmA1vONGKPJ7I7sE73vGjepQVGZh8pnTAA6EMn3FwU1LCPWHfAVz8iazhY1ibtks/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=1)

它不止换法条，作者往里面塞了10个自足的中国法核心规则参考文件，覆盖劳动法、合同法、公司法、知识产权、行政诉讼、AI治理。每个文件都标注了法条原文来源，独立使用也行，不依赖外部知识库。

感觉这个工程量不是一般人能搞出来的，应该花了不少功夫，作者是陈石，项目主页有他的介绍：

![图片](https://mmbiz.qpic.cn/mmbiz_png/38IO1MnhnaxeRhWsGVQvNG3nlF0AZGzzKBxSrEWT9vpMFey10icuGayXAOe8uyYv19BR3yS9ibibQHBxibJG0hDrJ5ZlZ293NUJ0DYgK0UZdWIc/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=2)

这项目把法律业务拆成了12个垂直插件，我按我自己觉得重要的顺序写，不是按它文档里的顺序。

![图片](https://mmbiz.qpic.cn/mmbiz_png/38IO1Mnhnax3ah88ticiaFe8WryibbtR9HYCveVfIw9ApcWVYCv1PfEmTe1JXicPz9AbwZdgYsQkmXVXcZCOwk3oGRGS2J4D4WPcO6m149bs14M/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=3)

商事合同审查

commercial-legal 内置了合同审核质量门禁：效力审查、主体授权、八维条款审查、修订方式路由决策树。审完输出终稿三件套，风险等级还分了颜色。

劳动用工合规

employment-legal，710行的劳动法核心规则文件，劳动关系认定三要素、解除类型、经济补偿、竞业限制、工伤认定、三期保护，全写进去了。

我让它算一份违法解除劳动合同的赔偿金，它把2N和代通知金区分得清清楚楚。之前我用别的AI工具算，经常把这两个混在一块。

诉讼与争议解决

litigation-legal管的事最多。管辖规则、诉讼时效、举证责任、证据三性审查、执行措施体系，全有。它还内置了庭审准备框架，五模块庭审提纲：案件概览、争议焦点、事实查明、法律适用、发问提纲。原告被告仲裁员三种角色都能适配。

数据合规与隐私

privacy-legal，个保法核心 provisions 396行，从合法性基础到告知同意，从敏感个人信息到自动化决策，从PIA到数据出境，全覆盖。

它还能按内部格式生成个人信息保护影响评估报告，做数据合规的朋友这个应该是刚需。

公司并购与治理

corporate-legal跟进了2024年公司法修订。限期认缴制、出资加速到期、股东失权、审计委员会这些新东西全在里面。它还带六阶段尽职调查方法论，从项目立项到交付输出，每一步都有指引。

知识产权

ip-legal覆盖商标法、专利法、著作权法、反不正当竞争法四大块。专利三性审查、等同侵权判断、合理使用边界、商业秘密认定，这些硬骨头它都啃。

产品法务

product-legal专门盯着产品上线。审查营销文案有没有违反广告法和反不正当竞争法，它还能监控上线追踪器，提前预警需要法务介入的产品功能。

互联网公司的法务这个挺实用。

监管合规

regulatory-legal把行政处罚法、行政复议法、行政诉讼法、行政许可法、行政强制法五法合一，还带首违不罚判断和法规动态监控。

AI治理

ai-governance-legal，生成式AI管理办法、算法推荐管理规定、深度合成管理规定、科技伦理审查办法，这些新出台的监管文件全在里面。金融AI、医疗AI、自动驾驶AI的行业监管也单独列了章节。

这个是做AI合规的，目前市面上比较少见的。

法学教育与诊所

legal-clinic覆盖法律咨询分析工作流、法律服务报价八阶段流程、法考辅导。它还能按四档服务深度自动匹配：法条确认、单一问题、复杂商业法律问题、正式法律意见书。

法考辅导

law-student做法考客观题加主观题辅导，中国法学教育方式适配，跟legal-clinic共享底层知识库。

说到这我突然想起，去年我用百度文库会员，帮法学朋友下载过不少资料，质量参差不齐。这个skill可能比某些付费APP还靠谱。

技能注册表与二次开发

legal-builder-hub是一个技能注册表浏览器，能帮我们找到其他插件里相关的技能，还能自己fork改造，喜欢折腾的朋友可以看看这个。

![图片](https://mmbiz.qpic.cn/mmbiz_png/38IO1MnhnaxG7MNcMr1mA9rVEgFWKK0le9oPmCzQqsyJK62rRDl67mda14ecseV1nmT96yIrqJJUl0oHuGjjwsWXrhqCuZZfe1dE5LxymhU/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=4)

每个插件第一次运行都要走cold-start-interview。Claude Code不会上来就给一套通用模板，而是先问：你擅长什么领域？工作语言是什么？案件类型偏合同还是公司？工作节奏是稳健型还是深度研究型？常用工具是检索、模板还是图谱？

面试还会问升级阈值。事实不确定性超过70%要不要升级？法律冲突强度超过60%呢？争议金额超过1000万呢？监管敏感度高不高？这些偏好全部写进CLAUDE.md，存在你本地。每个skill运行时都会读取这个画像，输出风格跟着你的偏好走。

种子材料给得越多，效果越好，已签署的主合同、审查指引、过往审查备忘录，这些都可以喂进去。它甚至支持快速启动模式，2分钟就能开始工作，后面再慢慢精细调整。

这项目对法律检索的理解很到位，它不是把你的问题直接丢给搜索引擎，而是走三层C1/C2/C3路由。

![图片](https://mmbiz.qpic.cn/mmbiz_png/38IO1Mnhnay69JDDtibKX1Bx39kFXpNKDFLrWLGic0iakhID8SCm5M1xAiaicZKARqtAFOnCCHPDGFQrObLe57Gq4aGLdIQoPppJJbWJ05wicxazE/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=5)

C1是常规管线，简单问题走标准流程，改写检索表达、分层关键词、三轮递进检索。

C2是Agentic Search升级，问题涉及三个以上独立法律维度，或者常规管线检索结果不足，自动升级至多源并行深度检索。

C3是用户指令兜底，你明确说要深度检索，它直接跳过前两层。

知识库分了四级：

• 优先源是最高法法官权威释义、类案裁判指引、最高院审判实务观点。

• 扩展源是3万多篇法律公众号文章，按领域加权威双维组织。

• 效力警示源是各省法院指导意见，部分可能已经失效。

• 外部补充是MCP连接器，元典、北大法宝、威科先行、e签宝、聚法案例这些都能接。

所有法律依据强制标注三层来源溯源标签：法条原文、元典检索、模型知识。按可信度分层，不确定的标出来，不装 certainty。

![图片](https://mmbiz.qpic.cn/mmbiz_png/38IO1MnhnazexkrImXxMiavaBsA8RDiamiaCU3Q3fn1DJNNkHfXvUojMXY9lSgD8iadfJ3Qav8PvUTLQ1mRw8nIg79UDreiay9yZR6JMrA6ZFCn8/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=6)

除了各插件内置的规则文件，作者还抽了7个跨插件共享的工作流方法论。这些文件放在references目录下，任意插件都能按需引用。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/38IO1MnhnawWqtNtl6MqVB7B5YzRPpCTR3odLsAACEKAu42ta1htIyJyhH9Ny8GsuklEbIBX50FNeCUfhQgYJcqSCibfmJ3NWKy0Cy1mYGwc/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=7)

• 四步知识库交叉引用协议： 路由规则加载，Wiki概念检索，原始数据源检索，外部补充。每步强制不得跳过。

• 三层Agentic Search路由规则： C1自动判定，C2管线兜底，C3用户指令。复杂多维问题自动升级。

• 六阶段尽职调查方法论： 项目立项、指引加载、底稿摄入与转换、事实查明与证据映射、问题条线推进、交付输出。报告三段式写作加质量门禁。

• 庭审准备框架： 材料收集、案件分析、五模块庭审提纲。多角色适配。

• 合同审核质量门禁： 效力审查、主体与授权、八维条款审查、修订方式路由决策树、终稿三件套、特殊合同类型矩阵。

• 法律咨询分析工作流： 启动门禁、意图分析与问题拆解、分层检索研究、综合解答、效力审计。四档服务深度自动匹配。

• 法律服务报价八阶段流程： 项目启动、需求分析、知识库检索、服务策略、报价策略、方案撰写、质量审核、输出。支持诉讼代理、非诉专项、常年顾问三类方案结构。

这些工作流不是拍脑袋写的，全来自中国法律实务经验。没有个人路径，没有密钥，任何人都能直接用。

我装的是Codex版本，作者做了17个Codex Desktop/CLI的adapter skill，同一套法律知识也能服务Codex用户。

安装步骤：

1.克隆仓库。

git clone https://github.com/CSlawyer1985/claude-for-legal-ZH.git

2.把skill文件复制到Codex的skills目录。

Codex Desktop/CLI的skills目录一般在：

~/.codex/skills/          # macOS/Linux
%USERPROFILE%\.codex\skills\  # Windows

把仓库里 codex-adapters/ 目录下的skill文件复制过去，比如你要装商事合同审查，就复制 commercial-legal.codex-skill。

3.重启Codex。 关闭并重新打开Codex Desktop或CLI，不重启skill不生效。

4.运行初始化设置。

在Codex中输入：

/commercial-legal:cold-start-interview

面试大概10到20分钟，把你的执业偏好、升级阈值、常用模板全写进画像，后面所有skill都从这个画像读取配置。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/38IO1MnhnaymorsJ2ic2P9KpFldb8A487ftVqQhLUvR6mv0IzEQ2Ehj0g61XNloVWKAToIG7XbPEgRvvMWBWvEzwaxZUF2ZibYYUKuOKiaJsiaI/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=8)

5.连上法律检索工具。

作者预配置了元典MCP连接器，首次需要时系统会提示授权，也可以手动配北大法宝、威科先行这些。没连检索工具的时候，引用会标"未验证"，但不影响使用。

注意一个坑： Codex的skill安装范围选用户级user scope，别选项目级project scope。项目级会阻止skill读取项目文件夹之外的文件，你放在下载目录的合同、桌面上的客户材料都读不了。

我个人接触这个项目的话，最大的感受是这个工程量应该蛮大的，但是非常务实，非常实用，这才是AI该干的活儿。法律知识对普通人来说，都是可能知道点皮毛，有时候自己的权益被侵犯都不知道，这个工具有普惠的味道了。

它的安全机制做得扎实，每条引用标注来源，涉主观法律判断默认保守处理，管辖权假设明示标注，任何提交发送依赖前都设了明确门槛。作者在README里反复强调：所有输出都是律师审查草稿，不替代律师。插件让审查更快，但不能替代审查。。

这项目目前Star数不高，但质量我觉得远超很多万星项目，法律是一个极度依赖本地知识、本地规则、本地实务经验的领域，通用大模型厂商很难直接做好。claude-for-legal-ZH这种由一线法律从业者主导、基于开源框架深度改造的项目，可能是法律AI在中国落地的更现实路径。

GitHub仓库：

https://github.com/CSlawyer1985/claude-for-legal-ZH

点击下方卡片，关注极客之家

这个公众号曾分享过许多有趣的开源项目。如果你不想逐篇翻阅历史文章，也可以直接关注微信公众号“极客之家”，通过后台留言与我们互动交流

![图片](https://mmbiz.qpic.cn/mmbiz_jpg/38IO1Mnhnax7VSW0uYtwImXAOFVV5Oqic2fUK1iaKquHr26yicJfibbEWCIQdXukKicWVOVBiaCibPJHCcSMLCAuXemAVwCaBbcZf06eXicdrD0ibXXo/640?wx_fmt=jpeg&amp;from=appmsg&amp;watermark=1&amp;wxfrom=5&amp;wx_lazy=1&amp;tp=webp#imgIndex=6)
