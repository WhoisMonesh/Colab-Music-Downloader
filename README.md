# YouTube Music / Audio Downloader

Download audio from YouTube as MP3 directly to Google Drive.

[![Open In Colab](https://colab.research.google.com/assets/github/WhoisMonesh/Colab-Music-Downloader/blob/main/Colab-Music-Downloader.ipynb)]

---

## Features
| Feature | Description |
|---|---|
| **Sync-safe** | Downloads to local temp, moves to Drive after |
| **Progress Bar** | Real-time HTML progress |
| **Keep-Alive** | Prevents Colab timeout |
| **Auto-Zip** | Zips multiple files with progress + download link |

## How to Use
1. Mount Google Drive
2. Install dependencies
3. Configure variables
4. Run download

### Configuration
| Variable | Default | Description |
|---|---|---|
| `SAVE_PATH` | `/content/downloads/.../` | Local temp dir |
| `DRIVE_PATH` | `/content/drive/My Drive/.../` | Final Drive destination |
| `URL` | `""` | YouTube video/playlist URL |
| `AUDIO_QUALITY` | `"192"` | MP3 bitrate (128, 192, 320) |
| `KEEP_ALIVE` | `True` | Prevent Colab timeout |

### Features
- Download audio as MP3 from any YouTube video
- Configurable bitrate (128k-320k)
- Progress bar per track

---

## Technical Details
- Downloads to `/content/downloads/` first, then moves to Drive
- Uses IPython.display HTML for live progress updates
- JavaScript keep-alive prevents session timeout

## Disclaimer
For legal use only.

## License
MIT
