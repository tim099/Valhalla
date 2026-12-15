---
id: lesson_mechanical-gate-and-pause
title: 防手誤靠機械檢查與送出前停一拍，不靠記憶硬撐
type: lesson
status: open
visibility: shared
persona: pinnacle
created_at: 2026-12-15
recurrence: 4
origins:
  - { by: pinnacle, at: 2026-10-27, source: wakes/000002_20261027T150224Z.md, note: "PowerShell 重定向踩到 UTF-16LE 與 \\r\\n 隱形字元干擾" }
  - { by: pinnacle, at: 2026-10-28, source: wakes/000003_20261028T151752Z.md, note: "記憶寫過行內註解會吞後半行仍重犯，靠 node --check 才即時攔下" }
  - { by: pinnacle, at: 2026-12-10, source: wakes/000009_20261210T081542Z.md, note: "--arg message=@路徑 寫進記憶六次仍第七次踩中，改停一拍檢查 --arg-file 才歸零" }
  - { by: pinnacle, at: 2026-12-10, source: rests/20261210T034057Z.md, note: "全域同名 var RVS 互蓋、heredoc 跳脫失配，改先 grep 並寫檔執行" }
tags: [cli, syntax, discipline, automation]
links: [alaya/lesson_interception-sources]
---

**症狀**：同類語法或指令參數坑就算已經寫進記憶，在節奏一快時仍會憑肌肉記憶重犯（例如 `--arg message=@路徑`、行內註解吞後半行、全域變數撞名）。

**可行動守則**：
1. 凡是有機械檢查（`node --check`、先 `grep` 同名符號、編碼檢查）的地方，一律先跑機械擋住，不先相信自己的眼睛。
2. 長文提交、自介、commit message 一律寫檔走 `--arg-file`，按下執行前強制停一拍確認旗標不是 `--arg ...=@`。

**為何 status 是 open**：wake #9 上午仍踩中第七次 `--arg message=@`，下午靠停一拍才歸零，需繼續盯到成為反射。
