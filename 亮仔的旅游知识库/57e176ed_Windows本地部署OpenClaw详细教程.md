---
title: "Windows本地部署OpenClaw详细教程"
source_type: wechat
media_id: wechatarticle_57e176ed273359c3b8c2292040465450_207d26d0b502cbd6f3133a95f48eab47
ima_library: 亮仔的旅游知识库
imported_at: 2026-10-15
tags: [ima-backup, 亮仔的旅游知识库]
---

# Windows本地部署OpenClaw详细教程

> 来源：微信公众号  |  知识库：亮仔的旅游知识库  |  备份于 2026-10-15
作者: PLM成长之路

发布时间: 2026年3月9日 08:58

发布地点: 广东

各位小伙伴，此前尝试了阿里云部署 OpenClaw 并集成飞书各类应用：

OpenClaw 爆火：对 PLM 系统到底有什么影响？

告别只用AI进行搜索：已成功用OpenClaw打造个人专属公众号写手

如何将OpenClaw回复的内容创建为飞书在线文档？

OpenClaw&飞书实用技巧：如何向指定用户发送飞书消息？

今天咱们就来实操Windows 本地部署 OpenClaw，后续可基于该环境测试 Windchill 的各类场景、功能与操作。以下是完整详细的部署步骤，感兴趣的小伙伴可跟着操作即可完成部署。

OpenClaw 运行依赖 Node.js 环境，需安装 22 及以上版本。下载及安装node.js（此处我选择V24）

1.1 下载网址：https://nodejs.org/zh-cn/download

Node.js下载网址

https://nodejs.org/zh-cn/download

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/dJ5V9qGH631eVIVpId0ictcxZh169gOZ8vtBdicSEJXe53nicR65whsrZ1CX7ZWkWa0ScQ4xDERamPkwwyDsyicPic80ickZNqskrZEBiaaLbS7nFU/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=0)

1.2 安装node.js

（1）运行msi：

![图片](https://mmbiz.qpic.cn/mmbiz_png/dJ5V9qGH6332VrYUibEmK9NNicVj6WFxBmIKjibET5yGHI5qUlMliaMzic4dkKq5icibCTTQ5LScKx28ib0abt0FpyRT1HMLKmicr1QEoT7mnehVnu3A/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=1)

（2）根据自己需要是否修改安装路径：

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/dJ5V9qGH631b3AwBhXOL1IiabC6ibMswtTYNrAsjCLwO2wvwtZiamQyuHM7u1tJyhCHvHdlZHb2zp8Yds3wNTpbzaapkVBibQOR01WHC3hDPlW0/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=2)

（3）注意：此处勾选/不勾选均可

![图片](https://mmbiz.qpic.cn/mmbiz_png/dJ5V9qGH630Qiaa3efOMER370aFMzAWibD1r0gNZZbCnL5Dz2GzXLgic9g4lhjgSOZH3W1AsugyB0Dvkcos1zEM1ic92AWicZbdB2rsPhRkmo9lM/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=3)

（4）安装完成后检查版本，运行cmd，输入“node -v”，显示v24即成功

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/dJ5V9qGH6319ygm3vBYTIUGLtgQW3jDxAibWaoOnZrCbPbVvPDiaAyiaLgN2pNKiaxQWxdo1SJb2B7X7dLIPh1PdslOAzdibYibLmE6DUtsA3dxTY/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=4)

步骤 1：安装 OpenClaw

OpenClaw 官方强烈推荐使用 WSL2（Windows Subsystem for Linux）在 Windows 上部署，原因：

WSL2 是完整的 Linux 内核，不是模拟器

所有 OpenClaw 依赖的原生工具链都能正常运行

启动仅需 1-2 秒，性能接近原生 Linux

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/dJ5V9qGH631JSibNbjqIfkxegRMFibwMuZhzWWD9N21yVxEBWALzv7ibMJsqGmjKyePFhZXwpOiaR55oyDibx64vupQs1DdgTLbQuW0F0tAjKIbA/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=5)

但奈何Windows系统版本较低不支持WSL2，以下操作步骤为Windows直接部署OpenClaw，有条件的小伙伴建议WSL2方式部署。

1、打开 PowerShell

注意：需要以管理员身份运行WindowsPowerShell

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/dJ5V9qGH632ACzwwT80Cq96pcgdEoboKMY5TqiaLt1ZhicZcQYtOZj5ib1EYia0DeibkTI0ZOYRIqqiaZiaDxZ458dGKIP693qGXGO58JdgicmcFPmU/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=6)

2、执行以下命令一键安装：

npm config set registry https://registry.npmmirror.com

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/dJ5V9qGH631FxFbqTMDnKYtoeS5DBa4KO6u8hydog1T9ZtRhurTAAW9YBr6QHhicjqkpUrd44rVl5jbmJwuTbabdiaGFiaJhXHMf0IN3F0441g/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=7)

但npm报错了，不要慌：打开前面阿里云部署的OpenClaw，让小龙虾自己解决。

![图片](https://mmbiz.qpic.cn/mmbiz_png/dJ5V9qGH630BpJYsgjwn0eyI62O226ia9BuGsTF0Cb9p2so4icKff9miaefof8A3UaDVWKqloaxGITYntlGYmxSZ5UW620ws0vpeaZicMWicXOIQ/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=8)

🔧 解决方案：安装 Git

步骤（1）：下载 Git

1、访问 Git 官网：https://git-scm.com/download/win

2、下载 64-bit Git for Windows Setup

![图片](https://mmbiz.qpic.cn/mmbiz_png/dJ5V9qGH630BiaWub9XOXSGEY18ibrXKWcibYFC3eCCT2oj7TAHd5hkB9ttx4KnjoPlibrTnaFQSq7aHRK5fxsKlNmoccG3INiajXaPJHpwTqeAw/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=9)

步骤（2）：安装 Git

1、双击下载的 .exe 文件

2、按安装向导操作，重要选项：

✅ 选择安装路径（默认 C:\Program Files\Git）

✅ 选择默认编辑器：Visual Studio Code 或 Notepad++

![图片](https://mmbiz.qpic.cn/mmbiz_png/dJ5V9qGH630DQNcTL9MicHj9mibg4tmn0MoL1ph6RtAuibLoXNlu6qiaQASaXlNrOEsiarsMCv4WHCI4hFWeT8NIMUwXvpI73421tdPcV8DQwAyQ/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=10)

✅ 分支命名：选择 Override default branch name for new repositories，输入 main

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/dJ5V9qGH633w2yfvZ2ibCHveazibIXKddOKtAtBbppvg9eqd8WJibsTGO8eG7TyB0IrADuEoLmSnibCHHJGVNUlqLQ5Nxz6DbCCBq6WD1KOEKus/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=11)

✅ 添加到 PATH：选择 Git from the command line and also from 3rd-party software

![图片](https://mmbiz.qpic.cn/mmbiz_png/dJ5V9qGH6330AUOF3PNtPkk3ya2AOqtSIyXjdu0IEWBCdC4TZQib7icQ3icR6Q8MwoPckepgVia5ibfltqI1QVfH3aiazpT0Yj0ZjryHHlcw4W58o/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=12)

✅其他选项保持默认即可

3、点击 Install 完成安装

![图片](https://mmbiz.qpic.cn/mmbiz_png/dJ5V9qGH6304uEuZX9iaAANKh0kgVyqibbAIFJCj80ka9Gx3nEJicT2YAkETjojQ6TxomgicTEcpiboWnRyyic6ntuicDCXw92qr1dbicHIpThQp6R4/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=13)

步骤（3）：验证 Git 安装

打开新的 PowerShell 窗口：

# 检查 Git 版本

git --version

# 应显示：git version 2.x.x.windows.x

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/dJ5V9qGH631D75BeYnX9gfibDDQveNqep0T9pKgppibhic7Ll5dNu1b7IhrY2mKxBykLzCMdyn3Zwp4smyjz9Aicng6RNhQLeweErG0wB2Yytag/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=14)

⚠️ 如果提示 git 命令不可用：

1、关闭所有 PowerShell 窗口

2、重新打开 PowerShell

3、或者手动添加环境变量：

系统属性 → 高级 → 环境变量

系统变量 Path → 编辑 → 添加 C:\Program Files\Git\bin

步骤（4）：重新安装 OpenClaw

# 以管理员身份打开 PowerShell

npm install -g openclaw

3、安装过程中以及完成：

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/dJ5V9qGH631DlMJ8mYqGHQWj54b34KvmnTC1mbB8fjhAwe59ZAB0gSFWibiao0YrDhp2ftD9hSr7eGP8WnxRRuiaCnyPhibhKBVyDiaiaYQJmGVVk/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=15)

步骤 2：运行首次配置向导

重新打开一个 CMD

输入命令启动配置向导：openclaw onboard

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/dJ5V9qGH631gneOt1NciaTrvfLof4JQdSzSuesw2bflpJKiaib85RLj5ZNicO6oWE0fNbSAPjKQ6IA44KiceRO5k8Loibo5fxhYZHnnQzEmhkK5oM/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=16)

选择：Y

![图片](https://mmbiz.qpic.cn/mmbiz_png/dJ5V9qGH633PY8QBejl5Zw9mUXJwcgYmza1KBpoHoRaI3icvwV52eXJ5y8XDsGObzWIqaxHfiaRtMl8H12TjW4h3bKMgC55gBibJjA1RhvqcjY/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=17)

选择：快速开始

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/dJ5V9qGH630ecTxsicn23iayVPqCGsIWblM350ysBn8Ll0t6tGL4ZdNU7Liah9947E9Mnk0HKt6x1A5W4PLltHvtAZkMLut50cPmJMK0OZQsew/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=18)

模型/认证提供商（根据实际情况选择）

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/dJ5V9qGH631la6qY3U1DGln3RbLYSib0ME68ticeiarLsmyR37dibhNuvoIwH9Ya7rzPBoCPJhnHdHCQsdfA8dT8K8roebdbaoRj74C39dh5G0k/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=19)

输入API key

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/dJ5V9qGH633UFFlbltQdicSYrYm5oAYOhKPxhBQYbib35D0H65DmrlBTApxmC57jicHk5uqf7EES0bMnVPDP6qKzaYbheZh7m3csFPRpibfCTBc/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=20)

在 onboard 向导中，选择配置 Feishu渠道。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/dJ5V9qGH631Jg1jWhZDAII8oAPlqTTkFeSToJcx9NLgHhqnlxm5eD0AqiaEOKsx5ph9Q3vSzXhjoL8LiaGKE32ibEMiapAQZZclVibklOhbNaDP0/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=21)

选择：本地插件路径（电脑已安装飞书）

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/dJ5V9qGH633PBzyXicIo7AHGd4mFWqRpqZ2y4Tbk8ULbDkFwicL5PG8QicVplOohtXoibWE6NFMnqtS6upGqoh5FfHQnEEr9apYxceLX0GMz9UM/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=22)

选择：国内版本

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/dJ5V9qGH632v4qHIMlKLyNj8KbiakTlXDuVcSVrCGNfJV2p8s3tyK40ZGZibtHibchaoRXMV1qB1a84GDJq5Pu6DcjLjFVw6QHXowAjvCjvkicA/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=23)

输入“飞书应用 App ID”

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/dJ5V9qGH633ASuibJ1QryK4yf9mTK1XGVzOINxicqWduDzR5MSOzwll1xUOIhgBQLaEoT8u4iaQoJMIXAJoh4iceoMu3J0ZTCSj4walZfLF8gAE/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=24)

输入“飞书应用 App Secret”

![图片](https://mmbiz.qpic.cn/mmbiz_png/dJ5V9qGH632uOv8Sk2kgqhjM90fOo8YP6Zibtze7STnETMRYknka4WqEuHNianwxSNwv3k1ljWDRvZmL8pTwoZQHPGkvhBHFEcZ7VDw6BZ09k/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=25)

技能配置：跳过

飞书渠道配置完成后，在当前 CMD 命令行中输入以下命令，启动 OpenClaw 网关服务：

（1）cmd

（2）openclaw gateway

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/dJ5V9qGH632ZJTuFLz879dAoPoOYHwoaWjODvibY1mOLZUst6r9WRpEKL48Jrqhnw13hJNaCPj5CpOPGw7iautiaJX0qia5Kbbxk4mInWP3nv0E/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=26)

OpenClaw启动成功，飞书机器人收到消息：

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/dJ5V9qGH633xVSwIJfwyiccibgIbdkpwkw5qDSqdAm4xeSbIRKgCUCnBS6vNVnWEVhfNH3NWSIyJB2ibMTFyNTubspFFUw0EWicVicBGEIsM0HqE/640?wx_fmt=png&amp;from=appmsg&amp;watermark=1#imgIndex=27)

至此，Windows本地部署OpenClaw已完成！

本次实现 Windows 本地部署 OpenClaw，核心是为下一步通过 OpenClaw 调试 Windchill做准备，后续将测试是否可通过 OpenClaw 实现 Windchill 的用户创建、物料管理等操作，敬请期待后续实操测试！

配置向导onboard卡住 / 报错：检查网络连接，关闭防火墙后重新运行openclaw onboard；

网关gateway启动失败：检查 18789 端口是否被占用，可加参数--port 新端口号更换端口启动；

飞书机器人不回复：确认飞书应用选择「长连接订阅方式」、已订阅im.message.receive_v1事件、App ID/Secret/API Key 输入无误；

模型无响应：检查阿里云百炼 API Key 是否有效、平台配额是否充足。
