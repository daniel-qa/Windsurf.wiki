| 放哪        | 放什麼                      |
| --------- | ------------------------ |
| Rules     | 技術規範、風格、框架、命名            |
| Workflows | DDD、測試碼、Code Review、文件流程 |
| Memories  | 專案背景、技術棧、長期偏好            |



* **Memory 的用途是：**

```
幫 AI 建立穩定世界觀

幫 AI 理解你的專案語意模型

幫 AI 在未來對話中快速定位
```

但不是：

```
高頻查詢結構

即時推理資料來源

精準 schema reference
```

| 層級          | 適不適合 |
| ----------- | ---- |
| 欄位完整 schema | ❌    |
| JSON 範例     | ❌    |
| DDD 語意角色    | ✅    |
| 聚合關係        | ✅    |
| 模組責任        | ✅    |
| 名詞對應        | ✅    |


最佳實戰建議（你這份資料）

你可以在 Windsurf Memory 存成：

```
專案包含 Volume、VolumeShare、School 三個核心 Aggregate
Volume 為冊別實體，隸屬於 School
VolumeShare 負責跨校課綱分享與 mapping
School 為分享節點，period 為學段聚合
```

然後在對話時：

👉 真正推理 → 貼 schema

👉 長期理解 → Memory