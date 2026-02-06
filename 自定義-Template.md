* 1 .建立 template

例如你叫它 **i18nSyllabus.md**，內容就是你固定 prompt：

```
請在檔案 zh-TW.js 中做「局部修改」：只修改 syllabus 區塊。


【定位錨點】
找到完整匹配的行：
        schoolCreatedCurriculum:
若找不到，立即停止並回報「找不到錨點」。


【插入位置】
僅在 schoolCreatedCurriculum 正下方插入新的 key-value 對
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