### Hi, I'm Vincent 👋

I build small, self-hosted tools: the kind I wanted and couldn't find. Everything here is MIT-licensed
and runs on your own machine or server, with no account to create. Toronto, Canada.

---

#### 🎛️ [TFT Panel](https://github.com/r45635/tft-panel): a 7" touch screen for Roon, with the lyrics in time

<p>
  <img src="https://raw.githubusercontent.com/r45635/tft-panel/main/docs/media/lyrics.gif" width="480" alt="TFT Panel scrolling the lyrics, then showing the cover">
  <img src="https://raw.githubusercontent.com/r45635/tft-panel/main/docs/media/in-use.jpg" width="183" alt="TFT Panel on a hi-fi rack, above a turntable and a network audio player">
</p>

Open firmware for three 7" ESP32 touch screens: Elecrow CrowPanel 7.0", Waveshare ESP32-P4 7B and
VIEWE ESP32-P4 7". Give it your Wi-Fi and it finds Roon by itself. Then it is a remote you never have
to unlock: the cover and title, the lyrics line by line, play/pause and skip, the queue, a volume
slider per zone, zones grouped and split under your finger, and your whole library to search. A sleep
timer eases the music down at night; when it stops, the panel becomes a clock with the weather and
the day's headlines.

Nothing else to run: no computer left on, no app, no container needed. The lyrics come from LRCLIB
or the hosted TextFromTrack lyrics service (free token), or from the companion below if you want your
own `.lrc` files. Flash it from your browser once; after that it updates itself over the air.

→ [Web installer](https://r45635.github.io/tft-panel/install.html) ·
[User guide](https://github.com/r45635/tft-panel/blob/main/docs/USER_GUIDE.md) ·
[Media kit](https://r45635.github.io/tft-panel/media-kit.html)

#### 🎤 [TextFromTrack Roon Companion](https://github.com/r45635/roon.app.textfromtrack.com): synced lyrics for everything Roon plays

Follows a Roon zone and shows the lyrics line by line, in time with the music (Qobuz, TIDAL, radio or
your own files), full screen on your phone or a tablet on the shelf. On your network it also feeds
TFT Panel with *your* lyrics: the `.lrc` files beside your music, the words in your tags, a per-song
offset. Desktop app (macOS, Windows, Linux) or Docker on your NAS.
→ [Download](https://github.com/r45635/roon.app.textfromtrack.com/releases/latest)

#### 🐾 [claude-pet](https://github.com/r45635/claude-pet): see what Claude Code is doing, at a glance

<img src="https://raw.githubusercontent.com/r45635/claude-pet/main/docs/media/hero.gif" width="240" alt="The creature coding, with three subagents walking around it">

A tiny creature in a corner of your Mac that shows when Claude Code is thinking, coding, storming
through a big task, or waiting for you. Custom avatars in the [avatar library](https://github.com/r45635/claude-pet-avatars).

```bash
brew install r45635/tap/claude-pet && claude-pet setup
```

#### 🛡️ [Easy-WG-Combo](https://github.com/r45635/Easy-WG-Combo): your own VPN + ad-blocking DNS on one small VPS

WireGuard, AdGuard Home and an admin portal in one install: devices and QR codes, per-device DNS
filtering, an optional VLESS + Reality tunnel (Xray) for censored networks, security checks, backups,
monitoring and alerts. English, French, Chinese.

```bash
curl -fsSL https://raw.githubusercontent.com/r45635/Easy-WG-Combo/refs/heads/main/install.sh | bash
```

#### 📚 [PDF to CBZ Converter](https://github.com/r45635/pdf-to-cbz-converter): comics and manga, PDF ↔ CBZ

Live preview, smart DPI detection, batch mode, no recompression when it isn't needed. 10k+ Docker pulls.
[Try it online](https://pdf-to-cbz-converter.vercel.app), run `docker run -p 3000:3000 r45635/pdf-to-cbz`,
or get the [desktop app](https://github.com/r45635/pdf-to-cbz-converter2/releases/latest) for macOS, Windows and Linux.

---

<sub>Older but still used: <a href="https://github.com/r45635/HVAC-IR-Control">HVAC-IR-Control</a>:
control Mitsubishi and Panasonic heat pumps over IR from an Arduino (270+ ★).</sub>
