# 今天，我在社科大

从一个问题开始，体验社科大的一天。为中国社会科学院大学良乡校区设计的移动端招生体验，采用 React、TypeScript 和 Vite，所有互动和图片导出都在浏览器内完成。

## 先看效果

- **Mac 本地预览**　解压完整项目，在已安装 Python 3 的 Mac 上双击 [本地预览.command](本地预览.command)。保持终端打开，按 Control + C 可停止服务。
- **跨平台预览**　在项目根目录执行 `python3 -m http.server 4189 --bind 127.0.0.1 --directory dist`，访问 [本地预览](http://127.0.0.1:4189/)。请用 HTTP 服务访问，浏览器直接打开 HTML 文件可能会阻止模块、字体和图片加载。
- **静态部署**　把 [dist](dist) 内的文件原样上传到静态站点目录。支持根目录和子目录，访问路径以斜杠结尾。建议开启 HTTPS、JS 和 CSS 压缩、MP4 分段请求。生产包仅含网页所需文件，无需 Node 服务。约 50 MiB 的校方宣传片只在点开「校园影像」时加载。

## 开发与构建

建议使用 Node.js 22.13 以上或 24 LTS，并安装 npm。依赖版本由 package-lock.json 锁定。

```sh
npm ci
npm run dev -- --host 127.0.0.1 --port 5179
npm run build
npm run preview -- --host 127.0.0.1 --port 4189
```

开发和预览均为常驻命令，可分开在两个终端运行。构建先做 TypeScript 类型检查，再生成 dist。重新构建会覆盖 dist，日常修改请编辑 src、public 和 index.html。

## 一天如何推进

1. 首页可切换三张真实校园照片、播放校方宣传片，或主动开启轻音乐。选择「开启我的一天」后完成五道题。返回可修改选择。
2. 兴趣结果决定学院方向、课堂问题、研究关键词和晚间问题选项。改变画像时会清空旧行程。判断逻辑与七个学院的校方依据见[学科与计分](docs/学科与计分.md)。
3. 地图采用校学生会良乡简图的方向，北朝右。点击任一站可看图文，按时间推进后解锁下一站。17 点在小花园翻阅校外实践手记，图片所示场地见图注。连线用于讲述行程，校门开放与真实通行安排请查阅校方通知。
4. 晚间选择问题或自填最多 40 字，可选填昵称。生成的 1200 × 1920 PNG 包含用户的真实选项。桌面浏览器支持下载，在微信或 iPhone 上可点开大图长按保存。
5. 体验状态保存在本机同源 localStorage 的 `ucass-day-v1`。海报按保存的字段重新绘制。确认重新体验后清除记录。用户内容不上传，建议避免在可分享图片中写入敏感信息。

## 调整内容和素材

| 需要改动 | 编辑位置 |
| --- | --- |
| 测试题、权重与判定、学院、身份、课堂、晚间选题 | [src/content/study.ts](src/content/study.ts) |
| 照片、视频、学校信息、招生链接、地图点位和路径、生活、阅读与实践 | [src/content/campus.ts](src/content/campus.ts) |
| 海报文案、校徽图和背景 | [src/content/poster.ts](src/content/poster.ts) |
| 海报绘制、字体与二维码 | [src/poster.ts](src/poster.ts) |
| 页面、进度恢复和样式 | [src/main.tsx](src/main.tsx)、[src/state.ts](src/state.ts)、[src/components](src/components)、[src/style.css](src/style.css) |
| 真实素材与示意图 | [public/media](public/media)、[网页素材表](docs/网页素材表.md) |
| 对外分享标题、描述、图标 | [index.html](index.html)、[src/share.ts](src/share.ts) |

替换图片时优先使用同域文件，避免跨域画布限制。地图坐标系为 888 × 789，路线为 SVG path。若改变题目数量、选项数量或站点顺序，请同步检查状态校验、旧缓存版本与测试样例。

## 动效与字体

GSAP 负责主标题、镜头和场景切换。Lenis 与 GSAP ticker 同步，触屏保留原生惯性滚动。开场副标题采用 [React Bits BlurText](https://reactbits.dev/text-animations/blur-text) 的 TypeScript 组件及 Motion，授权说明随站点分发。尊重系统减少动态效果设置。轻音乐由 Web Audio 在用户主动开启后合成，与校方宣传片的原声分开。

本地 WOFF2 为 Ma Shan Zheng 与 Noto Serif SC 的项目字形子集，附 [字体许可](public/fonts)。新文案中未收录的字形会回退到系统字体，扩展标题时建议同步补充字体子集。校徽和校名由校方样张等比提取。

## 正式发布

将 `.env.example` 复制为 `.env.production.local`，仅在确认真实公开网址后填写 `VITE_PUBLIC_URL`，包含 HTTPS、实际部署目录和末尾斜杠。重建并部署后，新生成的海报会带访问二维码。默认不绘制二维码，也不会将本地预览地址写到图片上。

[微信分享适配函数](src/share.ts) 已挂到 `window.setUcassWechatShare`。由正式发布方完成 JS 安全域名设置、签名和 `wx.config` 后，在 `wx.ready` 内调用 `window.setUcassWechatShare(wx)`。项目未接入公众号凭据，前端不应存放密钥。

- [素材与出处核验](docs/素材与出处核验.md)
- [上线核验清单](docs/上线核验清单.md)
- [测试结果](docs/测试结果.md)

## GitHub 发布说明

项目源码和网页素材以 `今天我在社科大-源码.zip` 提交至 GitHub。原始校园视频体积较大，作为仓库 Release 附件 `ucass.mp4` 发布；页面视频地址指向 `v1.0.0` Release。部署前请在 GitHub 发布该附件，或在 `src/content/campus.ts` 中替换为可访问的视频地址。
