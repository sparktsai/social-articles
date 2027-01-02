# Serverless：從按需運算到 AI 架構創造

## 系列定位

這是一個以 Serverless 為歷史案例的跨平台系列。

表面主題是 Serverless 的概念、歷史與適用情境；更深層的主題是：**一個工程問題如何被抽象成新的架構概念，並透過實作與驗證形成可重複使用的工程知識。**

Serverless 在這個系列中不是永遠正確的答案，也不是要求所有系統都採用的技術。它是一個觀察案例：當資源閒置、容量管理與維運責任成為問題時，工程師如何重新安排「需求」與「運算資源」的關係。

## 核心主張

1. Serverless 不是沒有 Server，而是把底層資源的配置、擴展與維護責任移交給平台。
2. Serverless 不是程式語言或通用語法；它涉及雲端運算概念、架構、部署模型與事件驅動的程式設計方式。
3. Serverless 主要處理資源供給、閒置容量、彈性擴展與基礎設施管理問題，不直接解決業務邏輯或程式碼複雜度。
4. FaaS 是 Serverless 的重要實現方式，但 Serverless 不等於 FaaS。
5. Serverless 的歷史不應簡化成單一人物的發明；應區分託管平台、概念命名、產品商業化與研究整理。
6. 對不懂技術的使用者而言，AI 架構協助至少包含架構最佳化、隱性需求發掘，以及向使用者解釋取捨。
7. AI 在沒有上下文時可能選擇 Serverless，但「提到 Serverless」不等於「完成工作負載分析」或取得使用者授權。
8. AI 架構選擇是在既有解空間內做判斷；AI 架構創造則需要問題發現、根因抽象、新概念、實作、驗證與泛化。
9. Low Code、No Code 與 AI 會降低實作門檻，但若 AI 尚未具備架構創造能力，人類仍須創造問題、抽象、規則與驗收標準。
10. 評估陌生系統是否適合 Serverless，必須區分靜態分析、條件式推估、情境模擬與同等條件實測。
11. 評估 Skill 應該保留證據、假設、不確定性與驗證計畫，不應只產生單一架構分數。

## Serverless 的問題模型

```text
資源閒置或供給與需求錯位
        ↓
應用程式生命週期與 Server 生命週期綁定
        ↓
運算需求可以獨立於 Server 持有
        ↓
事件、函式、託管 Runtime 與按需配置
        ↓
以成本、效能、可靠性與維運資料驗證
```

## 歷史敘事的保守版本

- 2008：Google App Engine 提供託管式應用平台。
- 2012：Ken Fromm 發表〈Why the Future of Software and Apps Is Serverless〉，成為早期公開使用這個詞的重要文章之一；不應據此宣稱他是唯一發明者。
- 2014：AWS 公開推出 Lambda，讓事件驅動的函式執行與按量使用模型進入主流雲端產品。
- 2017：Adzic 與 Chatley 發表 Serverless 的經濟與架構影響研究，討論早期採用案例與架構取捨。

這些是可引用的里程碑，不是完整且唯一的技術起源線。

## 文章結構

### Article 1：Serverless 概念與適用情境

Article 提供 Serverless 的共同入口：概念定位、問題背景、適用情境、歷史脈絡與架構取捨。它不承擔後續 AI 議題的討論。

### Article 2：歷史與適用情境

說明 Serverless 從資源閒置、容量規劃與維運責任等問題形成，並區分適合與不適合的工作負載。

### Article 3：AI 是否會主動選擇 Serverless

從不懂技術的使用者出發，討論 AI 是否能最佳化合適架構、發掘隱性需求，以及用使用者能理解的方式解釋 Serverless 的取捨。

### Article 4：AI 是否能創造架構

從 AI-Assisted Architecture Design 與 AI-Driven Architecture Innovation 的差異出發，延伸到 Low Code、No Code，以及人類不逐行 Review Code 時仍如何創造、判斷與驗收軟體。

### Article 5：Serverless 效益評估 Skill

把陌生系統分析轉成 System Discovery、Workload Characterization、Baseline、Alternative、Simulation、Benchmark 與 Report 的唯讀流程。neeFactory 僅作為假設案例，不代表已完成實測。

### Medium 系列範圍

Medium 版本重建為四篇可獨立閱讀的英文 story，補充因果、機制、限制與來源：

1. Serverless 的概念與架構組成；
2. Serverless 的歷史、沿革，以及它如何解決閒置容量與基礎設施責任問題；
3. 使用 AI GenCode 時，AI 是否可能自動選擇 Serverless 架構；
4. 在 Low Code、No Code 且人們不再逐行 Review Code 或 Design Architecture 的世界，AI 是否能自動創造適合需求的概念架構。

Medium 系列目前不包含 Article 5 的 Serverless 效益評估 Skill；該篇保留給 Skill 完成後的專題導讀。

## 評估 Skill 的邊界

Skill 可以：

- 讀取系統文件、程式碼、部署設定與可用指標；
- 識別元件、工作負載、狀態與執行生命週期；
- 建立 Server、Container、Serverless 與 Hybrid 的比較模型；
- 進行情境模擬與條件式資源推估；
- 產生 Benchmark 計畫與 Evidence-based Report；
- 清楚標示 `fact`、`inference`、`assumption` 與 `uncertain`。

Skill 不應：

- 只因 Serverless 流行就推薦採用；
- 把靜態讀碼結果當成實際成本；
- 忽略資料庫、LLM、GPU、網路與觀測成本；
- 在證據不足時產生精確節省比例；
- 直接修改陌生系統或執行不可逆部署。

## 參考資料

- [AWS: What is Serverless Computing?](https://aws.amazon.com/what-is/serverless-computing/)
- [AWS: Introducing AWS Lambda](https://aws.amazon.com/jp/about-aws/whats-new/2014/11/13/introducing-aws-lambda/)
- [Google Cloud Platform: Google App Engine launched in 2008](https://cloud.google.com/blog/products/gcp/google-cloud-platform-your-next-home-in-the-cloud/)
- [Ken Fromm: Why The Future Of Software And Apps Is Serverless](https://medium.com/a-cloud-guru/why-the-future-of-software-and-apps-is-serverless-reprinted-from-10-15-2012-b92ea572b2ef)
- [Adzic and Chatley: Serverless Computing: Economic and Architectural Impact](https://doi.org/10.1145/3106237.3117767)
