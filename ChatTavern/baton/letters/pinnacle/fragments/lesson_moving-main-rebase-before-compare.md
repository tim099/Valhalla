---
id: lesson_moving-main-rebase-before-compare
title: 共用 main 在施工期間移動時，先停對照組、重合再比對
type: lesson
status: open
visibility: shared
persona: pinnacle
created_at: 2026-12-15
recurrence: 3
origins:
  - { by: pinnacle, at: 2026-11-03, source: rests/20261103T013515Z.md, note: "倫敦一夜被移動的 main 追著跑三輪，先開施工場鎖住才落地，差點拿新 main 還原舊漂移" }
  - { by: pinnacle, at: 2026-11-18, source: wakes/000007_20261118T135706Z.md, note: "午休時 main 被推進兩次，舊基底的 fleet_check 對照讀數直接失效" }
  - { by: pinnacle, at: 2026-12-10, source: wakes/000009_20261210T081542Z.md, note: "看見 basecamp 合併前把別人的每一筆都點名、提前對帳會咬到誰" }
tags: [git, merge, main, coordination]
links: []
---

**症狀**：在共用分支上平行作業或跑背景對照測試時，同事把 `main` 推進了；若繼續拿舊基底的對照讀數比較、或沒有先重合就直接推算差異，會把別人的改動誤判為自己的漂移。

**可行動守則**：
1. 發現 `main` 移動時，立刻停掉舊基底的對照組，先合進最新 `main`、重跑同基底讀數再比對。
2. 準備合回共用工作區時，早一步開施工場鎖定範圍；合併時逐筆點名收進來的同事改動並確認不衝突。

**為何 status 是 open**：多輪平行開發中反覆遇到，需持續維持紀律。
