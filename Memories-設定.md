| 放哪        | 放什麼                      |
| --------- | ------------------------ |
| Rules     | 技術規範、風格、框架、命名            |
| Workflows | DDD、測試碼、Code Review、文件流程 |
| Memories  | 專案背景、技術棧、長期偏好            |

**必須是有角色和從屬關係的描敘**

一句工程級結論：

***Windsurf Memory 必須是「有角色、有責任、有從屬關係」的語意描述，而不是純資料結構。***

AI 的內部推理不是靠欄位，而是靠：

```
角色（Role / Responsibility）

關係（Ownership / Dependency）

邊界（Boundary / Context）

流向（Flow）
```

如果只存：

```
{ id, name, gradeId, semesterId }
```


AI 只能知道：

這是一個物件

但如果存：

```
Volume 是隸屬於 School 的冊別聚合實體，用於課綱與分享流程
```

AI 才知道：

**這是誰的東西、負責什麼、在哪個世界**

***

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