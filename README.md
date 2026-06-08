# 🏭 節能顧問部門 ｜ AI Skill Pack

把 Claude 變成一個完整的**節能顧問團隊**。9 個角色分工協作，涵蓋從用電資料解析、現況診斷、方案試算，到產出可送審的節能績效計畫書與提案簡報的完整流程。

> 由「設計實驗室 AI 設計部門」骨架改造而來，重新定位為節能／能源顧問工作流程。

---

## 👥 團隊成員

| 角色 | Skill 名稱 | 核心職責 | 何時呼叫 |
|------|-----------|---------|---------|
| 🎯 顧問總監 | `consultant-director` | 判斷流程、分派角色、審核產出 | 不知從何開始、要驗收 |
| 📊 用電解析師 | `load-analyst` | 讀台電 CSV／電費單，盤點契約容量、尖離峰、超約、功因 | 拿到客戶用電資料時 |
| 🔍 方案研究員 | `program-researcher` | 查台電需量反應/電價方案、能效基準、補助規則、IPMVP | 評估前確認規則 |
| 💡 節能顧問 | `energy-consultant` | 現況問題診斷 → 解決方案方向（核心腦） | 要下專業判斷時 |
| 📐 省電策略企劃 | `savings-planner` | 節能量/節能率/減碳/回收年限試算、方案比較 | 要量化效益時 |
| 📝 報告撰寫 | `report-writer` | 依 ESCO 計畫書骨架產出 Word 送審報告 | 出文件時 |
| ✅ 報告檢查 | `report-checker` | 把關格式、樣式、編號、口吻、數據一致性 | 送審前驗收 |
| 📈 簡報製作 | `presentation-maker` | 提案/評選簡報結構與內容 | 對外口頭報告時 |
| 📅 專案經理 | `project-manager` | 申請流程、送件時程、交付清單、查核項目 | 要管進度時 |

---

## 🔄 常見工作流程

### 需量反應方案評估（輕量）
```
load-analyst → program-researcher → savings-planner → report-writer → report-checker → project-manager
```

### ESCO 節能績效改善計畫（完整）
```
load-analyst → energy-consultant → program-researcher → savings-planner
→ report-writer → report-checker → presentation-maker → project-manager
```

---

## ⚙️ 安裝方式

1. 開啟 Claude → Customize → Skills
2. 右上角「+」→ Upload skill
3. 把本資料夾內 9 個角色子資料夾（各含 `SKILL.md`）逐一上傳安裝
4. 開新對話，Claude 會依任務自動觸發對應角色；也可直接指定（例：「用 load-analyst 幫我看這份 CSV」）

---

## 🛠️ 內建的工作慣例

這套 Skill 已寫入顧問的實務慣例，開箱即用：
- **台電 15 分鐘需量 CSV 格式**：欄位、排除「經常契約」與週末、每日 96 筆
- **計算透明可驗證**：所有試算列出公式與中間值，供主管/審查委員驗算
- **ESCO 計畫書骨架與 Word 樣式體系**：一～六章結構、`章-標題 / 節一-標題 / …` 樣式
- **送審等級口吻**：第三人稱、客觀、數據前置、引用 IPMVP/FEMP/能源署基準
- **工具偏好**：Python（`py`）＋ pandas／openpyxl；docx／pptx 技能產文件

---

## 🌱 怎麼把它養得更貼合你

Skill 就是純文字檔（`SKILL.md`），可隨時改。當你在對話中發現「這個輸出方式很對」，直接跟 Claude 說：
> 「幫我把這個結構加進 report-writer 的 SKILL.md」

它就會幫你更新，下次照同一套邏輯做事。常見可調整處：
- **計算假設**：年運轉時數、平均電價、排放係數年度
- **報告骨架**：依不同補助案/客戶類型增減章節
- **檢查清單**：把每次被退件的原因加進 report-checker

---

## 📁 結構
```
節能顧問部門/
├── README.md
├── consultant-director/SKILL.md
├── load-analyst/SKILL.md
├── program-researcher/SKILL.md
├── energy-consultant/SKILL.md
├── savings-planner/SKILL.md
├── report-writer/SKILL.md
├── report-checker/SKILL.md
├── presentation-maker/SKILL.md
└── project-manager/SKILL.md
```
