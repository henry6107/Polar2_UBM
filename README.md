# Polar2_UBM

## PackML Service 撰寫指南

本專案中，取得單一 BaseUnit 資源、執行一次命令並自然完成的 Service，沿用 [FB_AxisMoveAbsSrv](Polar2_UBM/Polar2_UBM/Untitled1/20_Module/Chamber1/21_Service/FB_AxisMoveAbsSrv.TcPOU) 的生命週期，在 FB 主體呼叫 `M_UpdateService(CompletionBehavior := E_ServiceCompletionBehavior.NaturalCompletion)`。

### 方法與資料夾

在每個 Service FB 下建立 TwinCAT 的 `Hook` 和 `Private` 資料夾。`Hook` 收納覆寫的 PackML hook，例如 `H_OnExecute`；`Private` 收納 Service 的私有方法，例如 `M_ParametersValid`、`M_OwnsAxis` 和 `M_StopAndRelease`。直接編輯 `.TcPOU` 時，使用 `Folder` 宣告資料夾，並為每個方法設定對應的 `FolderPath`。

### 參數與命令結果

- 模組保證同一次生命週期內 BaseUnit interface 和 `ServiceId` 固定，直接使用兩個輸入。於 Starting 鎖存目標、動態參數、方向及正值 `Timeout`。Service 檢查參數範圍與數值有效性，設備專屬限制由 BaseUnit 判定。
- Starting 必須確認 Acquire 成功。取得資源後，主要命令與 Stop 每個 scan 各自依序判斷 **Error → Done → Timeout**。Error 記錄設備回傳的錯誤碼；Done 和 Timeout 在同一個 scan 成立時採 Done；其餘維持 Busy。
- 本專案的 Service 不為命令的 Accepted、Reject、CommandAborted 設獨立分支。Acquire 確認 ownership；軸庫 1.0.0.46 仍會檢查啟用狀態、定位參考等條件。若只有拒絕或中斷、一直沒有 Error 或 Done，Service 在該階段的 Timeout 到期時才告警。

### 等待與逾時的判斷寫法

對需要逐 scan 重試、且成功與逾時都要執行相同收尾的命令，使用兩個同層的 `IF`。以氣缸的同步 `M_Stop` 為例，方法預設回傳 Busy。第一個 `IF` 在停止尚未成功且計時未到時直接 `RETURN`，保留資源供下一個 scan 重試。走到第二個 `IF` 時，停止仍未成功就代表已逾時，這時才告警。計時器復位與資源釋放放在兩個判斷之後。若停止成功與計時到期落在同一個 scan，按成功處理。

```iecst
bStopped := Cylinder.M_Stop(OwnerId := ServiceId);
IF NOT bStopped AND NOT _StopTimer.Q THEN
    RETURN;
END_IF

IF NOT bStopped THEN
    M_AddError(cStopTimeout, 0, 'Cylinder stop timed out.');
END_IF

_StopTimer(IN := FALSE);
Cylinder.M_ReleaseResource(OwnerId := ServiceId);
```

### 各狀態的責任

| Hook | 流程 |
|---|---|
| Starting | 首個 scan 檢查介面、鎖存參數、驗證、Acquire。成功回 Done；介面無效、參數錯誤或資源占用時記錄原因、要求 Abort 並返回 Busy。 |
| Execute | 啟動執行計時並逐 scan 呼叫主要命令。完成回 Done；錯誤或逾時記錄原因並要求 Abort，保留資源供 Aborting 收尾。 |
| Completing | 將主要命令的 Execute 復位，Release 後回 Done。 |
| Stopping | 未持有資源直接回 Done。持有時受控停止，成功就復位 Stop、Release 並回 Done。錯誤或逾時先告警、復位 Stop、Release，再要求 Abort 並回 Busy。 |
| Aborting | 未持有資源直接回 Done。持有時執行一次完整的限時 Stop。錯誤或逾時先記錄原因；成功與失敗都復位 Stop、Release，並在同一個 scan 回 Done。 |
| Clearing | 收到 Clear 後清除 Service 告警並回 Done。只有 Service 明確負責設備復歸且介面提供 Reset 時才擴充復歸流程。 |
| Resetting | 復位計時器和會影響下一次 Start 的流程狀態，回 Done。 |

Stopping 和 Aborting 共用停止及釋放邏輯。停止計時和主要命令計時各自從零開始。對需要上升沿的 Stop，進入任一停止流程的首個 scan 先將 Stop 和主要命令的 Execute 拉低並復位停止計時器，下一個 scan 再送 Stop 並開始計時。這也涵蓋 Stopping 途中收到外部 Abort 的情境。

### 驗收情境

確認正常完成、無效參數與資源占用、執行錯誤與逾時、截止 scan 收到 Done，以及 Clear、Reset 後再次 Start。另確認 Stopping 失敗時先 Release 再要求 Abort；外部 Abort 打斷 Stop 時能重新觸發並取得完整時限；Aborting 的 Stop 失敗時在 Release 當下回 Done。停止未確認或故障仍存在時，由 BaseUnit 拒絕後續不允許的動作。
