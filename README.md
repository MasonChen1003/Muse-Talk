# Muse-Talk

> **非 Muse 官方專案。** 這是個人興趣專案，Meta 沒有製作或背書。
> 使用 Muse 裝置功能受 Meta 的 Gadget SDK 條款規範。

![把 Muse 當成你的家庭小管家](docs/home-butler.png)

## 實拍影片

[![Muse-Talk 實拍影片](https://img.youtube.com/vi/WhqrIJGQlLA/maxresdefault.jpg)](https://www.youtube.com/watch?v=WhqrIJGQlLA)

點圖看 YouTube 實拍影片。


把舊 Android 手機變成家裡的控制中心，像 Echo Show／Nest Hub 一樣的
家庭小管家：常駐桌面顯示時間、天氣、新聞輪播，按一下說話，Muse 回答，
文字顯示在右邊，聲音唸出來。硬體是你的舊手機，腦袋是 Muse。

![主機和副機的概念](docs/main-companion.png)

**手機是臉和嘴巴，雲端 Muse 才是腦袋。**

1. 按「按一下說話」，手機用 Android 語音辨識把話轉成文字
2. 文字經官方 SDK 的加密連線送上雲端
3. 雲端的 Muse 負責思考：記憶、搜尋、整理答案
4. 答案文字送回手機，顯示在右邊整塊區域（小字體，太長可以上下滑）
5. 手機用 Android TTS 把答案唸出來，聲音可以自己換

主畫面左上角是時間和日期，下面是頭像動畫；右上角擠著連線狀態、
聲音開關、「聲音」（選 TTS 聲音）和「設定」。「按一下說話」在正下方中間。

## 架構

- **官方 SDK 原封不動**：配對、加密握手、跟 Muse 的通訊，全部由官方
  Muse Gadget SDK 的 Linux Python 版（`musegadget`）負責，本專案不修改它。
  SDK 不直接收進這個 repo；GitHub Actions 編譯時會把官方 SDK 以固定版本
  clone 到 `vendor/muse-gadget-sdk`（見 `.github/workflows/build.yml` 的
  `SDK_COMMIT`）。本機開發時也可以自己 clone 到同一個位置。
- **Android 適配層**：Linux 版 SDK 的藍牙層是 BlueZ，Android 上沒有，
  所以外面包一層 Kotlin 外殼 + Chaquopy 內嵌 Python + Android BLE
  transport。這層來自上游專案
  [hypery11/muse-gadget-everywhere](https://github.com/hypery11/muse-gadget-everywhere)，
  Muse-Talk 是它的 fork，換上簡潔的對話主畫面、頭像 zip 匯入與 TTS 選聲，
  其餘 gadget 功能（卡片、鬧鐘、待機畫面等）仍可從「設定」進入控制台使用。

## 安裝與配對

![Muse-Talk 端配對教學](docs/pairing-guide.png)

![Muse 端配對指引](docs/muse-pairing-guide.png)

需求：Android 7.0 以上、支援 Bluetooth LE 廣播（BLE advertising）的舊手機，
以及一個 Muse 帳號與手機上的 Muse App。

1. 到本 repo 的 **Releases** 頁面，下載最新版的 `muse-talk-debug.apk`，
   裝到舊手機（https://github.com/MasonChen1003/Muse-Talk/releases ）
   （需要允許安裝未知來源 App）。這是 debug 簽章的開發版 APK。
2. 到 [gadgets.muse.ai](https://gadgets.muse.ai) 的設定裡取得 SDK token，
   並先讀 Gadget SDK 使用條款。Token 只在配對時輸入 App，不要寫進任何程式碼或 repo。
3. 打開 Muse-Talk，主畫面左滑進設定，貼上 SDK token，按「開始配對」
   （手機藍牙要開啟）。
4. 在你的手機 Muse App 裡開啟 **設定 → 裝置 → Developer mode**，
   再到 **設定 → 裝置 → 新增裝置**，選舊手機顯示的 `MuseGadget…` 名稱完成配對。
   配對時兩台要放在附近；配對完成後舊手機自己連 Wi-Fi 就能用。
5. 回到主畫面看到「已連線到你的 Muse」，按「按一下說話」就可以開始。

如果舊手機不支援 BLE 廣播，配對會失敗——這是硬體限制，換一台支援的裝置即可。

## 頭像 zip

頭像不是寫死在 APK 裡的：使用者可以自行製作頭像 zip，長按主畫面左邊的
頭像，選 zip 檔更換頭像動畫，隨時可以再換。格式如下（範例 zip 只是
格式示範）：

```
muse-avatar.zip
├── manifest.json
├── idle.png        （待機，必填）
├── listening.png   （聆聽）
├── thinking.png    （等回覆）
└── talking.png     （唸話中）
```

`manifest.json` 範例（每張 png 是 sprite sheet，一格一個影格橫排）：

```json
{
  "cell": 512,
  "fps": 2.5,
  "animations": {
    "idle":      { "frames": 4, "columns": 4, "loop": true },
    "listening": { "frames": 4, "columns": 4, "loop": true },
    "thinking":  { "frames": 4, "columns": 4, "loop": true },
    "talking":   { "frames": 4, "columns": 4, "loop": true }
  }
}
```

缺少的狀態會用 idle 代替。匯入時會驗證內容；格式錯誤會保留原來的頭像並顯示原因。
匯入成功的頭像會存在 App 私有目錄，重新開機也還在。還沒匯入前，畫面顯示的是
程式畫的預設頭像。

## 聲音（TTS）

- 右上角「聲音：開／關」控制要不要唸出回覆，關閉會立刻停止正在唸的聲音。
- 「聲音」按鈕列出這台裝置 TTS 引擎提供的聲音（中文聲音排在前面），
  點選後會試聽一句並記住選擇。能選哪些中文聲音取決於裝置安裝的 TTS 引擎
  與語音包；清單是空的時會用系統預設聲音。
- 因為走的是文字流程（辨識 → 文字 → 雲端 → 文字 → TTS），聲音才能這樣換；
  即時語音通話的聲音是雲端 Muse 的，不在這個範圍。

## ⚠️ 長時間插電安全提醒

> [!WARNING]
> 舊手機當家庭小管家常駐時，通常會長時間插著電。電池長期滿電加上發熱會加速老化，嚴重時可能膨脹，甚至起火。請務必注意以下事項：

- **不要一直滿電**：用智慧插座定時充電（例如充 2 小時、停 4 小時），或讓電量在 40%–80% 之間循環。
- **用小功率充電器**：5W 慢充即可，不要用快充，發熱少很多。
- **散熱**：拆掉手機殼、放在通風處、避免陽光直曬，不要放在布料或易燃物上。
- **螢幕亮度調低**：常駐顯示時降低亮度，減少發熱。
- **定期檢查電池**：背蓋鼓起、螢幕被頂起、異常發燙時，立刻停用並妥善處理。
- **開啟電池保護**：如果手機有「充電上限」或 bypass charging 功能，請啟用。

## 安全性說明

- **無相機**：基本版沒有相機功能，也不要求相機權限，雲端無法拍照。
- **麥克風**：只在你按「按一下說話」時錄音，不會常駐監聽。
- **SDK token**：只存在手機 app 的私有空間，請勿外流或截圖分享；若懷疑外洩，請到 gadgets.muse.ai 立即 Revoke 並重新產生。
- **對話資料**：送到 Muse 雲端處理，與使用 Muse app 相同；app 本身不把資料送給第三方。
- **開源可查**：程式碼公開，基於 hypery11/muse-gadget-everywhere 與官方 Muse Gadget SDK，歡迎自行檢視。
- **開發版簽名**：目前 APK 為 debug 簽名的開發版，請只從本 repo 的 Releases 頁面下載，不要安裝來路不明的版本。

## 出處與授權

Muse-Talk 是獨立的社群專案，與 Meta 無關，也不是官方產品。

- 本專案 fork 自
  [hypery11/muse-gadget-everywhere](https://github.com/hypery11/muse-gadget-everywhere)
  （Apache-2.0），Android 適配層、配對畫面與 gadget 功能來自該專案。
- 官方 Muse Gadget SDK：
  [meta/muse-gadget-sdk](https://github.com/meta/muse-gadget-sdk)（Apache-2.0），
  編譯時以固定版本原封不動引入，配對、加密握手與通訊皆由它負責。
- 本 repo 以 Apache-2.0 授權，見 [LICENSE](LICENSE) 與 [NOTICE](NOTICE)；
  App 內的授權清單可在控制台的裝置設定裡查看。

使用 Muse 服務與 SDK token 受 Muse 的服務條款與 Gadget SDK 使用條款約束。
