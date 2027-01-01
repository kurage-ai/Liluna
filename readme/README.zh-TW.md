<p align="center">
  <img src="../images/cover.jpg" alt="Liluna，Android 本機音樂播放器" width="100%">
</p>

<p align="center">
  <a href="../README.md">简体中文</a> · <b>繁體中文</b> · <a href="README.en.md">English</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a>
</p>

<p align="center">
  <b>Liluna 是一個 Android 本機音樂播放器，播放你存在手機裡的專輯和歌曲。</b><br>
  沒有廣告，不收集任何資料。
</p>

<p align="center">
  <a href="#下載">下載</a> · <a href="#能做什麼">能做什麼</a> · <a href="#它沒有什麼">它沒有什麼</a> · <a href="#權限和隱私">權限和隱私</a> · <a href="https://github.com/kurage-ai/Liluna/issues/new/choose">回報問題</a>
</p>

## 下載

**[下載 Liluna-0.1.0-beta.3.apk](https://github.com/kurage-ai/Liluna/releases/download/v0.1.0-beta.3/Liluna-0.1.0-beta.3.apk)**

現在是公測版，每一版改了什麼都寫在 [Releases](https://github.com/kurage-ai/Liluna/releases) 裡。

- 需要 Android 7.0 以上，64 位元（arm64）手機
- 安裝檔約 29 MB
- 有新版本時直接覆蓋安裝，曲庫、歌單和聽歌記錄都會保留

## 截圖

截圖是簡體中文介面，App 裡可以切換成繁體中文。

<p align="center">
  <img src="../images/players.jpg" alt="三種播放頁" width="32%">
  <img src="../images/lyrics.jpg" alt="逐字歌詞" width="32%">
  <img src="../images/pages.jpg" alt="主頁、專輯、資料庫" width="32%">
  <br><sub>三種播放頁 · 逐字歌詞 · 主頁、專輯、資料庫</sub>
</p>
<p align="center">
  <img src="../images/signal-path.jpg" alt="音訊路徑" width="32%">
  <img src="../images/equalizer.jpg" alt="等化器" width="32%">
  <img src="../images/stats.jpg" alt="聽歌統計" width="32%">
  <br><sub>音訊路徑 · 等化器 · 聽歌統計</sub>
</p>
<p align="center">
  <img src="../images/glass.jpg" alt="液態玻璃" width="32%">
  <img src="../images/light-dark.jpg" alt="淺色和深色" width="32%">
  <img src="../images/artists.jpg" alt="藝人頁" width="32%">
  <br><sub>液態玻璃 · 淺色和深色 · 藝人頁</sub>
</p>

## 能做什麼

**支援的格式**

- 無損：FLAC、ALAC、WAV、AIFF
- DSD：DSF、DFF、SACD ISO
- 有損：MP3、AAC、OGG、OPUS

DSD 會轉成 88.2 或 176.4 kHz 的 PCM 播放。用 DST 壓縮過的 DFF 和 SACD 映像檔目前放不了。

**播放頁和歌詞**

- 三種播放頁：標準、沉浸封面、會轉的黑膠唱片，背景顏色取自封面
- 歌詞逐字高亮，支援翻譯；只有逐句時間的 .lrc 整行高亮
- 點一句就從那句開始放，歌詞快了慢了可以單獨調

**聲音**

- 十段等化器，±12 dB，直接拖曲線，也有現成的預設
- 音訊路徑：正在放的歌經過了哪些處理、有沒有被系統重取樣，都直接寫出來
- ReplayGain 音量平衡，按歌曲或按專輯
- 無縫播放、淡入淡出、變速不變調、睡眠定時

**整理**

- 自動按專輯和藝人整理，合作的歌會分別算到每個人名下
- 搜尋支援拼音首字母，「晴天」打 qt 就能找到
- 改歌名、專輯名，換封面，排除不想看到的資料夾
- 歌單可以匯入和匯出 M3U，歌單、聽歌記錄和設定每週自動備份
- 聽歌統計，可以看今天、7 天、本月、今年和全部

介面有簡體中文、繁體中文、英文、日文和韓文。

## 它沒有什麼

- 沒有線上曲庫，不能搜歌、下載歌，只放手機裡已有的檔案
- 不會連網找歌詞，讀的是內嵌歌詞和同名的 .lrc 檔案
- 不支援 APE、WV，也不支援 CUE 分軌
- 沒有按資料夾瀏覽

## 權限和隱私

| 權限 | 用來做什麼 | 必要 |
|---|---|---|
| 音樂和音訊 | 掃描和播放手機裡的音樂 | 是 |
| 存取所有檔案 | 讀 .lrc 歌詞和 SACD 映像檔，把改過的歌曲資訊寫回檔案 | 否 |
| 通知 | 在通知列和鎖定畫面顯示播放控制 | 否 |
| 背景不受限制 | 避免鎖定畫面後系統中斷播放 | 否 |
| 顯示在其他應用程式上層 | 桌面歌詞，開啟時才需要 | 否 |

連網只用來找藝人的照片（Apple Music、網易雲音樂和 Deezer），只會傳送藝人的名字，可以在設定裡關掉。聽歌記錄只存在手機裡。

## 回饋

公測版肯定還有沒發現的問題。遇到了請[在這裡告訴我](https://github.com/kurage-ai/Liluna/issues/new/choose)，寫上機型和系統版本，我找起來會快很多。

這裡的內容所有人都能看到，請不要寫手機號碼、信箱這類個人資訊。

## 說明

這個儲存庫只放說明和安裝檔，Liluna 不開放原始碼。用到的第三方元件寫在 App 的「關於 › 第三方授權」裡。

截圖裡的專輯封面和藝人照片，版權歸各自的擁有者。

設計與製作 · 海月藍 和 Claude
