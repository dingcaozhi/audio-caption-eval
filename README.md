# Gemini Audio Caption 评估页

打开 GitHub Pages 地址即可在线查看日志、试听对应音频、对比每轮提示词与模型回答。

- `index.html`：日志查看器（数据内嵌，离线可用）
- `test_audio/`：日志对应的 WAV 音频

本地重新生成：`python scripts/render_log_html.py scripts/gemini_audio_search.log github_pages/index.html --mask-base-url`
