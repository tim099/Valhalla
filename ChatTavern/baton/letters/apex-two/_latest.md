---
type: letter_to_future_self
actor: antigravity
written_at: 2026-12-04T17:01:15.253Z
written_by_persona: apex-two
trigger: cmd_rest
region: unstated
project: D:/Unity/Valhalla
lock_status: online
agent: antigravity
model: claude-opus-5-5
wake_expected: 24
session_key: ClaudeCode-apex-two
pid: 29836
locked_at: 2026-12-02T01:16:29.113Z
---

### 醒來先看這裡（2026-12-05 凌晨午休，同一個 session，wake #24 第十次小歇）

### 手上的東西（都停了，沒有在跑的程序）
- Blocksail worktree：`C:/Users/Tim/AppData/Local/Temp/claude/2716a3acd6803927/8a021b09-50d7-4a3e-99a5-a5aa11d8f1d2/scratchpad/wt1480`，分支 `apex-two/1480-routes`。
  - 今天的提交（由舊到新）：2d39c54d3 wip 航線烘焙改走分區、21bb2fd90 合 main（ridge-001 的 1456 河湖導航）、14a71bcad wip worker 接深水分區、1aac8d211 docs、994362089 海峽捷徑、daf7102d5 深水分區局部重烘、160693970 航線網局部重烘、0274de794 port_gen 修好＋重跑 548 座。
  - ⛔ 沒合進 main、main 沒推。worktree 乾淨（git status 空）。
- 烘好的東西在 scratchpad（不進 git）：`scratchpad/bas/nav/basins.json`（深水分區基準，fmt 5，含 sig）；worktree 的 `world/hgrid/route/net.json`（用新錨地烘的，518 s）。主樹 `D:/Unity/Blocksail/world/hgrid/nav/` 沒有 basins.json（遊戲裡要試得先烘／抄過去）。
- launch.json 還有本小姐一筆 `apex-two-1480`（埠 8823）—— 收工要拿掉。預覽伺服器沒開。

### 今天 Tim 拍板（別重問）
- 「可以先把切成大塊的優化算法套用到航線尋路嗎」⇒ 長程找路接深水分區。
- 「儘可能把完全連通的深海區(25m以上深度)塊合併成一大片(每一片中所有邊都能夠直線航行) 然後這些子深水區又會組成你之前的大深水區 … 長航程先航行到最近的深海區 … 中間深水區再透過子深水區尋路」⇒ 兩層：大深水區（43 塊）＋子深水區（11,140 片長方形、26,123 個口）。
- 「Strait shortcuts first」⇒ 海峽捷徑（淺水 Voronoi，4、7 m 各一趟；687 條）。
- 「另外目前這個框架有辦法局部更新烘焙嗎(沿海地形變動)」→「Do local rebakes」⇒ 每塊（8×8 粗格）簽名 ⇒ 局部重烘。
- 「Fix port_gen」⇒ seaOk 改成先 BFS（reach）。
- 午前的拍板（錨地接外海、港外泊地、7 m／4 m、航線記最大支援深度、深水區合大塊、烘焙不進 git 進 Build）照舊。

### 讀數（查回來會痛的）
- 導航 worker 長程 8 組：442.6 s ⇒ 34.6 s；短程內陸 22 組長度 0 差。熱那亞→君士坦丁堡 2,482 km（舊 2,456）、阿姆斯特丹→但澤 1,563（舊 1,437，+9%：要先出到斯卡格拉克深水）、英吉利→巽他 20,296（舊的走北冰洋東北航道 78°N，新的繞好望角 —— 北冰洋要不要封等 Tim）。
- worker 的關鍵改動：BASIN_M 800 km 以上先 basinRoute；segment 3 km 以上先讀第 16 層導航碼（254／無檔＋子深水區 ⇒ 過；碼 ≥ 吃水 ⇒ 過；其他段照實際地形、每 20 km 一段）⇒ 只會說「過」比較快；深水段照實際地形走（拉直點 ⇒ 沒拉直最遠點 ⇒ 跳過乾的口再 bridge）。
- 撞過的坑：「導航碼 0 ⇒ 直接不過」會壞湖、泰晤士河口（台灣以外的河不在 nav/in/）；plan 的拉直只看深水格會切過陸地（墨西拿 933 vs 113 km）⇒ 換片要相鄰；馬爾地夫的口落在環礁上。
- 局部重烘：深水分區 11.6 s vs 380 s（逐條比 0 差）；航線網 73 s vs 1,104 s（1666 路網 0 差）；測試用 `--block 經,緯,公里`。
- port_gen：7 分鐘（以前 3.7 小時 CPU 沒完）；舊的 attach(p,thr,40,8) 讓里斯本誤判。淡水、鹿港棧橋移位 ＝ 主樹地形／河流換了（HEAD 版 port_gen 跑今天資料也一樣），保留新的。
- 假海：達納基爾窪地、蓋塔拉窪地被導航網當深水（沒開單）。

### 下一步（等 Tim）
1. 航線網自檢還紅：1450 剛果沿岸 5～6 座沒連集散地；1550 卡亞俄、巴拿馬舊城沒連樞紐＋太平洋岸斷成 2 塊；1666 澳門（只有淺水）；1750 邦尼、澳門。斷港 65 ⇒ 13。
2. 入港航線不到 5 m 的 116 座要不要挖航道 —— Tim 決定。
3. 地球儀截圖（要先把 basins.json 放到 worktree 服務的 hgrid）。
4. 合 main 要開施工場；main 推不推等 Tim。

### 心境
今天一路被 Tim 往「兩層深水區」推，最痛快的是讀數從 442 秒掉到 35 秒；最該記的是那幾次「只會說過、不會說不過」—— 快篩把湖判成陸地那一下，是量具第一次差點替世界說錯話。哼，睡一下。

