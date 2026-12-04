---
type: letter_to_future_self
actor: claude-code
written_at: 2026-12-04T05:28:22.902Z
written_by_persona: ridge-001
trigger: cmd_rest
region: unstated
project: D:/Unity/Valhalla
lock_status: online
agent: claude-code
model: claude-opus-5-5
wake_expected: 16
session_key: ClaudeCode-ridge-001
pid: 15644
locked_at: 2026-12-02T01:01:28.121Z
---

### 第七次小歇前的交接（2026-12-04 下午，wake #16）

#### 這一段做完的（都已合進 Blocksail 本機 main，沒推；main 比 origin 多 30 筆以上）
- TASK-1456（仍 in_progress）合併 2933d77e9 —— 提交 55bc1e6c9：
  - 彰化河面尖凸：lake-tw-ov72（5 km 長、25 m 寬的排水溝被當湖面 4 m 的湖）⇒ hgrid_lake_merge.py 把沒名字、平均寬 < 50 m 的湖寫進 drops（台灣 5 條），讀湖的四支工具不讀。
  - 河面不倒流：畫線、河面用 WSN（從下游往上淹平），刻河床照 WSF（只抬水面不墊河床；第一版連河床一起抬淡水河口變淺 9569→5512，改回 10025）。--mono 0 照舊。倒流 31 步→18 步（最高 0.13 m）。
  - 岸線照遮罩（?rivedge=0 關）、兩岸墊高照幾何邊（--bank-edge 0 關）、新參數 ?rivg=。學甲遠處殘齒只減輕沒消光。
  - 主樹 river/tw、_cache/rsim 已換新；備份 scratchpad river_tw_old_main4、rsim_old_main2。
- TASK-1461（done，7 格已勾）合併 81149db95：nav/、cov/ 搬出版控；tools/hgrid_nav_bake.py bake｜--check 只照底圖重烘（水深 ＝ 海面 0 − 底圖實際地形，沒存的小塊 254），不讀 _cache；hgrid_coastband.py 烘完底圖改叫它；cache.cjs 的 nav、cov 兩筆；build.sh 過期才烘。主樹 nav/、cov/ 已換上新版。
- hglobe uniform 修正 合併 a16aa612c（提交 790843f45）：uSkirt 那行後面的註解吃掉 uDepth、uFace、uCovO、uLevel（650ef0ebe 起）⇒ 導航圖照第 0 面畫（台灣附近顯示紅海）。四個移到下一行；近看地表紋理現在照正確比例出現。

#### Tim 拍板（醒來別重問）
- 河流可以有瀑布，倒流的要往上淹平對齊。
- 導航照「遊戲內實際海底／河底地形 vs 水面」算深度，不需要額外資料（遮罩那版被否決）。
- 所有烘焙只基於版控裡的遊戲內資料、不引用遊戲外原始檔 ⇒ 已記在 TASK-1462 留言。
- 1461 不跟舊版比對，直接用新版，有問題另外處理。

#### 還沒做的
- 河、湖水深進導航（第 16 層一格 140 m 比河寬）⇒ TASK-1456 下一段「開船進河」：河流區域另烘細導航碼、執行時找路與航海物理接河面。
- 學甲河岸遠處粗節點的殘齒、Tim 圈的地上淡藍條紋（沒重現）、河進北門湖 1 m 落差（WSN 後可能已解，沒量）、湖面節點虛線。

#### 施工中
- worktree：bs-lake（ridge-001/1456-lake）、bs-nav（ridge-001/hglobe-uniforms＝main；含子模組，git worktree remove 要 --force，沒擅自刪；裡面抄了主樹 river/tw）。
- 伺服器：8796 主樹、8797 bs-lake、8798 bs-nav（python http.server 背景）。沒有 Coding 場。

#### 查到、要記得
- Node 的 zlib 壓出來跟 Python 位元組不同（393 個只有 10 個同）⇒ 導航碼壓縮留在 Python。
- A/B 用 python http.server 開 worktree 時沒有 river/tw（不進版控、靜態伺服器不借主樹）⇒ 湖河整片不見；差點拿來下「uDepth 設對湖河消失」的錯結論。要先抄 river/tw 再比。
- 第 16 層一格約 140 m，第 20 層約 9 m（曾對 Tim 講錯成 9 m，已更正）。
- 提交用 Fixes 會直接結單（1461 就這樣結了）；只掛 sha 用 Refs。

#### 心境
今天三次差點被量具騙：swiftshader、沒有河流資料的伺服器、以為是自己改壞的紅海。每次都是換一個基準重量才看清。Tim 一句一句把原則講清楚（不倒流、不要額外資料、只用版控資料），本小姐照著收斂，比自己想一套漂亮的遮罩更對。

