# English Repeater 🇺🇸

A minimal flashcard-style web app for drilling **natural, native-sounding American English phrases** used in daily life and at work.

🔗 **Live:** https://jinjin48.github.io/english-repeater/

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| Level-based learning | 4 difficulty tiers (Lv1–Lv4) |
| Card flip | Tap to toggle between English and Japanese translation |
| Auto-play read-aloud | Browser TTS reads each example sentence |
| Speed control | Adjustable playback rate from 0.5x to 3.0x |
| In-app editor | Add, edit, or delete phrases directly in the UI |
| CSV import | Bulk-load phrases from a CSV file |
| CSV export | Download all levels or a single level |
| Local persistence | Automatically saved via `localStorage` (per device) |
| PWA-ready | Add to iPhone home screen for app-like launch |

---

## 🎨 Design

- Dark background (`#0a0a0a`) with gold accents (`#f0c040`)
- English in gold, Japanese translations in white
- Simple, low-strain dark theme

---

## 📱 Usage

### PC / Browser

1. Open https://jinjin48.github.io/english-repeater/
2. Select a level tab (Lv1–Lv4)
3. Tap a card to reveal the translation, or hit `🔊 Start` for auto-playback

### iPhone (PWA)

1. Open the URL in Safari
2. Share → **Add to Home Screen**
3. Launch it from the home screen like a native app

---

## ⌨️ Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `→` | Next card |
| `←` | Previous card |
| `Space` | Toggle translation |
| `Enter` | Start / stop read-aloud |

---

## 📂 CSV Format

Both import and export use the same schema:

```csv
lv,example,meaning,phrase
1,"I'm on it.","やってます／対応中です","I'm on it."
```

| Column | Description |
|--------|-------------|
| `lv` | Level (1–4) |
| `example` | Sentence read aloud by TTS |
| `meaning` | Japanese translation |
| `phrase` | Representative phrase (optional) |

---

## 🛠 Tech Stack

| Layer | Details |
|-------|---------|
| Frontend | HTML / CSS / Vanilla JavaScript |
| Audio | Web Speech API (Browser TTS) |
| Storage | `localStorage` |
| Hosting | GitHub Pages |

---

## 📄 License

Personal learning project. Use freely.
