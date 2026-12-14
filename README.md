# G.Y.V|# GET YOur Video

**GET YOur Video** is a Windows desktop bulk media scraper, downloader, caption processor, and video/photo converter built in Python.

## Features

1. **Multi-Platform Bulk Downloader & Queue (`Downloader` tab)**
   - Supports TikTok, Douyin, Instagram, Facebook, YouTube (videos, Shorts, playlists), Pinterest, Twitter/X, Kwai, SnackVideo, Threads, Reddit, Bilibili, Vimeo, Dailymotion, SoundCloud, and any site supported by `yt-dlp` / `gallery-dl`.
   - Paste bulk URLs, paste from clipboard, or import `.txt` / `.csv` link lists.
   - Multi-threaded concurrent downloads, fragment concurrency, optional `aria2c`, H.264 MP4 preference, quality selector (`best` down to `360p`), audio extraction (`mp3`/`m4a`/`wav`/`flac`/`opus`), and persistent resume/skip archive.
   - Save thumbnails alongside media, save cleaned captions as `.txt`, or automatically rename downloaded files by caption.
   - Save and reload download queues as JSON.

2. **Auto Profile / Channel / Playlist Scraper (`Profile Scraper` tab)**
   - Scrape entire creator profiles, channels, playlists, or Pinterest boards.
   - Filter scraped results by keyword, minimum views, or upload date; toggle selection with checkboxes; export to `.txt`, `.csv`, or `.json`; or send selected posts straight to the Downloader queue.

3. **Simultaneous Video & Photo Converter (`Media Converter` tab)**
   - Batch convert videos, audio, and photos concurrently with adjustable parallel workers and CPU threads.
   - **GPU Hardware Acceleration** auto-detection (`h264_nvenc`, `hevc_nvenc`, `h264_qsv`, `h264_amf`).
   - Resolution presets (`1080x1920` Reels/TikTok, `720x1280` LDPlayer, `1920x1080`, `1080x1080`, `4K`, or custom `WxH`) with `pad`, `blur_pad` (blurred background fill), `crop`, `stretch`, and `fit` modes.
   - **One-click LDPlayer Mobile Compatibility Mode** (H.264 Main / `yuv420p` / AAC 44.1kHz / `faststart` / 30fps).
   - **Video Frame Extraction**: extract photo frames every N seconds into a dedicated folder.
   - **Batch Photo Conversion** (via Pillow): convert between `jpg`, `png`, `webp`, `bmp` with resizing, cropping/padding, quality control, and EXIF stripping.

4. **Caption Studio & Translation (`Caption Studio` tab)**
   - Live caption cleaning preview: remove `@mentions`, remove or limit `#hashtags`, strip URLs/emojis, custom find & replace, and safe filename preview.
   - Auto-translate captions via Free Google Translate, LibreTranslate, or any OpenAI-compatible AI endpoint (also supports AI caption paraphrasing/rewriting).
   - Batch-process an existing folder of `.txt` captions and rename matching media files.

5. **Settings, Cookies & Built-in Tools Manager (`Settings & Tools` tab)**
   - One-click download/install/update for `yt-dlp`, `gallery-dl`, and `ffmpeg` + `ffprobe`.
   - Extract cookies directly from Chrome, Edge, Firefox, Brave, or Opera, or configure per-platform Netscape `cookies.txt` files.
   - Proxy, bandwidth rate limit, custom `yt-dlp` arguments, and download archive management.
