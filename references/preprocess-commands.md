# 前處理指令集

這些指令在本機執行，需要 ffmpeg（含 ffprobe）；scenedetect 切鏡偵測另需 Python，沒有時用 3b 的 ffmpeg 備援。依下列順序挑選：1 至 3 所有模式都要；4 至 5 給原生影片模式；6 至 7 給影格模式，6b 總覽圖給 Prompt A 或直接執行的總表階段；8 至 9 給影格加音訊文字模式，9 是影片含音軌時的音訊分析。直接執行模式由 agent 依同樣順序執行，輸出寫進影片旁的新資料夾。

實測範圍：除步驟 3 的 scenedetect 外，本頁指令已在 Windows PowerShell 5.1 原樣執行成功；步驟 1 至 5 與 8 另在 Linux 實測過；新增的 3b、6b、9 與改寫後的 6、7 尚未在 Linux 與 macOS 實測。需要解析 ffmpeg 的分析結果時，一律寫入檔案（`metadata=print:file=`、`ametadata=print:file=`），再讀檔；PowerShell 5.1 以 `2>&1` 擷取 ffmpeg 的 stderr 會把每行包成錯誤物件，不要用它解析。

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

## 3b. 切鏡偵測備援（不安裝套件）

用途：scenedetect 未安裝、或使用者不同意安裝時，用 ffmpeg 內建的畫面差異分數找硬切點。

```powershell
ffmpeg -i input.mp4 -vf "select='gt(scene,0.3)',metadata=print:file=cuts_ffmpeg.txt" -an -f null -
```

說明：`cuts_ffmpeg.txt` 中每個 `pts_time` 就是一個切點；門檻 0.3 適合硬切，漏切時可降到 0.2。結果為 0 個切點或明顯少於畫面印象時，先用 6b 的總覽圖確認是否為一鏡到底、材質或場景連續變形（Morph）或長溶接；這類轉場沒有單一切點，改在 Prompt A 的長鏡頭段落表分段。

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

用途：每批各擷取一組聯絡表，每 N 幀一格（約 0.3 秒），每 9 格拼成一張；一張聯絡表對應 Prompt B 的一組 Grid。每批第一格固定是該批首幀，最後一張不足 9 格時會留黑格。

```powershell
mkdir sheets
ffmpeg -ss 2.98 -to 6.98 -i input_tc.mp4 -vf "select='not(mod(n\,7))',scale=640:-2,tile=3x3:padding=6:color=black" -fps_mode vfr -q:v 3 sheets/b02_%03d.jpg
```

`-ss` 填本批首幀時間減半個幀時長，`-to` 填下一批首幀時間減半個幀時長（24 fps 的半幀約 0.02 秒；範例為首幀 3.000 秒、下一批首幀 7.000 秒），確保邊界幀被包含、下一批的首幀不被包含；`b02` 換成批次編號。片長只有一批時刪掉 `-ss` 與 `-to`。

N 取原片幀率乘 0.3 後四捨五入，替換指令中的 `7`：

| 原片幀率 | N | 格間隔 | 每張聯絡表涵蓋 |
|---|---|---|---|
| 23.976 / 24 | 7 | 約 0.29 秒 | 63 幀，約 2.63 秒 |
| 25 | 8 | 0.32 秒 | 72 幀，2.88 秒 |
| 29.97 / 30 | 9 | 0.30 秒 | 81 幀，2.70 秒 |
| 50 | 15 | 0.30 秒 | 135 幀，2.70 秒 |
| 59.94 / 60 | 18 | 0.30 秒 | 162 幀，2.70 秒 |

說明：
- 每格寬 640 像素，整張約 1932 × 1092。本批首幀為原片第 S 幀時，第 k 張聯絡表第 j 格是原片第 S + ((k−1)×9 + (j−1))×N 幀，可與格內燒錄的幀號互相驗證。
- 逐批擷取讓批次邊界（切點或長鏡頭段落邊界）不必對齊任何聯絡表；整段一次擷取再分批，會讓聯絡表跨在兩批之間，也會漏掉批次首幀。
- `-fps_mode` 需要 ffmpeg 5.1 以上；較舊版本改用 `-vsync vfr`。不要改回 `fps=10/3`：它的第一格不是首幀，格間隔也會在 N 與 N+1 幀之間跳動。

## 6b. 擷取全片總覽圖（Prompt A 與直接執行的總表階段）

用途：每秒一格、每 45 格拼成一張 5x9 總覽圖，一張圖看完 45 秒的結構，用於總表階段判讀場景、資產、轉場與分段；逐格細節仍用步驟 6 的聯絡表。

```powershell
ffmpeg -i input_tc.mp4 -vf "fps=1,scale=384:-2,tile=5x9:padding=4:color=black" -fps_mode vfr -q:v 3 overview_%02d.jpg
```

說明：每格寬 384 像素，整張約 1936 × 1976，格內時間碼仍可辨識；片長每多 45 秒多一張。片長超過 10 分鐘時，把 `fps=1` 改成 `fps=1/2`，每張涵蓋 90 秒。

## 7. 擷取首幀、尾幀與極值格原圖（影格模式）

用途：聯絡表適合看節奏與構圖，細節不足；每顆鏡頭的首幀、尾幀與極值格另擷取原圖，供完整版 Image Prompt 使用。

```powershell
ffmpeg -ss 12.0 -i input_tc.mp4 -frames:v 1 -q:v 2 shot03_first.jpg
```

把 `12.0` 換成切鏡表中該鏡頭或段落的起點；極值格用聯絡表上該格的時間碼。

尾幀用鏡頭終點減 1.5 個幀時長（24 fps 減 0.0625 秒、30 fps 減 0.05 秒）。減太少會擷取到切點那一幀，也就是下一顆鏡頭的首幀：24 fps 的一幀約 0.042 秒，減 0.04 秒就會發生。

```powershell
ffmpeg -ss 2.9375 -i input_tc.mp4 -frames:v 1 -q:v 2 shot01_last.jpg
```

整段影片的最後一幀改用從片尾倒數的寫法；以片長減一點秒數的方式可能超出最後一幀而沒有輸出。

```powershell
ffmpeg -sseof -0.5 -i input_tc.mp4 -update 1 -q:v 2 clip_last.jpg
```

長鏡頭段落沒有切點，尾幀就是與下一段共用的邊界幀：以邊界幀時間減半個幀時長擷取（例：邊界幀在 3.000 秒、24 fps 時用 `-ss 2.98`），同一張圖也當作下一段的首幀。

擷取後核對原圖左上角的幀號：硬切鏡頭的尾幀幀號等於下一顆鏡頭首幀幀號減 1；長鏡頭段落的尾幀幀號等於共用邊界幀幀號。

## 8. 抽出音訊（影格加音訊文字模式）

用途：只讀圖片的模型聽不到聲音。先抽出單聲道 16 kHz 音訊，交給使用者慣用的語音轉文字工具產出含時間戳的 SRT，再把 SRT 文字貼進 Prompt。

```powershell
ffmpeg -i batch_02.mp4 -vn -ac 1 -ar 16000 batch_02.wav
```

說明：逐字稿只涵蓋對白；音效、音樂與靜音點由步驟 9 的音訊分析表補上，兩者都沒有時在 Prompt 中標 [不可見：無音訊輸入]。

## 9. 音訊分析（影片含音軌時）

用途：分析模型或執行本 skill 的 agent 聽不到聲音時，用 ffmpeg 把音軌轉成可讀的時間資料與頻譜圖，產出音訊分析表，作為 Prompt 的聲音來源。先確認有沒有音軌；沒有輸出就表示無音軌，跳過本步驟。

```powershell
ffprobe -v error -select_streams a -show_entries stream=codec_name,channels,sample_rate -of csv=p=0 input.mp4
```

靜音點（Audio Drop）：

```powershell
ffmpeg -i input.mp4 -vn -af "silencedetect=noise=-30dB:d=0.1,ametadata=print:file=silence.txt" -f null -
```

每 0.5 秒一筆的音量包絡（RMS dB）：

```powershell
ffmpeg -i input.mp4 -vn -af "aresample=16000,aformat=channel_layouts=mono,asetnsamples=n=8000:p=0,astats=metadata=1:reset=1,ametadata=print:key=lavfi.astats.Overall.RMS_level:file=rms_0p5s.txt" -f null -
```

附時間軸的頻譜圖：

```powershell
ffmpeg -i input.mp4 -lavfi "showspectrumpic=s=1800x400:legend=1:scale=log" spectrum.png
```

判讀與證據等級：
- `silence.txt` 的 `lavfi.silence_start`、`lavfi.silence_end` 與音量包絡的低谷、峰值、規律重音間距，屬於 [觀察]；片尾仍在靜音時不會有 `silence_end`，以片長作為結束，可直接寫進音訊分析表與聲音欄位的時間點。
- 頻譜圖上的水平諧波線表示有音高的樂器或人聲，垂直亮線表示打擊或撥奏的瞬態，約 16 kHz 以上整片截斷表示有損壓縮；這些判讀屬於 [觀察]。
- 樂器、曲風、BPM 與情緒由上述資料推得，屬於 [推論]，要附依據（例：重音約每 1.5 秒一次，推為 80 BPM 的兩拍或 120 BPM 的三拍）。
- 對白內容：本機已安裝語音轉文字工具時才轉錄，產出含時間戳的 SRT；需要安裝套件或下載模型時先詢問使用者。沒有轉錄時，對白欄位標 [不可見：未轉錄]，但仍可依音量包絡標出有聲段落。
