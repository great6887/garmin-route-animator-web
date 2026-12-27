# 路線動畫網站（garmin-route-animator-web）

在手機瀏覽器把 GPS 路線（.fit / .gpx / .tcx，可多段合併）變成 3D 路線飛越影片。檔案都在使用者裝置上處理，不上傳。

線上版：https://great6887.github.io/garmin-route-animator-web/

## 簡單版範圍

只釋出五個選項：**地圖風格、路線顏色、總時間上限、照片、段間停頓**。

- 總時間上限是整支影片總長（含開場、照片卡、段間停頓、結尾），不是路線播放時間；系統先扣固定段與照片卡時間，剩餘分配給路線速度，照片很多時壓縮卡片停留保證不超上限。拉霸範圍依預估總長動態延伸，上限只縮短不拉長。
- 相機、比例、播放長度、即時數據、開場、匯出畫質等複雜選項先不 release，功能保留在 bundle 裡、介面隱藏、沿用預設值（直式 9:16 等），之後要釋出再打開。
- 沒有音樂功能。

## 結構

- `index.html` / `404.html`：入口（乾淨網址、無版本號；404 供 SPA 深連結回退）。
- `ui-enhance.js`：注入層——首頁、4 步驟、多路線合併、勾選清單設定、確認套用、中英切換、簡單版隱藏邏輯都在這裡。
- `assets/`：編譯後的 app bundle（含歷次修復 patch），不是原始碼。
- `demo-data.js` / `samples/`：首頁範例（作者本人路線）。
- 地圖圖磚 attribution 顯示在頁面地圖上。

## 部署

GitHub Pages：Settings → Pages → Deploy from a branch → `main` / `/ (root)`。

AI skill 本體在另一個 repo：https://github.com/great6887/garmin-route-animator

## License

MIT，見 [LICENSE](LICENSE)。
