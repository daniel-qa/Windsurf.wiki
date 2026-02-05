**在 Agent 架構中，Workflow 指的是由 LLM 主導、以 Skill 為單位、在 runtime 動態決策與調度 Tool 的任務執行流程。**

```
LLM
 └─ 判斷：這是數據分析任務
     └─ 選擇「財務分析 Skill」
         ├─ 呼叫「資料查詢 Tool（SQL / API）」
         ├─ 呼叫「數值計算 Tool（Python）」
         └─ 回傳結構化結果
LLM
 └─ 解讀結果，產出說明與建議
```