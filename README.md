<div align="center">

# BahaGoat Archieve

**Beta v1.0.0** — Retired Chess.com bots, Custom Engines, Custom Army Chess, Sandbox Mode & more.

[[https://img.shields.io/badge/Version-Beta%20v1.0.0-81b64c?style=for-the-badge]](../../releases/latest)
[[https://img.shields.io/badge/Platform-Android%20%7C%20PC%20%7C%20Mac-3b82f6?style=for-the-badge]](#how-to-install)
[[https://img.shields.io/badge/Bridge-Python%203%20(Zero%20Deps]-f59e0b?style=for-the-badge)](#native-engine-setup-optional)
[[https://img.shields.io/badge/TikTok-%40b0hagoat-000000?style=for-the-badge&logo=tiktok&logoColor=white]](https://www.tiktok.com/@b0hagoat)

</div>

---

## Quick Links

- [Download](#download)
- [How to Install](#how-to-install)
  - [Android (Quetta Browser)](#android-quetta-browser)
  - [PC (Windows / Linux) & Mac (macOS)](#pc-windows--linux--apple-mac-macos)
  - [Apple iPhone / iPad (iOS / iPadOS)](#apple-iphone--ipad-ios--ipados)
- [Native Engine Setup (Optional)](#native-engine-setup-optional)
  - [Supported Engine Filenames](#supported-engine-filenames)
  - [Option A: Android (Termux)](#option-a-android-termux)
  - [Option B: PC (Windows / Linux) & Mac (macOS)](#option-b-pc-windows--linux--apple-mac-macos)
- [Optional Tuning & Troubleshooting](#optional-tuning)

---

## Download

Grab **`BahaGoat-Archieve-Beta-v1.0.0-Release.zip`** from the **[Releases](../../releases/latest)** page.

> **Tip:** On **Quetta (Android)**, select the `.zip` file directly — no need to extract it to install. On **PC / Mac**, extract the `.zip` first so the browser can see `manifest.json`.

---

## How to Install

### Android (Quetta Browser)

1. Install **Quetta** (or another Chromium Android browser with extension support).

2. Download `BahaGoat-Archieve-Beta-v1.0.0-Release.zip`.

3. Open **Quetta** → **Extensions** → turn on **Developer mode**.

4. Tap **Load unpacked** and select **`BahaGoat-Archieve-Beta-v1.0.0-Release.zip`** directly.

---

### PC (Windows / Linux) & Apple Mac (macOS)

Works on **Chrome, Edge, Brave, Opera, and Vivaldi**:

1. Extract `BahaGoat-Archieve-Beta-v1.0.0-Release.zip`.

2. Go to `chrome://extensions` (or `edge://extensions` / `brave://extensions`).

3. Turn on **Developer mode** (top right).

4. Click **Load unpacked** and select the extracted `BahaGoat-Archieve-Beta-v1.0.0-Release` folder.

---

### Apple iPhone / iPad (iOS / iPadOS)

- iOS/iPadOS **cannot** directly load unpacked Chrome `.zip` extensions — Apple restricts browser extensions to Safari Web Extensions from the App Store / Xcode builds.

- The native engine bridge below also cannot run locally on iOS without jailbreaking or sideloading.

- **On Mac (macOS)**, use the Chrome/Edge/Brave steps above — full support works there.

---

## Native Engine Setup (Optional)

> **Only do this if you want the engines in the `Custom` tab (Stockfish, Reckless, PlentyChess, etc.) to play at full strength — otherwise they're USELESS.**
>
> All regular bots, **Custom Army Chess**, and **Sandbox Mode** work **100% without this**.

The bridge has **zero pip dependencies** — **Python 3** is all you need. It runs locally on:

- HTTP: `http://127.0.0.1:8765`
- WebSocket: `ws://127.0.0.1:8765/ws`

### Supported Engine Filenames

Place `data/engine/native_sf19_bridge.py` and any engine binaries you want in the **same folder** (`engines/`):

| Engine | Expected filename (any one) |
| :--- | :--- |
| **Stockfish 19** | `stockfish`, `stockfish-android-armv8`, `stockfish19` |
| **PlentyChess** | `PlentyChess-8.0.0-android-neon`, `plentychess-android-neon`, `PlentyChess`, `plentychess` |
| **Reckless** | `Reckless`, `reckless`, `reckless-android` |
| **Viridithas** | `viridithas-20-linux-aarch64-dotprod`, `viridithas-20-linux-aarch64-generic`, `Viridithas`, `viridithas` |
| **Caissa** | `Caissa`, `caissa`, `caissa-android`, `caissa-aarch64-neon` |
| **Torch** | `Torch`, `torch` |
| **Lc0** | `lc0` |
| **Triumviratus** | `Triumviratus`, `triumviratus` |
| **Patricia** | `Patricia`, `patricia`, `patricia_5.1`, `patricia_5`, `patricia-android` |
| **AlphaZero** | `alphazero` |

---

### Option A: Android (Termux)

1. Install **Termux** from **F-Droid** or GitHub *(avoid the Play Store version)*.

2. Run these commands to install Python and copy the bridge:

```bash
pkg update && pkg upgrade -y

pkg install python -y

termux-setup-storage

mkdir -p ~/engines

cp ~/storage/downloads/BahaGoat-Archieve-Beta-v1.0.0-Release/data/engine/native_sf19_bridge.py ~/engines/
```

3. Copy your Android/ARM64 engine binaries into `~/engines/`, then make them executable and start the bridge:

```bash
chmod +x ~/engines/*

cd ~/engines

python3 native_sf19_bridge.py
```

4. Keep Termux open in the background — set Android battery usage for Termux to **Unrestricted** so Android doesn't kill it mid-game.

---

### Option B: PC (Windows / Linux) & Apple Mac (macOS)

1. Install **Python 3** (from `python.org` or Homebrew / your package manager).

2. Put `native_sf19_bridge.py` and your Windows / macOS / Linux UCI engine binaries in the same folder.

3. Start the bridge:

**Windows (Command Prompt / PowerShell):**

```bat
cd path\to\engines

python native_sf19_bridge.py
```

*(On Windows, name binaries like `stockfish` or set `STOCKFISH_BIN=stockfish.exe`, `RECKLESS_BIN=reckless.exe`, etc.)*

**macOS / Linux (Terminal):**

```bash
cd /path/to/engines

chmod +x *

python3 native_sf19_bridge.py
```

4. Keep the terminal window open while playing on Chess.com.

---

## Optional Tuning

Set any of these environment variables before starting the bridge:

| Variable | Description | Example |
| :--- | :--- | :--- |
| `SF_THREADS` | CPU threads for the engine | `SF_THREADS=4` |
| `SF_HASH` | Hash table size in MB | `SF_HASH=256` |
| `SF_PORT` | Local bridge port | `SF_PORT=8765` |
| `SYZYGY_PATH` | Path to Syzygy tablebases | `SYZYGY_PATH=/path/to/syzygy` |
| `STOCKFISH_BIN` | Custom Stockfish binary path | `STOCKFISH_BIN=stockfish.exe` |
| `RECKLESS_BIN` | Custom Reckless binary path | `RECKLESS_BIN=reckless.exe` |
| `PLENTYCHESS_BIN` | Custom PlentyChess binary path | `PLENTYCHESS_BIN=plentychess.exe` |

<details>
<summary><b>Troubleshooting (Tap to expand)</b></summary>

<br>

- **`Permission denied` in Termux / Linux / macOS:** Run `chmod +x ~/engines/*` (or `chmod +x *` inside your `engines/` folder) before launching the bridge.

- **Bridge stops when switching back to Quetta:** Set Android's battery setting for **Termux** to **Unrestricted** and keep Termux's notification pinned.

- **Custom engine shows offline / weak:** Make sure the terminal running `python3 native_sf19_bridge.py` is still open and that your binary filename matches the [table above](#supported-engine-filenames).

- **Updated extension not showing changes:** Remove the old version in **Extensions**, load the new `.zip` (Quetta) or unpacked folder (PC/Mac), and refresh Chess.com.

</details>

---

<div align="center">

Made by **BahaGoat** · Follow **[@b0hagoat](https://www.tiktok.com/@b0hagoat)** on TikTok

</div>
