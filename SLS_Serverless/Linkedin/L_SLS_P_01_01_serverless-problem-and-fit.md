# Serverless 的歷史，不是從 Lambda 開始

很多 Serverless 介紹，會直接從 AWS Lambda 開始。

但 Lambda 比較像是把一條長期累積的工程問題，做成了容易使用的產品。

Serverless 真正要處理的問題，是：

> 為什麼應用程式沒有請求時，計算資源仍然要被持有？

傳統架構把 Application 與 Server 綁在一起。

要讓服務隨時可用，就要預先配置主機、Runtime、容量與網路。流量上升時擴充，流量下降時縮減。對穩定負載而言，這很合理；對間歇性、不可預測或具有尖峰的工作，卻容易出現兩種浪費：

- 平常為了高峰而閒置資源；
- 高峰來臨時，擴充速度追不上需求。

Serverless 的抽象是：

```text
Application 不必等同於常駐 Server
運算資源可以在事件發生時才配置
```

這條路徑並不是 2014 年才出現。

Google App Engine 在 2008 年提供託管式應用平台；Ken Fromm 在 2012 年的文章讓 Serverless 成為公開討論的概念；AWS Lambda 在 2014 年把事件觸發、函式執行與按量計費帶進主流雲端產品。

因此，Serverless 沒有單一「發明者」可以完整代表它的歷史。它是從託管平台、雲端運算、事件驅動與資源效率等方向逐步形成的架構語言。

## 它適合什麼？

適合的工作通常有幾個特徵：

- 請求或事件不是持續發生；
- 工作可以被切成清楚的執行單元；
- 平台可以處理擴展與隔離；
- 團隊更想管理業務行為，而不是管理 OS 與容量；
- 使用量和成本之間需要更直接的關係。

Webhook、檔案處理、排程任務、訊息消費、IoT 事件與流量變動大的 API，通常值得評估 Serverless。

但「Serverless」不是「永遠比較便宜」。長時間執行、穩定高負載、嚴格低延遲、需要常駐記憶體，或依賴特殊 GPU 的工作，可能更適合 Container、VM 或 Hybrid Architecture。

真正的架構問題不是比較名詞，而是比較工作負載：

```text
固定配置的資源
vs.
依需求啟動的資源
```

這也是為什麼 Serverless 的歷史值得放進 AI 討論。它不是一個漂亮的新名詞，而是由一個資源問題開始，最後形成新的抽象、架構與產品。

相關參考：[AWS Lambda 發布公告](https://aws.amazon.com/jp/about-aws/whats-new/2014/11/13/introducing-aws-lambda/)、[Serverless Computing: Economic and Architectural Impact](https://doi.org/10.1145/3106237.3117767)。
