# Suwayomi 漫畫閱讀器（一鍵安裝包）
後端係官方 Suwayomi-Server v2.4.2373（Windows x64，內置 JRE，唔使另外裝 Java），原生支援 Mihon/Tachiyomi 擴充，包括 .apk/.jar 同 index.pb / index.min.json 擴充倉庫。
## 安裝
解壓 zip，雙擊 install-suwayomi.bat：由官方 GitHub 下載 Suwayomi-Server（約330MB）、驗證 SHA256、解壓到 %LOCALAPPDATA%\SuwayomiReader、預置 server.conf（只綁 127.0.0.1:4567）、建立桌面捷徑並啟動。
## 一鍵啟動
撳桌面「Suwayomi Manga Reader」捷徑，介面 http://127.0.0.1:4567
## 繁體中文介面
Settings → Appearance → Language → 繁體中文。
## 加擴充倉庫（Keiyoushi）
預設冇任何來源，自己加：

### 1. 喺 Settings 入面搵 Browse / Extension stores（視乎 WebUI 版本名稱）
### 2. 貼上 [https://github.com/keiyoushi/extensions/raw/repo/index.pb](https://github.com/keiyoushi/extensions/raw/repo/index.pb) 並儲存
### 3. 再去 Browse → Extensions 安裝來源

注意：唔預載任何來源擴充，內容版權由來源站負責，請自行判斷倉庫同來源是否合法。
## 移除
刪 %LOCALAPPDATA%\SuwayomiReader、%LOCALAPPDATA%\Tachidesk 同桌面捷徑。
## SmartScreen 藍窗提示
安裝檔未有數碼簽名，Windows SmartScreen 可能彈藍色警告窗，撳「其他資訊 → 仍要執行」即可，唔係病毒；來源係官方 Suwayomi 下載並驗證 SHA256。
