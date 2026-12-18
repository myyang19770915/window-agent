# Window Agent

在 Windows 側欄詢問目前視窗、已授權的 Chrome 網頁或選取的文字。可用來摘要文章、翻譯段落，或解釋畫面中的表格。

**[下載最新版 Windows 桌面程式](https://github.com/myyang19770915/window-agent/releases/latest)** · [Chrome 擴充功能](https://chromewebstore.google.com/detail/nohlpaceehkkfjlaigfkfpnkieemajha) · [English installation guide](#english) · [隱私政策](./PRIVACY.md)

> [!IMPORTANT]
> **對話需要 Windows 桌面程式和可用的模型服務。** Chrome 擴充功能負責讀取已授權網頁的文字、HTML 和選取範圍。只裝擴充功能時，看不到對話框、設定齒輪或亮暗切換。

| 你目前的情況 | 從這裡開始 |
| --- | --- |
| 第一次安裝，或只看到「網站授權與預覽」 | [安裝 Windows 桌面程式](#install) |
| 已看到對話框，還不能提問 | [設定模型或 Agent](#model) |
| 桌面版已能對話，想讀取網頁 | [連接 Chrome](#chrome) |
| 安裝後無法使用 | [疑難排解](#help) |

<a id="install"></a>
## 1. 安裝 Windows 桌面程式

準備 Windows 10 或 11 電腦。若使用公司服務，先向管理員取得連線網址、模型名稱或 Agent 資訊，以及個人 API 金鑰。需要公司網路時，先連上 VPN。安裝包不含帳號、金鑰或模型額度，服務費用依供應商而定。

1. 開啟 [GitHub 最新發行頁](https://github.com/myyang19770915/window-agent/releases/latest)，往下找到 **Assets**，若清單收合，點一下展開。
2. 下載檔名以 **`-Windows-Store.zip`** 結尾的檔案，例如 `WindowAgent-0.5.1-Windows-Store.zip`。請略過兩個 **Source code** 檔案。
3. 開啟檔案總管的「下載」資料夾，在 ZIP 上按右鍵，選 **全部解壓縮** → **解壓縮**。
4. 進入解壓縮後的資料夾，連按兩下 **`Install-WindowAgent.exe`**，按「確定」。程式會安裝到目前的 Windows 帳戶。若公司電腦封鎖未簽章的安裝程式，請交由 IT 確認。
5. 看到「Window Agent 安裝完成」後按 **開啟 Window Agent**。若已關閉安裝畫面，從 Windows「開始」搜尋 **Window Agent** 即可。隨附的 `WindowAgent-Guide.html` 可離線閱讀。

**成功時**會看到下方有輸入框、右上角有齒輪及亮暗切換的側欄。若畫面只有藍色浮球，點一下即可展開。桌面版 0.5.1 預設依 Windows 語言顯示，從齒輪選單切換繁中或英文後，關閉並重開程式即可生效。

<a id="model"></a>
## 2. 設定模型或 Agent

按側欄右上角的 **齒輪**。依手上的連線資訊選一種方式即可。

| 拿到的資料 | 選單 |
| --- | --- |
| Gateway 網址、模型名稱或可用模型清單 | **LiteLLM 模型設定** |
| 已發布的 Agent 完整呼叫網址及專屬金鑰 | **管理 Agent API** |

### A. LiteLLM Gateway

1. 在「LiteLLM Gateway 網址」貼上管理員提供的服務網址，支援基礎網址、以 `/v1` 結尾的網址或完整的 `/v1/chat/completions` 端點。
2. 在「API 金鑰」貼上個人金鑰。只有服務不需驗證時才留空。
3. 按 **載入模型**，從下拉選單選擇模型。若管理員已提供確切名稱，也可直接輸入。要分析畫面時，請選支援圖片輸入的模型。
4. 推理等級先保留「使用模型預設」，按 **儲存**。

### B. Agent API

1. 選 **管理 Agent API** → **新增 Agent**，取一個容易辨認的名稱。
2. 貼上完整的 HTTPS 呼叫網址及這支 Agent 的 API 金鑰。請使用 API 呼叫網址，別貼管理後台的頁面網址。
3. 按 **儲存並使用**，確認視窗標題顯示你取的名稱。日後可從齒輪選單切換 Agent。

<a id="chrome"></a>
## 3. 連接 Chrome（選用）

只使用一般 Windows 程式可跳到[第一次提問](#test)。已裝擴充功能的人從第 2 步開始。

1. 在 Chrome 開啟 [Window Agent 商店頁](https://chromewebstore.google.com/detail/nohlpaceehkkfjlaigfkfpnkieemajha)，按 **加到 Chrome** → **新增擴充功能**。商店版不需要開啟開發人員模式。
2. 點 Chrome 工具列的拼圖圖示，找到 **Window Agent**，點旁邊的圖釘。
3. 開啟一篇公開文章，離開商店頁或 Chrome 設定頁。在工具列的 Window Agent 圖示上按 **右鍵** → **網站授權與預覽** → **允許讀取此網站**，依提示確認。
4. 看到「已授權」後，可展開「檢視擷取內容」確認文字。關閉預覽，回到文章，**左鍵**點圖示開啟對話側欄。
5. 確認側欄上方顯示正確的網域和標題。切換到其他已授權網站時即可直接提問。

<a id="test"></a>
## 4. 第一次提問

1. 在記事本輸入「週三下午兩點開會，請在週二前交報告。」反白這句話並按 **Ctrl+C**。也可以在已授權網頁反白一段文字。
2. 回到側欄，確認上方來源和選取預覽正確。再複製一次會取代上一段，若預覽沒更新，點 **貼上複製文字**。
3. 輸入「請列出會議時間和繳交期限」，按 **Enter** 送出。**Shift+Enter** 可換行。
4. 使用記事本範例時，回覆應包含「週三下午兩點」及「週二前」。右下角垃圾桶可清除對話。

> [!NOTE]
> 送出後，問題及參考內容會傳給你設定的服務。一般桌面視窗搭配 LiteLLM 時會自動附上視窗截圖，即使只選取一段文字也一樣。Chrome、VS Code 或 Agent API 可取消勾選「附上視窗畫面」。請先以不含敏感資訊的視窗測試。

<details>
<summary>選用：連接 VS Code，直接詢問選取的程式碼</summary>

1. 在 VS Code 開啟「擴充功能」，點 **⋯** → **Install from VSIX**。
2. 在檔案選擇器的路徑列貼上 `%LOCALAPPDATA%\WindowAgent\App`，按 Enter，選取 `window-agent-vscode-*.vsix`。
3. 在目標編輯器按 **Ctrl+Shift+P**，執行 **Window Agent: Connect This Editor**。反白程式碼後回到側欄提問。

</details>

<a id="help"></a>
## 疑難排解與更新

| 遇到的狀況 | 處理方式 |
| --- | --- |
| 找不到安裝程式 | 確認下載的是 Windows-Store.zip，已解壓縮，且開啟的是解壓縮後的資料夾。 |
| 只看到網站授權，沒有齒輪 | 從 Windows「開始」搜尋 Window Agent。找不到就回到[步驟 1](#install)。 |
| Chrome 顯示「無法開啟側欄」 | 先確認桌面版能獨立開啟。若仍失敗，關閉 Chrome 和 Window Agent，在使用 Chrome 的同一個 Windows 帳戶重新執行安裝程式，再重開 Chrome。 |
| 模型清單空白或顯示 401 | 檢查網路或 VPN、端點、金鑰有效期及模型權限。請勿在公開討論區貼出金鑰或內部網址。 |
| 模型不支援圖片 | 有「附上視窗畫面」時可取消勾選再試。一般桌面視窗搭配 LiteLLM 時請改用支援圖片的模型。 |
| 最小化後找不到側欄 | 找到上次停放的藍色浮球，點一下即可展開，拖曳可改變位置。 |

**更新桌面版**：關閉 Window Agent 和 Chrome，再依[步驟 1](#install)執行新版安裝程式。Chrome 商店的擴充功能更新不會一併更新 Windows 桌面程式。

---

<a id="english"></a>
## English

**[Download the Windows app](https://github.com/myyang19770915/window-agent/releases/latest)** · [Chrome extension](https://chromewebstore.google.com/detail/nohlpaceehkkfjlaigfkfpnkieemajha) · [Privacy policy](./PRIVACY.md)

**Chat requires the Windows app and access to a model service.** The extension adds text, HTML and selections from authorized websites. If you only see “Site access and preview,” start with the desktop installation below.

### 1. Install on Windows 10 or 11

1. Open [the latest release](https://github.com/myyang19770915/window-agent/releases/latest). Expand **Assets** and download the file ending in **`-Windows-Store.zip`**. Skip both **Source code** archives.
2. In Downloads, right-click the ZIP and select **Extract All** → **Extract**. Open the extracted folder.
3. Double-click **`Install-WindowAgent.exe`** and select **OK**. The app installs for the current Windows account. If your organization blocks the unsigned installer, contact IT.
4. Select **Open Window Agent**, or search for **Window Agent** in Start. The chat window has a gear and a theme switch at the top right. Click the blue floating button if minimized.
5. Version 0.5.1 follows the Windows language by default. To switch between English and Traditional Chinese, use the gear menu, close the app and reopen it.

### 2. Connect one service

Ask your administrator or provider for the endpoint and your own key. Connect to your VPN if required. The installer includes no credentials or model credits. Provider charges may apply.

- **LiteLLM** — Select the gear → **LiteLLM settings**. Enter the gateway URL and key. Click **Load models**, choose a model or enter its exact name, leave reasoning at **Model default**, then click **Save**. Choose an image-capable model for screenshots.
- **Agent API** — Select the gear → **Manage agents** → **New agent**. Enter a name, the full HTTPS run endpoint and the matching key. Click **Save & use**. Look for the agent name in the title bar.

### 3. Connect Chrome if you want page content

1. [Open the Chrome Web Store](https://chromewebstore.google.com/detail/nohlpaceehkkfjlaigfkfpnkieemajha) and select **Add to Chrome** → **Add extension**. Skip this step if already installed.
2. Open the puzzle-piece menu and pin **Window Agent**. Visit a public article outside the store.
3. Right-click the pinned icon → **Site access and preview** → **Allow this site**. Confirm the prompt. In older versions these options may appear as **網站授權與預覽** → **允許讀取此網站**.
4. Close the preview and left-click the icon. Check that the correct site and page title appear in the sidebar.

### 4. Test your first question

Use a window without confidential information. When you send, the configured service receives your question and reference material. **LiteLLM automatically includes a screenshot for ordinary desktop windows**, even when text is selected. For Chrome, VS Code or an Agent API, clear **Attach screenshot** to omit the screenshot.

1. Type “Meeting Wednesday at 2 PM. Report due Tuesday.” in Notepad. Select it and press **Ctrl+C**.
2. Check the source and selection in the sidebar. If needed, click **Paste text**. Copying again replaces the previous selection.
3. Ask “When is the meeting and when is the report due?” Press **Enter** to send or **Shift+Enter** for a new line. The answer should mention Wednesday at 2 PM and Tuesday.

### Troubleshooting and updates

- **Chrome cannot open chat** — Try launching Window Agent from Start. If it opens but Chrome still fails, close both apps, rerun the installer under the same Windows account and reopen Chrome.
- **No models or HTTP 401** — Check VPN access, endpoint, key and permissions. Keep keys and internal URLs out of public reports.
- **Image rejected** — Disable **Attach screenshot** where available or choose a model that supports images.
- **VS Code** — In Extensions, choose **⋯** → **Install from VSIX**. Select the VSIX from `%LOCALAPPDATA%\WindowAgent\App`. Press **Ctrl+Shift+P** and run **Window Agent: Connect This Editor**.
- **Update** — Close Window Agent and Chrome, then repeat the installation with the latest ZIP. Updating the extension alone does not update the desktop app.
