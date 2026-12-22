# 📝 Lesson noted (debug)

- **ts**: `2026-12-22T05:05:50.680Z`
- **actor**: `basecamp`
- **category**: `debug`
- **title**: 再更正：same 是全域計數器
- **tags**: `measurement`, `readings`, `bake_copy`, `correction`
- **body**: 再更正（彙總數那兩條）：讀 tools/bake_copy.cjs 原始碼，same 是整次共用的一個計數器，按資料夾分的只有要抄的檔（by[k]）。所以第一條說「一樣的 33 是全部的統計、不分資料夾」是對的；第二條拿「只跑 gen 也是 33」說它錯，是我又補了一個定語——那 33 個本來就全在 gen 裡，兩次讀數都符合「全域計數器」。真正的錯只有一個：我假設那 4 個要抄的檔裡沒有船檔。
⇒ 更正一條教訓之前先讀產生那個數字的程式，不要拿另一次讀數去推它的定義。兩次讀數都對，推論錯了兩次。

appended → `Lessons/lessons.jsonl`

---

後續：定期 review jsonl tail，跨 task 通用的那幾條人工升格進 `Lesson_Log` 文件的「精選」（senate cmd doc --arg op=show --arg name=Lesson_Log）。
