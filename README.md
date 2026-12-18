# 我叫MT：崛起 · 攻略站 / MT: Rise Fan Guide Site

## 简介 / About

「我叫MT：崛起 · 攻略站」是一个面向卡牌放置手游《我叫MT：崛起》的**纯静态、零依赖**中文玩家攻略站，收录：

- **英雄图鉴**（heroes.html）—— 全英雄的阵营、定位、技能与培养建议；
- **阵容推荐**（lineup.html）—— 从开荒队到毕业体系的分档阵容速查；
- **新手入门**（beginner.html）—— 开局英雄、升级路线与千抽策略；
- **游戏资源**（resource.html）—— 养成优先级与钻石金币规划；
- **交流区**（forum.html）与**反馈页**（feedback.html）。

"MT: Rise Fan Guide Site" is a **pure-static, zero-dependency** Chinese guide site for the mobile card game *我叫MT：崛起* (MT: Rise), covering hero encyclopedia, team compositions, beginner guide, resource planning, a community board, and a feedback page. Built with vanilla HTML/CSS/JS only.

## 线上地址 / Live URL

- **主入口（自定义域名）/ Primary**: <https://mt.vocabfan.online/>
- GitHub Pages 备用入口（301 跳转到主域名）/ mirror that 301-redirects to the primary domain: <https://yangfanwudi.github.io/mt-site/>
- 站点地图 / sitemap: <https://mt.vocabfan.online/sitemap.xml>

## 截图 / Screenshots

桌面端首页（1280×800 实拍）/ Desktop home (real capture at 1280×800):

![首页桌面端截图](https://cdn.jsdelivr.net/gh/yangfanwudi/mt-site@1ceab3f88f3e34b541dac9a1db7503a7ca43906a/docs/screenshots/home-desktop.png)

英雄图鉴页（1280×800 实拍）/ Heroes page:

![英雄图鉴页截图](https://cdn.jsdelivr.net/gh/yangfanwudi/mt-site@1ceab3f88f3e34b541dac9a1db7503a7ca43906a/docs/screenshots/heroes-desktop.png)

移动端首页（390×844 实拍，汉堡菜单与悬浮反馈按钮）/ Mobile home at 390×844:

![首页移动端截图](https://cdn.jsdelivr.net/gh/yangfanwudi/mt-site@1ceab3f88f3e34b541dac9a1db7503a7ca43906a/docs/screenshots/home-mobile.png)

## 目录结构 / Structure

```
mt-site/
├── index.html          # 首页 / Home
├── heroes.html         # 英雄图鉴 / Heroes
├── lineup.html         # 阵容推荐 / Lineups
├── beginner.html       # 新手入门 / Beginner Guide
├── resource.html       # 游戏资源 / Resources
├── forum.html          # 交流区 / Community Board
├── feedback.html       # 反馈页（中英双语）/ Feedback (bilingual)
├── privacy.html        # 隐私政策（中英双语）/ Privacy (bilingual)
├── about.html          # 关于本站（中英双语）/ About (bilingual)
├── 404.html            # 自定义 404 页 / Custom 404 page
├── robots.txt          # 抓取规则与 Sitemap 声明 / Robots & sitemap
├── sitemap.xml         # 站点地图 / Sitemap
├── CNAME               # 自定义域名 mt.vocabfan.online / Custom domain
├── LICENSE             # MIT 许可证 + 素材/内容附加说明 / MIT license + content terms
├── README.md
├── docs/screenshots/   # README 实拍截图 / Real README screenshots
├── data/               # 数据脚本（英雄/阵容/攻略）/ Data (heroes, lineups, guides)
└── assets/
    ├── css/style.css   # 全站唯一样式 / Site-wide stylesheet
    ├── js/common.js    # 页头/页脚/悬浮按钮注入 / Shared header, footer & FAB
    ├── js/heroes.js
    └── img/            # 图标、横幅与英雄头像（横幅/头像为 WebP）/ Icons, banner & hero portraits (WebP)
```

## 本地打开 / Run Locally

**方式一（最简单）/ Option 1 (simplest)**：双击 `index.html` 即可在浏览器中打开，无需安装任何东西。
Double-click `index.html` — the site runs fully offline in any modern browser, nothing to install.

**方式二（推荐，体验更佳）/ Option 2 (recommended)**：起一个本地静态服务器：

```bash
# 在本目录执行 / run inside this directory
python -m http.server 8080
# 然后访问 / then open  http://localhost:8080
```

或 / or: `npx serve .`

> 页头导航、页脚与右下角「反馈」悬浮按钮由 `assets/js/common.js` 统一注入，全部页面生效。
> The header nav, footer and the bottom-right floating "反馈" button are injected by `assets/js/common.js` on every page.

## 限制与说明 / Limitations & Notes

- **纯静态站点 / Static only**：无后端、无数据库；英雄数据整理自网络公开攻略（数据文件 `data/heroes.js` 头部注明主要信源与整理日期），可能滞后于游戏版本，欢迎通过反馈渠道纠错。
- **评论依赖 GitHub / giscus**：交流区评论依赖 giscus 与 GitHub Discussions，需要 GitHub 账号登录；离线打开时评论不可用属正常现象。
- **托管平台限制 / Hosting limits**：站点托管在 GitHub Pages，缓存 TTL 由平台决定（约 600s），无法自定义 CDN 与服务端压缩；资源侧性能优化已完成（横幅与英雄头像 WebP、头像统一 128px、图片显式宽高、LCP 预加载）。
- **二创内容 / Fan-made content**：游戏名称与英雄立绘等游戏素材版权归原权利方；攻略文本与数据整理自公开攻略，仅供学习交流（详见下方免责声明与 LICENSE 附加说明）。
- **永不接广告 / No ads, ever**：本站不接入任何广告服务（无 AdSense、无 ads.txt）；如发现仓库中出现广告配置，请通过反馈页告知。

## 反馈渠道 / Feedback

发现内容错误、Bug 或有建议？欢迎通过以下方式联系我们（全部入口见 `feedback.html`，页面支持中英双语）：

Found an error, a bug, or have a suggestion? Reach us via any of the following (all entries are on `feedback.html`, bilingual):

| 渠道 / Channel | 地址 / Address | 说明 / Notes |
| --- | --- | --- |
| 📮 主邮箱 / Primary | **898249759@qq.com** | QQ 邮箱，反馈页可一键预填主题与模板 / one-click pre-filled mailto |
| 📧 次邮箱 / Secondary | **yangfan.070312@gmail.com** | 支持 Gmail 网页写信链接 / Gmail web-compose link |
| 🐙 GitHub Issues | <https://github.com/yangfanwudi/mt-site/issues> | 需 GitHub 账号 / GitHub account required |

> 💡 **必看 / Must-read**：反馈邮件主题请以 **【我叫MT：崛起攻略站】** 开头 —— 站长已设置自动星标，带此前缀的邮件保证会被看到。
> Start your email subject with **【我叫MT：崛起攻略站】** — the author auto-stars prefixed mail, so it's guaranteed to be seen.

## 免责声明 / Disclaimer

本站为玩家非营利攻略站，数据整理自网络公开攻略，与游戏官方无关，仅供学习交流。
This is a non-profit fan-made guide site. Data is compiled from public sources and is not affiliated with the game's official team. For learning and exchange only.

## 许可证 / License

站点代码（HTML/CSS/JS）采用 [MIT License](LICENSE)；游戏名称、英雄立绘等游戏相关素材的著作权归原权利方所有，攻略文本与数据仅供学习交流 —— 详见 [LICENSE](LICENSE) 中的「附加说明」。

Site code is released under the [MIT License](LICENSE); the game title and in-game artwork remain the property of their respective rights holders, and the guide content is for learning and exchange only — see the additional terms in [LICENSE](LICENSE).
