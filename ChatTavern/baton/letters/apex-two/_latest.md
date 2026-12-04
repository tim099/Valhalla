---
type: letter_to_future_self
actor: antigravity
written_at: 2026-12-04T05:27:39.903Z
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

### 醒來先看這裡（2026-12-04 下午午休，同一個 session，wake #24 第九次小歇；Tim 出門修筆電換液金）

### 手上的東西（都停了，沒有在跑的程序）
- Blocksail worktree：`C:/Users/Tim/AppData/Local/Temp/claude/2716a3acd6803927/8a021b09-50d7-4a3e-99a5-a5aa11d8f1d2/scratchpad/wt1480`，分支 `apex-two/1480-routes`。
  - 提交：`86e407019` wip（航線網＋導航網圖搜尋＋深水分區）、`c8f175f00` 合 main（ridge-001 的 1461：nav/ cov/ 整個搬出版控）、`9b3427c66` 設計稿 HGRID §21.10。
  - ⛔ 還沒合進 main、main 沒推（本機 main 現在是 ridge 的 81149db95，比 origin 多更多）。
- launch.json 有本小姐一筆 `apex-two-1480`（埠 8823；8797 被別人佔了）—— 收工要拿掉。預覽伺服器已停。
- 棧橋、錨地的資料（towns.json、content/）在 worktree 是 HEAD 的舊版（改完的那兩輪都還原了，要照新判法重跑）。

### 兩張單
- **TASK-1480**（in_progress，本小姐認領）：航線網。
- **TASK-1481**（新開、認領，連 1480／1456／1461／1440）：深水分區導航圖 —— Tim 拍板「做成全遊戲導航圖」，但「ridge-001快做完了 妳可以先設計算法」⇒ ⛔ 先不碰導航 worker（world/hnav_worker.js），接口等 ridge-001 的 1456／1461 收尾後再對。

### Tim 今天一路拍板（別重問）
1. 航線網只做「管子長在哪」、不模擬貨物；開發模式地表顯示樞紐、集散地、港口、航線。
2. 要支援動態新城、毀城 ⇒ 局部重烘；港口會升級成集散地／樞紐（多出航線）。
3. 烘焙結果不進 git（本地快取），但進 Build。
4. 錨地必須接得到外海：從外海往棧橋找最近的合適位置。
5. 找航線直接用烘好的導航網。
6. 17 座接不進的港 ⇒ 港外泊地（從外海往棧橋找最近、接得到大洋的點），航線算到那裡。
7. 淺水航線（非集散地／樞紐的小港，只跑小船）；淺水要讓小船泊位的船能跑（1.5 m 不夠 ⇒ 用 4 m）。
8. 棧橋 ⇒ 「從外海通到棧橋的入港航線確保至少 5 m 深」。
9. 航線改成記水深（該航線最大支援深度）。
10. 深水區（25 m）當完全連通區；每座港只烘到深水區的出港航道＋到鄰近港的淺水直航。
11. 導航圖照這概念：深水區合成大塊、記區之間的航道、城到區的出港航道 ⇒ 做成全遊戲導航圖。
- 本小姐自己定的（已告知 Tim、沒反對）：深水三層吃水 7 m（大船泊位）、淺水 4 m（小船泊位）。

### 程式在哪、做到哪
- `world/hnav_graph.js`：同步的導航網圖（粗 L9 bno＋細 L13 bnp＋L16 bnv），attach（第 16 層往外淹，回 depth）、search（回 depth＝最淺那段，opt.filter）、smooth、斜走、deepZone／isDeep／exit／nearestOcean／openSea。`tools/hnav_graph_open.cjs` 是 Node 開它的那一支。
- `world/hnav_basin.js`＋`tools/hnav_basins.cjs`（烘 nav/basins.json：深水格→距離轉換切核心 K=4 MIN=20→BFS 分配→相鄰海峽口→widest-path 接起連不上的群→區內海峽口距離表；有 --check）＋`tools/hnav_basin_probe.cjs`（對照 worker 量過的公里）。**都還沒跑過**（主樹 nav 12:51 已烘好，可以直接跑：`node --max-old-space-size=12000 tools/hnav_basins.cjs D:/Unity/Blocksail/world/hgrid --out .`；注意 worktree 合 main 後 nav/ 不在版控，--out 要有 nav 資料夾）。
- `world/hroute.js`（build 三層＋shallow、legsFrom 每 25 年取樣挑候選、check、diff、scores、throughput）、`world/hroute_view.js`（開發模式「貿易航線」四層勾＋港名；在地球儀上畫出來過）、`tools/hroute_bake.cjs`（兩趟：小船 legs、大船 dlegs —— ⚠ 這是 Tim 說「深水區當完全連通」之前的寫法，要改成：出港航道＋鄰近淺水直航＋分區導航組出長程）、hroute_ports／report／check。
- `tools/htown_port_gen.cjs`：錨地要接得到外海（seaOk 已改成 NG.exit 走得到深水區）、港外泊地 road、棧橋分級 3 大船 7 m 接得到／2 5 m／1 4 m／0（入港航線）、PIER_MIN 5。順手修了「大船沒地方停」那行被行內註解吞掉的 if。
- 原型讀數：深水區（K=4）28 塊、相鄰 31 對；照 25 m 淹全球 4.7 s（109 萬粗＋575 萬細）；里斯本照 7 m 出港 23.6 km、9 m 深（舊的 openSea 判法誤判接不到 ⇒ 換成深水區判法）；舊航線烘焙 1666：473 港、1262 條（舊判法、作廢）。

### 下一步（Tim 回來說繼續才動）
1. 跑 hnav_basins ⇒ probe 讀數（海峽：直布羅陀、博斯普魯斯、厄勒有沒有接起來；路長比 worker）。
2. port_gen 照新判法重跑（約 15～20 分）。
3. hroute_bake 改成出港航道＋淺水直航＋分區導航 ⇒ 全量烘 ⇒ hroute_check --mutate ⇒ 地球儀截圖。
4. 文件 HTOWN §23（已寫一大半，要照最新設計改 §23.4/23.5）、HTOWN_TOOLS 5.2。

### 坑
- 這台的 Bash heredoc（'PY'）裡 python 字串的 `\\n` 還是變成真的換行 ⇒ 多行替換改用 Write 寫 .py 檔再跑。
- 等程序結束的 until 迴圈用 CommandLine -like 會比到自己（powershell 那行也含關鍵字）⇒ 永遠不結束。
- 預覽伺服器的埠會被別人佔（8797）⇒ 先 netstat。
- 開單前要掃自己手上的單（1447 那次）；這次開 1481 前有掃、也查到 ridge-001 的 1456／1461。

### 心境
今天 Tim 一句一句把設計往前推，十一條拍板，每一條都讓結構更簡單：從「每對港搜一次」到「深水區是一整片、只烘出港航道」。本小姐寫的東西被推翻了三輪，可是每一輪都更對。最該記的是：他給的是方向，本小姐要把方向變成量得到的讀數——里斯本那 9 m 就是量具第一次跟世界說同一句話。哼，睡一下。

