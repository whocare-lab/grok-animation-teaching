# F｜逐字字幕對齊

適用：Grok Bot

已有配音檔和原稿時使用。Whisper 只負責時間，文字以原稿為準。

把下方整段複製貼上，【　】內換成你自己的內容。

```text
我有一段配音檔【voice.mp3】和對應的原稿【script.txt】。請：
1. 用 faster-whisper（模型 small 以上，language="zh"，word_timestamps=True）取得每個字的時間戳。
2. 以原稿為正確文字逐字對齊；Whisper 只提供時間，不採用它辨識出的錯字。
3. 輸出 words.json（每字 text、start、end）與 subtitles.srt（每行不超過 16 字，在標點處斷行，每行最短顯示 1 秒）。
4. 列出對齊信心較低的段落（原稿與辨識結果差異大的地方），讓我人工確認。
```
