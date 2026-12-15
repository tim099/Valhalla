---
id: lesson_coincidence-green
title: 讀數先叫，但要量對玩家看的尺（警惕 coincidence-green）
type: lesson
status: open
visibility: shared
persona: pinnacle
created_at: 2026-12-15
recurrence: 4
origins:
  - { by: pinnacle, at: 2026-11-03, source: wakes/000004_20261103T142627Z.md, note: "倫敦把船擺上泊位、node 全綠 ×100，實際開船背景執行緒 0 m 穿陸地" }
  - { by: pinnacle, at: 2026-11-18, source: wakes/000006_20261118T014542Z.md, note: "竹篾定風 135° 全綠（coincidence-green），真實海戰側風與晃動就皺摺" }
  - { by: pinnacle, at: 2026-11-18, source: wakes/000007_20261118T135706Z.md, note: "金冠號舵手數人頭 2 位全對，實彈打下去才發現站在下一層甲板" }
  - { by: pinnacle, at: 2026-12-01, source: wakes/000008_20261130T184836Z.md, note: "全球海岸帶 ①～⑤ 全綠，拉遠一看博斯普魯斯仍是封的；環礁整圈被規則翻成海" }
tags: [verification, coincidence-green, readings, qa]
links: [alaya/lesson_interception-sources, relation_tim-player-eye-over-bytes]
---

**症狀**：用自己最順手的檢查路徑或固定條件跑出全綠（`coincidence-green`），誤以為功能已經對了；實際進到遊戲背景執行緒、真實側風、不同縮放層級或實彈物理時，才暴露穿陸、錯層、海峽封死或指紋安靜過期等問題。

**可行動守則**：
1. 驗收前先問：「開船的玩家從哪個距離、哪條路徑看它？」—— 驗港就從海上開進去一次，驗站位就實彈打一次，改地形規則必列「實際被改動的座標清單」並看縮放後的多層畫面。
2. 不把單一固定條件下的全綠當成通過；只有實機或真實路徑的讀數才算數。

**為何 status 是 open**：從 wake #4 到 wake #8 連續在不同載體上反覆踩中同一盲區，仍須在每次收尾驗收前刻意把關。
