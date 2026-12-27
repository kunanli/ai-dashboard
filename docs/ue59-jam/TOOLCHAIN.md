# UE 5.9 實作｜讓玩家看懂電池要送去哪裡

[48 小時時間表](README.md) · [賽前演練](SETUP.md) · [分工](AGENTS.template.md) · [驗證與打包](VERIFY.md) · [私人紀錄範本](RUN-LOG.md)

**先讓人玩一次。** 場上有一顆電池、一個出口。玩家空手到出口會被擋住，拿到電池再過去就能過關。用方塊、文字與原有待機動作做出可重玩的版本。看第一位玩家在哪裡停下來，再選一件事改善。

| 玩家卡在哪裡 | 先動哪裡 | 最小交件 | 超時就用 |
| --- | --- | --- | --- |
| 不知道自己拿到了沒 | Recraft MCP | 兩個同尺寸的電池狀態圖示 | 文字「空手／已取得」 |
| 路過電池卻沒認出來 | Hyper3D Rodin MCP | 一個靜態電池模型 | 有清楚正負極的白盒 |
| 拿了電池仍找不到出口 | NVIDIA Kimodo | 既有引導員在出口揮手 3 秒 | 原有動畫加方向提示 |
| 要確認改的是哪個場景、哪個物件 | Unreal MCP | 兩次實際讀取和一項整合後核對 | 由 00 在 Editor 核對 |

**誰做決定。** 00 是唯一整合者，用同一個對話管理任務。每輪最多兩張互不衝突的製作單。素材可以在不同目錄平行準備，對同一個 Editor 的要求逐一送出。07 從同一份 ZIP 獨立重測。一人參賽就標自測。

### 可貼給遊戲 00 的第一句

> 先做唯讀盤點。只查測試工程的 Unreal MCP 連線、Recraft 向量模型清單、Rodin 預設類別和本機 Kimodo 執行環境。逐項回報實際證據、缺口和備案。禁止生成、外傳專案內容、安裝、修改工程和付費。若 UE 已連線，讀取我當前選取的 Actor，等我換選後再讀一次。先列出能讓遊戲啟動、過關與重開的最小工作單，未實際執行就標待做。

## 1　賽前先做唯讀檢查

只用允許的測試資料。先確認賽規、帳戶、工具權限和外傳範圍。未授權時不送參賽內容、不上傳參考圖、不下載新權重、不生成、不付費。讀到設定、列到工具、取得實際回覆、通過成品驗收分開記。缺工具就寫「未取得」，繼續白盒流程。

### Unreal MCP ｜ 選兩個物件驗證連線

1. 先核對 [引擎版本](VERIFY.md)。只開一個隔離的 UE 5.9 測試工程，在 Plugins 確認 Unreal MCP。到 Editor Preferences 搜尋 Model Context Protocol，核對伺服器狀態、連接埠和路徑。外部 Codex 直連時，客戶端的 `unreal-mcp` 設定要指向同一個端點。預設為 `http://127.0.0.1:8000/mcp`。若用 Unreal Assistant 面板，另見 [ACP 選項](SETUP.md)。
2. 查看當次 Output Log 的 `LogModelContextProtocol` 與 `HttpListener`。如見無法綁定，先檢查是否另有 Editor 或程序占用。不要任意結束其他程序。若確需改埠，由操作人同步調整 Editor 和客戶端，重新連線後再驗。只在本機使用，不開外網或轉送。
3. 等 Editor 就緒，再開啟或重新連接客戶端。開啟工具搜尋時，先查 `list_toolsets` 和 `describe_toolsets` 找可讀場景與選取的工具。只見探索工具時，先查內容。找不到唯讀方法就由 00 手查，不執行任意 Python 或主控台命令代替。
4. 在 World Outliner 選一件物件，不告訴 AI 名字。交下方指令，接著換另一類物件再問一次。兩次地圖要相同，物件和類別要各自吻合。若回覆不變、讀錯工程或只有文字猜測，停止對該 Editor 的自動操作。

> 僅用已確認的唯讀工具重新查詢目前地圖、選取物件的顯示名稱與類別。回報這次呼叫的工具名稱及結果。任何欄位取不到就標未取得。不要改選取、建立、儲存、執行腳本或進入播放模式。

### 其他三項各自驗證

| 工具 | 開工前只查這件事 | 仍待驗證 |
| --- | --- | --- |
| Recraft MCP | 確認連線到 `https://mcp.recraft.ai/mcp` 的工作區。只列模型，找支援 SVG 的向量模型，例如 Recraft V4.1 Vector | 不同客戶端各自驗證。列得出模型還要另驗實際圖示、匯出及使用權 |
| Hyper3D Rodin MCP | 核對 `https://api.hyper3d.com/api/mcp` 和 OAuth 所選工作區。官方列明 `rodin_list_animation_presets` 查詢不耗點，只查類別即可 | 查詢成功只能證明連線。模型生成、下載、匯入另驗 |
| NVIDIA Kimodo | 在既有環境用 `Get-Command kimodo_gen` 找 CLI。核對本機可用的模型、文字編碼器及既有動作樣本 | 有權重快取仍需驗證執行環境。此處採本機 CLI 或既有檔案，不依賴 Kimodo MCP |

Recraft MCP 使用 Studio 點數。依 [Recraft 方案說明](https://www.recraft.ai/pricing)，免費方案生成的圖會公開且未授權商用。未公開題材先確認可見性。Rodin 另計。每張外部製作單先寫清楚可送出的內容、服務、數量、點數上限、期限與用途。上限未知就不送。不同服務間轉送圖檔要另有授權。

## 2　只換表現，維持玩法規則

H0–12 用白盒完成 J01–J03，保存通過的 P1 包。H12–30 先測玩家，再選下列一項。每項先試一件。建議圖示 15 分鐘、道具 30 分鐘、角色動作 45 分鐘，包含等候、轉檔和首次預覽。到時未通過就沿用備案。H30 後停換素材。

**共同約定**　只有玩法元件可以改持有狀態和結算。HUD 和引導員只讀取狀態。模型不決定拾取範圍，動作播放完畢也不觸發勝利。每個候選版本先放在私人工作區的 `Content` 之外。00 預覽後指定唯一寫入者，用 Editor 匯入隔離資料夾，保留舊版引用和還原點。以下製作步驟僅在取得對應授權後使用。

### A　Recraft MCP → SVG 原稿 → 透明 PNG → UMG

- 試作描述可用「同一組方形 HUD 電池圖示，統一外框、線寬和留白。空手用空輪廓，已取得用實心加勾號。透明底、無字、無陰影、無品牌，縮小後仍有區別」。先用已核准的向量模型，取回兩個可分開使用的狀態。若只得到合圖，先離線拆分，不自動再送單。
- 保留 SVG。匯出相同畫布的兩張透明 PNG，例如 256 × 256。匯入 UE，核對透明通道，在 UMG Image 依狀態切換貼圖。按鍵與文字留在 Widget，方便換語言。
- **驗收**　從空手到取得再到重開，圖示切換一次又復原。在 32 與 64 像素、深淺背景和灰階下看得出差別，不閃動、沒有白框。看不懂就保留文字。

### B　Hyper3D Rodin MCP → GLB → Static Mesh

- 試作描述可用「一顆掌上尺寸的工業電池，正負極輪廓清楚，單一剛體，低面數，大色塊，無文字、無品牌、無底座」。只送一件，保存 generation ID。等待逾時就查原 ID。若未收到 ID 且送出結果不明，先查工作區紀錄，不重送。
- 取回 GLB，先預覽輪廓與材質。用 Content Browser 的 Import 匯入所需資產，避免把整個場景放進主地圖。核對實際尺寸、軸向、樞紐、材質槽和貼圖。把網格掛在原本拾取 Actor 的視覺元件，保留原有碰撞體，避免新網格額外阻擋或重複觸發。
- **驗收**　原相機距離能看出是電池。從兩側靠近都能取一次，擦邊不誤拾，快速連按不重複，重開後位置和碰撞正常。失敗就換回白盒。

### C　NVIDIA Kimodo → BVH → 角色動畫

- 優先用已有的 SOMA 動作。需新動作時，固定已核對的本機模型版本與 seed，僅做一次原地右手揮手。下例假設已配置 v1.1、文字編碼器和相容 CLI，在新的空白工作目錄執行。先看本機版本的 `kimodo_gen --help`。缺資源就跳過，不自動安裝或下載。避免與 UE 打包搶同一張顯卡。

```powershell
kimodo_gen "A person stands in place, waves their right hand, then returns to standing still." --model Kimodo-SOMA-RP-v1.1 --duration 3 --num_samples 1 --seed 48 --bvh --output jam_wave_01
```

- 保留 NPZ 與 BVH。先看原始動作。依來源休息姿勢建立對映，只有需要標準 T 姿時才加 `--bvh_standard_tpose`。這個選項只改來源休息姿勢，角色骨架還要對映。
- **已有目標骨架**　用 Blender 或熟悉的動畫工具匯入 BVH，核對幀率與軸向，把動作重定向、烘焙到與遊戲相容的骨架。匯出單段動畫 FBX，在 UE 匯入動畫時選匹配的 Skeleton。不要直接把未轉換的來源骨架指定為遊戲骨架。
- **已有可用的來源角色和動畫**　也可用 UE 的 IK Rig 與 IK Retargeter 對齊姿勢和骨鏈，預覽後匯出到目標。沒有可靠對映就沿用現有動作，別等新角色綁定。
- **驗收**　玩家拿到電池後，出口旁的引導員只揮一次右手。雙腳不滑、根節點不漂、肩腕不扭，動作結束能回待機。中途重開不得殘留動作或阻斷操作。

## 3　00 整合後，07 從打包版重測

1. 記下基線，逐項換入。Editor 重新開啟後讀回物件和資產引用，確認非目標檔案未變。工具未提供匯入或讀回能力就由 00 手動核對。在編輯器內播放一次，再按 [打包與測試](VERIFY.md) 取得新 ZIP。
2. 關閉製作工具。從新目錄啟動同一份 ZIP，走「空手到出口 → 拿電池 → 回出口 → 勝利 → 重開」，再走一次失敗重開。快速連按只結算一次。每項素材各自判定，不以生成成功、截圖或代理摘要代替試玩。
3. 在 [紀錄表](RUN-LOG.md) 留下來源、AI 揭露、實際用量、版本、包雜湊與影片時間碼。比較替換前後玩家第一次有效操作的時間、找錯路次數和製作返工分鐘。未做盲測就照實註記。若無改善或破壞玩法，還原引用並重驗，或直接保留已驗的舊包。

### 官方參考

- [Epic Unreal MCP](https://dev.epicgames.com/documentation/unreal-engine/unreal-mcp-in-unreal-editor) · [glTF 匯入](https://dev.epicgames.com/documentation/en-us/unreal-engine/importing-gltf-files-into-unreal-engine)
- [Recraft MCP](https://www.recraft.ai/mcp) · [Hyper3D MCP](https://docs.hyper3d.ai/en/get-started/use-mcp)
- [NVIDIA Kimodo CLI](https://research.nvidia.com/labs/sil/projects/kimodo/docs/user_guide/cli.html) · [模型版本](https://github.com/nv-tlabs/kimodo) · [執行環境](https://research.nvidia.com/labs/sil/projects/kimodo/docs/getting_started/quick_start.html)
- [Epic FBX 動畫](https://dev.epicgames.com/documentation/unreal-engine/fbx-animation-pipeline-in-unreal-engine?application_version=5.9) · [雙足角色重定向](https://dev.epicgames.com/documentation/unreal-engine/retargeting-bipeds-with-ik-rig-in-unreal-engine?lang=en-US)
