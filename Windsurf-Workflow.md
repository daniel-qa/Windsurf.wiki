[#](https://docs.windsurf.com/zh/windsurf/cascade/workflows?utm_source=chatgpt.com)

workflow 有分公開和專案用
```
 C:\Users\daniel\.codeium\windsurf\global_workflows\test-new-change.md
 C:\IES5\TEAMModelOS\TEAMModelOS\.windsurf\workflows\my-workflow.md
```

**Windsurf 的 Workflow 本質上就是「把一組 prompt / 步驟文字化、結構化」，存成 Markdown 文件，然後 Cascade 幫你「按順序執行」這些步驟。**

可以想像成：


* **Prompt = 單個任務**

例如「幫我改成標準格式、檢查語法、生成 commit message」。

* **Workflow = 任務清單**

把多個 prompt 串起來，按順序跑，像自動化腳本，但全是文字描述而非程式碼。


執行方式

在 Cascade 輸入 **/workflowName** → Windsurf 就**讀 Markdown 裡每一行 prompt → 逐一執行 → 產生結果**。

✨ 好處是：

不需要每次都手打 prompt

可以分享給團隊

可版本控制（存在 repo 裡）

可跨 workflow 呼叫，像小模組化

所以，Workflow 就像 「文字化的自動化任務腳本」，而不是一個程式碼工具。



要执行工作流，用户只需在 Cascade 中使用 **/[workflow-name]** 命令调用它。

你可以在一个工作流内调用其他工作流！

例如，/workflow-1 可以包含诸如“调用 /workflow-2”和“调用 /workflow-3”的指令。


 * **如何创建 Workflow**

要开始使用 Workflows，点击 Cascade 右上角侧边菜单中的 Customizations 图标，然后进入 Workflows 面板。在这里，你可以点击 **+ Workflow** 按钮来创建新的 Workflow。
Workflows 会以 **markdown 文件的形式保存在 .windsurf/workflows/ 目录下**，包含标题、描述，以及一系列供 Cascade 执行的具体步骤与指令。