# Skill 目錄

> A searchable, offline catalog of your installed Claude Code skills. Scans
> `~/.claude/skills` and the plugin cache, merges in MCP-provided skills that
> never touch disk, and emits a single self-contained HTML page you can search
> by *what you want to do* instead of by skill name. Interface is Traditional
> Chinese.

裝到一百多個 skill 之後，Claude Code 本身只給你一種找法：在 session 裡打 `/`
然後往下捲。名字記得住的還好，記不住的等於不存在。

這支工具掃描本機，產出一個可離線開啟的搜尋頁：輸入「動畫」「寄信」「重構」
這種**你想做的事**，而不是 skill 叫什麼名字。

```bash
node scan.js        # 掃描，產出 skills.json
# 然後用瀏覽器打開 index.html
```

沒有相依套件，不需要 `npm install`。

## 為什麼需要另外掃

有一類 skill 是**掃磁碟看不到的**。MCP server 提供的 skill 只存在於連線期間的
session 裡，硬碟上沒有對應檔案——任何純掃資料夾的工具都會漏掉它們，而它們
往往佔了不小的比例（本機實測：138 個本機 skill、83 個 plugin skill，另外 105 個
只存在於 MCP）。

`mcp-skills.js` 就是為此存在的手動清單。這不優雅，但目前沒有可程式化查詢的
介面，漏掉三分之一的 skill 比維護一份清單更糟。

## 分類是怎麼決定的

`scan.js` 用「前綴優先、關鍵字次之、先命中先贏」的順序分類。順序本身是設計的
一部分：`plan`、`workflow` 這兩個詞幾乎出現在每一個行銷類 skill 的描述裡，
所以泛用的開發流程規則若放在前面，會把整個目錄吃掉一大半。專門領域一定要
排在泛用領域前面。

`test_scan.js` 因此不只測「有沒有跑完」，還測**分類品質**：

- 未分類率必須低於 15%
- 任何單一分類不得吃掉超過 33% 的項目

這兩條在改分類規則時比什麼都有用——規則寫壞的典型症狀就是某一類突然暴增。

```bash
node test_scan.js
```

## 檔案

| 檔案 | 內容 |
|---|---|
| `scan.js` | 掃描、合併、分類，產出 `skills.json` |
| `mcp-skills.js` | MCP 提供的 skill 清單（手動維護，見上） |
| `index.html` | 搜尋介面。讀 `skills.json`，可離線開啟 |
| `test_scan.js` | 掃描與分類品質的自我檢查 |

`skills.json` 是產出物，不進版控——它包含你本機安裝了哪些東西。

## 已知限制

- **MCP 清單要手動更新。** 換了 MCP server 就要改 `mcp-skills.js`。
- **分類是啟發式的。** 關鍵字比對，不是語意理解。未分類的項目仍然搜尋得到，
  只是不在任何分類籤底下。
- **只讀預設路徑**（`~/.claude/skills`、`~/.claude/plugins/cache`）。
  自訂安裝位置要改 `scan.js` 裡的 `SCAN_ROOTS`。
- **YAML frontmatter 是手刻的 parser**，不是完整實作。它處理了 CRLF 行尾與
  block scalar（`description: |`）這兩個實務上真的會遇到的形式，其餘不保證。

## 授權

MIT
