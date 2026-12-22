# Serverless 不是沒有 Server：它是一次資源生命週期的重新設計

Serverless 最容易被誤解的地方，是它的名字。

它不是「沒有 Server」。

所有程式仍然需要運算、記憶體、網路與儲存。改變的是：這些底層資源不再由產品團隊直接長期持有與維護，而是交給雲端平台依需求配置、擴展與管理。

所以 Serverless 不是程式語言，也不是某種特殊語法。它是一種雲端運算概念、架構選擇與部署模型。

## 它解決的是什麼問題？

傳統 Server-based 架構常把兩件事綁在一起：

```text
應用程式要存在
=
Server 必須持續被持有
```

但很多工作並不是持續發生的。

Webhook 只在事件到達時執行。

檔案轉換只在檔案上傳後執行。

排程任務只在特定時間執行。

流量尖峰也不會平均分布在每一秒。

Serverless 重新安排這個關係：事件發生時才配置執行資源，事件完成後由平台管理後續生命週期。

它因此減少部分容量規劃與基礎設施維運工作，也讓「實際使用多少」更直接地影響資源分配與計費。

## 它不是所有情況的答案

Serverless 值得評估的工作，通常是：

- 間歇性或波動性負載；
- 事件驅動、可以拆成清楚執行單元；
- 團隊不想自行管理 OS、Runtime 與容量；
- 產品仍在探索，尚未知道穩定負載。

長時間執行、持續高負載、極低延遲、需要常駐記憶體或特殊 GPU 的工作，可能更適合 VM、Container 或 Hybrid。

Serverless 還會帶來 Cold Start、Timeout、Concurrency、State、Observability 與成本預測等新問題。

## 它從哪裡來？

Serverless 沒有單一人物可以代表完整的發明歷史。

Google App Engine 在 2008 年提供託管式應用平台；Ken Fromm 在 2012 年公開討論「serverless」；AWS Lambda 在 2014 年把事件觸發的函式執行帶進主流雲端產品；後續研究開始系統性討論它的經濟與架構影響。

真正重要的不是誰先命名，而是這條工程路徑：

```text
觀察資源閒置
→ 找到需求與 Server 生命週期的錯位
→ 提出按需配置的抽象
→ 形成事件、函式與託管 Runtime
→ 用成本、效能與可靠性驗證
```

這也是 AI 時代值得研究的地方。

AI 不只是要選擇 Server、Container 或 Serverless。

更深的問題是：未來 AI 能不能從新的工程問題出發，創造一個我們還沒有名字的抽象，將它實作、驗證，最後變成可以被其他人使用的架構知識？

這個系列會從 Serverless 的概念、歷史、AI 的架構選擇、架構創造，以及 neeFactory 的資源效益評估 Skill，逐步展開。

參考：

- [AWS: What is Serverless Computing?](https://aws.amazon.com/what-is/serverless-computing/)
- [AWS Lambda 發布公告](https://aws.amazon.com/jp/about-aws/whats-new/2014/11/13/introducing-aws-lambda/)
- [Serverless Computing: Economic and Architectural Impact](https://doi.org/10.1145/3106237.3117767)
