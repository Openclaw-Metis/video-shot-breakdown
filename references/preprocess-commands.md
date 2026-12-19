# 前處理指令集

這些指令在本機執行，需要 ffmpeg（含 ffprobe）；切鏡偵測另需 Python。依下列順序挑選：1 至 3 所有模式都要；4 至 5 給原生影片模式；6 至 7 給影格模式；8 給影格加逐字稿模式。直接執行模式由 agent 依同樣順序執行，輸出寫進影片旁的新資料夾。

## 1. 查影片 fps 與長度

用途：確認原片幀率與總長，作為分批與時間換算的基準。

```powershell
ffprobe -v error -select_streams v:0 -show_entries stream=r_frame_rate:format=duration -of default=noprint_wrappers=1 input.mp4
```

## 2. 燒錄時間碼與幀號

用途：讓分析模型直接讀出每個影格的原片時間（到毫秒）與幀號。先燒錄，之後剪出的片段、擷取的影格與聯絡表都會保留原片時間。

Windows PowerShell：

```powershell
ffmpeg -i input.mp4 -vf "drawtext=fontfile='C\:/Windows/Fonts/consola.ttf':text='%{pts\:hms}  F%{n}':fontsize=h/14:fontcolor=white:box=1:boxcolor=black@0.7:boxborderw=12:x=24:y=24" -c:a copy input_tc.mp4
```

其他系統只替換 `fontfile` 的路徑：
- macOS：`fontfile='/System/Library/Fonts/Menlo.ttc'`
- Linux：`fontfile='/usr/share/fonts/truetype/dejavu/DejaVuSansMono.ttf'`

說明：`%{pts\:hms}` 顯示 `HH:MM:SS.mmm`，`F%{n}` 是從 0 起算的幀號；字級 `h/14` 縮進聯絡表後仍可辨識。

## 3. 偵測切鏡點

用途：用畫面差異演算法找硬切點，作為 Prompt A 的外部切點清單。影格模式下模型看不到連續動作，這份清單更重要。

```powershell
pip install scenedetect
scenedetect -i input.mp4 detect-adaptive list-scenes
```

說明：預設在目前資料夾寫出 `input-Scenes.csv`，加 `-n` 只在終端機列出。硬切偵測準確；溶接、閃白與快速搖鏡可能漏切或多切，交給 Prompt A 核對。

## 4. 依批次剪片段（原生影片模式）

用途：依分批計畫剪出每批片段。重新編碼可確保切點落在正確幀上。能在請求中設定片段起訖的模型可以略過這步。

```powershell
ffmpeg -ss 12.0 -to 27.0 -i input_tc.mp4 -c:v libx264 -crf 18 -preset veryfast -c:a aac batch_02.mp4
```

把 `12.0` 與 `27.0` 換成該批的起訖秒數。

## 5. 放慢片段（原生影片模式，介面不能調採樣率時）

用途：介面以每秒 1 幀處理影片時，放慢後等於提高對原片的採樣密度；畫面上的時間碼仍是原片時間。

```powershell
ffmpeg -i batch_02.mp4 -vf "setpts=4*PTS" -an batch_02_slow4x.mp4
```

說明：放慢 4 倍等於原片每 0.25 秒一幀；打鬥段改用 `setpts=8*PTS`。放慢版移除音訊，聲音分析另送原速的 `batch_02.mp4`。

## 6. 擷取 3x3 聯絡表（影格模式）

用途：每約 0.3 秒擷取一格，每 9 格拼成一張聯絡表；一張聯絡表對應 Prompt B 的一組 Grid。最後一張不足 9 格時會留黑格。

```powershell
mkdir sheets
ffmpeg -i batch_02.mp4 -vf "fps=10/3,scale=640:-2,tile=3x3:padding=6:color=black" -q:v 3 sheets/grid_%03d.jpg
```

說明：每格寬 640 像素，整張約 1932 × 1092；要整段一次擷取時，把 `batch_02.mp4` 換成 `input_tc.mp4`。

## 7. 擷取首幀、尾幀與極值格原圖（影格模式）

用途：聯絡表適合看節奏與構圖，細節不足；每顆鏡頭的首幀、尾幀與極值格另擷取原圖，供完整版 Image Prompt 使用。

```powershell
ffmpeg -ss 12.0 -i input_tc.mp4 -frames:v 1 -q:v 2 shot03_first.jpg
```

把 `12.0` 換成切鏡表中該鏡頭的起點；尾幀用鏡頭終點減 0.04 秒，極值格用聯絡表上該格的時間碼。

## 8. 抽出音訊（影格加逐字稿模式）

用途：只讀圖片的模型聽不到聲音。先抽出單聲道 16 kHz 音訊，交給使用者慣用的語音轉文字工具產出含時間戳的 SRT，再把 SRT 文字貼進 Prompt。

```powershell
ffmpeg -i batch_02.mp4 -vn -ac 1 -ar 16000 batch_02.wav
```

說明：逐字稿只涵蓋對白；音效、音樂與靜音點需要使用者另外標註，或在 Prompt 中標 [不可見：無音訊輸入]。
