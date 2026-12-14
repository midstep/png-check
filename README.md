# 透明 PNG 檢查　<sub>PNG Inspector</sub>

換成深色底，貼圖旁邊才冒出一顆白點。打開 PNG，逐一看過獨立色點和透明孔洞，再決定哪些該留。

**[開啟練習圖](https://midstep.github.io/png-check/)**　·　[下載離線版](https://github.com/midstep/png-check/releases/download/v0.1.1/png-check-0.1.1.zip)　·　[版本與校驗值](https://github.com/midstep/png-check/releases/tag/v0.1.1)　·　[English](#english)

[![透明 PNG 檢查畫面。練習圖是一隻睡在杯子裡的貓。畫布圈出待確認處，右側並排顯示原圖與清除預覽。](inspector.png)](https://midstep.github.io/png-check/)

## 先試兩個點

按「顯示微光」。貓咪左上方幾乎透明的點顯現了。看過右邊的清除預覽，按「清除此處」。再點右上方的金色小點，選「保留」。那是星星旁邊的裝飾。

加入自己的圖片前，先按「下載 PNG 副本」存下練習成果。只有確認過的修改會寫入副本，微光和標記都不會畫進去。決定錯了，可以按編號重選或「復原」。

## 換成自己的圖

- 拖入 PNG，或按「加入 PNG」。圖片在瀏覽器內處理。若想全程離線，解壓縮後用近期桌面版 Chrome 或 Edge 開啟 `半步-透明PNG檢查.html`。
- 虛線圈是待確認的位置。外圈指出目前選取處，編號旁會顯示「已保留」或「已修改」。改動面積上限會重算當前圖片。
- 「匯出整批 ZIP」會收進所有副本和 CSV 紀錄。紀錄含檔名，分享前請先檢查。關閉或重新整理頁面會清空工作，請先下載並另外保留原稿。

<details>
<summary>哪些地方容易判錯？</summary>

獨立色點按八方向連通計算，略過最大的一塊。透明孔洞是沿上下左右走不到圖邊的全透明區域。填補只取最不透明的相鄰像素，以單色填滿，無法還原漸層或紋理。

離線包裡有一張 `bird-small.png`。把檢查面積上限調到 256，留意被圈起來的空白。那是鳥的眼睛。

</details>

<details>
<summary>檔案、尺寸與輸出限制</summary>

| 項目 | 範圍 |
|---|---|
| 輸入 | 靜態、非交錯 PNG。支援 8 位元及較低位元的灰階或索引色。不支援 APNG、16 位元與灰階 ICC。 |
| 單張 | 128 MiB 以內，單邊不超過 8,192 px，最多 16,777,216 像素、1,000 處標記。 |
| 每批 | 最多 32 張，合計 3,200 萬像素。 |
| 輸出 | 8 位元 RGBA。會移除文字、EXIF 等部分附加資訊。畫面預覽未套用嵌入的色彩描述檔。 |

</details>

[回報問題](https://github.com/midstep/png-check/issues/new?template=report.yml)時，用練習圖說明操作順序就好。公開留言請避開未發表的原稿與個人資料。

## English

**[Open PNG Inspector](https://midstep.github.io/png-check/)** and select **EN**, or [download the offline ZIP](https://github.com/midstep/png-check/releases/download/v0.1.1/png-check-0.1.1.zip) and open the HTML file in a recent desktop Chrome or Edge browser.

Try **Boost alpha** on the sample. Erase the faint spot above the cat on the left. Keep the gold dot beside the stars on the right. A dashed ring means pending. The outer ring marks the current selection. **Save PNG copy** applies only confirmed edits.

Adding your own image replaces the sample. Save before switching, closing or refreshing. Images stay in your browser. ZIP exports include a CSV with file names. Keep the originals. Export writes 8-bit RGBA and strips some metadata. The preview ignores embedded color profiles. Fill uses a single neighboring color.

Use static, non-interlaced PNGs. No APNG, 16-bit or grayscale ICC. Up to 32 images and 32 million pixels per batch. Each image is limited to 128 MiB, 8,192 px per side, 16,777,216 pixels and 1,000 marks.

[Report a problem](https://github.com/midstep/png-check/issues/new?template=report.yml)　·　[半步 Midstep](https://github.com/midstep)
