# Sonic Atlas／Score Hub（音樂知識系統）

> 📘 中文說明書（2026-11-28 整理）｜狀態：🟡 6 月後沒更新
> 全部 29 個 repo 的總表與封存建議：[repo 地圖](https://github.com/jay0916746661/jimframe-site/blob/main/docs/repo地圖與封存建議.md)

## 這是什麼
以吉他樂句庫、和弦進行、編曲練習為中心的音樂知識系統原型，含樂句雷達（追 YouTube 頻道／RSS 的新樂句）、和弦進行練習室、譜（gp5、pdf）。

## 怎麼用／怎麼改
瀏覽器開 `index.html`。更新樂句雷達：在 Mac 跑 `node scripts/update-radar.mjs`。

## 要注意
跟「歌曲分析頻道」構想相關，之後做那個頻道可以從這裡拿素材。

### 怎麼修（不用 Claude 也做得到）
1. 小改字：在 GitHub 網頁打開檔案 → 右上角鉛筆 ✏️ → 改完按 Commit changes。
2. 大改：用 Antigravity（Gemini）開這個 repo，第一句貼：「先讀 README.md，照裡面的說明改，改完給我分支名＋PR 連結，不要直接改 main。」
3. 改壞了：GitHub 網頁 → Commits → 找到改壞前那一版 → 點 `<>` 看舊檔，複製回來。**不要刪 repo、不要 force push。**

## 封存建議（只是建議，沒有動任何東西）
暫時保留（跟歌曲分析頻道有關）。

---

## 原本的 README（保留原文）

# Sonic Atlas

Sonic Atlas is a high-fidelity HTML prototype for a music knowledge system centered on guitar phrase libraries, chord progression study, arrangement practice, DJ foundations, and MuseScore-based notation workflows.

## Included

- `index.html`: the main prototype
- `sonic-atlas-desktop-v4.png`: desktop preview
- `sonic-atlas-mobile-v4.png`: mobile preview
- `data/radar-sources.json`: radar source watchlist
- `data/lick-radar.json`: generated lick radar feed
- `scripts/update-radar.mjs`: local radar updater for YouTube handle feeds and RSS

## Focus

- phrase archive for guitar licks and motifs
- chord lexicon for harmony and mood mapping
- daily coach for guitar, Logic, DJ, and MuseScore practice priorities
- score workflow bridging notation, MusicXML, MIDI, and Logic
- lick radar for pulling public lesson/video sources into the practice flow

## Radar Update

Run the local updater with:

```bash
NODE_PATH=/Users/jimlin/.cache/codex-runtimes/codex-primary-runtime/dependencies/node/node_modules \
/Users/jimlin/.cache/codex-runtimes/codex-primary-runtime/dependencies/node/bin/node \
scripts/update-radar.mjs
```

Notes:

- `youtube_handle` sources are supported by resolving the public channel page and then reading the official YouTube RSS feed.
- `rss` sources are supported directly.
- Instagram is scaffolded as a source slot, but not automatically scraped in this version because public access is brittle and often requires API/auth decisions.
