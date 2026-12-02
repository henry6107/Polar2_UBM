# Polar2_UBM

## PackML Service 撰寫指南

本專案中，取得單一 BaseUnit 資源、執行一次命令並自然完成的 Service，沿用 [FB_AxisMoveAbsSrv](Polar2_UBM/Polar2_UBM/Untitled1/20_Module/Chamber1/21_Service/FB_AxisMoveAbsSrv.TcPOU) 的生命週期，在 FB 主體呼叫 `M_UpdateService(CompletionBehavior := E_ServiceCompletionBehavior.NaturalCompletion)`。

### 方法與資料夾

在每個 Service FB 下建立 TwinCAT 的 `Hook` 和 `Private` 資料夾。`Hook` 收納覆寫的 PackML hook，例如 `H_OnExecute`；`Private` 收納 Service 的私有方法，例如 `M_ParametersValid`、`M_OwnsAxis` 和 `M_StopAndRelease`。直接編輯 `.TcPOU` 時，使用 `Folder` 宣告資料夾，並為每個方法設定對應的 `FolderPath`。

### 空行與程式可讀性

撰寫獨立成行的註解時，在註解上方留一個空行，讓註解與前一段程式碼有清楚的間隔。若註解說明下一行程式碼，兩者保持相鄰。

```iecst
_StopTimer(IN := TRUE, PT := _ActiveTimeout);

// 停止命令為同步呼叫，可在逾時前逐 scan 重試。
bStopped := Cylinder.M_Stop(OwnerId := ServiceId);
```

### 參數與命令結果

- 模組保證同一次生命週期內 BaseUnit interface 和 `ServiceId` 固定，直接使用兩個輸入。於 Starting 鎖存目標、動態參數、方向及正值 `Timeout`。Service 檢查參數範圍與數值有效性，設備專屬限制由 BaseUnit 判定。
- Starting 必須確認 Acquire 成功。取得資源後，主要命令與 Stop 每個 scan 各自依序判斷 **Error → Done → Timeout**。Error 記錄設備回傳的錯誤碼；Done 和 Timeout 在同一個 scan 成立時採 Done；其餘維持 Busy。
- 本專案的 Service 不為命令的 Accepted、Reject、CommandAborted 設獨立分支。Acquire 確認 ownership；軸庫 1.0.0.46 仍會檢查啟用狀態、定位參考等條件。若只有拒絕或中斷、一直沒有 Error 或 Done，Service 在該階段的 Timeout 到期時才告警。

### 等待與逾時的判斷寫法

以氣缸的同步 `M_Stop` 為例，方法預設回傳 Busy。用兩個同層的 `IF` 先處理逾時告警，再決定是否等待。計時到期且尚未停止時，記錄告警後繼續收尾。尚未停止且仍有時間時，直接 `RETURN`，保留資源供下一個 scan 重試。停止成功時直接收尾，即使剛好在計時到期的 scan 也一樣。

```iecst
bStopped := Cylinder.M_Stop(OwnerId := ServiceId);
IF _StopTimer.Q AND NOT bStopped THEN
    M_AddError(cStopTimeout, 0, 'Cylinder stop timed out.');
END_IF

IF NOT bStopped AND NOT _StopTimer.Q THEN
    RETURN;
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

### 多設備、多階段的 Service

1. **成對取得資源。** 若服務需要同時持有多個 BaseUnit，Starting 應依固定順序取得資源。任一 Acquire 失敗時，在同一個 scan 釋放本次已取得的資源，記錄原因並要求 Abort。
2. **在停機入口確認 ownership。** 若模組保證進入停機方法時資源皆持有或皆未持有，在入口註明此約定並逐一檢查 ownership。以兩個設備為例，`IF NOT bOwnsFlow OR NOT bOwnsValve THEN` 即可回 Done。通過入口後可直接操作兩個設備。若允許部分持有，則須對仍持有的設備執行收尾。
3. **用具名階段表達命令順序。** 跨 scan 且有先後相依的命令，以 `CASE` 區分階段，例如 `StopFlow` 和 `CloseValve`。每個分支送出該階段的命令，依 Error → Done → Timeout 判斷結果。等待時回 Busy。若下一個命令應於下一個 scan 送出，更新階段後立即 `RETURN`。
4. **明定停機失敗後仍須執行的動作。** 以供液服務為例，停流 Error 或逾時要先告警，再進入關閥階段。用跨 scan 的旗標保留先前的失敗，讓 Stopping 即使在關閥成功後，仍會於資源釋放後要求 Abort。
5. **集中釋放資源。** 各階段負責復位自己的命令，例如在 `CloseValve` 分支呼叫 `M_Close(Execute := FALSE)`。成對持有的資源統一在 `END_CASE` 後釋放，再依 Stopping 或 Aborting 的規則處理結果。

### 驗收情境

確認正常完成、無效參數與資源占用、執行錯誤與逾時、截止 scan 收到 Done，以及 Clear、Reset 後再次 Start。另確認 Stopping 失敗時先 Release 再要求 Abort；外部 Abort 打斷 Stop 時能重新觸發並取得完整時限；Aborting 的 Stop 失敗時在 Release 當下回 Done。停止未確認或故障仍存在時，由 BaseUnit 拒絕後續不允許的動作。
