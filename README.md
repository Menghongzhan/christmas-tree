# 圣诞星光 · Christmas Tree

一个可自定义照片、祝福和音乐的 3D 圣诞树。保留原版 3D 效果与 V14 交互，支持鼠标、触屏和摄像头手势。

版本：`V7_promo_v4`。这是统一版，不再区分会缺少手势资源的网页导出版。

## 在线制作器

[打开圣诞树在线制作器](https://mortymengzzz.github.io/christmas-tree/)

日常制作和分享直接使用这个网页即可：填写祝福、选择照片和音乐，在线预览后下载生成的 HTML。**把生成的 HTML 发给别人就能分享，不需要先下载本仓库 ZIP。**素材在本机处理，不会上传到服务器；摄像头功能仍需浏览器和系统授权。

![默认圣诞树](preview.png)

## 使用

- **在线制作和分享（推荐）：**打开[在线制作器](https://mortymengzzz.github.io/christmas-tree/)，上传照片、选择音乐、填写祝福，预览并下载 HTML；将生成的 HTML 发给收件人即可。
- **直接体验默认圣诞树：**打开[体验页面](https://mortymengzzz.github.io/christmas-tree/experience.html)。
- **下载 ZIP（可选）：**只有要在电脑本地保存整套项目、离线使用，或自己部署网站时才需要。下载[最新完整 ZIP](https://github.com/MortyMengzzz/christmas-tree/releases/latest)，解压后保留 `assets` 文件夹。
- **分享在线链接：**可以把[在线制作器链接](https://mortymengzzz.github.io/christmas-tree/)发给对方，让对方自己制作；如果要把你制作好的照片和祝福发给对方，请发送生成的 HTML。
- **摄像头：**进入圣诞树后点击右上角相机并允许授权。再次点击相机或“关闭摄像头”停止。

照片最多 20 张，照片与音乐总量最多 40 MB。默认未附带音乐，请自行选择有权使用的音频。

## 功能

- 原版 3D 圣诞树、飘雪、照片装饰、散开与聚合、照片聚焦。
- 祝福卡、相册翻页、自选音乐与试听。
- 摄像头手势：张开、握拳、捏合；浏览器本地识别。
- 同源页内预览；树画面不显示左上角摄像头诊断框，摄像头仍需浏览器授权。
- 下载的 HTML 包含 3D、照片、音乐和手势程序/模型，可以单独发送给别人。
- 摄像头按钮错误提示、加载失败提示、关闭摄像头与预览时释放资源。

## GitHub Pages（自行部署时才需要）

普通使用者无需部署。若要把项目部署到自己的 GitHub Pages，请上传完整 ZIP 解压后的目录内容，在仓库 Settings → Pages → Deploy from a branch 中选择 `main` / `/(root)`。
无需 Node、Python、数据库或自行维护服务器。用 GitHub 提供的 HTTPS Pages 地址访问，不要用仓库源码地址。

`assets` 内每个文件小于 25 MB，便于网页上传；其中的手势数据由本项目在浏览器本地读取。整个站点首次加载约 37 MB，较慢网络需等待。导出的独立 HTML 约 35 MB 起，再加用户素材。

## 隐私与使用限制

应用不上传所选照片、音乐或摄像头画面，不依赖第三方 CDN。公开上传生成的 HTML 会同时公开其中嵌入的素材和文字。

摄像头仍受浏览器安全环境、授权、硬件和图形加速限制。推荐 HTTPS；部分桌面浏览器允许本地文件摄像头，但不能保证所有文件管理器或聊天软件内置浏览器都允许。

本版本通过 Windows Chrome 自动化测试，包含模拟摄像头、模型启动、停止/重启和导出验证。真实手势、手机实机、所有浏览器及本机双击方式尚未全面验收，详见 [测试报告](TEST_REPORT.txt)。

## 作者与许可

原作者：wp/electronicminer；二次开发：罐头。保留原作者声明。
本项目许可见 [LICENSE](LICENSE)，第三方依赖见 [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt) 与 `licenses`。
