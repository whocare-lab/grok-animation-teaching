# 用程式碼拍動畫：AI 教學影片產線

不開剪輯軟體，畫面、字幕、配音全部由程式產生。先看下面兩支，打開就能播放。

- 作者：石頭哥（方格子 [https://vocus.cc/user/@iiStone](https://vocus.cc/user/@iiStone)）
- 元智DBA博士生｜教育部部定講師｜27年半導體品管副處｜元智大學業師｜明新科大講師
- 線上講義：<https://whocare-lab.github.io/grok-animation-teaching/>

---

## 致謝

這份教學整理自《數位敘事力期刊》在 Facebook 公開分享的 Reels 影片與提示詞。感謝原作者無私分享，讓我有機會把內容重新組織成更容易複製使用的教學頁面。

原影片連結：https://www.facebook.com/share/v/1DBkA1pYDP/?mibextid=wwXIfr

---

## 先看兩支影片

### 1. 江之島電鐵線・夕陽海景列車

[![ 江之島電鐵綠色列車沿海岸駛過，夕陽映在海面上](examples/enoden-sunset/still.jpg)](https://whocare-lab.github.io/grok-animation-teaching/enoden-sunset.html)

**[立即播放](https://whocare-lab.github.io/grok-animation-teaching/enoden-sunset.html)**

26 秒、1920×1080、Three.js、無旁白。打開即播放；點畫面可重播。

- [enoden-sunset.html](enoden-sunset.html)（根目錄，可播放）
- [storyboard.json](storyboard.json)（根目錄分鏡）
- [examples/enoden-sunset/storyboard.json](examples/enoden-sunset/storyboard.json)

### 2. 英文文獻輕鬆讀：免費 AI Skill close-reading

[![ 英文文獻輕鬆讀開場：每週都要讀多篇英文文獻](examples/close-reading/still-01.jpg)](https://whocare-lab.github.io/grok-animation-teaching/close-reading.html)

**[立即播放](https://whocare-lab.github.io/grok-animation-teaching/close-reading.html)**

打開即開始播放畫面。若瀏覽器擋住聲音，第一次點擊會從當時的時間開始語音；再點一次，從 0 重播。

[![ 彩色標註 PDF，黃綠藍紅四色](examples/close-reading/still-02.jpg)](https://whocare-lab.github.io/grok-animation-teaching/close-reading.html)
[![ 結尾畫面：下次精讀，先讓它幫你理一次，下方是石頭哥品牌](examples/close-reading/still-end.jpg)](https://whocare-lab.github.io/grok-animation-teaching/close-reading.html)

- [close-reading.html](close-reading.html)（根目錄，可播放）
- [examples/close-reading/storyboard.json](examples/close-reading/storyboard.json)
- [examples/close-reading/narration.json](examples/close-reading/narration.json)

## 一、這套方法在做什麼

語言模型不會畫圖，但很會寫「描述」。影片其實是每秒 30 張圖快速播放，每一張長什麼樣子，只由「現在是第幾秒」決定：

```
frame(t) = f(狀態, t)
```

所以可以用 HTML + CSS + GSAP（或 Remotion、Manim）寫出「第幾秒、哪個東西、移到哪裡」，讓瀏覽器畫出每一格，再用程式逐格截圖、交給 ffmpeg 合成影片。這叫做宣告式動畫。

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

## 四、這兩支影片是用 Grok 與 Grok Bot 做成的

江之島電鐵線・夕陽海景列車，以及英文文獻輕鬆讀，都是用 Grok 與 Grok Bot 做成的。上面的做法也可以在 Grok／Grok Bot 使用。

複雜整支用較強的模型、日常微調用較快的模型，以官方模型頁為準。

## 五、注意事項

- API 金鑰只放環境變數，不要貼進提示詞、程式檔或上傳到 GitHub。
- 配音工具支援的停頓與情緒標籤各不相同，使用前查官方文件。
- 截圖、圖示、字型、配樂都要確認授權。
- 模型產出要自己檢查，尤其是事實、數字和引用。
- 江之島電鐵是 Three.js 的 3D 畫面、無旁白；英文文獻輕鬆讀是 Canvas＋GSAP、含語音解說。可播放的 HTML 都在倉庫根目錄。

## 六、資料夾結構

```
grok-animation-teaching/
├─ index.html                         線上講義
├─ README.md                          本說明
├─ enoden-sunset.html                 案例 1，根目錄可播放
├─ close-reading.html                 案例 2，根目錄可播放
├─ storyboard.json                    案例 1 分鏡（根目錄）
└─ examples/
   ├─ enoden-sunset/                  說明、分鏡、still.jpg（沒有 HTML）
   └─ close-reading/                  說明、分鏡、旁白、三張靜態畫面（沒有 HTML）
```

## 七、如何開啟 GitHub Pages

這個倉庫的 Pages 已由 `main` 分支根目錄提供：<https://whocare-lab.github.io/grok-animation-teaching/>

若要重新指定來源：

1. 到倉庫頁面，點上方的 **Settings**。
2. 左側選單點 **Pages**。
3. 在 **Build and deployment** 的 **Source** 選 **Deploy from a branch**。
4. **Branch** 選 `main`，資料夾選 `/ (root)`，按 **Save**。
5. 等 1–3 分鐘，網址是 `https://whocare-lab.github.io/grok-animation-teaching/`。

用 iPhone 操作：用 Safari 開 github.com，點網址列左邊的「大小」圖示，選「要求桌面版網站」，就看得到 Settings。GitHub App 不能設定 Pages。

## 授權

教學內容歡迎分享與修改，請保留出處「石頭哥／whocare-lab」。