# CozyBusy 隱私權政策

**生效日期：2026-12-26**

---

**營運者：** GoWeAre · **聯絡方式：** go.we.are.official@gmail.com

CozyBusy（以下稱「本應用程式」）是僅在使用者電腦上執行的 Windows 與 Mac 應用程式。營運者不會透過本應用程式蒐集、傳送或販售使用者的個人資料。

**本應用程式讀取的資訊。** 讀取使用者所連結的 AI 程式開發工具（Claude Code、Codex、Antigravity、Gemini CLI、OpenCode、Cursor）的本機工作階段紀錄（專案名稱、工作狀態、時間、請求與工具執行紀錄、用量等），並顯示於畫面與通知中。不會修改原始紀錄，本應用程式也不會呼叫任何 AI 模型。僅在使用者要求預覽時，才會讀取該工作階段工作資料夾中的檔案。

**工作視窗資訊。** 為了連結、前往及自動排列工作視窗，並略過您正在查看之工作的完成通知，本應用程式會讀取視窗資訊。在 Windows 上，會檢查已開啟視窗的標題與程式名稱，僅挑選支援的 IDE 與終端機視窗使用，不會保留其他視窗的資訊。在 Mac 上，僅在您授予「輔助使用」權限時，才會讀取支援的 IDE 與終端機視窗標題。自動排列時也會使用視窗的位置與大小。視窗連結僅儲存視窗與處理程序編號以及程式啟動時間，不儲存視窗標題。不會擷取視窗內容，也不會將這些資訊傳送給營運者。

**儲存在電腦上的資訊。** 連結資料夾路徑、樓層配置、畫面與通知設定、工作階段別名與備忘、視窗連結、辦公室裝飾進度在 Windows 上會儲存在 `%LOCALAPPDATA%\AgentOffice`，在 Mac 上會儲存在 `~/Library/Application Support/AgentOffice`。Mac 的畫面設定與快取由 macOS 存放於 `~/Library/WebKit/com.goweare.agentoffice` 和 `~/Library/Caches/com.goweare.agentoffice`。這些資訊不會傳送給營運者。

**對外傳送。** 本應用程式沒有分析工具、廣告、帳號伺服器或紀錄上傳功能。畫面與蒐集程式僅在這部電腦內部（127.0.0.1）通訊。Windows、macOS、Microsoft Store、Steam、WebView2 及各 AI 程式開發工具本身的資料處理，依各提供者的政策辦理。

**選用的存檔同步。** 啟用 Steam Cloud，或使用者選擇 OneDrive 等同步資料夾時，該同步用戶端（Steam、OneDrive 等）會傳輸共用存檔。此檔案包含辦公室與寵物名稱、顯示語言、燈光與主題、員工、使用者與寵物外觀、擁有的家具、大廳佈置、配置預設、生活進度及相簿名稱，不包含工作階段原始紀錄、專案路徑、各專案的樓層配置、工作階段別名與備忘，以及視窗連結。傳輸與保存依各提供者的政策辦理，營運者不會收到存檔。關閉同步或刪除電腦上的資料，都不會刪除已上傳的雲端副本。

**刪除。** 解除安裝 Microsoft Store 版本會刪除套件內的本機儲存空間，但先前 ZIP 版等建立的 `%LOCALAPPDATA%\AgentOffice` 資料夾可能仍會保留。Windows 的 Steam 版與 ZIP 版請在完全結束應用程式後刪除 `%LOCALAPPDATA%\AgentOffice` 資料夾，即可清除本應用程式建立的資料。在 Mac 上，請從選單列完全結束應用程式，再刪除 `~/Library/Application Support/AgentOffice`、`~/Library/WebKit/com.goweare.agentoffice` 和 `~/Library/Caches/com.goweare.agentoffice` 資料夾。若資料夾仍保留，以相同使用者重新安裝時會延續進度。原始工作階段紀錄不會被刪除，由各程式開發工具管理。

**聯絡與意見回饋。** 使用者以電子郵件直接寄送的意見回饋，僅用於回覆詢問，並會依要求刪除。請勿寄送工作階段原始紀錄、API 金鑰或完整路徑。

**變更。** 若新增需要對外傳送資料的功能，我們會先更新本政策，並在應用程式中取得您的同意。
