# Serverless 不是沒有 Server：從按需運算到 AI 時代的架構選擇

很多人第一次聽到 Serverless，會先問：

**既然沒有 Server，程式到底跑在哪裡？**

答案是：Server 並沒有消失。

消失的是開發團隊對底層 Server 的直接管理責任。

Serverless 不是程式語言，也不是某種只能由特定語言使用的語法。它比較接近一組雲端運算概念、架構選擇與部署模型：由平台負責配置、擴展、修補與管理執行環境，開發者把注意力放在應用程式的行為、事件、資料與服務邊界。

## Serverless 到底改變了什麼？

傳統的 Server-based 應用程式，通常需要先決定：

- 要租用多少台主機；
- CPU、記憶體與磁碟要配置多少；
- 如何處理流量高峰；
- 如何在低流量時避免資源閒置；
- 如何進行 OS、Runtime、Patch、監控與容量管理。

這種模式沒有錯。它適合長時間運行、負載穩定、需要高度控制，或必須在特定環境中維持常駐資源的系統。

但它也有一個結構性問題：**資源的生命週期，經常被綁定在應用程式的生命週期上。**

即使沒有請求，常駐的 Server 仍可能持續占用容量。流量突然增加時，團隊又必須提前規劃擴充，或承受擴展速度跟不上需求的風險。

Serverless 將這個關係重新安排：

```text
預先持有計算資源
        ↓
需求發生時才配置執行資源
```

常見的 Serverless 架構會以事件、請求或排程觸發函式，再由平台依照需求啟動執行環境。這讓系統可以把部分成本從「持有多久」轉向「實際使用多少」，也把部分維運責任轉移給平台。

## Serverless 不是 FaaS 的同義詞

Function as a Service 是 Serverless 的重要實現方式，但兩者不完全相同。

Serverless 也可以包含由平台管理的 API、儲存、訊息、資料庫、工作流程與容器執行環境。FaaS 強調的是函式執行；Serverless 更廣泛地描述「由平台管理基礎設施，並依需求提供服務能力」的架構與營運方式。

因此，Serverless 不會要求所有程式都使用同一種語言，也沒有一套通用的 Serverless 語法。Python、JavaScript、Java 或其他 Runtime 都可能被平台支援；平台與函式之間真正需要遵守的是 Handler、Event、Permission、Timeout 等介面契約。

## 它適合哪些情境？

Serverless 特別適合：

- 流量不穩定或具有尖峰的 API；
- Webhook、事件處理與訊息消費；
- 排程任務與批次處理；
- 檔案上傳後的轉換、縮圖或抽取；
- IoT 事件與資料管線；
- 產品早期需要快速驗證、但尚未知道穩定負載的服務；
- 可以被清楚拆成獨立觸發與執行單元的工作。

它不會自動適合所有系統。

長時間執行、持續高負載、極度敏感的低延遲交易、需要常駐記憶體或特殊硬體的工作，可能更適合 VM、Container、專用叢集，或 Hybrid Architecture。即使採用 Serverless，也仍然要處理 Cold Start、Timeout、Concurrency、State、Observability、成本預測與 Vendor Lock-in。

真正的問題不是：

> Serverless 比 Server 好嗎？

而是：

> 這個工作負載，是否值得把資源配置與基礎設施管理責任交給平台？

## Serverless 的歷史，值得用來理解 AI

Serverless 並不是某一位提出者突然發明的完整理論。它是多個技術方向逐步匯聚的結果：更高層的託管平台、虛擬化、雲端運算、事件驅動，以及對資源閒置與維運成本的重新思考。

幾個較穩妥的里程碑是：Google App Engine 於 2008 年推出託管式應用平台；Ken Fromm 在 2012 年發表〈Why the Future of Software and Apps Is Serverless〉，成為早期公開使用這個詞的重要文章；AWS Lambda 在 2014 年公開推出，讓事件驅動的函式執行成為主流雲端產品；2017 年的研究則開始系統性討論 Serverless 的經濟與架構影響。

這段歷史真正重要的地方，不只是年份，而是它呈現了一條工程路徑：

```text
觀察資源閒置與管理成本
        ↓
辨識「運算需求」與「Server 持有」不必綁在一起
        ↓
抽象出按需配置的概念
        ↓
形成事件、函式、託管 Runtime 與服務組合
        ↓
透過產品、部署與成本資料驗證
```

這也是我想把 Serverless 放進 AI 系列討論的原因。

## AI 會主動選擇 Serverless 嗎？

如果只給 AI 一句「請建立一個 API」，它不一定會選 Serverless。

AI 通常會根據已知的 Prompt、Context、工具、平台限制與常見範例，產生一個看起來合理的架構。它可能選擇 Container、Monolith、Managed Service、Serverless，或把多種方式混合使用。

如果沒有提供流量型態、延遲要求、執行時間、資料狀態、部署環境與成本目標，AI 沒有足夠證據判斷 Serverless 是否適合。它選擇某個架構，可能只是因為該架構在訓練資料或既有範例中很常見，而不是因為它完成了工作負載分析。

所以，要求 AI 做架構選擇時，問題不應該只有：

> 請使用 Serverless。

也不應該只有：

> 請自行選擇最佳架構。

更有價值的要求是：

```text
請先描述工作負載與限制，
比較 Server、Container、Serverless 與 Hybrid，
列出假設、證據缺口、資源模型與驗證計畫，
最後才提出架構建議。
```

## AI 能不能像 Serverless 一樣創造新架構？

這是比「AI 會不會選 Serverless」更深一層的問題。

選擇既有架構，是在已知解空間中做判斷；創造新架構，則要先發現某個反覆出現但尚未被充分抽象的問題，提出新的概念邊界，再把它實作並驗證。

我們可以先用四個層次描述：

1. 人類提出問題，AI 使用既有架構解決；
2. 人類提出問題，AI 組合或創造新的架構；
3. AI 從資料與運行現象中發現問題，再提出架構；
4. AI 發現問題、創造概念、實作、驗證，並將結果泛化成可重複使用的工程知識。

現在的 AI 已能在前兩個層次展現很強的能力，也能協助第三個層次的探索。但不能只因為它產生了一個新名稱或一組不同的元件，就宣稱它創造了新的架構概念。

真正的架構創造至少需要回答：

- 它解決的問題是否真實且可重複出現？
- 新概念是否比既有概念提供更好的解釋或操作方式？
- 架構是否能被實作，而不只是漂亮的圖？
- 在相同條件下，是否能以證據改善成本、可靠性、效能或變更能力？
- 其他團隊能否理解、重現與批判它？

## 這個系列接下來會談什麼？

接下來的 Post 會從四個方向展開：

- Serverless 的歷史，以及它解決的資源與維運問題；
- 沒有明確指定時，AI 是否會主動採用 Serverless；
- AI 是否可能由問題出發，創造新的概念架構並完成實作；
- 如何製作一個 Skill，讓 AI 評估陌生系統在使用與未使用 Serverless 時的資源效益。

最後一點尤其重要。

一個好的 Skill 不應該只回答「要不要 Serverless」，而應該把系統理解、工作負載建模、替代架構比較、情境模擬、實測驗證與證據缺口保留下來。

Serverless 的價值不在於它永遠是答案，而在於它示範了一種工程思考：**先找到資源與需求之間的錯位，再創造能重新安排兩者關係的抽象。**

也許 AI 時代真正值得觀察的，不是 AI 會不會使用 Serverless，而是它未來能不能從新的工程問題中，提出下一個我們還沒有名字的概念。

## 參考資料

- [AWS: What is Serverless Computing?](https://aws.amazon.com/what-is/serverless-computing/)
- [AWS: Introducing AWS Lambda](https://aws.amazon.com/jp/about-aws/whats-new/2014/11/13/introducing-aws-lambda/)
- [Google Cloud: Google App Engine launched in 2008](https://cloud.google.com/blog/products/gcp/google-cloud-platform-your-next-home-in-the-cloud/)
- [Ken Fromm: Why The Future Of Software And Apps Is Serverless](https://medium.com/a-cloud-guru/why-the-future-of-software-and-apps-is-serverless-reprinted-from-10-15-2012-b92ea572b2ef)
- [Adzic and Chatley: Serverless Computing: Economic and Architectural Impact](https://doi.org/10.1145/3106237.3117767)
