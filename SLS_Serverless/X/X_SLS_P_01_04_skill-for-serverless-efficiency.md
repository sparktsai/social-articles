# 用 Skill 評估 neeFactory 要不要 Serverless

「使用與未使用 Serverless，哪一個資源效益比較好？」

這不是一句 Prompt 能可靠回答的問題。

AI Skill 應該先做：

```text
System Discovery
→ Workload Characterization
→ Current Baseline
→ Serverless / Hybrid Alternative
→ Scenario Simulation
→ Benchmark
→ Evidence-based Report
```

對陌生系統，AI 至少要讀取：

- 需求與架構文件；
- Source Code 與部署設定；
- 資料庫與狀態邊界；
- Runtime Logs 與 Resource Metrics；
- 任務量、執行時間、併發與業務預測。

以 neeFactory 作為假設案例，文件生成可能是間歇性工作，Workflow 可能是長時間狀態任務，品質驗證可能是事件觸發，LLM 呼叫涉及網路等待與外部費用，本地模型可能需要常駐 GPU。

這些元件不應被一個「Serverless 適合／不適合」標籤覆蓋。

Skill 應該比較：

```text
固定 VM / Container
vs.
按需 Function / Managed Service
vs.
保留常駐核心的 Hybrid
```

如果只有程式碼，AI 可以做條件式推估；沒有監控與實測，就不能把推估寫成實際節省比例。

最好的輸出不一定是「採用 Serverless」。

可能是：文件處理按需執行、Workflow 保留狀態、核心 API 使用 Container，並用 Benchmark 決定下一步。

Skill 的價值，是讓架構選擇留下證據、假設與不確定性。
