一、安裝 Windsurf IDE

下載安裝程式

前往官網：https://windsurf.dev/

點擊「Download for Windows」按鈕，下載最新版安裝檔（約 70 MB）。

執行安裝程式

雙擊下載好的 .exe 檔。

跟著安裝精靈一路點「Next」→「I Agree」→「Install」。

安裝完成後，勾選「Launch Windsurf IDE」並按「Finish」。

首次啟動與設定

第一次啟動會要求你登入／註冊帳號，推薦使用 GitHub 或 Google 快速登入。

登入後，可在「Settings → Theme」選擇你喜歡的配色（建議開個淺色主題，早晨寫碼不眩光😎）。

二、新增 Vue 3 專案（Hello World 範例）
Windsurf IDE 最強的就是「用自然語言」就能 scaffold 專案。下面示範兩種方法：一鍵命令與 手動建立，你可以擇一使用。

方法 A：自然語言一鍵 Scaffold
在 Windsurf 左下角，按下「🧠 AI Command」圖示（或按 Ctrl+Shift+P 呼出指令面板）。

輸入：

pgsql
複製
編輯
Create a new Vue 3 project with Vite and TypeScript, name it hello-vue3
按下 Enter。

AI 立刻幫你：

生成資料夾 hello-vue3

初始化 package.json、安裝 Vite、TypeScript、Vue 3 相關套件

建立預設的 src/main.ts、src/App.vue、index.html

等待終端機跑完安裝（約 30 秒），就完成專案 scaffold！

方法 B：手動透過終端機
如果你喜歡手動，也可以在 Windsurf 的內建終端機（Terminal）裡執行：

bash
複製
編輯
# 切換到你想放專案的資料夾
cd C:\Users\<你的使用者>\Projects

# 使用 Vite 建立 Vue3 + TS 專案
npm create vite@latest hello-vue3 -- --template vue-ts

# 進入專案資料夾
cd hello-vue3

# 安裝依賴
npm install
三、編輯 Hello World 程式
開啟專案

在 Windsurf 左側「Open Folder」選擇 hello-vue3。

修改 src/App.vue
用 <script setup> 語法改成最簡單的 Hello World：

vue
複製
編輯
<template>
  <div class="app-container">
    <h1>{{ message }}</h1>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const message = ref('Hello World from Vue 3 + Windsurf IDE! 🎉')
</script>

<style scoped>
.app-container {
  display: flex;
  height: 100vh;
  justify-content: center;
  align-items: center;
  font-family: sans-serif;
  background-color: #f0f0f0;
}
</style>
啟動開發伺服器

在 Windsurf 的終端機輸入：

bash
複製
編輯
npm run dev
看到類似 Local: http://localhost:5173/ 的訊息，就可以在瀏覽器開啟那個網址。

即時預覽

瀏覽器打開後，你應該會看到大大的「Hello World from Vue 3 + Windsurf IDE! 🎉」。

修改文字或樣式，瀏覽器會自動熱重載（Hot Reload），刷新馬上生效。

四、小結與後續建議
你已完成！
恭喜你：從零到一，一路用 Windsurf AI 幫手快速建立出 Vue 3 Hello World 專案！👏

接下來可以試試看

套入 Element Plus：在終端輸 npm install element-plus，再在 main.ts 引入全局樣式。

自然語言改程式：選取一段程式碼，按 Ctrl+Enter，輸入「把這段改成 Composition API 的寫法」。

AI 測試生成：在 src 資料夾選擇 App.vue，呼出 AI Command，輸入「Generate a basic unit test for this component」。