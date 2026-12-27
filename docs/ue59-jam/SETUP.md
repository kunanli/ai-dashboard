# 賽前演練｜UE 5.9、Win64 與 Codex

[返回時間表](README.md) · [查看測試與打包](VERIFY.md)

**演練通過的標準**是把測試專案打成可離線執行的包，重開編輯器後也能找回測試和報告。用可丟棄的空專案，不提前製作參賽內容。若賽制限制賽前練習，以賽事規定為準。

## 1　先驗證不依賴 AI 的交付路徑

| 步驟 | 操作 | 通過的證據 |
| --- | --- | --- |
| 引擎 | 先用 [引擎定位段落](VERIFY.md) 找現有 UE 5.9，確認 Windows 支援與完整修訂版。找不到時先核對 Launcher 的自訂位置。不要在唯一副本上轉換舊專案 | `Engine/Build/Build.version` 與實際開啟的引擎版本相符 |
| 工具鏈 | 建立 Third Person 或 Blank 測試專案。Blueprint 專案先打一次包。有 C++ 或原生外掛，再確認編譯器、SDK 和 Editor target 都可建置 | 重新啟動後專案正常，沒有缺模組提示 |
| 封裝 | 設 Game Default Map。先用 Development 打 Win64 包，測試無編輯器啟動、移動與退出。再完整演練預計提交的設定 | 封存整個打包目錄，另處解壓成功，實記首次與第二次打包耗時 |
| 復原 | 從乾淨副本重開，確認專案設定、必要外掛、地圖、資產都在。若採用 Git LFS，確認抓回的是實際內容 | 另一份目錄能重新打包。另存 ZIP、版本識別碼與還原說明 |

UE 5.9 的 C++ 工具鏈請對照 [Epic 版本表](https://dev.epicgames.com/documentation/unreal-engine/setting-up-visual-studio-development-environment-for-cplusplus-projects-in-unreal-engine)。例如 VS 2022 需 17.14 或更新的相容版本。也要核對 MSVC 和 Windows SDK，不能只看 IDE 名稱。

**備案**　若演練無法打包，先排除工具鏈與不必要外掛。距開賽仍未解決時，另用已驗過且賽事允許的版本開新專案。保留原副本，不用較舊的引擎直接開啟 5.9 另存過的內容。若指定平台是 Web，先獨立驗證平台工具鏈，Win64 成功不能代表 Web 成功。

## 2　選擇一條 AI 接入方式

| 選擇 | 適合 | 上限 |
| --- | --- | --- |
| 先用外部 Codex 對話或 CLI | 工作單、C++、測試、編譯記錄、打包問題 | 不假定可以看見編輯器、讀懂二進位資產或操作視窗 |
| 外部 Codex 直連 Unreal MCP（已設好時優先） | 連上本機測試工程，讀取目前場景與選取項 | [逐項核對](TOOLCHAIN.md)。先驗證實際工具和回覆，只由 00 對同一個 Editor 送出操作 |
| 加測 Unreal Assistant ＋ Codex | 要求讀取場景、列出可用工具或查看目前選取項 | 只在拋棄式工程先試 15 分鐘。無法重現就回外部流程 |

**區分兩個接點。** ACP 連接 Unreal Assistant 面板與外部 Agent。Unreal MCP 讓 Agent 呼叫目前編輯器公開的工具。能聊天不代表能存取場景。此路徑不要求先架調度伺服器。

**已有 Unreal MCP 設定就先走直連。** 開一個測試工程，確認 Output Log 無監聽失敗，再從遊戲工作區開啟或重新連接 Codex。依 [四工具實作指引](TOOLCHAIN.md) 測兩次選取，通過即可略過下面的 ACP 安裝段落。已有 Codex 設定檔時，Epic 的設定產生器不會更新現有 TOML。若連接埠不一致，先核對兩端，不要刪除既有設定。

### 可選的編輯器內實驗

1. 先關閉其他引擎實例與不信任的本機服務，使用獨立測試工程。確認賽規和模型帳戶用量。只開必要外掛與工具集，檢查 Unreal Assistant、Unreal MCP 是否啟用。
2. 用執行 Editor 的同一個 Windows 帳號，在普通終端檢查 `node --version`、`npm --version`、`Get-Command codex-acp`。需要安裝時先核對 [Epic 指定的 ACP 轉接器](https://dev.epicgames.com/documentation/en-us/unreal-engine/run-external-ai-agents-in-the-unreal-assistant-panel-in-unreal-engine)。不要安裝無作用域的同名套件。
3. 已有可用的轉接器和登入就跳過對應步驟。以下是選用的安裝及登入指令，請在獲准的電腦操作。記錄實際版本，賽中不更新。

```powershell
npm install -g @agentclientprotocol/codex-acp
codex-acp cli login
```

4. 重開 Editor。到 **Edit → Editor Preferences → General → Unreal Assistant → External Agent** 選 Codex，勾 **Use External Agent**。檢查狀態列能找到轉接器，再開 **Window → Unreal Assistant**。
5. 在測試關卡選取一個已知 Actor。先交下面的唯讀題，再改選另一個物件重試。兩次都要和 World Outliner 相符。缺工具或無權限時，記錄「未取得」，不要要求模型猜測。

> 只使用目前已啟用的唯讀工具，列出實際讀到的地圖名稱、選取物件及其類別，附工具名稱。無法讀取就說明缺口。不要建立、修改、儲存或執行任何內容。

6. 通過後才在副本試一項小改動，例如只調整一個測試物件的位置。先記原值，確認變更範圍、重開後的結果和回復方式。回到正式參賽工程前先關閉測試連線。

> [!WARNING]
> [Unreal MCP](https://dev.epicgames.com/documentation/unreal-engine/unreal-mcp-in-unreal-editor) 在 5.9 仍屬實驗功能，預設自動啟動，沒有伺服器身分驗證。其他本機程序也可能呼叫工具。不要公開連接埠、轉送到其他機器、放寬來源或把金鑰貼進面板。提示詞不能限制實際權限。停用時在 Editor Preferences 搜尋 Model Context Protocol，關閉 **Auto Start Server**，並在編輯器主控台輸入 `ModelContextProtocol.StopServer` 結束現有會話。

## 3　做一次故意失敗的演練

- 在測試專案將一項預期值改成明顯錯誤。確認自動測試報告有明確失敗項，不能標「通過」。
- 恢復正確值，再跑一次，兩輪使用不同輸出目錄。故意打錯測試名稱時，即使程序正常退出也要擋住。
- 關閉 Agent 與 Editor，在乾淨目錄啟動打包版。如果只能在編輯器玩，演練仍未通過。
- 把結果填進 [RUN-LOG.md](RUN-LOG.md)。沒有練過的工具，不放進比賽關鍵路徑。

[UE 5.9 發布說明](https://www.unrealengine.com/news/unreal-engine-5-9-is-now-available?lang=en) · [打包官方指南](https://dev.epicgames.com/documentation/unreal-engine/packaging-your-project) · [Epic 自動測試](https://dev.epicgames.com/documentation/unreal-engine/run-automation-tests-in-unreal-engine)
