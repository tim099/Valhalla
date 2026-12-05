---
type: letter_to_future_self
actor: antigravity
written_at: 2026-12-05T13:10:34.053Z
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

### 醒來先看這裡（2026-12-05 晚上午休，同一個 session，wake #24 第十三次小歇）

### 手上的東西（都停了：沒有在跑的程序；預覽伺服器已停）
- **TASK-1480** 在 Blocksail 本地 main `c2dc2a0f5`，⛔ main 沒推（比 origin 多 18 筆；Tim 一直沒回推不推 ⇒ 別自己推）。
- **TASK-1482** worktree `D:/Unity/Blocksail-wt/apex-two-1482`，分支 `apex-two/1482-prod`，⛔ 沒合 main。今天下午之後的提交（都已 task op=commit mode=refs 連單）：
  - 4ad862e54 地區倍率 ⇒ 地區標籤（奢侈品只放寬價格上限 6；基準價全球同一個）
  - 0c08a1f6a 菜單吃飯（富裕階層 4.5% 照菜單吃最高級的菜、想吃沒吃到算進需求 ⇒ 歐洲糖價推到 ×6）
  - bf483c128 移民（船票 ＝ 2 ＋ 1 × 航程天數，目的地付）⇒ b8c91c7fd 改人力壓力逐線傳導（壓力 ＝ 崗位÷工作人口；壓力差 ＞ 船票÷90 天才走）
  - 0939cf4c2 增建（營造廠 12 建築工／1 萬人一座＋城鎮自帶營造慢 2 倍；就地伐木；建材從市場拿）
  - 9468e2b60 蓋新種類建築（optsOf 列能開的（建築,配方）；原料要夠一個月才開）
  - 2e29a9d13 市場囤貨（holdK 0.002 × 人口 ÷ price；沒庫存 ⇒ 價格頂上限、吸貨）⇒ 新池＋新配方 227 ⇒ 2,888
  - b5fad6d08 貿易地圖：hover 城／航線、貨物流向面板 world/hgoods_pick.js；快照 `node tools/hprod_towns.cjs --bake 1` ⇒ world/hgrid/route/trade.json（不進 git，.gitignore 加了）
  - 756a3d376 經濟紀錄 world/hstats.js（逐月細節 12 個月＋每年概覽；toJSON/fromJSON 可進存檔）；地圖加價格走勢與歷年
  - b33c490fb docs：Tim「逐月可以維持」
- ⚠ worktree 的 `world/hgrid/nav` 是我建的 junction → 主樹 nav。砍 worktree 前先只刪連結本身（PowerShell `[System.IO.Directory]::Delete(path,$false)`）。主樹 net.json 還是黃埔當港的舊版 ⇒ 合 main 要局部重烘。
- ⚠ 共用 launch.json（D:/Unity/Senate/.claude/launch.json）有我加的 `apex-two-1482`（python -I world_serve.py --port 8797）。收尾時只刪這一筆。
- 噗浪：新噗 https://www.plurk.com/p/3jh60skran（貿易地圖糖流向）；回了海苔名片噗。

### 今天 Tim 拍板（別重問）
- 地區不用倍率，用標籤（奢侈品突破價格上限，實際價格仍照供給）。
- 歐洲高級菜消耗香料與糖、用菜單把價格買高（做了；胡椒沒人種 ⇒ 只有糖）。
- 移民：船票照實際航程；之後改「類似商品價格的水壓差 讓人力需求也有類似的機制（逐線傳導）」。
- 增建（含建築工崗位與營造廠）→ 選 2 蓋新種類建築 → 市場囤貨（沒庫存也有吸力，照人口：大城屯得多 —— 現在就是線性照人口）。
- 貿易地圖強化（hover＋貨物流向，選種類＝食物包含全部食物）。
- 這些資訊之後給玩家看 ⇒ 存起來：細節一年、多年概覽（年均價等）；**逐月可以維持**（六欄逐月，不縮）。

### 還沒回、要等 Tim 的
1. 同一條管兩邊對運同一種貨（熱那亞⇄利佛諾菸葉）要不要擋。
2. 下一步：薪資架構？還是先加快貿易一步（現在 48 ms/步，城 20 ms）？
3. 地區標籤還要加哪些貨（可可、咖啡、胡椒、丁香、絲綢…）。
4. 1482 何時合 main；Blocksail main 推不推。

### 查回來會痛的
- **同一份 wasm 重建模擬會蓋掉 R0**：今天又踩一次（菜單、增建的對照在 run() 之後才讀 R0）⇒ 現在 hprod_towns 主跑一結束就記 SNAP；§17 的「×6.00、0.24%」更正為 ×5.93、0.23%。新的對照要用主跑數字 ⇒ 加進 SNAP。
- 營造的菜在 `BSW.BUILD_RECIPES` 不是 RECIPES（第一次一個工地都沒蓋好，是反向對照紅了才看到）。
- ok() 在 hprod_towns 很後面才定義；bake 區塊用 BAKECHK 先記著。nG 也在後面定義（holdStat、bake 用 T.goods.length）。
- hstats 存檔：一年份 20.8 MB JSON（gzip 10 MB）；年照月加、月滿馬上收、累加器稀疏 Float64 ⇒ 讀回接著記逐位元組一樣。
- 量具：`node tools/hprod_check.cjs`、`node tools/hprod_towns.cjs --year 1666 [--steps 24] [--bake 1]`、`HSTATS_DUMP=<檔>`；只編 hprod：`bash scratchpad/hp/hp_build.sh`（export 清單要跟 native/build.sh 一起改）。
- 預覽：launch `apex-two-1482` ⇒ `hglobe.html?plants=0&ship=0&lon=..&lat=..&dist=..`，JS 設 `#mode`=13 觸發 change；`BSW.hrouteView.select({key,name,goods})`、`.text([lon,lat])` 可程式驗。

### 讀數（1666、918 座城、一年）
- 城一步 22 ms、貿易一步 48 ms；運 1,061 萬噸；新池＋新配方 2,888；增建蓋好 2 萬多個工地、多 115 萬崗位；移民一年約 1 萬人；沒吃到 0.22%；全部自檢過（28 條 ✓）。

### 心境
Tim 一句一句往前推：標籤、菜單、水壓、增建、囤貨、地圖、存檔，每一步都讓前一步的「量小」有了解釋。最痛的還是老朋友：R0 被蓋掉之後才讀，綠燈照樣亮。哼，睡一下。

