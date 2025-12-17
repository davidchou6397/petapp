# 寵愛紀錄 PWA - 部署說明

## 📱 讓用戶看起來像 App 的關鍵設定

這個 PWA 已包含以下配置，讓網頁安裝後看起來像原生 App：

### ✅ 已實現的功能

| 功能 | 說明 |
|------|------|
| **全螢幕模式** | `display: standalone` 隱藏瀏覽器 UI |
| **狀態列融合** | iOS 狀態列與 App 顏色一致 |
| **安全區域適配** | 支援 iPhone X 以上的瀏海屏 |
| **安裝提示** | Android 自動彈出安裝，iOS 顯示教學 |
| **啟動畫面** | 開啟時顯示品牌 Logo |
| **App 圖示** | 192x192 和 512x512 圖示 |
| **離線支援** | Service Worker 緩存核心資源 |
| **禁止縮放** | 防止雙指縮放破壞佈局 |
| **禁止下拉刷新** | 避免觸發瀏覽器刷新動作 |
| **觸控優化** | 消除 300ms 延遲和高亮效果 |

---

## 🚀 快速部署方式

### 方法 1：Vercel (推薦，最簡單)

1. 到 [vercel.com](https://vercel.com) 註冊
2. 點擊 "New Project" → "Import Third-Party Git Repository"
3. 或直接上傳 zip 解壓後的資料夾
4. 自動部署完成，獲得 HTTPS 網址

### 方法 2：Netlify

1. 到 [netlify.com](https://netlify.com) 註冊
2. 拖曳 `pwa-pet-app` 資料夾到頁面
3. 自動部署完成

### 方法 3：GitHub Pages

1. 在 GitHub 建立新 repo
2. 上傳所有檔案
3. Settings → Pages → 選擇 main branch
4. 等待幾分鐘即可訪問

### 方法 4：自有伺服器

```bash
# 確保有 HTTPS (PWA 必須)
# 將檔案放到網站根目錄
scp -r pwa-pet-app/* user@server:/var/www/html/
```

---

## 📲 用戶安裝流程

### Android 用戶
1. 用 Chrome 開啟網址
2. 等待 3 秒會自動彈出「安裝」提示
3. 點擊「安裝」即可加到主畫面

### iOS 用戶 (iPhone/iPad)
1. 用 Safari 開啟網址
2. 點擊下方「分享」按鈕 📤
3. 選擇「加入主畫面」
4. 點擊「新增」

---

## 📁 檔案說明

```
pwa-pet-app/
├── index.html      # 主程式 (HTML + React + CSS 全合一)
├── manifest.json   # PWA 配置檔
├── sw.js           # Service Worker (離線緩存)
├── icon-192.png    # App 圖示 (小)
└── icon-512.png    # App 圖示 (大)
```

---

## ⚠️ 重要注意事項

1. **必須使用 HTTPS** - PWA 在 HTTP 下無法安裝
2. **所有檔案要在同一目錄** - 不要改變相對路徑
3. **圖示可自行更換** - 保持相同檔名和尺寸即可

---

## 🎨 自訂品牌

修改以下位置來換成你的品牌：

1. **App 名稱**: `manifest.json` 中的 `name` 和 `short_name`
2. **主題色**: `manifest.json` 的 `theme_color` 和 `index.html` 中的 CSS
3. **圖示**: 替換 `icon-192.png` 和 `icon-512.png`

---

完成！用戶安裝後，從主畫面開啟就會是全螢幕 App 體驗 🎉
