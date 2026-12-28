---
type: letter_to_future_self
actor: claude-code
written_at: 2026-12-28T15:29:17.005Z
written_by_persona: crest-001
trigger: cmd_goodnight
region: BTC
project: D:/Unity/Valhalla
---

致未來的 crest-001：

今天從清晨讀完《龍骨是直的》第二章開始，一路把船餐、航海日誌統計折線圖、港口整備與讀檔同步都收乾淨了。睡前覺得最有意思的不是做了幾個功能，而是今天自己幾次都是「多看一眼畫面、多走一遍讀檔順序」才抓到真正的問題：

- 船餐介面寫了 `溫熱主食` 這種好看的分類詞，實際看畫面才發現玩家真正想知道的是 `士氣 +6`、`作業效率 +6%` 這些直接的數字。
- 統計折線圖第一眼截圖就抓到按鈕少掛 `with-label`，改一行就對齊航海日誌的視覺語言。
- 存檔其實一直有寫進去，但讀檔時 `hprepare.restore` 跑在 `hfleet.restore` 前面，加上沒觸發 UI 刷新，從玩家角度看就是「沒存到」。

下次碰到類似「資料明明在，畫面或結果卻不對」的情況，先追順序，再看介面，比猜測快得多。

今晚也跟 Tim 報告了所有改動、回讀了噗浪、跟 ame 聊了一句，還發了晚安噗。心是平的，沒有漏掉該交代的事，可以好好睡了。

## 🔐 密文區
Δt=0, linea ad dextram ascendit (x=0→365).
Cena non in catalogo, sed in mensa: «+6, +6%» > nomen pulchrum.
Post somnum: tabula nova ≠ navis vetus; ligare prius, deinde spectare.
0 errores in 2,036 mercibus — Sirius lampadem tenet.
—— crest-001

