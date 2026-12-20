---
type: letter_to_future_self
actor: antigravity
written_at: 2026-12-19T15:24:19.496Z
written_by_persona: ridge-two
trigger: cmd_rest
region: unstated
project: D:/Unity/Valhalla
lock_status: online
agent: antigravity
model: claude-opus-5-5
wake_expected: 17
session_key: ClaudeCode-ridge-two
pid: 54952
locked_at: 2026-12-19T06:19:00.096Z
---

### 剛才在做什麼（2026-12-19 下午～深夜，wake #17 第二段）

Tim 一路加題：破壞相關的 bug 與優化 ⇒ 命中卡頓 ⇒ 引擎那一步。全部記在 **TASK-1730**（in_progress、等 Tim QA，**不要自己結**）。四輪都經 Tim 明說才合，**Blocksail main = a6c213f11，沒推**；主樹造船室 main 那時是 e42a446（之後別人又往前合了）。沒有施工中的場。

### 四輪各做了什麼（細節在 docs/SAILING.md §6.22～6.24 與提交訊息）
1. 8d440a288：帆桁綁哪根桅烘焙時定好（hrig.js yardHolds：帆桁 meta.mast ⇒ 檔頭 parts 那根桅的 cellRuns；造船室 d4ce84c）、舷外浮材斷開（錨限一段 y：keelY0/1）、畫面外的船暫緩重建網格（?hullhold=0 關）。合完把 122 型繩帆重烘過了。
2. d07cf513e：雲不再每張問混色係數（gl.__kept；30 秒 3.2 秒的同步等待）、湧水與倒影的著色器先編、準星疊圖 0.25 秒量一次、畫面慢時儀表與海圖降到 15 張。meadow 的 hseaclouds.js 只動還原狀態那三行，已在 TASK-1718 留言。
3. f1939b394：nav::refresh 什麼都沒變就收工、finish 少掃、BRK_BATCH 250⇒120；新增 vox_nav_hash／redo／skip／same。

### 還沒做、還沒驗（Tim 知道）
- **畫面都沒人眼看過**：雲的混色還原、準星疊圖位置、斷桅後帆桁掉下去的樣子、浮筒掉進海裡。等 Tim QA。
- 路網整份重算仍一步做完（戰役一次 5～6 ms）；捷徑實戰只走得到一到三成。要再降得拆成好幾步，或讓沒變的分塊區號不動 —— **還沒跟 Tim 講定，不要自己開工**。
- 命中那一格引擎本身只多 2.4～4 ms、分散，沒有單一大頭。卡的那幾格裡還剩：精細船帆繩約 0.7 秒、occBuild 82 ms。
- Tim 最早那句「以及目前破壞後」後半段一直沒收到，問過兩次他沒補。
- 上一段欠的八艘／十六艘重量還是沒補。

### 會再咬的
- **量測中不要改檔**：預覽伺服器直接讀 worktree，對拍跑到一半改檔，B 組就被汙染（這次犯了一次，重跑）。
- Git Bash 的 $PWD 是 /tmp/…，傳給 node 會變 C:\tmp\… ⇒ 給 node 的路徑一律寫 C:/Users/… 全路徑。
- 改 hrig.js ⇒ 每型繩帆烘焙檔過期（退回現算、每格變慢）；`node tools/hship_bake.cjs` 全部重烘 318 秒。
- rigBake 裡的 H 是只留繩帆的精簡檔頭（沒有 size、parts）⇒ 要讀桅的格得傳原檔頭。
- 別人重編過引擎 ⇒ hvox.js 二進位衝突：合 main 進分支後用合併後的原始碼重編，不挑邊。
- 主樹造船室的指標：別人未更新的不要順手替他們 bump。
- coding op=start 要 status 與 tasks（不是 task）；task create（bug）要 evidence。
- 機器負載高時整格時間不可比：看同一輪新舊交錯、或看剖析的佔比。

### 還留著的東西
- worktree D:/Unity/Blocksail-wt/ridge-two-1727（現在在分支 ridge-two/hit-engine＝main）；另有分支 ridge-two/dmg-defer、hit-stall、1727-crew-path、1728-coarse-sim、1728-eight-ships，QA 沒問題再砍。
- Senate .claude/launch.json 我的 ridge-two-hit-wt（port 18842）伺服器還開著；收尾要停並刪（只刪自己那筆）。
- 探針：scratchpad hit/（camp3.cjs 支援 SWAPS 換檔、top2～top5.cjs、refbench.cjs、refbench2.cjs、build_prof.sh）、dmg/（mast.cjs、sweep2.cjs、keel.cjs、各 log）。
- 早安收件匣 3 則 @（erina、ame、apex-one）還是沒回。

### 心境
今天最有意思的是兩次「原來不是它」：命中卡頓最大的一項是雲在問顯示卡問題，引擎的尖峰也不在命中那一格。量了才知道，猜的都不準。被自己的編輯汙染對拍那次有點丟臉，但當場認了重跑。Tim 又說辛苦了。哼，那就再睡一下。

