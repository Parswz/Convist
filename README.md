<p align="center">
  <img src="assets/convist-mark.svg" alt="Convist logo" width="120">
</p>

<h1 align="center">Convist (کانویست)</h1>

<p align="center">
  <b>Get your cover art and songs ready for music distributors — in one HTML file.</b><br>
  No install · no account · no upload · works on phone and desktop · Persian / English
</p>

<p align="center">
  <img src="docs/cover.jpg" alt="Convist cover tool" width="860">
</p>

## Why I built it

When I release music, distribution sites ask for very specific files: a **3000×3000** cover, a **44.1 kHz** song in the right format, clean tags, no junk in the metadata. Doing that took several different tools. Convist puts it all in one small page: drop a file, pick what you need, convert, download.

## Use it online or download it

**Online:** open the link in the repository's *About → Website* (GitHub Pages). Nothing is uploaded; it runs in your browser.

**Download:**

**Get [`convist.html`](convist.html)** (use *Download raw file*, or grab it from the [Releases](../../releases) page) and open it in any modern browser (Chrome, Edge, Firefox, Safari). That's it — everything runs locally on your device.

> MP3 export loads the `lamejs` encoder from a CDN, so it needs an internet connection. WAV, FLAC and AIFF work offline.

## What it does

### Cover
- Resize to **3000×3000**, 1500, 1400, 1000 or any custom size
- **Precise crop** tool with draggable box and aspect presets (free, 1:1, 4:5, 3:4, 16:9, 9:16)
- Fill / fit with blur / fit with color / stretch, rotate, flip, brightness · contrast · saturation
- Export **JPG / PNG / WebP**, set **DPI** (72 / 150 / 300)
- Writes image metadata: **EXIF + XMP** (JPG) and **text chunks + XMP** (PNG) — title, author, description, copyright, keywords, software

<p align="center"><img src="docs/crop.jpg" alt="Crop tool" width="720"></p>

### Song
- Convert between **WAV, FLAC, MP3 and AIFF**
- Sample rate, bit depth (16 / 24 / 32-float), channels, MP3 bitrate, dithering
- Waveform with trim handles, fades, volume / normalize / reverse
- Reads the original tags and cover and writes them into the output

<p align="center"><img src="docs/song.jpg" alt="Song tool" width="860"></p>

### Info (tag editor)
- Edit every common tag without re-encoding the audio: title, artist, album, album artist, year, genre, track, disc, composer, publisher, copyright, BPM, language, key, ISRC, comment, lyrics, and the embedded cover — for **MP3, FLAC, WAV and AIFF**
- **Live preview** of the final file (name, artist, title, cover)
- **Smart suggestions**: splits "Artist - Title" from file names, cleans numbers / quality tags / site names, learns from artists you used before, and offers a swapped option when it is only guessing
- **Spam cleanup**: finds site names, `@handles`, hashtags and "downloaded from…" text in any field and offers a one-click fix
- **Find info online** (iTunes + MusicBrainz) to fill album, year, genre, track number, ISRC and cover, and **Fill empty fields** for your own singles

<p align="center"><img src="docs/info.jpg" alt="Info tab" width="860"></p>

### On your phone

<p align="center">
  <img src="docs/phone-cover.jpg" alt="Phone layout, cover" width="280">
  &nbsp;&nbsp;
  <img src="docs/phone-info.jpg" alt="Phone layout, info" width="280">
</p>

## Under the hood

- **One file, no build step, no framework.** Plain HTML, CSS and JavaScript.
- **Audio encoders written from scratch**: WAV, AIFF (with dithering), and a FLAC encoder verified against `ffmpeg`. MP3 uses [lamejs](https://github.com/zhuker/lamejs).
- **Tag readers/writers written from scratch**: ID3v2.3 (text, comment, lyrics, cover), FLAC Vorbis comments + picture block, RIFF `LIST INFO` + `id3 ` chunk, AIFF `ID3 ` chunk. Only the metadata blocks are rewritten, so the audio stays bit-identical.
- **Image pipeline** on canvas with EXIF / XMP / PNG-chunk writers and JFIF density patching.
- **Bilingual UI** (Persian RTL / English LTR) with a phone layout and a wider desktop layout.
- Traced the logo to vector SVG so it stays crisp at any size.

## Privacy

Your files never leave your device. The only network requests are the optional MP3 encoder download and, **only when you press "Find info online"**, the title/artist text sent to iTunes and MusicBrainz.

## About

Made by **Parswz** (Parsa) — independent music, design and software projects.

<!-- Add your links here, for example: Instagram · SoundCloud · Spotify · Telegram -->

## License

MIT — see [LICENSE](LICENSE). The MP3 encoder (lamejs) is LGPL.

---

<div dir="rtl">

## فارسی

**کانویست** یه ابزار ساده برای آماده کردن کاور و آهنگ قبل از آپلود توی سایت‌های دیستریبیوشنه. کاور رو به ۳۰۰۰×۳۰۰۰ (یا هر اندازه‌ای) تبدیل می‌کنی و برش می‌دی، آهنگ رو بین WAV، FLAC، MP3 و AIFF تبدیل می‌کنی، و همه‌ی تگ‌ها و کاور آهنگ رو ویرایش می‌کنی. پیشنهاد هوشمند اسم هنرمند و آهنگ، پاک‌سازی اسپم (اسم سایت و کانال)، و جستجوی اطلاعات از اینترنت هم داره.

برای استفاده فقط فایل [`convist.html`](convist.html) رو دانلود کن و توی مرورگر باز کن. همه‌چیز روی دستگاه خودت انجام می‌شه و هیچ فایلی آپلود نمی‌شه.

</div>
