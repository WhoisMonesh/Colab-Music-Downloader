# Multi-Source Audio Downloader

Download audio as MP3 from YouTube, SoundCloud, Dailymotion, Bandcamp, and 1000+ other sites directly to Google Drive.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/WhoisMonesh/Colab-Music-Downloader/blob/main/Colab-Music-Downloader.ipynb)

---

## Features
| Feature | Description |
|---|---|
| **Multi-Source** | YouTube, SoundCloud, Dailymotion, Bandcamp, Vimeo, Facebook, and more |
| **Sync-safe** | Downloads to local temp, moves to Drive after |
| **Progress Bar** | Real-time HTML progress per track |
| **Keep-Alive** | Prevents Colab timeout |
| **Auto-Zip** | Zips multiple files with progress + download link |
| **Large File Safe** | >500 MB files get a Drive link instead of browser download |

## How to Use
1. Mount Google Drive
2. Install dependencies
3. Configure variables
4. Run download

### Configuration
| Variable | Default | Description |
|---|---|---|
| `SAVE_PATH` | `/content/downloads/AudioDownloader/` | Local temp dir |
| `DRIVE_PATH` | `/content/drive/My Drive/AudioDownloader/` | Final Drive destination |
| `URL` | `""` | Video/audio URL from any supported site |
| `AUDIO_QUALITY` | `"192"` | MP3 bitrate (128, 192, 320) |
| `KEEP_ALIVE` | `True` | Prevent Colab timeout |

### Supported Sources (partial list)
- YouTube, YouTube Music, YouTube Shorts
- SoundCloud
- Dailymotion
- Bandcamp
- Vimeo, Facebook, Twitter/X, TikTok, Instagram
- Twitch, LinkedIn, Reddit
- And [1000+ more](https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md) via yt-dlp

---

## Disclaimer / Fair Use

This tool is provided for **educational and personal use only**. You are responsible for complying with:

| Policy | Notice |
|---|---|
| **Platform ToS** | Downloading content may violate platform Terms of Service. Use only with content you own or have permission to download. |
| **Copyright Law** | Only download audio from content you have the legal right to copy. Unauthorized distribution of copyrighted material is prohibited. |
| **Local Laws** | Ensure compliance with applicable copyright laws in your jurisdiction. |

By using this software, you agree to use it **lawfully and responsibly**. The author assumes no liability for misuse.

---

## Technical Details
- Downloads to `/content/downloads/` first, then moves to Drive
- Uses IPython.display HTML for live progress updates
- JavaScript keep-alive prevents session timeout
- Large files (>500 MB) skip browser download — use Drive link instead

## License
MIT
