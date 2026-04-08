# 💧 Water Tracker — 飲水追蹤器

> 一個超靚、零依賴嘅飲水追蹤 Web App — 單一 HTML 文件，即開即用。

---

## ✨ 功能特色

- 🥤 **互動水杯** — 點擊即加水，波浪動畫隨水位上升
- 🎯 **進度環** — 漸變色圓環即時顯示達標進度
- ⚡ **快捷加水** — 250ml / 350ml / 500ml / 自訂容量，一按即加
- 📋 **飲水時間線** — 垂直時間軸記錄每次飲水時間
- 🔥 **連續達標** — 連續日數追蹤，斷咗顯示 💀，持續中顯示 🔥
- 📊 **每週圖表** — 過去 7 日飲水量柱狀圖，一目了然
- 🔔 **飲水提醒** — 超過 2 小時冇飲水，瀏覽器推送通知
- 🌙 **深色模式** — 自動跟隨系統設定
- 💾 **離線儲存** — localStorage 持久化，資料唔會唔見
- 📱 **PWA 支援** — 可以加到主畫面，體驗如原生 App

## 🎨 設計亮點

- 🌊 CSS 波浪動畫（三層 sine wave 交錯）
- 💎 Glassmorphism 毛玻璃卡片
- 🎆 達標慶祝彩紙動畫
- 💫 每次加水都有 ripple + 數字跳動微動畫
- 📐 Mobile-first 響應式設計，手機體驗極佳
- 🎨 海洋藍漸變配色（#0077B6 → #00B4D8 → #90E0EF）

---

## 🚀 點樣用

### 三步開始

1. **下載** `index.html`
2. **打開** — 用瀏覽器直接開啟
3. **飲水** — 點擊水杯或快捷按鈕記錄飲水量

就係咁簡單！冇需要安裝任何嘢。

---

## 🌐 部署

### GitHub Pages（推薦）

1. Fork 呢個 repo
2. 去 Settings → Pages
3. Source 選 `main` branch，目錄選 `/ (root)`
4. 等幾秒就有你嘅專屬連結

### 本地使用

```bash
# 方法一：直接打開
open index.html

# 方法二：用 Python 起 server
python3 -m http.server 8080
# 然後打開 http://localhost:8080

# 方法三：用 Node.js
npx serve .
```

### Vercel / Netlify

直接拖入 `index.html` 即可部署，零配置。

---

## 🛠️ 技術重點

| 技術 | 用途 |
|------|------|
| CSS `@keyframes` | 三層波浪動畫 |
| SVG `conic-gradient` | 進度環漸變描邊 |
| `requestAnimationFrame` | 流暢數字跳動動畫 |
| `localStorage` | 離線資料持久化 |
| Notification API | 瀏覽器推送提醒 |
| Service Worker | PWA 離線支援 |
| CSS `backdrop-filter` | Glassmorphism 效果 |
| `prefers-color-scheme` | 自動深色模式 |

---

## 📸 截圖分享

呢個 App 設計得夠靚，值得截圖分享！
歡迎 tag 我哋或者用 hashtag：

`#WaterTracker` `#飲水追蹤器` `#OpenSource`

---

## 📄 授權

[MIT License](LICENSE) — 自由使用、修改、分發。

---

## 🤖 Built with Claude Code

呢個項目由 [Claude Code](https://claude.ai/claude-code) 協助建構。

---

> 💡 **小提示**：成人每日建議飲水量為 2000-3000 毫升。保持水分，保持健康！
