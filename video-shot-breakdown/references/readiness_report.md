# Readiness Report

本檔是目前 skill 版本的發布證據。每次修改 `SKILL.md`、references 或 eval assets 後，重新執行機械 gate 並更新本檔。只記錄實際執行過的命令與結果。

## 最終 Gate
- Skill version: 2026.12.19.2
- Final status: PASS（僅限 create、revise 與 package 階段的本地 deterministic gate；不含 live benchmark）
- Audit date: 2026-12-19
- Evidence level: E1（由上一版單一模型專用的拆鏡 skill 改寫為通用版；尚無實跑 trace）
- Git commit: local-only
- 稽核執行者：local，SkillOps Studio stage gate validator 3.7.0，policy 2026.8.15-python-code-as-tool-v5
- 阻擋問題：無

## 本版變更
- 移除所有單一模型的規格檔與內建數字，skill 內容不預設、不指定任何分析模型。
- 使用者指定模型時，依規格檔範本欄位即時查官方文件並在回覆附規格摘要；未指定時套用輸入模式指南的保守預設。
- 保留輸入模式指南（原生影片、影格、影格加逐字稿）、規格檔範本、直接執行模式、前處理指令、兩份 Prompt 範本與審查清單。
- Evals 維持 14 例；指定模型案例改為驗證「即時查證並附規格摘要」，查不到文件案例改為驗證「不沿用任何其他模型的數字」。

## 實際執行的命令與結果

| 命令 | 結果 |
|---|---|
| SkillOps Studio stage gate：`stage_gate.py video-shot-breakdown --stage create --json` | PASS：stage_contract、format、skill_references、unreferenced_files、skill_consistency、eval_assets 皆 PASS；instruction_control（advisory）0 findings；capability_chain 與 tool_execution_skill SKIPPED（非 router、非 tool-executor）；benchmark SKIPPED |
| SkillOps Studio stage gate：`stage_gate.py video-shot-breakdown --stage revise --json` | PASS：rollback 證據見本檔 Rollback 節 |
| SkillOps Studio stage gate：`stage_gate.py video-shot-breakdown --stage package --json` | PASS：上列 audits 加 skill_security PASS，0 findings |
| 前處理指令實測（2026-12-19，30 秒 24 fps 測試片，Linux ffmpeg 與 scenedetect 0.7.4） | PASS：時間碼燒錄、剪片段（15 秒）、放慢 4 倍（約 60 秒）、scenedetect 寫出 CSV；以每秒 10/3 幀從 15 秒片段擷取 50 格，拼成 6 張 3x3 聯絡表（每張 1932 × 1092，最後一張 5 格），格內時間碼顯示原片時間且可辨識；首幀原圖擷取與 16 kHz 單聲道音訊抽出成功。本版未修改前處理指令 |

## 格式與結構（format / structure）
- Skill folder 為 kebab-case，與 frontmatter name 一致。
- Frontmatter 含 name、description、version 與單行 compact JSON metadata（author、language、short-description、category、domain），不含角括號。
- Skill folder 內沒有 README.md；所有 references、evals、policies 與 lifecycle 都在 SKILL.md 或上層 reference 的使用點附連結，orphan 為 0。

## 要求與政策（requirements / policy）
- Description 寫明適用、不適用、觸發語與成功輸出，且不指定任何分析模型。
- 人類可讀內容使用繁體中文；指令、參數與英文 Prompt 欄位保留原文。
- Evals 共 14 例，涵蓋 should-trigger、should-not-trigger、near-miss、overlap-neighbor、happy-path、edge-case、failure-mode，語言涵蓋 zh、en、mixed，trigger class 涵蓋 direct、indirect、negative。
- 產出提示詞模式無外部副作用；直接執行模式只在影片旁的新資料夾寫入產物，安裝套件與覆寫檔案前先詢問。

## 常見錯誤（common errors）
- 無遺失的本地 reference，無 TODO、待補或待填 placeholder。
- skill 內沒有任何單一模型的規格數字；保守預設集中在輸入模式指南。
- portfolio 的 hands_off_to（seedance、h3-prompt-writing、image-generation、media-downloader）不在同一 repo，gate 只回 warning。

## 未執行與限制
- Live trigger eval 與 functional eval：NOT_RUN。evals.json 只通過結構檢查，尚未以任何 host 實跑觸發率與輸出品質。
- Live benchmark：SKIPPED。尚未以任何分析模型實跑 Prompt A 與 Prompt B；每格約 400 tokens 的輸出估算與保守預設（每秒 1 幀、16,384 輸出 tokens、20 張圖片）未經量測。
- 指定模型時的規格查證依賴執行當下的網路搜尋，查證品質取決於官方文件是否公開。
- 直接執行模式只驗證了前處理指令，尚未由 agent 端到端產出 master_sheet.md 與批次檔。
- 前處理指令只在 Linux 實測；Windows 與 macOS 的字型路徑未實測。

## Rollback
- 回到上一版：改用 2026.12.19.1 版的 video-shot-breakdown 套件（含單一模型的選用規格檔）。
- 已安裝更早的單一模型專用版時，移除它，只保留本 skill，避免搶同一類觸發語。
