```
mempalace mine C:\IES5\TEAMModelOS\TEAMModelOS\ --exclude "node_modules,bin,obj,.git,dist"
```

***

### Memplace 


**「init 建骨架，mine 才是讓系統真的活起來」**

***

* 一開始的手動分類 (Edit)

```
1. 建立「側翼」（Wings）與「房間」（Rooms）的導航標籤
主鍵效果： 你將 Azure 設為 Project，就等於在宮殿裡立了一根大柱子（Wing）。

強制關聯： 之後 AI 看到有關 Blob 或 Cosmos 的程式碼時，會自動把這些「資料列」與「Azure 這個主鍵」掛鉤。這確保了檢索時不會發生「張冠李戴」的情況。

2. 進行「資料清洗」（Data Cleaning）
剔除無用索引： 當你對 Microsoft 或 Debug 選擇 Skip 時，你是在告訴系統：「不要幫這些詞建立索引鍵」。

提升效能： 這樣可以避免 AI 的大腦被無意義的系統關鍵字塞滿，讓檢索回想率維持在 96.6% 的高水準。
```
***

如果你是在做「整理優化」

👉 幫它們加分層更重要，而不是刪除

例如：
```
Core Layer:
- Core

Compute Layer:
- Functions

Communication:
- Grpc

Data Layer:
- Blob
- Cosmos

Platform:
- Azure

Domain:
- Record
- Content
- Region
```

```
    WING: teammodelos
  (486 files found, rooms detected from folder structure)

    ROOM: bin
          Files from bin/
    ROOM: clientapp
          Files from ClientApp/
    ROOM: codex
          Files from codex/
    ROOM: backend
          Files from Controllers/
    ROOM: filter
          Files from Filter/
    ROOM: jsonfile
          Files from JsonFile/
    ROOM: lang
          Files from Lang/
    ROOM: lib
          Files from Lib/
    ROOM: loglang
          Files from LogLang/
    ROOM: obj
          Files from obj/
    ROOM: properties
          Files from Properties/
    ROOM: wwwroot
          Files from wwwroot/
    ROOM: frontend
          Files from Client/
    ROOM: general
          Files that don't fit other rooms
```

***

核心專案是 IES5，那麼在 MemPalace 的邏輯中，IES5 應該是最高層級的 Wing（側翼），而 Azure 的各項服務則適合歸類為 Rooms（房間） 或 Topics（主題）。

雖然 MemPalace 的掃描介面將它們初步列在 PROJECTS 候選名單中，但為了讓記憶結構更符合你的開發直覺，建議透過 [edit] 進行以下歸類：

**建議歸類方式**

在 **MemPalace** 中，你可以將這些服務視為 **「基礎設施主題」**，並掛載在 IES5 之下：

| 服務名稱                     | 建議歸類 (Type)        | 理由 |
|------------------------------|------------------------|------|
| IES5WING（核心專案）         | Project / Core         | 這是所有開發活動的主幹，包含注音字型開發與編輯器修改 |
| Azure                        | Domain / Platform      | 作為大分類，存放與雲端部署相關的通用記憶 |
| ROOM（主題房間）             | Category / Namespace   | 用來區分不同領域的知識空間 |
| Cosmos / Blob / Functions    | Room / Feature Space   | 這些是具體的技術實現，獨立空間可避免與其他領域（如 Vue2 前端）混淆 |


***

**快速入門**

```
# Mine content into the palace
mempalace mine ~/projects/myapp               # project files,(讓 MemPalace 掃描並學習專案原始碼，進行「程式碼挖掘」)   
mempalace mine ~/chats/ --mode convos         # conversation exports，(「繼承」如 ChatGPT、Claude 所累積的知識)

# Search
mempalace search "why did we switch to GraphQL"

# Load context for a new session
mempalace wake-up
```

***

* 1 .會專案建立一個專屬的記憶索引。

```
mempalace init C:\IES5\TEAMModelOS
```

* 2 .挖掘專案程式碼



```
# 讓 MemPalace 讀取你的前端程式碼
mempalace mine C:\IES5\TEAMModelOS\TEAMModelOS\ClientApp\src
``` 
```
# 如果也想記住後端邏輯
mempalace mine C:\IES5\TEAMModelOS\TEAMModelOS\Controllers
```

* 3 .整合 Windsurf MCP [#](https://docs.windsurf.com/windsurf/cascade/mcp)

在 Windsurf 的 MCP 設定中（mcp_config.json），加入：

C:\Users\daniel\\.codeium\windsurf\mcp_config.json

```
{
  "mcpServers": {
    "pencil": {
      "name": "pencil",
      "transport": "stdio",
      "command": "c:\\Users\\daniel\\.windsurf\\extensions\\highagency.pencildev-0.6.42-universal\\out\\mcp-server-windows-x64.exe",
      "args": [
        "--app",
        "windsurf"
      ],
      "env": {}
    }
  }
}
```
加入
```
{
  "mcpServers": {
    "mempalace": {
      "command": "C:\\Users\\daniel\\AppData\\Local\\Programs\\Python\\Python314\\python.exe",
      "args": ["-m", "mempalace.mcp_server"],
      "env": {
        "MEMPALACE_HOME": "C:\\mempalace"
      }
    }
  }
}
```
***

1 .**結構化關聯**： 它強迫 AI 把資訊分類到特定的「房間」。當 AI 進入「專案需求」這個房間時，它會同時看到「過去的決策」與「最新的更改」，從而理解事情的來龍去脈，而不是只看單詞的相似度。

2 .**極致壓縮（AAAK）**： 就像把一整本書濃縮成幾頁大綱。它能把數月的對話壓縮到極小，讓 AI 每次啟動時，只要讀取一點點 Token 就能掌握所有背景知識。


***

**1. 從「機率尋找」轉為「路徑導航」**

原本（向量檢索）： 像是在一個堆滿文件的黑漆漆倉庫裡，拿著手電筒找「長得像」的文件。AI 是靠機率計算這兩句話「看起來相關」。

MemPalace： 像是建立一個檔案目錄系統。它強制要求 AI 在存入記憶時，必須先決定這屬於哪個「側翼（Wing）」、哪個「房間（Room）」。當你要提取時，AI 是沿著「專案 A -> UI 決策 -> Vue 組件規範」這條路徑直接走進去，這確保了相關資訊會被同時提取。

**2. 強制維護「時間與空間」的連續性**

傳統的 RAG 很容易斷章取義，而 MemPalace 的空間結構強制保留了上下文：

空間鎖定： 即使你三個月前說的話和今天說的話用詞完全不同，只要它們被歸類在同一個「房間（Room）」，AI 在進入該房間時，就會強制看到這兩者之間的演進過程。

避免衝突： 這種結構讓 AI 能夠發現「原本想 A，後來改 B」的邏輯鏈，而不是隨機抓到 A 或 B。