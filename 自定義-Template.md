* 設定 value 規則
```
請在檔案 zh-CN.js 中做「局部修改」：只修改 patch 區塊。


【定位錨點】
找到完整匹配的行：
        implementationPlan:
若找不到，立即停止並回報「找不到錨點」。


【插入位置】
僅在 implementationPlan 正下方插入新的 key-value 對
保持原縮排 8 空格和逗號
不改動上方任何內容


【翻譯內容】
{{input}}


【Key 命名規則】
- lowerCamelCase
- 短且語意清楚
- 不與現有 key 重複
- value重覆則不新增


【輸出格式】
- unified diff patch
- 每個 key-value 都加逗號
- 不重新排序或格式化
- 只修改 patch 區塊
```

* Template Ex
```
請在檔案 zh-TW.js 中做「局部修改」：只修改 patch 區塊。


【定位錨點】
找到完整匹配的行：
        implementationPlan:
若找不到，立即停止並回報「找不到錨點」。


【插入位置】
僅在 implementationPlan 正下方插入新的 key-value 對
保持原縮排 8 空格和逗號
不改動上方任何內容


【翻譯內容】
{{input}}


【Key 命名規則】
- lowerCamelCase
- 短且語意清楚
- 不與現有 key 重複


【輸出格式】
- unified diff patch
- 每個 key-value 都加逗號
- 不重新排序或格式化
- 只修改 syllabus 區塊
```

***

* 1 .建立 template

例如你叫它 **i18nSyllabus.md**，內容就是你固定 prompt：

```
請在檔案 zh-TW.js 中做「局部修改」：只修改 syllabus 區塊。

【定位錨點】
找到以下完整匹配的行（必須完全匹配，包括縮排、冒號及後續逗號）：
        schoolCreatedCurriculum:
⚠️ 若找不到此錨點，立即停止並回報「找不到錨點」。

【插入位置】
- 僅在 schoolCreatedCurriculum 這行的正下方插入新的 key-value 對
- 不得插入到其他位置或其他物件層級
- 不得修改該行或上方任何內容

【翻譯內容】
{{input}}




【Key 命名規則】
- lowerCamelCase
- 語意清楚、簡短（<= 24 字元）
- 不包含 "syllabus" 等模組名
- 不得與現有 key 重複

【輸出格式】
- 只輸出 unified diff patch（git diff 格式）
- 保持原有縮排（8 空格）和逗號風格
- 最小變更原則，不改上方內容
- 每個 key-value 行都必須加逗號

【禁止事項】
- 不得修改 syllabus 區塊以外的內容
- 不得重新格式化或排序
- 不得更動既有 key/value
- 不得在 diff 中包含上方或其他區塊的行
```

* 2 .呼叫 template

假設 template 名叫 insertSyllabus，你只要在 Windsurf 裡打：

```
/insertSyllabus
取得分享狀態失敗
載入學科資料失敗
載入分享課綱一覽失敗
...
```

\ 後面接翻譯文字，每一行就是要插入的翻譯

Windsurf 會自動生成 diff patch

不需要每次重打 prompt

可以重複使用，方便新人或多任務

***

template 會放在專案目錄下的 .windsurf 的 workflows 資料夾中

```
\.windsurf\workflows
```