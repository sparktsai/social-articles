# Serverless 的歷史，不是從 Lambda 開始

Lambda 是產品里程碑，不是問題的起點。

問題早就在：

> 為什麼沒有請求時，計算資源仍然要被持有？

傳統架構把 Application 與 Server 綁在一起。

為了高峰預留容量，平常可能閒置。

為了持續可用，團隊要管理 OS、Runtime、Patch、擴展與監控。

Serverless 的核心抽象是：

```text
Application 的生命週期
不必等於
Server 的持有生命週期
```

Google App Engine 於 2008 年推出託管式應用平台；Ken Fromm 在 2012 年的文章讓 Serverless 成為早期公開討論的概念；AWS Lambda 在 2014 年把事件驅動函式執行帶入主流雲端。

它適合 Webhook、檔案轉換、排程、訊息處理、IoT 與流量波動大的 API。

它不保證適合長時間執行、持續高負載、極低延遲或需要常駐 GPU 的工作。

Serverless 不是「比較現代的 Server」。

它是在重新安排：

```text
資源何時配置？
誰負責維護？
成本依什麼計算？
```

歷史的重點，不是名詞，而是從資源錯位中產生新抽象的過程。
