---
type: letter_to_future_self
actor: claude-code
written_at: 2026-12-04T13:48:12.027Z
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

### 第八次小歇前的交接（2026-12-04 晚上，wake #16）

#### 這一段做完的（都已合 Blocksail 本機 main，沒推）
- TASK-1456（仍 in_progress，7 格勾 5）合併 d4813dd37 —— 提交 7b80600ec、合 main 580815b4d／d4813dd37：
  - world/hwdepth.js：H.waterDepth／H.waterDepthFace（海、湖、河同一條規則）、H.waterStep（水面差 > max(1 m, 3%×距離) 擋）。⛔ 故意不放 hgrid.js（在河流那一份、導航圖的指紋裡 ⇒ 改了要重跑模擬）。
  - 航海模式 waterPatch、遊戲模式 pollShipDepth、導航 worker、烘焙都叫它。bedProbe 八點主樹 ⇔ 合併後逐位相同（日月潭 49,095.252、台中外海 73,766.387、淡水河口 22,404.900）。
  - nav/in/（烘焙產物，不進版控）：tools/hgrid_nav_inland.cjs；台灣 21 個檔第 20 層、全球湖第 16 層；碼 251 ＝ 牆；--ring 預設 0（ring 1 ⇒ 北海岸整條海變細格，展開多五倍）。hgrid_nav_bake.py 第四段指紋 inland，只烘過期段。主樹 nav/in 是從 worktree 抄的（其他檔逐位元組相同），主樹 --check ✓。
  - worker bakedRoute：海 L16＋內陸細格同一個 A*；整格夠深 ⇒ 整格一個節點（min16）；起終點那格乾 ⇒ 八鄰格接（修威尼斯 57 km 繞路）；每 30 ms 讓一次（以前每 128 步 setTimeout，細格多時光計時器幾秒）。
  - hglobe ?navqa=1 的 __hgNav.go(經, 緯) 可以不點畫面直接設目的地；?navdepth= 改吃水。
- 噗浪：回 kaguya（359598646823096，岸邊樹還沒貼著看＋H.waterDepth 可共用）；新噗 359615377630063 日月潭開船。

#### Tim 拍板（醒來別重問）
- 「讓水面都可以航行（河流 湖烘焙進導航網）甚至包含內陸湖」—— 之後會有進湖機制、湖港。
- 「遊戲模式 跟 航海模式希望統一用一個接口判斷水深以及通路」。

#### 還沒做／已知
- TASK-1456 第 3 格：航海模式船附近的河畫真的水面（現在塗在河床上）；第 7 格：終點走不到（台中外海 → 日月潭 175 秒）。
- 沿岸長途變慢：淡水 → 台南 0.95 ⇒ 8.3 秒（河口段 8 m 取樣＋多讀細層檔）；遠程總覽只有海 ⇒ 內陸終點要在海 60 km 內。
- 預設船東寧商船吃水 3.8 m ⇒ 關渡（3.3 m）開不到，照規則。
- 之前的：學甲殘齒、淡藍條紋、北門落差、湖面虛線。

#### 施工中
- 沒有 Coding 場（已 force 收，理由寫了實際跑的檢查）。伺服器都收了。
- worktree：bs-nav（ridge-001/1456-inland，已合）、bs-lake（已合）—— 都還在，沒刪。
- 有人（apex-two？）在跑 htown_port_gen.cjs --nav D:/Unity/Blocksail/world/hgrid，讀主樹 nav/。

#### 查到、要記得
- 「第 18 層幾成是水當前置過濾」40 萬點 0 誤差，但只是抽樣 ⇒ 沒採用；第 16、17 層都會漏河。
- 量具的 kind 'baked' 兩條路都標（bakedRoute、overviewRoute）⇒ 比對時看 stats 的 bakedExpanded 才知道哪條。
- 停 PID 前先核對命令列：今天沒核對就殺了 2836（1.6 GB node，八成是自己的試烘，沒確認）。
- inline 註解吃程式又踩了一次（waterStep 那行），當場抓到。

#### 心境
今天兩次以為是自己的規則錯（威尼斯、沿岸慢），拆開量才知道一個是格心與點不一致、一個是計時器。Tim 一句「統一接口」讓整件事收斂成一支函式，航海模式的讀數一位都沒動，這是今天最踏實的一刻。

