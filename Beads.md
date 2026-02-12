* **Beads 和 傳統 Prompt**

| 機制    | 傳統 Prompt | Beads                   |
| ----- | --------- | ----------------------- |
| 記憶形式  | 一段文字      | 結構化狀態資料                 |
| 可被覆蓋  | 會，被新對話吃掉  | 不會，像 Git 一樣存在           |
| 可查詢   | 幾乎不行      | 可以問「現在 ready 的 task 是？」 |
| 可持續數週 | 很難        | 這就是設計目標                 |
| 本質    | Chat log  | Agent 的工作記憶庫            |


**Beads 做的事不是保存 prompt，而是把它「結晶化」**

它會把原本藏在 prompt 裡的這些東西抽出來：

任務是什麼（**task**）

子步驟有哪些（**subtasks**）

彼此依賴關係（**dependency graph**）

現在做到哪（**state**）

為什麼這樣做（**decision trace**）

然後存成像這樣的結構（概念上）：

```
beads/
 ├─ issue-123.json
 ├─ issue-124.json
 └─ graph.json
```
**這些是 資料，不是對話**。


如果你正在設計自己的 AI workflow，可以把它想成：

```
RAG：回答「知道什麼」

Beads：記住「做到哪」

LLM：負責「現在怎麼做」
```

**RAG 是 Retrieval-Augmented Generation（檢索增強生成）。**

一句話版本：

先去外部資料庫「查資料」，再把查到的內容交給 LLM 生成答案。

它的目的，是讓模型不要只靠自己訓練時學到的知識（那是固定的），
而是能 即時使用你的文件、系統資料、知識庫。

***

**Beads 解決的是：**

AI 在專案裡「做事不一致、不穩定、容易越界」的問題。

它不是讓模型變聰明。
它是讓模型變「可控」。


**具體來說，Beads 通常用來做什麼？**

1️⃣ 固定修改範圍

例如：

只允許修改 implementationPlan 區塊

禁止全檔重新排序

不得跨 namespace 修改

2️⃣ 固定命名規則

例如：

lowerCamelCase

不得重複

key 簡潔清楚

3️⃣ 固定 patch 產出格式

例如：

只能 unified diff

每行必須有逗號

不得重新格式化

4️⃣ 固定專案風格

例如：

不改 indentation

不改 lint 規則

不改 import 排序

Beads 和 Reasoning 的關係

```
Beads ≠ 推理引擎
Beads = 推理的邊界條件
```

它的角色是：

```
Prompt
+ Beads 規則
→ 模型推理（被限制）
→ 輸出
```

Beads 的作用是：

**把模型的自由推理空間「縮小」。**

***

**有持續語意累積的開發環境（Windsurf + Beads）**

* **增加語意 (semantics)**


方法待確認

***

1 . 新增資料夾

ClientApp（或 repo root） 建立一個人類可讀的資料夾

```
ClientApp/.ai/beads/i18n-insert-workflow.md
```
.ai/ 在 Windsurf 裡本來就不是單純的「一般資料夾」，它是被當成 AI 專用的語意資源入口（convention-based special directory）。

可以把它理解成一種「約定式資料夾（convention over configuration）」：

不是因為它叫 .ai 才神奇，
而是 Windsurf 寫死會去掃描這個位置，把裡面的內容當成 AI 可用知識來源。


2 . 寫成「知識描述」，不是命令（這點非常重要）

**請用「解釋現況」語氣，而不是寫成 rule**。

把下面內容放進去（可以直接用）：

```
# Bead：多語系字串新增流程（i18n Insert Workflow）

此 Bead 定義「新增翻譯字串時的固定行為」，與 namespace 無關。
Template 會提供 namespace，本 Bead 只負責如何安全插入。

---

## 必須遵守的行為

1️⃣ 只允許在指定 namespace 區塊內操作
不得搜尋整檔取代、不得跨區塊修改。

2️⃣ 新增前必須進行語意去重（Semantic Deduplication）
若已有語意相同的 key，必須重用，不得新增同義 key。
判斷依據為「功能語意」，不是字面是否完全相同。

3️⃣ key 命名必須遵守專案慣例：camelCase。

4️⃣ 僅允許插入，不得：
- 重新排序
- 重新格式化
- 修改既有字串
- 清理舊 key

5️⃣ 必須保持原始縮排、逗號、排列方式完全一致。

6️⃣ translation table 視為「追加式資料結構（append-only）」，
除非 Template 明確要求，否則禁止覆寫。

---

## 此 Bead 不關心

- namespace 名稱（由 Template 決定）
- 本次新增的內容（由 Template 提供）

本 Bead 只定義「如何做」，不定義「做什麼」。
```

***


```
Beads 是「結構化 issue 系統」，不是聊天紀錄器。

如果你想讓它真的成為專案大腦，需要：

明確建立 issue

或在 AGENTS.md 規範 feature 必須追蹤
```

***

* 在 Windsurf 中使用 beads

```
bd status

bd list
```
***

* **第一步：確認 Windsurf 是從正確資料夾開啟**

一定要用這種方式開：

Open Folder → 選擇：
```
C:\IESS\TEAMModelOS\TEAMModelOS\ClientApp
```

不要只開單一檔案。

原因：

```
Windsurf 會把「開啟的資料夾」當作 repo root
beads 會根據 git root 找 .beads
```

**第二步：確認 Windsurf 能看到 AGENTS.md**

你 bd init 時已建立：

```
ClientApp/AGENTS.md
```

這個檔案就是 agent 的 landing instruction。

在 Windsurf 中：

打開 AGENTS.md

確認內容存在

不用改（除非你要自訂行為）


**第三步：在 Windsurf 對話中觸發 beads**

現在可以在 chat 裡直接問，例如：

What is the architecture of this project?


或

Summarize the Vue structure of this repo.


Windsurf agent 會：

讀 repo 結構

查 beads index

建立記憶

回答

* **如何確認 beads 真的在運作？**

在終端機執行：

bd status


或

bd list


如果有 issue 被建立（例如 ClientApp-a3f2dd 這種），代表 agent 有寫入記憶。

***

一句話架構

```
Beads 是「repo 層級的本地記憶庫」
Windsurf 是「對話介面 + agent 執行環境」
```

兩者透過：

```
AGENTS.md  +  git repo  +  beads.db
```

串起來。


***

### .beads/ 全部本地化（gitignore）

實作步驟

1️⃣ 在專案 **.gitignore** 加上：

```
# AI local memory (Beads)
.beads/
```

.gitignore 作用範圍 = 它所在資料夾 + 子資料夾

**所以你要忽略哪裡的 .beads/，就把規則放在能覆蓋到那個位置的 .gitignore。**

2️⃣ **初始化 Beads（只存在本地）**

```
bd init
```
裡面應該至少有：**beads.db**

3️⃣ 確認不會被追蹤

```
git status
# 不會出現 .beads/
```

👉 這時 Beads = 本地 long-term memory

👉 remote repo 完全無感

👍 優點

0 風險

不影響任何人

最簡單

適合個人使用 Windsurf

⚠️ 代價

換機器 / 重新 clone → 記憶消失

無法共享 AI 決策

***

目標先對齊需求：

本地用 Beads / Windsurf 當 AI 長期記憶，但「完全不影響 remote repo」

也就是： 不 push .beads/  不讓 PR / CI / 同事看到

但本地依然有持久記憶

***

| Windsurf 需要 | Git + Beads 提供    |
| ----------- | ----------------- |
| 任務續跑        | persistent state  |
| 不重複規劃       | historical memory |
| 多代理協作       | mergeable memory  |
| 可審計         | diff / log        |
| 可回滾         | reset / revert    |

Git 對 Beads 來說，不是版本控制，而是「**時間 + 因果 + 決策**」的儲存引擎。
Beads 則是把 Git 從 code history，升級成 AI 的 **long-term memory graph**。
***

Beads 跟 Git 的實際關連結構

📁 專案裡的真實樣子
```
your-project/
├─ .beads/
│  ├─ issues.jsonl
│  ├─ index.sqlite
│  ├─ meta.json
│  └─ ...
├─ src/
├─ package.json
└─ .git/
```

關鍵是這句：

.beads/ 是 Git repo 的一部分

也就是說：

Bead = Git tracked file 中的一行資料

**記憶 = commit history**

**決策變更 = git diff**

***

* 安裝 beads
```
npm install -g @beads/bd
```
（安裝後 bd 也會是可執行命令）

安裝完後可以測試：

```
bd version
bd help
```
bd 是 CLI 工具本體；安裝完還需要在專案裡初始化才真正開始用：



```
bd init
```
這會建立 .beads/ 工作目錄。

如果安裝後出現 command not found，通常是 PATH 沒設好，把 Go bin 路徑加進去就 OK。




***

試試 Beads

* 1 .那就開一個新資料夾：

```
mkdir beads-playground
cd beads-playground
git init
```
為什麼一定要 git？
因為 Beads = Git-native 記憶系統，沒有 git 就沒有「長期記憶」。

* 2 .安裝 Beads（最重要的一步）

在 專案根目錄 執行：

打開「Git Bash」

不是 cmd，不是 PowerShell，是 Git Bash

再執行一次

curl -fsSL https://beads.dev/install.sh | bash

```
curl -fsSL https://beads.dev/install.sh | bash
```
3️⃣ 確認安裝成功（關鍵檢查點）

馬上執行：

```
bd status
```
***

* **AI 的記憶**

「Agent 一次只做一件事，做完就重開」

這一點非常反直覺，但非常正確。

傳統工程師會覺得：

「我腦袋還熱著，為什麼要關？」

但對 AI 來說：

**session ≠ 記憶**

**Beads 才是記憶**

所以這其實是：

用冷啟動換穩定性


Yegge 的隱含規則其實是：

只要你會對 AI 說「等一下再做」，那就該拆成 bead

**在 Windsurf 裡，把 AI 當「一次性 contractor」，把 Beads 當「唯一真實的專案記憶」。**


讀取目前 beads

用 bd ready 找一個可執行 issue

告訴我你要做哪一個，等我確認再開始

什麼時候「不該」用 Beads（很重要）

公平說一句，不是萬能：

❌ 5 分鐘就能試完的小 POC
❌ 純探索、亂玩 API 的時候
❌ 你只是想看模型能不能寫出某段 code

但只要是：

會跨 session

會改架構

你不想下週忘記

👉 一定值得 Beads