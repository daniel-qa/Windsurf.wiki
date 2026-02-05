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

這個 Workflow 是：

❌ 不是寫死的 BPMN

❌ 不是固定 DAG

✅ 由 LLM 動態決策路徑

所以它屬於：

**LLM-driven Adaptive Workflow**

* p.s

正如克勞德所說，「沒人會來取代 grep。」