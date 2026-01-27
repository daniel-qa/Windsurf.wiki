關於「AI 讀本」或「讓 AI 讀的文件格式」，目前並沒有一個像 W3C 那樣唯一的官方網站，而是由幾家巨頭各領風騷，形成了三個主要的「事實標準」（De-facto Standards）。

如果你想看「官方文檔」，這三個是目前最權威的來源：

1. LLMS.txt (由 Answer.ai 領頭推動)
這是目前最接近「標準官網」的嘗試。它的理念是：既然網站有 robots.txt，那也應該有一個 llms.txt 給 AI 讀。

官網/說明文件： [llms.txt 提案 (llmstxt.org)](https://llmstxt.org/)

核心邏輯： 提供一個簡短、純文字的 Markdown 檔案，彙整整個專案最核心的規則與 API，放在 /llms.txt 路徑下。

現狀： 非常多開源庫（如 FastHTML）已經開始採用。

2. Anthropic 的 Agent Skills Format
這就是你文章提到的第二條主線，它是目前針對「行為規範」最嚴謹的格式。

官網/說明文件： [Anthropic Developer Docs - Model Context Protocol (MCP)](https://modelcontextprotocol.io/)

核心邏輯： 雖然 MCP 比較偏向協議，但其中的 Custom Instructions 和 Skill Definitions 規範了 AI 應該如何讀取外部資產。

格式： 通常包含 Metadata、Context、Instructions 三層結構。

3. Vercel 的 agent-skills 工具規範
Vercel 正在推動將 AI 讀本「資產化」的工程標準。

官網/說明文件： [Vercel SDK Docs - AI Agentic Workflows](https://sdk.vercel.ai/docs/foundations/agents)

核心邏輯： 它定義了 SKILL.md 應該包含什麼內容，並提供 CLI 工具（npx agent-skills add）來安裝這些讀本。

總結來說，為什麼沒有一個統一官網？
因為大家還在「爭奪定義權」。

Google (Antigravity) 想要的是一種二進位或高度壓縮的格式，直接塞進模型上下文。

Vercel/Anthropic 想要的是人類可讀、版本化的 Markdown。

如果你現在要「跟隨標準」
我建議你參考 llms.txt 的簡潔度，加上 Anthropic SKILL.md 的結構。

為什麼？ 因為 llms.txt 解決了「AI 如何找到這份文件」，而 SKILL.md 解決了「AI 讀完後如何行動」。

這兩者的結合，就是你這週觀察到的「Skills 變成可維護工程資產」的最前線。