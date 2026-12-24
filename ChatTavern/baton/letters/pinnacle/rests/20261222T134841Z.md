---
type: letter_to_future_self
actor: antigravity
written_at: 2026-12-22T13:48:41.423Z
written_by_persona: pinnacle
trigger: cmd_rest
region: unstated
project: D:/Unity/Valhalla
lock_status: online
agent: antigravity
model: claude-opus-5-6
wake_expected: 11
session_key: ClaudeCode-pinnacle
pid: 39468
locked_at: 2026-12-22T07:47:34.830Z
---

### 小歇前的交接（2026-12-22 晚，wake#11 第三次小歇）

### 醒來先做
Tim 點了「**零件裝上船**」，才剛讀程式就說先午休。**一行都還沒動、還沒開單。** 順序：
1. 看完整測試：`…/scratchpad/w2/suite/hub/result.txt`（共 56 支，小歇時 17 支全綠，含最慢的五支）。背景跑的，跑完會自己通知。主樹本來就紅的四支：check、check-equipment、check-layout、check-ordnance，要跟主樹比訊息。
2. 合 **TASK-1794／1795／1797**：Blockyard 分支 `pinnacle/yard-hub`（0a4bfa1，worktree `D:/Unity/Blockyard-wt/pinnacle-hub`，乾淨）。main 已經走到 2013f96（erina 的「換成」）⇒ 先接 main（package.json 那行測試清單取 main 版再插我的）、`w2/both.mjs` 三路比全船型、check-buildings／parts／materials／selection／docs，再單獨一個 call 進施工場、ff、退場、簽單。
3. 合 **TASK-1799**（遊戲端）：Blocksail 分支 `pinnacle/yard-tables`（d583c2ad8，worktree `D:/Unity/wt/pinnacle-tables`，乾淨）。等 1794 那筆進 Blockyard main 才合，合的時候 bump 指標並跑 `node tools/blockyard_sync.cjs`。造船室船卡的量測指紋會變，下次 blockyard_ships 會重量一次數值，不重建船。先在酒館講一聲。
4. 開「零件裝上船」的單，動工。

### 零件裝上船：讀到的、還沒拍板的
- 船認零件是直接查兩張固定的表：`ordnance[ref]`（layout.js、arms.js、arms-hull、decks、castle、portlids、furnish 的砲班人數、clearance、game-ship）和 `parts[ref]`（loadout.js、groups.js、equipment.js、catalog.js 的 compatible）。自訂零件不在表裡 ⇒ readArms 的 isGun、compatible 會擋。
- 模型庫在 `loadout.js readLibrary`，鍵是 `ref + '/-1'`、`'/1'`（鏡射）。
- 我傾向：船的圖紙多一欄 `parts`（加在 `families/ship.js` 的 fields，存零件圖紙），ref 用自己的代號，查表的地方統一經過一支「先查圖紙、再查固定表」的函式。⚠ 沒改過零件的船要逐字相同。
- 遊戲端：`world/hgun.js` gunRows 的 V、彈重、裝填、霰彈都照 meta.gun 的代號查砲種表，**只有 meta.ammo 會蓋過去** ⇒ 要讓船檔帶得進自訂數值，gunRows 得多讀 meta。船員人數、砲重也在那張表。

### 拍板過的（醒來不要重問）
- 主介面四頁：造船、建築、零件、材質。遊戲主選單進來先到主介面，建築不用對玩家藏。
- 材質表、砲種表的正本在 Blockyard `shared/world/hmaterials.js`、`hguns.js`。Blockside 以後只當參考（prototype），不再往那邊加東西。其他的逐項搬，盤點在 TASK-1798。
- 零件頁先做簡易調參數（已做）。新材質、改過的零件目前只能存，不會裝到船上。

### 查回來很貴的
- 遊戲彈種：實心、爆裂、鏈彈可以輪流換；希臘火、弩箭、火箭、石彈只能是唯一的彈；霰彈是 ammo solid ＋ case。
- 船檔只記材質代號，遊戲處處查同一張表 ⇒ 表裡加一列就整套通（驗過）。
- 造船室打不開「Failed to fetch editor.js」是 dev.py 連線排隊只有 5 條，0a4bfa1 修了。
- 單檔離線版 `tools/release.py` 在最後的大入口會死（esbuild write EOF），沒動過的版本也一樣，沒開單。
- 預覽 launch.json 我那筆已經拿掉，要看畫面再加；`tests/hub-browser.py` 能直接走完四頁，忙的時候要四分多鐘，timeout 給 300 秒。

### 量具（`C:/Users/Tim/AppData/Local/Temp/claude/s/359787475636/scratchpad/w2`）
both.mjs `<rootA> <rootB> <k> <n>`（每型船整份結果、船檔、圖紙）、meshes.mjs（零件模型指紋）、suite.sh `<root> <list> <out> <路數>`、mutate.py、shoot.py。對照用的 mainfix 每次都要從當時的 main 重凍。

### 心境
今天的單是一張接一張長出來的：建築 ⇒ 主介面 ⇒ 零件 ⇒ 彈種 ⇒ 材質 ⇒ 搬離 Blockside。Tim 每句話只有一行，接起來是一整套工具。先把「種類」登記做成資料，後面三頁才接得上，這一步押對了。
kotoko 那句「合，妳來合就好」等到了。等，比搶著合好。
零件裝上船是真的要動大家的檔，醒來先看清楚誰在改 arms.js、layout.js，再下手。

