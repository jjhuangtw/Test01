# Test01

## AeroBook Pro 16 — 3D 筆電功能互動展示

以純 HTML / CSS 3D / JavaScript 打造的筆電產品展示頁，**不需任何外部函式庫**，直接用瀏覽器開啟 `index.html` 即可。

### 功能

- 🖱️ **360° 自由旋轉**：按住拖曳即可旋轉筆電，閒置時自動展示旋轉
- 🎬 **自動運鏡**：點選右側六大功能（顯示器、RGB 鍵盤、觸控板、連接埠、散熱、電池），鏡頭自動轉到最佳視角並亮起對應部位
- 💻 **可開闔的上蓋**：右上角按鈕可闔上／打開筆電
- 🔗 **深連結**：網址加上 `#display`、`#keyboard`、`#trackpad`、`#ports`、`#cooling`、`#battery` 可直接跳到指定功能（加 `!snap` 可跳過運鏡動畫）

### 使用方式

```bash
# 直接開啟
open index.html          # macOS
xdg-open index.html      # Linux

# 或起一個簡單的靜態伺服器
python3 -m http.server 8000
# 瀏覽 http://localhost:8000
```
