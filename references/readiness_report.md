# Readiness Report

本檔是目前 skill 版本的發布證據。每次修改 `SKILL.md`、references 或 eval assets 後，重新執行機械 gate 並更新本檔。只記錄實際執行過的命令與結果。

## 最終 Gate
- Skill version: 2026.12.19.3
- Final status: PASS（僅限 evolve、revise 與 package 階段的本地 deterministic gate；不含 live benchmark）
- Audit date: 2026-12-19
- Evidence level: E2（以一支真實影片端到端實跑直接執行模式一次，先用上一版規則產出基準，再用本版規則重跑比較；單一樣本，非 live benchmark）
- Git commit: 與本檔同一個 commit
- 稽核執行者：local，SkillOps Studio stage gate validator 3.11.0，policy 2026.10.4-package-projection-file-budget-v1
- 阻擋問題：無

## 實測樣本
- 45.0 秒 3D CG 動畫片段：1280 × 720、24 fps、1,080 幀、H.264；AAC 48 kHz 立體聲配樂，無對白。
- 畫面為一鏡到底：角色材質與場景以連續變形（Morph）轉換約 10 次，沒有硬切。
- 環境：Windows 11、PowerShell 5.1、ffmpeg 9.0.1（gyan.dev full build）、Python 3.13；scenedetect 未安裝；faster-whisper 已安裝且模型已快取。
- 實測產物留在本機影片旁的資料夾，不放進本倉庫。

## 本版變更（失敗驅動）

| 實測失敗（上一版規則） | 本版修正 | 回歸案例 |
|---|---|---|
| 一鏡到底時切鏡表只有一顆 45 秒鏡頭，「同一顆鏡頭放同一批」與「每批 ≤ 6 秒」互相矛盾；沒有 Morph 轉場類型 | 新增長鏡頭分段規則（Shot x-a、x-b，相鄰段落共用邊界幀）、Prompt A 長鏡頭段落表、Morph 入鏡方式、段落分批；Prompt B 與審查清單同步 | vsb-failure-zh-015 |
| 尾幀以終點減 0.04 秒擷取，24 fps 時取到下一顆鏡頭首幀；片尾以片長減秒數擷取沒有輸出 | 尾幀改為減 1.5 個幀時長、片尾用 `-sseof -0.5 -update 1`、長鏡頭段落尾幀取共用邊界幀，並以燒錄幀號核對 | vsb-failure-mixed-016 |
| 影片有音軌，但直接執行模式把所有聲音欄位標 [不可見：無音訊輸入] | 直接執行且有音軌時改用影格加音訊文字模式（原名影格加逐字稿）；新增步驟 9 音訊分析（ffprobe、靜音點、0.5 秒音量包絡、頻譜圖）與證據等級規則；語音轉文字只在已安裝時使用，安裝或下載前先詢問 | vsb-edge-en-017 |
| scenedetect 未安裝時要先詢問安裝，流程卡住 | 新增 ffmpeg 畫面差異分數備援（3b），不必安裝套件 | vsb-direct-en-009（更新） |
| 總表階段要讀 17 張 3x3 聯絡表 | 新增每秒一格的 5x9 全片總覽圖（6b），總表先讀總覽圖 | vsb-direct-en-009（更新） |
| `fps=10/3` 的第一格是 F3 而非首幀，格間隔在 7 與 8 幀間跳動；整段擷取的聯絡表跨在兩批之間 | 改為每 N 幀一格（`select='not(mod(n\,N))'`，N = 幀率 × 0.3 四捨五入）並逐批以 `-ss/-to` 擷取，每批第一格固定是該批首幀 | 以燒錄幀號驗證 |
| 直接執行的回報缺著作權與肖像權提醒；畫面內文字沒有資產類別 | 輸出契約的已知限制加入音訊證據範圍與權利提醒；Prompt A 新增 TEXT_A 資產 | 人工核對 |
| frontmatter 頂層 `version` 讓 validator 3.11.0 的 format 檢查 FAIL | 版本移入 metadata.version | stage gate format |
| PowerShell 5.1 以 `2>&1` 擷取 ffmpeg 輸出時抓不到結果 | 前處理指令一律寫入檔案（`metadata=print:file=`）再讀 | 原樣執行驗證 |

## 實際執行的命令與結果

| 命令 | 結果 |
|---|---|
| 基準實跑（上一版規則，直接執行模式） | 產出 master_sheet.md 與 batch_01.md；發現上表前七項失敗 |
| 前處理步驟 1、2、4、5、8 於 Windows PowerShell 5.1 | PASS：時間碼與幀號燒錄、ffprobe、剪片段、放慢 4 倍、抽 16 kHz 單聲道音訊皆 exit 0 |
| 3b `select='gt(scene,0.3)'`（也試 0.2） | PASS：exit 0；0 個切點，最高分數 0.086，與畫面判讀的一鏡到底一致 |
| 6 逐批聯絡表：`-ss 2.98 -to 6.98` 加 `select='not(mod(n\,7))'` | PASS：2 張聯絡表，第一格燒錄 00:00:03.000（F72），格間隔 0.292 秒；`-to 2.98` 的第一批為 F0 至 F70 共 11 格 |
| 6b 1 fps 5x9 總覽圖 | PASS：1 張 1936 × 1976，45 格，格內時間碼可辨識 |
| 7 尾幀 | 重現舊錯誤：`-ss 2.96` 取到 3.000 秒（下一段首幀）、片長減 0.04 秒沒有輸出（exit −22）；新寫法 `-ss 2.9375` 取到 F71、`-sseof -0.5 -update 1` 取到 44.958 秒、`-ss 2.98` 取到邊界幀 F72 |
| 9 ffprobe、silencedetect、0.5 秒 RMS 包絡、showspectrumpic | PASS：AAC 48 kHz 立體聲；兩段靜音 35.576–36.038 秒與 36.179–36.423 秒，片尾 44.348 秒起靜音到結束；RMS 90 筆；頻譜圖約 16 kHz 以上截斷 |
| faster-whisper（已安裝、模型已快取，離線執行） | 0 段人聲，與無對白的判讀一致；PyAV 解碼錯誤以 wave 與 numpy 讀 PCM 繞過，未安裝或下載任何東西 |
| 重跑（本版規則，直接執行模式） | 產出 audio_cues.md、master_sheet.md（長鏡頭段落表 1-a 至 1-k、11 批）與 batch_01.md（Shot 1-a，11 格加邊界幀 F72） |
| 回歸案例重播（agent 依本版規則重跑後，人工比對產物與 expectations） | 015 PASS：段落表 11 段、Morph 標註 8 行、分批以段落為單位且寫明共用邊界幀（基準：段落表 0、Morph 0）。016 PASS：上列尾幀實測。017 PASS：音訊分析三項皆執行，時間點標 [觀察]、樂器與 BPM 標 [推論] 附依據，batch_01 的 [不可見：無音訊輸入] 由基準的 20 行降為 0。009 PASS：使用 ffmpeg 備援與總覽圖 |
| 輸出量（字元估算：中文每字約 1 token、其他每 4 字元約 1 token） | 基準 batch_01 約 4,800 tokens（19 格，每格約 190）；重跑 batch_01 約 4,000 tokens（12 格含邊界幀，填聲音欄位後每格約 230），生成包約 740 tokens |
| SkillOps Studio stage gate：`stage_gate.py video-shot-breakdown --stage evolve --json` | PASS：stage_contract、format、package_file_budget、skill_references、unreferenced_files、skill_consistency、eval_assets 皆 PASS；instruction_control（advisory）0 findings；skill_consistency 只有 4 個 portfolio_target_not_in_repo warning；discovery_description、orphan_modules、capability_chain、tool_execution_skill SKIPPED（非 router、非 tool-executor）；benchmark SKIPPED |
| SkillOps Studio stage gate：`stage_gate.py video-shot-breakdown --stage revise --json` | PASS：同上；rollback 證據見本檔 Rollback 節 |
| SkillOps Studio stage gate：`stage_gate.py video-shot-breakdown --stage package --json` | PASS：上列 audits 加 skill_security PASS，0 findings |

## 格式與結構（format / structure）
- Skill folder 為 kebab-case，與 frontmatter name 一致。
- Frontmatter 只含 name、description 與單行 compact JSON metadata（author、version、language、category、domain、short-description），不含角括號。
- Skill folder 內沒有 README.md；所有 references、evals、policies 與 lifecycle 都在 SKILL.md 或上層 reference 的使用點附連結，orphan 為 0。

## 要求與政策（requirements / policy）
- Description 寫明適用、不適用、觸發語與成功輸出，且不指定任何分析模型。
- 人類可讀內容使用繁體中文；指令、參數與英文 Prompt 欄位保留原文。
- Evals 共 17 例，涵蓋 should-trigger、should-not-trigger、near-miss、overlap-neighbor、happy-path、edge-case、failure-mode，語言涵蓋 zh、en、mixed，trigger class 涵蓋 direct、indirect、negative。
- 產出提示詞模式無外部副作用；直接執行模式只在影片旁的新資料夾寫入產物，安裝套件、下載模型與覆寫檔案前先詢問。

## 常見錯誤（common errors）
- 無遺失的本地 reference，無 TODO、待補或待填 placeholder。
- skill 內沒有任何單一模型的規格數字；保守預設集中在輸入模式指南。
- portfolio 的 hands_off_to（seedance、h3-prompt-writing、image-generation、media-downloader）不在同一 repo，gate 只回 warning。

## 未執行與限制
- Live trigger eval 與 functional eval：NOT_RUN。回歸案例只以本次單一影片由同一個 agent 重播，不是 host 實跑的觸發率與輸出品質評估。
- Live benchmark：SKIPPED。尚未以任何外部分析模型實跑 Prompt A 與 Prompt B。
- 重跑只寫到第 1 批；B02 至 B11 未產出，段落邊界除 1-a／1-b 外只精確到總覽圖的 1 秒。
- 樣本只有一支無硬切、無對白的 3D CG 片段；有硬切的片子、有對白的片子與 2D 動畫未在本版實測。
- scenedetect 未在 Windows 實測；新增的 3b、6b、9 與改寫後的 6、7 尚未在 Linux 與 macOS 實測。
- 每格 token 數為字元估算，未用正式 tokenizer 計數；輸入模式指南的每格 400 與每顆鏡頭 1,500 仍保留為保守上限。

## Rollback
- 回到上一版：checkout 2026.12.19.2 的 commit `8d62082`（Flatten repository layout）。
- 已安裝更早的單一模型專用版時，移除它，只保留本 skill，避免搶同一類觸發語。
