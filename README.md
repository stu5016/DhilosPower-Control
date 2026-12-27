# DhilosPower Control

DhilosPower 行動電源的**非官方**藍牙控制工具，有網頁版和 Android App。

原廠已停止營運並關閉伺服器，官方 App 無法再登入。裝置本身的藍牙控制不需要伺服器，所以這個專案分析了原 App 的藍牙協議，讓行動電源可以繼續查看狀態與調整設定。

| | 連結 |
|---|---|
| 網頁版 | <https://stu5016.github.io/DhilosPower-Control/> |
| 示範模式（不需要裝置） | <https://stu5016.github.io/DhilosPower-Control/?demo=1> |
| Android App（v0.3.0） | [下載 APK](https://github.com/stu5016/DhilosPower-Control/raw/main/release/DhilosControl-debug.apk) |
| 藍牙協議 | [BLE_Protocol.md](BLE_Protocol.md) |

> 本專案與原廠無任何關係。協議內容由原 App 反編譯推導而來，未經原廠確認，使用風險自負。

## 功能

- **狀態**：電量、可用時間、充電剩餘時間、電池與電路板溫度、各埠的電壓 / 電流 / 功率，可每 5 秒自動更新
- **工作模式**：UPS / POWER BANK
- **充電設定**：出差、一般、保養三種預設，或自訂充電上限（90–100%）與充電電流（0.1–5 A）
- **DC 輸出**：5–24 V、電流上限 4–10 A
- **電池健康**：健康度、充放電次數、設計容量、歷史溫度、近 16 天電量範圍
- **進階**：指令選單（可直接解讀回應）、自訂 hex、完整通訊紀錄
- **其他**：深色 / 淺色主題、連線時保持螢幕常亮

不支援韌體更新，原廠韌體檔已無法取得。

## 使用方式

### Android App

1. 用手機下載上方的 APK 並安裝，需要 Android 8.0 以上，並允許「安裝不明來源的應用程式」。
2. 開啟 App，按「搜尋並連線」，第一次會要求「附近的裝置」權限。Android 11 以下是定位權限，而且要開啟手機定位。
3. 在清單中選擇名稱含 `Dhilos` 的裝置。

App 內含同一份控制頁，不需要網路。Android WebView 不支援 Web Bluetooth，所以藍牙由原生程式處理。

### 網頁版

用支援 Web Bluetooth 的瀏覽器開啟網頁版，按「搜尋並連線」後選擇裝置：

| 平台 | 瀏覽器 |
|---|---|
| Android | Chrome |
| Windows / macOS | Chrome、Edge |
| iPhone / iPad | Safari、Chrome 等瀏覽器都不支援 Web Bluetooth |

Android 可以用 Chrome 選單的「加到主畫面」，把網頁版當 App 使用。

## 使用前請注意

- **DC 輸出要按裝置上的按鈕才會套用**：送出設定後，請在 60 秒內按一下行動電源上的按鈕。電壓與轉接頭不符時，裝置會回報失敗。設定前請先拔掉 DC 上的設備，或確認它能承受這個電壓。
- **充電預設會一併設定放電下限**：出差是 10%、一般 30%、保養 40%，自訂固定為 10%。依原 App 的說明，電量低於這個值時裝置會停止輸出。
- **工作模式與充電上限顯示的是上次的設定**：裝置不會回報這兩項，畫面顯示的是這支手機上次套用的值。用其他手機改過時，重新套用一次即可。
- **USB-A 平常就是開啟的**：要有 50 mA 以上的電流才會顯示「輸出」，否則顯示「無負載」。
- **藍牙沒有密碼**：裝置沒有配對或加密機制，範圍內的任何人都能連線控制。

## 支援機型

| 型號碼 | 機型 | 埠 | 測試狀況 |
|---|---|---|---|
| 0、1 | 99C2 | USB-A、Type-C1（可輸入 / 輸出）、Type-C2、DC 輸出 | 這種埠配置的裝置已用 Android App 實測，v0.3.0 的充電剩餘時間也確認正常 |
| 2、3 | AC 機型 | 未確認 | 未測試 |
| 4、5 | 150C / 150C Plus | USB-A、Type-C、DC 輸出、DC 輸入 | 未測試 |

機型名稱取自原 App 的圖片檔名，可能與實際產品名稱不同。型號碼可在狀態頁或「進階 → 版本 / 型號」查看。歡迎到 [Issues](https://github.com/stu5016/DhilosPower-Control/issues) 回報測試結果，並附上「進階 → 通訊紀錄」的內容。

## 開發

### 本機執行網頁

Web Bluetooth 只能在 `https://` 或 `http://localhost` 使用，所以要透過本機伺服器開啟（需安裝 [Go](https://go.dev/)）：

```bash
go run web/serve.go -dir web
```

然後用 Chrome 開啟 <http://localhost:8080>。手機要連電腦上的伺服器時，接上 USB 並開啟 USB 偵錯，執行 `adb reverse tcp:8080 tcp:8080`，再用手機開同一個網址。

推送到 `main` 且 `web/` 有變動時，GitHub Actions 會自動更新網頁版。

### 建置 APK

需要 JDK 17 與 Android SDK（`platforms;android-34`、`build-tools;34.0.0`），不需要 Gradle。Windows 請在 Git Bash 執行：

```bash
VERSION_CODE=4 VERSION_NAME=0.4.0 \
JAVA_HOME=/path/to/jdk17 ANDROID_SDK=/path/to/android-sdk \
bash android/build.sh
```

產出在 `android/build/DhilosPower-debug.apk`。

- `VERSION_CODE` 不能比手機上已安裝的版本小，否則無法覆蓋安裝。v0.3.0 是 `3`，沒指定時預設為 `1`。
- 第一次建置會在 `~/.android/dhilos-debug.keystore` 產生簽章金鑰。自己建置的 APK 與這裡提供的簽章不同，要先移除原本的 App 才能安裝。

### 專案結構

```
web/                         控制頁（網頁版與 App 共用）
  index.html                 介面、協議與藍牙連線
  sw.js                      離線快取
  manifest.webmanifest       加到主畫面的設定
  icon.svg                   圖示
  serve.go                   本機伺服器
android/                     Android App
  src/…/MainActivity.java    WebView 外殼與原生藍牙橋接
  AndroidManifest.xml        權限與 App 設定
  res/                       圖示與字串
  build.sh                   建置腳本
release/                     建置好的 APK
BLE_Protocol.md              藍牙協議文件
.github/workflows/pages.yml  自動部署網頁版
```

## 授權

[MIT](LICENSE)
