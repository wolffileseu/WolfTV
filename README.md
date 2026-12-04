<p align="center"><img src="assets/logo.png" alt="WolfTV" width="380"></p>

# WolfTV

A 24/7 Wolfenstein: Enemy Territory broadcast on Twitch, made of three parts:

| part | runs on | repository |
|---|---|---|
| **WolfTV Client** — modified ET:Legacy client used as the spectator camera | stream PC | [wolffileseu/WolfTV_Client](https://github.com/wolffileseu/WolfTV_Client) |
| **WolfTV Agent** — runs ET and OBS, directs the camera, HTTP API | stream PC | [wolffileseu/WolfTV_Agent](https://github.com/wolffileseu/WolfTV_Agent) |
| **WolfTV Panel** — web control panel: rotation, events, overlay, replays | web server | [wolffileseu/WolfTV_Web](https://github.com/wolffileseu/WolfTV_Web) |

<p align="center">
  <a href="assets/shots/stream.webp"><img src="assets/shots/stream.webp" alt="The broadcast" width="49%"></a>
  <a href="assets/shots/angles.webp"><img src="assets/shots/angles.webp" alt="Panel: camera angles" width="49%"></a>
  <a href="assets/shots/control.webp"><img src="assets/shots/control.webp" alt="Panel: Control" width="49%"></a>
  <a href="assets/shots/agent.webp"><img src="assets/shots/agent.webp" alt="Panel: agent version, update and health" width="49%"></a>
</p>
<p align="center"><sub>Every page and the phone view: <a href="https://wolffileseu.github.io/WolfTV/#tour">screenshots in the guide</a>.</sub></p>

## 📖 Installation guide

**→ [wolffileseu.github.io/WolfTV](https://wolffileseu.github.io/WolfTV/)** (English) · **[Deutsch](https://wolffileseu.github.io/WolfTV/de/)**

Step by step: overview, stream PC (client, OBS, obs-websocket, scenes), agent
(`config.json`, token, firewall, autostart), web panel (upload, installer,
cron, overlay, chat bridge), a checklist and troubleshooting.

This repository only holds the guide (`index.html`, served by GitHub Pages
from `main`). The code and releases live in the three repositories above.

## License

Guide text and layout: MIT (see `LICENSE`). WolfTV branding © Wolffiles.eu.
The client is GPLv3 (based on [ET: Legacy](https://www.etlegacy.com)).
