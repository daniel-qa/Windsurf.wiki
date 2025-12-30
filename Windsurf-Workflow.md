[#](https://docs.windsurf.com/zh/windsurf/cascade/workflows?utm_source=chatgpt.com)



要执行工作流，用户只需在 Cascade 中使用 **/[workflow-name]** 命令调用它。

你可以在一个工作流内调用其他工作流！

例如，/workflow-1 可以包含诸如“调用 /workflow-2”和“调用 /workflow-3”的指令。


 * **如何创建 Workflow**

要开始使用 Workflows，点击 Cascade 右上角侧边菜单中的 Customizations 图标，然后进入 Workflows 面板。在这里，你可以点击 **+ Workflow** 按钮来创建新的 Workflow。
Workflows 会以 **markdown 文件的形式保存在 .windsurf/workflows/ 目录下**，包含标题、描述，以及一系列供 Cascade 执行的具体步骤与指令。