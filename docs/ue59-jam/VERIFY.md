# 驗證與打包｜從編輯器到玩家手上的 ZIP

[時間表](README.md) · [賽前演練](SETUP.md) · [填寫紀錄](RUN-LOG.md)

**三個結果分開記。** 資產規則通過、指定測試通過、打包版實際可玩，各自需要證據。下面的命令是 Windows 演練範例，只在信任且可還原的遊戲副本使用。沒有隨附引擎、測試地圖或已執行的測試結果。

## 1　先讓測試真的存在

1. 在 **Edit → Plugins** 確認 Functional Testing Editor 與需要的測試外掛，重啟。在獨立測試地圖放置 Functional Test Actor，或使用已有的專案測試。不要把測試 Actor 放進交付地圖。
2. 用 `PrepareTest` 重設狀態，`IsReady` 等待必要物件，`OnTestStart` 呼叫與遊戲相同的規則。比對實際結果，走到 `FinishTest` 的成功或失敗分支。設逾時失敗與結束清理。
3. **Tools → Test Automation** 選擇正確的執行實例，找出測試並手動執行。從日誌 `Test Completed` 的 `Path` 抄下完整路徑。沒有測試時先建一項，不能靠命名創造測試。
4. 先讓預期值故意錯一次，看到明確失敗後再改回正確值。測試若始終顯示綠燈，先修測試。

| 建議案例 | 給定與操作 | 要驗證的結果 |
| --- | --- | --- |
| 空手到達 | 初始持有數為 0，碰觸出口 | 不成功、分數不變，有下一步提示 |
| 重複觸發 | 取得道具，在同一輪連續觸發兩次結算 | 只結算一次，只送出一次結束事件 |
| 重新開局 | 成功或失敗後重開，再完成一輪 | 道具、計時器與 HUD 重置，輸入可用，舊事件不再觸發 |

遊戲題材不同就替換案例。先做一個最容易反覆壞掉的條件，其他保留人工測項。

## 2　一次執行兩種檢查

### 只讀定位 UE 5.9

在 **PowerShell 7** 開新視窗。第一段只讀取引擎資訊。先看 `UE59_ROOT`，未設定時才查使用者目錄與 Program Files 下的安裝。若為自訂位置或找出多份引擎，可先在這個視窗指定 `$env:UE59_ROOT = 'D:\Epic Games\UE_5.9'`，換成你信任的實際根目錄。核對輸出的版本和位置，失敗就停下來。

```powershell
$ErrorActionPreference = 'Stop'
if ($env:UE59_ROOT) {
    $Roots = @($env:UE59_ROOT)
} else {
    $Roots = @(
        (Join-Path $env:USERPROFILE 'Epic Games\UE_5.9')
        (Join-Path $env:ProgramFiles 'Epic Games\UE_5.9')
    )
}
$Found = @($Roots | Sort-Object -Unique | Where-Object {
    (Test-Path -LiteralPath (Join-Path $_ 'Engine\Build\Build.version') -PathType Leaf) -and
    (Test-Path -LiteralPath (Join-Path $_ 'Engine\Binaries\Win64\UnrealEditor-Cmd.exe') -PathType Leaf)
})
if ($Found.Count -ne 1) { throw 'Set UE59_ROOT to one trusted UE 5.9 installation, then retry.' }
$UE = $Found[0]
$Editor = Join-Path $UE 'Engine\Binaries\Win64\UnrealEditor-Cmd.exe'
$v = Get-Content -LiteralPath (Join-Path $UE 'Engine\Build\Build.version') -Raw | ConvertFrom-Json
if ($v.MajorVersion -ne 5 -or $v.MinorVersion -ne 9) { throw 'Expected UE 5.9' }
Write-Host "UE $($v.MajorVersion).$($v.MinorVersion).$($v.PatchVersion) at $UE"
```

### 在同一視窗執行檢查

先確認上段定位成功，關閉該工作副本的 Editor，存好可還原版本。修改下方 `$Project` 與 `$Expected`。例中的 `Jam.Smoke.Restart` 是佔位名稱。每次使用新目錄，不重用舊結果。預設先跑資料驗證，再跑選定的自動測試。

```powershell
$Project = 'D:\Jam\MyGame\MyGame.uproject'
$Expected = @('Jam.Smoke.Restart')
if (-not (Test-Path -LiteralPath $Project -PathType Leaf)) { throw "Missing: $Project" }
if (!$Expected.Count -or @($Expected | Where-Object { $_ -notmatch '^[A-Za-z0-9_./-]+$' }).Count) {
    throw 'Use simple exact test paths, or run in the editor.'
}
if (@($Expected | Sort-Object -Unique).Count -ne $Expected.Count) { throw 'Duplicate test path' }
$Run = Join-Path $env:TEMP ('UEJam-' + [guid]::NewGuid().ToString('N'))
$Report = Join-Path $Run 'Report'
$Log = Join-Path $Run 'Automation.log'
New-Item -ItemType Directory -Path $Run | Out-Null
Write-Host "Evidence: $Run"
& $Editor $Project -unattended -nop4 -run=DataValidation "-ABSLOG=$Run\Validation.log"
if ($LASTEXITCODE -ne 0) { throw 'DataValidation did not pass' }
$Filter = $Expected -join '+'
& $Editor $Project -unattended -nop4 "-ExecCmds=Automation RunTest $Filter;Quit" "-ReportExportPath=$Report" "-ABSLOG=$Log"
if ($LASTEXITCODE -ne 0) { throw 'Automation did not exit cleanly' }
$Reports = @(Get-ChildItem -LiteralPath $Report -File -Filter '*.json' | Where-Object Length -gt 0)
if ($Reports.Count -eq 0) { throw 'No JSON report' }
foreach ($File in $Reports) {
    $Parsed = Get-Content -LiteralPath $File.FullName -Raw | ConvertFrom-Json -ErrorAction Stop
    if ($null -eq $Parsed) { throw 'Empty JSON report' }
}
$Results = @(Select-String -LiteralPath $Log -Pattern 'Test Completed\.\s+Result=\{([^}]+)\}.*?Path=\{([^}]+)\}' |
    ForEach-Object {
        [pscustomobject]@{ State = $_.Matches[0].Groups[1].Value; Path = $_.Matches[0].Groups[2].Value }
    })
if ($Results.Count -ne $Expected.Count) { throw 'Unexpected test count' }
foreach ($Name in $Expected) {
    $MatchRows = @($Results | Where-Object { $_.Path -ceq $Name })
    if ($MatchRows.Count -ne 1 -or $MatchRows[0].State -cne 'Success') {
        throw "Missing, duplicate or unsuccessful test: $Name"
    }
}
$Results | Format-Table
Write-Host 'Expected test log entries passed. Review JSON and play the packaged game.'
```

**邊界**　這段只檢查程序退出碼、本輪有可解析的 JSON、日誌中指定測項一一對應且結果為 `Success`。它不判斷 JSON 中各欄位的業務含義，也沒有驗證遊戲包。核對 JSON 的失敗、警告、跳過及裝置資訊；和日誌矛盾就標「待查」。路徑含空格或非英數、引擎報告格式不同、模糊比對多跑測試、日誌缺行，都先在 Editor 核對，別刪掉檢查來換綠燈。若卡住，以賽前量到的正常耗時設定監看上限，保留日誌並人工處理；此範例不會自行終止程序。

Data Validation 命令列預設只跑 C++ 驗證規則。另對本輪改過的 Blueprint 做 Compile、Save、重開檢查。純藍圖且未建立自動測試時，寫「未建立」，按第 4 節手測。不要將手測或零項測試算成自動通過。

## 3　把第一次成功的打包變成可重播流程

1. 在 **Project Settings → Maps & Modes** 設 `Game Default Map`，核對 Cook 的起始地圖、重開地圖和動態載入資產。Editor Startup Map 只負責編輯器啟動。
2. **Project Launcher → Custom Launch Profile** 建立 Win64 設定。首輪 Development、Cook by the Book、打包到新的本機目錄，不依賴 Cook Server。提交設定若改為 Shipping，須在凍結前驗一次，提供可用的退出按鈕。
3. 首次成功後，從 Output Log 找 `Automation.ParseCommandLine`，擷取 `BuildCookRun` 起的必要參數。以 `<UE根目錄>\Engine\Build\BatchFiles\RunUAT.bat` 重播。先檢查命令只做本機建置，移除帳密、遠端部署及啟動參數，不把日誌當指令直接執行。
4. 下例僅示意常見的 Windows 參數。以已跑通的 Profile 為準。請先完成上節設定，在同一個 PowerShell 視窗執行。全新輸出路徑避免把舊包當成新包。

```powershell
$UAT = Join-Path $UE 'Engine\Build\BatchFiles\RunUAT.bat'
$Archive = Join-Path $Run 'Win64-Development'
if (Test-Path -LiteralPath $Archive) { throw 'Choose a fresh output directory' }
& $UAT BuildCookRun "-project=$Project" -noP4 -platform=Win64 -clientconfig=Development -build -cook -stage -pak -package -archive "-archivedirectory=$Archive" -unattended
if ($LASTEXITCODE -ne 0) { throw 'Packaging failed' }
Write-Host "Check the full archive at $Archive"
```

5. 保存 UAT 日誌，檢查 EXE、內容和依賴是否齊全。把完整可執行目錄封成 ZIP，不能只取 EXE。不要把原始碼、測試日誌、密鑰或未授權素材放進提交包。用 `Get-FileHash -Algorithm SHA256 -LiteralPath 'D:\Jam\Builds\RC1.zip'` 產生識別碼。實際 ZIP 名稱與位置自行替換。
6. 將 ZIP、當輪 `$Run` 目錄中的測試記錄與版本清單另存到安全且持久的位置，勿依賴暫存目錄。若重新打包或更換 ZIP，重新算雜湊、重新試玩。

## 4　最後一關用打包版

| 試玩動作 | 交件條件 |
| --- | --- |
| 在新路徑解壓，關閉 Editor 啟動 EXE | 預期畫面出現，無缺檔、黑屏或外部開發伺服器依賴 |
| 不口頭教學，讓新玩家玩 3 分鐘 | 記錄玩家首次有效操作用時、卡住的位置與原話。沒找人就填「未盲測」 |
| 各走一次成功與失敗路線，連續重開兩次 | 沒有重複結算、遺留計時、輸入鎖死或 UI 重疊 |
| 測視窗縮放、音量、主要控制器和退出 | 讀得到、聽得到、能返回或關閉。若主打多人，另用實際所需客戶端加入、離開與重開 |
| 若替換過素材，關閉製作工具後用同一個包重玩 | 按 [四工具測項](TOOLCHAIN.md) 核對 HUD、碰撞、動畫與重開。記錄未採用項，不要求玩家連線製作服務 |
| 回下載提交版本 | 雜湊或平台版本一致，入口正確。若平台重封裝則核對版本標記並再啟動 |

任一必要項失敗，保留紀錄並回到上一份實際可玩的包。人工試玩與授權由提交者確認。

### Epic 官方依據

[Functional Testing](https://dev.epicgames.com/documentation/unreal-engine/functional-testing-in-unreal-engine) · [執行測試](https://dev.epicgames.com/documentation/unreal-engine/run-automation-tests-in-unreal-engine) · [結果格式](https://dev.epicgames.com/documentation/unreal-engine/review-test-results-in-unreal-engine) · [命令列參數](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-command-line-arguments-reference) · [資料驗證](https://dev.epicgames.com/documentation/unreal-engine/data-validation-in-unreal-engine?application_version=5.9) · [打包與 UAT](https://dev.epicgames.com/documentation/unreal-engine/build-operations-cooking-packaging-deploying-and-running-projects-in-unreal-engine)
