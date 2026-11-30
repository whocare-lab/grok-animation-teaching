# 用程式碼拍動畫：AI 教學影片產線（附可複製提示詞）

不開剪輯軟體，畫面、字幕、配音全部由程式產生。先看下面兩支，打開就能播放。

- 作者：石頭哥（方格子 [https://vocus.cc/user/@iiStone](https://vocus.cc/user/@iiStone)）
- 元智DBA博士生｜教育部部定講師｜27年半導體品管副處｜元智大學業師｜明新科大講師
- 線上講義：<https://whocare-lab.github.io/claude-animation-teaching/>

---

## 先看兩支影片

### 1. 江之島電鐵線・夕陽海景列車

[![江之島電鐵綠色列車沿海岸駛過，夕陽映在海面上](examples/enoden-sunset/still.jpg)](https://whocare-lab.github.io/claude-animation-teaching/enoden-sunset.html)

**[立即播放](https://whocare-lab.github.io/claude-animation-teaching/enoden-sunset.html)**

26 秒、1920×1080、Three.js、無旁白。打開即播放；點畫面可重播。

- [enoden-sunset.html](enoden-sunset.html)（根目錄，可播放）
- [storyboard.json](storyboard.json)（根目錄分鏡）
- [examples/enoden-sunset/storyboard.json](examples/enoden-sunset/storyboard.json)
- [prompts/enoden-sunset.md](prompts/enoden-sunset.md)

### 2. 英文文獻輕鬆讀：免費 AI Skill close-reading

[![英文文獻輕鬆讀開場：每週都要讀多篇英文文獻](examples/close-reading/still-01.jpg)](https://whocare-lab.github.io/claude-animation-teaching/close-reading.html)

**[立即播放](https://whocare-lab.github.io/claude-animation-teaching/close-reading.html)**

打開即開始播放畫面。若瀏覽器擋住聲音，第一次點擊會從當時的時間開始語音；再點一次，從 0 重播。

54 秒、1920×1080、Canvas＋GSAP、含語音解說。結尾有石頭哥品牌。

[![彩色標註 PDF，黃綠藍紅四色](examples/close-reading/still-02.jpg)](https://whocare-lab.github.io/claude-animation-teaching/close-reading.html)
[![結尾畫面：下次精讀，先讓它幫你理一次，下方是石頭哥品牌](examples/close-reading/still-end.jpg)](https://whocare-lab.github.io/claude-animation-teaching/close-reading.html)

- [close-reading.html](close-reading.html)（根目錄，可播放）
- [examples/close-reading/storyboard.json](examples/close-reading/storyboard.json)
- [examples/close-reading/narration.json](examples/close-reading/narration.json)
- [prompts/close-reading.md](prompts/close-reading.md)

## 這兩支的完整提示詞

### 江之島電鐵線・夕陽海景列車

```text
你是一位專業的電影感動畫導演與 Three.js 工程師。請為我製作一支「江之島電鐵線（Enoden）夕陽海景列車」的短片。

【1. 角色與觀眾】
- 角色：電影感動畫導演
- 觀眾：喜歡灌籃高手、鎌倉風景、或想看程式碼生成動畫的人
- 語氣：電影感、安靜而優美
- 深度：以畫面與氛圍為主，旁白極少或無旁白

【2. 成品規格】
- 解析度：1920 × 1080（橫式電影感）
- 幀率：30 fps
- 總長度：約 24–30 秒
- 輸出形式：單一自包含 HTML 檔（Three.js），可直接在瀏覽器開啟播放

【3. 設計系統】
- 主色調：夕陽金橙、海面深藍、Enoden 經典綠白車身
- 光線：黃金時刻轉黃昏，海面有反射
- 風格：電影感、真實氛圍、略帶懷舊（呼應灌籃高手）
- 字型（如有字幕）：Noto Sans TC

【4. 分鏡 JSON（請先產出）】
請先產出完整 storyboard.json，再寫程式。建議結構如下（可微調）：

{
  "scenes": [
    {
      "id": "scene-01",
      "duration_sec": 5,
      "visual_intent": "夕陽下的海面與遠方 Enoden 列車駛來",
      "camera": "低角度海景，列車由遠而近",
      "transition_in": "fade"
    },
    {
      "id": "scene-02",
      "duration_sec": 6,
      "visual_intent": "列車經過平交道，警報燈閃爍，欄杆放下",
      "camera": "平交道側邊跟拍",
      "transition_in": "cut"
    },
    {
      "id": "scene-03",
      "duration_sec": 8,
      "visual_intent": "列車駛過鎌倉高校前站月台，可見站名與海景",
      "camera": "月台或軌道側邊，列車通過",
      "transition_in": "smooth"
    },
    {
      "id": "scene-04",
      "duration_sec": 7,
      "visual_intent": "列車沿海岸線繼續前行，夕陽灑在車窗與海面上",
      "camera": "車內或車外追蹤鏡頭",
      "transition_in": "fade"
    }
  ]
}

【5. 動畫語彙】
- 列車移動：平滑且有速度感
- 海面：輕微波浪與夕陽反射
- 平交道：警報燈閃爍、欄杆動畫
- 緩動：以自然慣性為主，避免過度彈跳
- 整體節奏：安靜、電影感，不要太快

【6. 技術約束】
- 使用 Three.js（建議 WebGL 或 WebGPU）
- 所有模型、材質、燈光、海面、天空、列車皆以程式碼生成
- 禁止使用外部圖片、GLTF、音檔
- 禁止 Math.random() 與 Date.now()，確保每次渲染結果一致
- 程式需可直接在瀏覽器開啟並自動播放

【7. 素材規則】
- Enoden 列車外觀：以經典綠白配色為主（可程序化簡化）
- 站名「鎌倉高校前」需可辨識
- 場景包含：平交道、海岸線、夕陽、海面反射
- 全部元素皆以程式生成

【8. 驗收標準】
完成後請自行檢查：
1. 列車是否順暢通過場景
2. 平交道與站台是否清楚可辨
3. 夕陽與海面氛圍是否到位
4. 畫面是否有明顯穿模或閃爍
5. 總長度是否落在 24–30 秒

請依以下順序執行：
1. 先產出完整的 storyboard.json
2. 再產出可直接執行的單一 HTML 檔（含 Three.js 程式碼）
```


### 英文文獻輕鬆讀｜主提示詞

```text
你是專業的教學動畫導演。請為「英文文獻輕鬆讀：免費 AI Skill close-reading」製作一支橫式教學影片。

【1. 角色與觀眾】
- 角色：教學動畫導演
- 觀眾：博士生、研究生、需要精讀英文文獻的人
- 語氣：清晰、實用、有點親切

【2. 成品規格】
- 解析度：1920 × 1080
- 幀率：30 fps
- 總長度：約 45–60 秒
- 形式：自包含 HTML（GSAP 或 Three.js 皆可）

【3. 設計系統】
- 主色：深藍 #0D1B2A、強調色 #00D4FF、卡片白
- 字型：Noto Sans TC
- 風格：清晰卡片式教學動畫

【4. 分鏡 JSON（請先產出）】
請產出完整 storyboard.json，建議結構：
- 開場：痛點（每週要讀多篇英文文獻）
- 介紹 Skill：上傳 PDF + 說「請精讀這篇文獻」
- 三大產出：
  1. 精讀卡（.md）— 固定格式、含主張/證據/詮釋
  2. 彩色標註 PDF — 黃綠藍紅四色
  3. 逐段中英對照
- 使用方式：GitHub 連結 whocare-lab/close-reading
- 結尾：鼓勵試用

【5. 動畫語彙】
- 卡片進出使用 0.6s ease-out
- 重點文字以數字或關鍵詞突出
- 避免隨機動畫

【6. 技術約束】
- 禁止 Math.random() 與 Date.now()
- 全部以程式碼生成

【7. 驗收標準】
- 三大功能清楚可辨
- 節奏適合教學
- 總長控制在 60 秒內

請先產出 storyboard.json，再產出完整可執行的 HTML 檔。
```


### 英文文獻輕鬆讀｜後續微調

```text
後續微調（同一支影片）：

一、整部影片幫我添加語音解說。
二、希望最後一頁底下簡短一點，幫我石頭哥呈現品牌形象。
石頭哥 元智DBA博士生｜教育部部定講師｜27年半導體品管副處｜元智大學業師｜明新科大講師
https://vocus.cc/user/@iiStone

三、HTML 第一頁不要「點一下播放」全畫面。打開就直接開始播放畫面。
```


---

## 一、這套方法在做什麼

語言模型不會畫圖，但很會寫「描述」。影片其實是每秒 30 張圖快速播放，每一張長什麼樣子，只由「現在是第幾秒」決定：

```
frame(t) = f(狀態, t)
```

所以可以用 HTML + CSS + GSAP（或 Remotion、Manim）寫出「第幾秒、哪個東西、移到哪裡」，讓瀏覽器畫出每一格，再用程式逐格截圖、交給 ffmpeg 合成影片。這叫做宣告式動畫。

講義整理自一支網路教學影片（作者未於影片中具名），提示詞為石頭哥依影片架構重新撰寫。

## 二、產線七步驟

| 步驟 | 做什麼 | 重點 |
|---|---|---|
| 1 選對模型 | 複雜整支用較強的模型，日常微調用較快的模型 | 以官方模型頁為準 |
| 2 八參數提示詞 | 一次給齊規格（見第三節） | 形容詞換成數字 |
| 3 分鏡 JSON | 先產出分鏡表，再寫程式 | 畫面、配音、字幕都照同一份資料走 |
| 4 畫面＋自我修正 | 渲染、截圖、讓模型自己檢查再修 | 品質差距主要在這一步 |
| 5 配音 | 加停頓、呼吸、語氣標註 | 機械感多半來自語調太平 |
| 6 對齊字幕 | 用 Whisper 取得每個字的時間戳 | 文字以原稿為準，Whisper 只提供時間 |
| 7 渲染成片 | 逐格截圖，ffmpeg 合成 MP4 | 同一個 t 每次畫面要相同 |

## 三、提示詞的八個參數

1. **角色與觀眾**：給誰看，決定語氣和用詞
2. **成品規格**：解析度、fps、總長，寫死
3. **設計系統**：色票、字型、間距，前後一致
4. **分鏡 JSON**：整支影片的藍圖
5. **動畫語彙**：緩動曲線、轉場、節奏
6. **技術約束**：指定引擎；禁用 `Math.random()`、`Date.now()`
7. **素材規則**：來源、授權、截圖尺寸
8. **驗收標準**：要求模型自己截圖檢查字超框、未對齊、中文變方塊

一句話記住：**形容詞不如數字**。「動畫流暢一點」不如寫「進場 0.6 秒 ease-out」。

## 四、提示詞清單

| 代號 | 用途 | 檔案 |
|---|---|---|
| A | 八參數總提示（教學長片，橫式） | [prompts/A-eight-params.md](prompts/A-eight-params.md) |
| B | 分鏡 JSON 產生器 | [prompts/B-storyboard-json.md](prompts/B-storyboard-json.md) |
| C | 完整產線：畫面→配音→字幕→MP4 | [prompts/C-full-pipeline.md](prompts/C-full-pipeline.md) |
| D | 自我驗收回圈 | [prompts/D-self-check.md](prompts/D-self-check.md) |
| E | 配音稿標註 | [prompts/E-voice-script.md](prompts/E-voice-script.md) |
| F | 逐字字幕對齊 | [prompts/F-subtitle-align.md](prompts/F-subtitle-align.md) |
| G | 24 秒直式 Reels 版 | [prompts/G-reels-24s.md](prompts/G-reels-24s.md) |
| 案例 1 | 江之島電鐵線完整提示詞 | [prompts/enoden-sunset.md](prompts/enoden-sunset.md) |
| 案例 2 | 英文文獻輕鬆讀（主提示詞＋後續微調） | [prompts/close-reading.md](prompts/close-reading.md) |

建議順序：教學長片 B → A 或 C → D → E → F。24 秒 Reels 用 G，要配音與 MP4 時接 C，並註明「規格依 G」。

線上頁面可以把每一段直接複製：<https://whocare-lab.github.io/claude-animation-teaching/>

## 五、這兩支影片是用 Grok 與 Grok Bot 做成的

江之島電鐵線・夕陽海景列車，以及英文文獻輕鬆讀，都是用 Grok 與 Grok Bot 做成的。A–G 提示詞可以在 Grok／Grok Bot 使用。

複雜整支用較強的模型、日常微調用較快的模型，以官方模型頁為準。

## 六、注意事項

- API 金鑰只放環境變數，不要貼進提示詞、程式檔或上傳到 GitHub。
- 配音工具支援的停頓與情緒標籤各不相同，使用前查官方文件。
- 截圖、圖示、字型、配樂都要確認授權。
- 模型產出要自己檢查，尤其是事實、數字和引用。
- 江之島電鐵是 Three.js 的 3D 畫面、無旁白；英文文獻輕鬆讀是 Canvas＋GSAP、含語音解說。可播放的 HTML 都在倉庫根目錄。

## 七、資料夾結構

```
claude-animation-teaching/
├─ index.html                         線上講義
├─ README.md                          本說明
├─ enoden-sunset.html                 案例 1，根目錄可播放
├─ close-reading.html                 案例 2，根目錄可播放
├─ storyboard.json                    案例 1 分鏡（根目錄）
├─ prompts/                           A–G 與兩支案例的完整提示詞
└─ examples/
   ├─ enoden-sunset/                  說明、分鏡、still.jpg（沒有 HTML）
   └─ close-reading/                  說明、分鏡、旁白、三張靜態畫面（沒有 HTML）
```

## 八、如何開啟 GitHub Pages

這個倉庫的 Pages 已由 `main` 分支根目錄提供：<https://whocare-lab.github.io/claude-animation-teaching/>

若要重新指定來源：

1. 到倉庫頁面，點上方的 **Settings**。
2. 左側選單點 **Pages**。
3. 在 **Build and deployment** 的 **Source** 選 **Deploy from a branch**。
4. **Branch** 選 `main`，資料夾選 `/ (root)`，按 **Save**。
5. 等 1–3 分鐘，網址是 `https://whocare-lab.github.io/claude-animation-teaching/`。

用 iPhone 操作：用 Safari 開 github.com，點網址列左邊的「大小」圖示，選「要求桌面版網站」，就看得到 Settings。GitHub App 不能設定 Pages。

## 授權

教學內容與提示詞歡迎分享與修改，請保留出處「石頭哥／whocare-lab」。
