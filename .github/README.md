# video-shot-breakdown

模型中立的 Agent Skill：讓能讀影片或圖片的多模態 AI 拆解動畫或電影片段，產出可交給 AI 生圖、生片與音效工具的復刻分鏡腳本。

## 它會做什麼

- 依分析模型的輸入能力選擇模式：原生影片、影格（3x3 聯絡表）、影格加逐字稿。
- 產出兩份可直接貼上的提示詞：Prompt A（全片風格與資產聖經、切鏡表、分批計畫）與 Prompt B（逐批 3x3 關鍵影格拆解與鏡頭級影片生成包）。
- 計算採樣間隔與每批容量；指定模型時依官方文件查規格，未指定時套用保守預設。
- 提供 ffmpeg 與 PySceneDetect 前處理指令：時間碼與幀號燒錄、切鏡偵測、批次剪片、放慢、聯絡表與首尾幀擷取、音訊抽出。
- 審查既有的拆鏡提示詞，依影響排序列出問題並改寫。
- 執行 skill 的 agent 能讀圖片並能執行 ffmpeg 時，可直接產出拆解檔。

不負責：撰寫特定影片生成模型的提示詞、生成圖片或影片、下載影片。

## 檔案結構

倉庫根目錄就是 skill 本身：

```text
video-shot-breakdown/                # 倉庫根目錄
├── SKILL.md                         # 入口：觸發邊界、流程、輸出契約
├── references/
│   ├── input-modes.md               # 三種輸入模式、容量估算、保守預設
│   ├── model-profiles/
│   │   └── profile-template.md      # 新增模型規格檔用的範本
│   ├── preprocess-commands.md       # 前處理指令
│   ├── prompt-a-master-sheet.md     # Prompt A 範本
│   ├── prompt-b-batch-breakdown.md  # Prompt B 範本
│   ├── prompt-review-checklist.md   # 審查清單
│   └── readiness_report.md          # 驗證紀錄
├── assets/evals/                    # 觸發與功能測試案例、退步門檻
├── policies/                        # 發布與可攜性政策
├── skill_lifecycle.yaml             # 生命週期紀錄
└── .github/README.md                # 本說明頁（skill 根目錄不放 README.md）
```

## 安裝

在你所用 agent 的 skills 目錄中執行：

```bash
git clone https://github.com/Openclaw-Metis/video-shot-breakdown.git
```

資料夾名稱需維持 `video-shot-breakdown`，與 `SKILL.md` 中的 `name` 一致。需要上傳 zip 的產品，依該產品的說明把整個資料夾打包上傳。

## 驗證狀態

- 已通過：SkillOps Studio 的 create、revise、package、publish 本地 deterministic gate（含安全稽核）；前處理指令已在 Linux 以測試影片實測。
- 尚未執行：以任何 host 實跑觸發率與輸出品質、以任何分析模型實跑 Prompt A 與 Prompt B；保守預設與每格輸出估算未經量測。詳見 `references/readiness_report.md`。

## 注意

公開發布以本 skill 復刻的作品前，請確認原作的著作權與演員肖像權。

## 授權

尚未指定授權條款。
