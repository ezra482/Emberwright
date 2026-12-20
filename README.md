# 铸剑纳贡 · ForgeTax 致敬复刻（GitHub Pages 版）

一个 **单文件、零外部依赖、可完全离线游玩** 的网页小游戏。整个游戏就是 `index.html` 一个文件：HTML + CSS + JavaScript + 内联 SVG + Web Audio 全部内联，没有 CDN、没有外链图片 / 字体、没有账号、没有联网功能。

- 官方在线试玩：<https://forge-tribute-game.app.workbuddy.host/?sharecode=GPNMAZCWKC>
- 好记短链：<https://v.gd/forgetax>
- \*\*本仓库 GitHub Pages（开启 Pages 后生效）：<https://ezr482.github.io/Emberwright/\*\*（若> GitHub 自动转为小写，用 `https://ezr482.github.io/emberwright/`）
- 当前版本：v1.9.4 · 署名 Emberwright

## 三步上线（GitHub Pages）

1. 登录 GitHub → 右上角 **+** → **New repository**。
   - 仓库名填 `Emberwright`（或任意名字），选择 **Public**（免费版 Pages 需要公开仓库），**不要**勾选 Add README。
   - 想要更短的地址，可把仓库名填成 `<你的用户名>.github.io`，这时得到的是用户站点。
2. 把本目录里的 **4 个文件** 全部上传到仓库根目录（网页端可直接拖拽上传，`.nojekyll` 是隐藏文件，别漏）：
   - `index.html` —— 游戏本体
   - `README.md` —— 本说明
   - `LICENSE.md` —— 原创部分的非商业许可说明
   - `.nojekyll` —— 空文件，让 GitHub 跳过 Jekyll 构建
3. 仓库 **Settings** → 左侧 **Pages** → **Build and deployment** → **Source** 选 **Deploy from a branch** → **Branch** 选 `main`、目录选 `/ (root)` → **Save**。  
   等 1–10 分钟，访问项目站点 `https://ezr482.github.io/Emberwright/`（通用格式为 `https://<用户名>.github.io/<仓库名>/`；若仓库名是 `<用户名>.github.io` 则为用户站点 `https://<用户名>.github.io/`）。

之后改游戏只需替换仓库里的 `index.html` 并 push，Pages 会自动更新。

**想要自己的域名**：Pages 设置里有 **Custom domain**，填入你自己的域名并按提示在域名服务商加一条 CNAME 记录即可，还能勾选 Enforce HTTPS。这是比第三方短链更彻底的「自己的地址」。

## 与官方在线版的差别

|    | 官方在线版              | 本 GitHub Pages 版                            |
| -- | ------------------ | ------------------------------------------- |
| 联网 | 仅「反馈 · 建议」页提交时按需联网 | **完全不联网**，无反馈入口                             |
| 反馈 | 顶栏可提交，仅作者可见        | 无（如需反馈请访问官方在线版）                             |
| 存档 | 存浏览器 localStorage  | 同样机制，但**与官方版互相独立**（不同域名，localStorage 按域名隔离） |
| 离线 | 本体可离线              | 本体可离线                                       |

反馈功能依赖云端 Origin 精确匹配官方域名，所以 GitHub Pages 版把它去掉了，保证这一版是真正干净、可自托管的单文件。

## 玩法速览

每天 3 把剑 → 选剑上砧 → 挥锤强化（每锤从 1,000 张票堆抽票，会出破坏 / 损伤 / 维持 / 成功 / 大成功）→ 上贡台 → 敲铃结算。24 天契约逐日抬高的配额，第 24 天后进入第一人称巨龙战，胜利可进无尽模式；3 次上贡不足或龙战落败为死亡结局。含 81 件遗物、8 种商人消耗品、21 项成就、78 个剑形态、6 款原创皮肤、契约日历、存档 / 战绩 / 外观图鉴。

快捷键：`空格` 挥锤 / 龙战挥剑、`E` 上砧、`R` 回溯、`Q` 消耗品、`X` 丢弃、`C` 日历、`L` 版权声明、`Esc` 关闭弹层。

## 版权与免责

本作品是玩家自制的 **非官方致敬复刻**，与原版开发者 GraveYardDev、发行商及 Steam / Valve 无任何隶属、授权、赞助或合作关系。全部代码、自绘 SVG 剑形、皮肤、音效与文案均为独立创作，**未使用原版任何代码、模型、贴图、字体、音乐或文本素材**；玩法规则与数值按公开资料近似实现，不保证与原版完全一致。

原版名称 `ForgeTax`、商标及相关权利归各自权利人所有，本复刻不主张、也不授予这些权利。仅供个人**非商业**娱乐与学习交流，完全免费、无广告、无内购；不得用于收费、挂广告、上架小游戏平台或以「官方 / 正版 / 授权」名义传播。本说明不构成正式法律意见；若权利人提出异议，将立即下架或整改。

喜欢这个玩法，建议前往 Steam 购买并支持原版：<https://store.steampowered.com/app/5245810/>

游戏内「版权 · 免责」页有完整声明，并可一键复制短版声明用于视频简介。
