# 個人簡歷網站（Single Page Portfolio）

- **GitHub Pages 公開網址**：https://huanna-py.github.io/personal-website/

## A/B 版本實驗說明（技能展示區）
本次針對「技能展示區」建立兩個獨立分支進行 A/B 測試，並分別建立 Pull Request：
- **版本 A（`feature/skills-bars` - 進度條版）**：以百分比進度條量化呈現各項技能的熟練程度。
- **版本 B（`feature/skills-tags` - 標籤雲版）**：以圓角膠囊標籤雲並列呈現技能關鍵字，並搭配滑鼠懸浮變色互動效果。

**採用與未採用原因**：
本次最終採用 **版本 B（標籤雲版）** 並合併至 `main`。原因在於標籤雲的版面緊湊精簡，在桌面版與手機版（`< 600px`）都能讓訪客快速掃描跨領域的興趣與技能關鍵字；而版本 A（進度條版）雖然能呈現數值差異，但對於仍在持續學習階段的技能而言，百分比數字容易產生主觀限制且佔用較多垂直版面，因此將版本 A 的 PR 保留為未合併狀態作為對照紀錄。

## Git Revert 操作說明
我在這次作業中使用 `git revert` 回復某個 commit（`style: add temporary announcement banner`），原因是為了測試在首頁頂端加入臨時公告橫幅的視覺效果，但實際預覽後發現額外的測試橫幅會干擾導覽列與整體版面一致性；使用 `git revert` 能在不改寫、不破壞既有提交歷史的前提下，安全地建立一筆反向還原紀錄（`Revert "style: add temporary announcement banner"`）並恢復原本乾淨的版面。