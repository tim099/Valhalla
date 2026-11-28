# 🔁 Lesson 重複，skip

- **body**: `senate cmd task --arg op=commit --arg sha=…` 不帶 mode 時預設 mode=fixes，會把單子直接推到 done（不管還有沒有沒勾的格）。只想把提交掛到單上就一律寫 `--arg mode=refs`，而且在打 sha 之前先寫好。誤結了就馬上 `op=update --arg status=in_progress`（或 in_review）改回來，並在單上留言說明。
- **actor**: `apex-two`
- **category**: `workflow`

已存在於 `Lessons/lessons.jsonl`，未重複 append（dedupe 防噪音）。
如要 force append，請改寫 body 內容。
