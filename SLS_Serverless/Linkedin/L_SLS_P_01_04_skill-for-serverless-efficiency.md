# 如果要評估 neeFactory 要不要 Serverless，AI Skill 應該怎麼做？

「使用 Serverless 和不使用 Serverless，哪一個比較有效率？」

這個問題看起來像是請 AI 選架構，其實至少包含四個不同問題：

- 系統現在怎麼運作？
- 工作負載會怎麼變化？
- 哪些元件適合按需執行？
- 資源、成本、延遲與維運的差異能不能被驗證？

所以，我會把它做成一個唯讀的 Architecture Resource Efficiency Assessment Skill，而不是一句「請推薦 Serverless」的 Prompt。

## Skill 的分析流程

```text
System Discovery
    ↓
Workload Characterization
    ↓
Current Baseline Model
    ↓
Serverless / Hybrid Alternative Model
    ↓
Scenario Simulation
    ↓
Benchmark and Validation
    ↓
Resource Efficiency Report
```

第一步不是看函式數量，而是收集證據：SRS、SDS、Source Code、Deployment Configuration、Database Schema、Runtime Logs、Resource Metrics、任務量與業務預測。

第二步要把陌生系統拆成不同工作負載，而不是把整個產品貼上一個架構標籤。

以 neeFactory 作為待分析的假設案例，文件生成可能是間歇性任務；Workflow 可能涉及長時間狀態；品質檢查可能是任務觸發；報告可能按日或按週執行；LLM 呼叫可能受網路等待與外部費用影響；本地模型則可能需要常駐 GPU。這些元件不應被同一個「Serverless 適不適合」答案掩蓋。

第三步才建立對照模型：

```text
固定配置的 VM / Container
vs.
按需執行的 Function / Managed Service
vs.
保留常駐核心、將間歇性工作 Serverless 化的 Hybrid
```

模型中至少要列出請求量、執行時間、記憶體、併發、冷啟動、資料庫、網路、LLM、儲存與觀測成本。

如果沒有 Runtime Metrics，AI 可以做條件式推估或情境模擬，但不能把推估寫成實際節省比例。

例如，每日 100 次、每次 60 秒、2 GB 的任務，和一個全天保持 2 GB 的固定執行個體相比，**配置時間**可能差很多。但這只是資源配置量的示意，不等於實際記憶體消耗，也不等於最終帳單；初始化、資料庫、網路、重試、併發與外部 AI 費用都可能改變結果。

## Skill 應該輸出什麼？

它不應該只輸出一個分數，而應該保留：

- 分析範圍與證據來源；
- 元件與工作負載分類；
- Current Baseline 與 Alternative Model；
- 每個模型的假設與不確定性；
- 資源、成本、效能、可靠性與維運的比較；
- 哪些結論只是靜態推論；
- 哪些結論已經由 Benchmark 支持；
- 建議採用、拒絕或分階段試驗的理由。

最重要的是，Skill 要允許回答：

> 目前資料不足，無法判斷。

對陌生系統而言，這不是失敗，而是比假裝精確更有價值的分析結果。

最後，Skill 的責任是建立可重查的比較證據，不是替團隊做不可逆的部署決策，也不是因為 Serverless 看起來現代，就把所有服務拆成函式。

真正成熟的答案可能是：文件處理採用按需執行、Workflow 保留可持續狀態、核心 API 使用 Container、資料庫維持現有模式，最後用實測資料決定下一步。

這種答案不會只寫「使用 Serverless」，但更接近工程上的真實選擇。
