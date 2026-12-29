<p align="center">
  <img src="https://raw.githubusercontent.com/herdofmacs/.github/main/profile/banner.png" alt="HerdOfMacs: a herd of cartoon apples on a hill" width="100%">
</p>

<p align="center">
  <a href="#quickstart"><b>Quickstart</b></a> ·
  <a href="https://github.com/herdofmacs/herdofmacs#readme"><b>Manual</b></a> ·
  <a href="https://github.com/herdofmacs/herdofmacs/releases/latest"><b>Latest release</b></a> ·
  <a href="https://github.com/herdofmacs/homebrew-tap"><b>Homebrew tap</b></a>
</p>

HerdOfMacs looks after Apple Silicon Macs that are always on. An apple in the menu bar
shows how each Mac is doing, and a Telegram bot tells you when something is wrong. The bot
also starts Claude or Codex sessions on the Mac, which you then control from your phone.

<table>
<tr>
<td width="55%" valign="top">

### What it does

- **Watches the Mac.** It checks temperature, load, memory, swap and disk every minute, and
  sends an alert when one gets worse or recovers.
- **Keeps software current.** Once a week it updates Homebrew, npm, Rust, mise and the other
  tools you list, then reports what changed.
- **Starts agent sessions.** Tap a folder in Telegram, then work with Claude or Codex from its
  own mobile app. Telegram never sees what you type.
- **Reboots past FileVault.** `herd reboot` restarts another Mac over SSH without leaving it
  at the unlock screen.
- **Keeps secrets encrypted.** Telegram credentials stay in a
  [dotsecenv](https://dotsecenv.com) vault.

The app is signed and notarized by Apple. Telegram is optional.

</td>
<td valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/herdofmacs/.github/main/profile/window-dark.png">
  <img src="https://raw.githubusercontent.com/herdofmacs/.github/main/profile/window-light.png" alt="The menu bar window with sample data: CPU, memory, temperature, network, disk, last update and bot status" width="100%">
</picture>
</td>
</tr>
</table>

## Quickstart

You need an Apple Silicon Mac with macOS 13 or later, and [Homebrew](https://brew.sh).

```bash
brew tap dotsecenv/tap
brew trust --cask herdofmacs/tap/herdofmacs dotsecenv/tap/dotsecenv
brew install --cask herdofmacs/tap/herdofmacs
herd status
```

That shows the Mac's health at once. To start the background jobs, the menu bar app and the
Telegram bot, continue with [step 3 of the full quickstart](https://github.com/herdofmacs/herdofmacs#quickstart).
