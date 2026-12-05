# Chinese Interlinear Reader

A zero-dependency, single-file, offline-first web app that breaks down Chinese text line by line into segmented words, tone-marked Pinyin, English word glosses, and full-sentence translations.

---

## Features

- **Single `.html` File, Zero Dependencies:** Works directly from your local filesystem or hosted on GitHub Pages—no build step, no frameworks, and no backend required.
- **Line-by-Line & Word-by-Word Breakdown:** Automatically segments Chinese text using the browser's native `Intl.Segmenter` and upgrades to dictionary longest-match segmentation when CC-CEDICT is loaded.
- **Two Display Modes (Instant Switch):**
  - **Card Mode:** Clean interlinear word boxes with full-line translation bars.
  - **Simple 4-Line Mode:** Minimalist, column-aligned 4-line layout (Chinese, Pinyin, English gloss, full-sentence translation) with a **Copy All (Aligned Text)** button that preserves CJK spacing.
- **Full-Word Underlining:** Continuously underlines each word's Pinyin and English gloss so multi-word English meanings (e.g., `Chinese language`, `to study`) stay clearly grouped.
- **100% Offline Dictionary Support:** Ships with a built-in starter dictionary (~120 common words) and supports one-time import of the free **CC-CEDICT** dictionary (~125,000+ entries), cached permanently in browser `IndexedDB`.
- **Hybrid Full-Line Translation:** Uses the browser's built-in on-device `Translator` API (`zh → en`) for offline translation on supported browsers, with automatic fallback to Google Translate when online.
- **Offline Audio Pronunciation:** Click any word or the **Listen** button on any line to hear Mandarin (`zh-CN`) pronunciation via the browser's `speechSynthesis` API.

---

## Example Output (Simple 4-Line Mode)

```text
你好     ，  今天     天气     很     好   。
nǐ hǎo  ,   jīn tiān tiān qì  hěn   hǎo  .
hello   ,   today    weather  very  good .
Hello, the weather is very nice today.
```

---

## Quick Start

1. Download `chinese-interlinear-reader.html` (or clone this repository).
2. Double-click `chinese-interlinear-reader.html` to open it in any modern browser.
3. Paste your Chinese text and click **Analyze & Translate**.

> **Tip:** You can also deploy this repo directly with **GitHub Pages** (rename the file to `index.html` if you want it served at the root URL).

---

## Making It 100% Offline

1. **Download CC-CEDICT (one-time):** Get `cedict_1_0_ts_utf-8_mdbg.zip` from [MDBG CC-CEDICT](https://www.mdbg.net/chinese/dictionary?page=cc-cedict) and extract `cedict_ts.u8`.
2. **Import into the app:** Click **Load CC-CEDICT (.u8 / .txt)** and select `cedict_ts.u8`. The app parses it and saves it permanently in your browser's `IndexedDB`.
3. **Download the offline translation pack (Desktop Chrome 138+ / Edge 148+):** Click **Analyze & Translate** once while online so your browser downloads its on-device `zh → en` translation model.
4. **Disconnect:** Word segmentation, Pinyin, English glosses, audio pronunciation, and full-sentence translation will now run completely offline.

---

## Tech Stack

- **HTML5 / CSS3 / Vanilla JavaScript** (single self-contained file)
- **Segmentation:** `Intl.Segmenter('zh', { granularity: 'word' })` + Longest-Match dictionary lookup
- **Offline Storage:** `IndexedDB`
- **Translation:** Browser `Translator` API (offline) + Google Translate endpoint (online fallback)
- **Audio:** Web Speech API (`window.speechSynthesis`, `zh-CN`)

---
## License
Free for personal and non-commercial use. Modifications and commercial use require prior written permission. See the [LICENSE](./LICENSE) file for full terms.

## Credits & License

- Dictionary support is designed for **CC-CEDICT**, which is licensed under [Creative Commons Attribution-ShareAlike 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

---
