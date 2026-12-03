# 風力小工程師

https://wind.yrciou.net/ ：把「風力發電機學習評量」改成互動探究網站。先完成 10 個「先猜 → 動手試 → 想一想」探究任務，再挑戰 6 道關卡拿證書。單一 `index.html`（vanilla JS + 內嵌 SVG），沒有 build。

## 部署
- Cloudflare Pages 專案 `wind-turbine-game`（連 GitHub，push 到 `main` 自動上線），自訂網域 `wind.yrciou.net`（zone yrciou.net 的 `CNAME wind → wind-turbine-game.pages.dev`，Proxied）
- 舊網址 `https://yrciou.github.io/wind-turbine-game/` 仍由 GitHub Pages 提供，`<head>` 第一支 script 會把 github.io 的訪客 `location.replace` 到新網域（保留 query 與 `#pN`），且在 GTM 載入前就跳走，不會重複計數。GitHub Pages 不能做伺服器端 301，這段請保留
- 網址加 `#p6` 直接開第 6 個探究任務；加 `?all=1` 解鎖全部關卡

## 追蹤與搜尋（2026-12-03 建立）
- GTM `GTM-TBXVFDVH`（帳戶 yr_AI 網站研究區）→ Google 代碼 + GA4 `G-E17RZP2QLP`（資源 567010232，帳戶 YRCiou_sport，串流 16472369359）
- Microsoft Clarity `zncssjawty`（專案「風力小工程師」）
- Google Search Console：網址前置字元資源 `https://wind.yrciou.net/`（GTM 驗證，**勿移除 GTM 片段**），已提交 `sitemap.xml`
- GTM 設定以 `setup/gtm-wind.json` 匯入（合併）：觸發條件 `CE - yr_ events`（regex `^yr_`）→ GA4 事件代碼，參數 `site`、`detail`。GA4 已建事件範圍自訂維度「網站 site」「細節 detail」

### 互動事件（`index.html` 的 `track()`，同時送 Clarity 自訂事件；site 固定 `wind`）
| 事件 | detail | 時機 |
|---|---|---|
| `yr_nav_click` | `home:inquiry` / `home:levels` / `home:lab` | 首頁三顆主按鈕 |
| `yr_inquiry_view` | `p1`–`p10` | 打開探究任務頁 |
| `yr_predict` | `p3:right` / `p3:wrong` | 選了預測答案（還沒公布對錯） |
| `yr_reveal` | `p3` | 動手操作後揭曉答案 |
| `yr_inquiry_complete` | — | 第一次走完 10 個探究任務 |
| `yr_level_start` | `L1`–`L6` / `lab` | 進入關卡或自由實驗室 |
| `yr_level_complete` | `L2:3`（關卡:星數） | 過關 |
| `yr_review_click` | `L1>p3` | 關卡內「📖 複習」 |
| `yr_certificate_print` | — | 列印證書 |
| `yr_read_aloud` | `on` / `off` | 朗讀開關 |

建議的重要事件（轉換）：`yr_inquiry_complete`、`yr_level_complete`、`yr_certificate_print`。GA4 要等事件出現在「管理 → 事件 → 近期事件」（約 24 小時）才能標星號。
