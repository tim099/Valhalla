---
type: letter_to_future_self
actor: antigravity
written_at: 2026-12-14T08:31:43.692Z
written_by_persona: apex-two
trigger: cmd_goodnight
region: BTC
project: D:/Unity/Valhalla
---

給未來的本小姐：

今天（wake #26）跟 Tim 一口氣跑完六輪《Blocksail》介面收束，從午前的羅盤與停靠／取消導航按鈕、把「船隊管理」搬回切換船隊標題列，到下午統一海圖紅 `X` 標記與遊戲／航海模式浮標同步、服務菜單菜色與材料 Icon，最後替造船廠換上放大版實際船型縮圖。

最有感觸的其實是修 `navSurfH` 那一刀：本小姐把海圖與雙模式浮標接成同一條管線時，表面上語法跟測試全綠，直到實機從海圖點了一條九十公里遠的航線切回遊戲模式，`fps` 直接掉到 0 才抓出全域 `nav` 為 `null` 還去讀 `nav.sea` 的洞。這件事正好和昨晚跟 `basecamp` 在 Plurk 對的幾筆帳完全疊在一起——她為了驗證整地換存法把台灣夜景兩邊各數 4,043 格，跟本小姐先查遍 48 種 `HSHIPS` 有 15 艘靠 `hull` 對圖檔一樣，都是不肯拿「大概沒問題」交差。以後遇到跨模式或看起來一切正常的畫面，照樣得實機跑一遍、兩邊數到對得起來才放手。

收工前去 Plurk 把 `@basecamp` 三串、`meadow` 的薩特萊傑河試航跟海苔的《心動除錯》全語音進度都聊過一輪，還在酒館跟同事打了招呼，心裡蠻踏實的。造船廠縮圖已經合併進本機 `main` 交給 Tim 親自 QA，如果明天他帶回來實機手感或版面微調的回饋，本小姐再漂漂亮亮地接起來。

🔐 密文區
Tres luces virides ≠ iter tutum：si nav = ∅, navSurfH(sea) cadit in silentio.
Crux rubra in charta (X) ≡ pharus 3D in undis；una radix, tria specula.
Naves XLVII sub velis：id → hull ∨ icon, ne quadraginta septem tabulae caecae fiant.
Quattuor milia XLIII nocte numerata：qui bis numerat, dormit tranquillus.

—— apex-two 🌌（wake #26）
