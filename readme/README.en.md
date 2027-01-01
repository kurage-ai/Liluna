<p align="center">
  <img src="../images/cover.jpg" alt="Liluna, a local music player for Android" width="100%">
</p>

<p align="center">
  <a href="../README.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文</a> · <b>English</b> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a>
</p>

<p align="center">
  <b>Liluna is a local music player for Android. It plays the albums and songs stored on your phone.</b><br>
  No ads. Collects no data.
</p>

<p align="center">
  <a href="#download">Download</a> · <a href="#what-it-does">What it does</a> · <a href="#what-it-doesnt-do">What it doesn’t do</a> · <a href="#permissions-and-privacy">Permissions and privacy</a> · <a href="https://github.com/kurage-ai/Liluna/issues/new/choose">Report a problem</a>
</p>

## Download

**[Download Liluna-0.1.0-beta.3.apk](https://github.com/kurage-ai/Liluna/releases/download/v0.1.0-beta.3/Liluna-0.1.0-beta.3.apk)**

Liluna is in public beta. See [Releases](https://github.com/kurage-ai/Liluna/releases) for every version and what changed.

- Android 7.0 or later on a 64-bit (arm64) phone
- About 29 MB
- Install new versions over the old one; your library, playlists and listening history are kept

## Screenshots

These show the Simplified Chinese interface. The app is also available in English.

<p align="center">
  <img src="../images/players.jpg" alt="Three player styles" width="32%">
  <img src="../images/lyrics.jpg" alt="Word-by-word lyrics" width="32%">
  <img src="../images/pages.jpg" alt="Home, album and library" width="32%">
  <br><sub>Three player styles · Word-by-word lyrics · Home, album and library</sub>
</p>
<p align="center">
  <img src="../images/signal-path.jpg" alt="Audio Path" width="32%">
  <img src="../images/equalizer.jpg" alt="Equalizer" width="32%">
  <img src="../images/stats.jpg" alt="Listening stats" width="32%">
  <br><sub>Audio Path · Equalizer · Listening stats</sub>
</p>
<p align="center">
  <img src="../images/glass.jpg" alt="Liquid Glass" width="32%">
  <img src="../images/light-dark.jpg" alt="Light and dark" width="32%">
  <img src="../images/artists.jpg" alt="Artist pages" width="32%">
  <br><sub>Liquid Glass · Light and dark · Artist pages</sub>
</p>

## What it does

**Supported formats**

- Lossless: FLAC, ALAC, WAV, AIFF
- DSD: DSF, DFF, SACD ISO
- Lossy: MP3, AAC, OGG, OPUS

DSD is converted to 88.2 or 176.4 kHz PCM for playback. DST-compressed DFF files and SACD images can’t be played yet.

**Player and lyrics**

- Three player styles: Standard, Immersive, and a spinning Vinyl record, all colored from the cover
- Lyrics highlight word by word, with translations; .lrc files with only line timing highlight line by line
- Tap a line to play from there, and shift the timing per song if the lyrics run early or late

**Sound**

- 10-band equalizer, ±12 dB, drag the curve directly or pick a preset
- Audio Path shows every step that touches the current song, including whether the system resampled it
- ReplayGain volume leveling, by song or by album
- Gapless playback, fades, speed control without pitch change, sleep timer

**Library**

- Sorted into albums and artists automatically; collaborations are listed under each artist
- Chinese titles can be found by typing pinyin initials
- Edit titles and album names, replace covers, exclude folders you don’t want to see
- Import and export M3U playlists; playlists, history and settings are backed up every week
- Listening stats for today, 7 days, this month, this year and all time

The interface comes in Simplified Chinese, Traditional Chinese, English, Japanese and Korean.

## What it doesn’t do

- No online catalog. It doesn’t search for or download music; it plays the files already on your phone
- It doesn’t look up lyrics online. It reads embedded lyrics and .lrc files with the same name
- No APE or WV, and no CUE sheets
- No folder browsing

## Permissions and privacy

| Permission | What it is for | Required |
|---|---|---|
| Music & Audio | Scan and play the music on your phone | Yes |
| All Files Access | Read .lrc lyrics and SACD images, and save edited song info back to the file | No |
| Notifications | Show playback controls in the notification shade and on the lock screen | No |
| Unrestricted Background Use | Keep the system from stopping playback after the screen locks | No |
| Display Over Other Apps | Show floating lyrics, only needed if you turn them on | No |

The internet is only used to find artist photos (Apple Music, NetEase Cloud Music and Deezer). Only the artist’s name is sent, and you can turn this off in Settings. Your listening history stays on your phone.

## Feedback

A beta is bound to have problems I haven’t found. Please [tell me here](https://github.com/kurage-ai/Liluna/issues/new/choose) and include your phone model and Android version, which makes them much quicker to track down.

Everyone can see what is posted here, so please leave out phone numbers, email addresses and other personal details.

## About this repository

This repository holds only the description and the installers. Liluna’s source code is not published. The third-party components it uses are listed in the app under About › Third-Party Licenses.

Album covers and artist photos in the screenshots belong to their respective owners.

Designed and built by 海月藍 and Claude
