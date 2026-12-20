# BahaGoat Archieve `Beta v1.0.0`

[[https://img.shields.io/badge/version-1.0.0--beta-10b981.svg]](../../releases/latest)
[[https://img.shields.io/badge/platform-Android%20%7C%20Windows%20%7C%20Linux%20%7C%20macOS-38bdf8.svg]](#platform-support)
[[https://img.shields.io/badge/bots-297%20across%2061%20groups-a855f7.svg]](#whats-inside)
[[https://img.shields.io/badge/native%20engines-Termux%20%2F%20Python%203-f59e0b.svg]](#how-to-setup-termux-optional)

**A Chess.com bot archive + Custom Army Chess + Sandbox Mode browser extension** for Quetta (Android) and desktop Chromium browsers.

> Made by **BahaGoat** — follow [`@b0hagoat`](https://www.tiktok.com/@b0hagoat) on TikTok.

---

## What's Inside

- **61 Bot Groups / 297 Bots / 251 With Speech / 97 Opening Books** — organized across `Live`, `All`, `2026`–`2021`, `Custom`, and `Own Bot` tabs.
- **Bundled Stockfish** — Stockfish is already bundled inside the extension so you can play right away without extra setup (use the Termux / Python bridge below if you want full native strength for Stockfish, Reckless, PlentyChess, etc.).
- **15 Full-Strength Silent Custom Engines** — `Stockfish 19`, `Reckless`, `PlentyChess`, `Viridithas`, `Caissa`, `Torch`, `Lc0`, `Triumviratus`, `Patricia`, `AlphaZero`, `Mr. Brilliant`, `Mr. Tricky`, `Last Hope`, `Drawfish`, and `OnepunchBot` (plus `Custom Bot` legends like Bobby Fischer, Garry Kasparov, Anatoly Karpov, Witty Alien, and Eugene Torre).
- **Create Your Own Bot (`Own Bot` tab)** — build and save custom bots directly from the popup.
- **Custom Army Chess (`8×8`)** — 5 custom armies (**Area 51**, **Modern**, **Fantasy**, **Future**, **Undead**), **Standard / Fog of War / Trapdoor** modes, Web Audio SFX, reduced non-dizzy screen shake, and offline alpha-beta AI.
- **Sandbox Mode (`8×8` to `16×16`)** — Build & Play editor, save/load up to 25 custom layouts, **18 Fairy Chess pieces**, **5 OP Legends** (**OP Angel**, **Goku** with 10 HP / 100 Energy / 15-turn unkillable teleport-dodge **Mastered Ultra Instinct** icon swap, **Sukuna** with Malevolent Shrine domain, **OP Titan Cameraman** with summon-only Titan TV Man & Titan Speakerman, and **Gojo** with Infinity Shield & Unlimited Void + Domain Clash), **mandatory Kings & Checkmate-only rules**, and a 2-ply tactical alpha-beta AI.
- **No bloat** — zero Bot vs Bot loops, zero built-in Game Review, zero Lichess Cloud Eval dependency.

---

## Platform Support

| Platform | Extension Support | Native Engines (Full Strength) |
| :--- | :--- | :--- |
| **Android** (Quetta / Kiwi / Lemur) | Yes — full support | Yes — via **Termux** (optional) |
| **Windows / Linux** (Chrome, Edge, Brave, Opera, Vivaldi) | Yes — full support | Yes — via **Python 3** (optional) |
| **Apple Mac (macOS)** (Chrome, Edge, Brave, Opera, Vivaldi) | Yes — full support | Yes — via **Python 3** (optional) |
| **Apple iPhone / iPad (iOS / iPadOS)** | Not directly supported* | Not locally supported |

\* *Apple restricts iOS/iPadOS browsers to WebKit and does not allow directly loading unpacked Chrome/Quetta `.zip` extensions. Mac users should use Chrome, Edge, or Brave on macOS.*

---

## Download & Install

Grab **`BahaGoat-Archieve-Beta-v1.0.0-Release.zip`** from the [Releases](../../releases/latest) page and extract it first.

### Android (Quetta Browser)
1. Download and extract **`BahaGoat-Archieve-Beta-v1.0.0-Release.zip`** into your `Downloads` folder.
2. Open **Quetta** → **Extensions**.
3. Turn on **Developer mode**.
4. Tap **Load unpacked** and select the extracted **`BahaGoat-Archieve-Beta-v1.0.0-Release`** folder.
5. Visit Chess.com and open the extension.

### PC (Windows / Linux) & Apple Mac (macOS)
1. Download and extract **`BahaGoat-Archieve-Beta-v1.0.0-Release.zip`**.
2. Open **`chrome://extensions`** (or `edge://extensions`, `brave://extensions`).
3. Toggle **Developer mode** ON (top right).
4. Click **Load unpacked** and select the extracted **`BahaGoat-Archieve-Beta-v1.0.0-Release`** folder.
5. Open Chess.com and enjoy.

> **Note about Stockfish sizing:** Stockfish is bundled inside the extension; if you swap in a different WASM build inside `data/engine/`, **`stockfish-*-lite-single`** keeps the extension fast on phones and comfortably under GitHub's 25 MB web upload limit (GitHub Releases supports up to 2 GB).

---

## How to setup Termux (Optional)

> **Only do this if you want the engines in the `Custom` tab (Stockfish, Reckless, PlentyChess, etc.) to play at full strength — otherwise they're USELESS.**
> All regular bots, **Own Bot**, **Custom Army Chess**, and **Sandbox Mode** work 100% without Termux.

### 1. Install Termux (use F-Droid or GitHub — NOT the Play Store)
1. Download and install **Termux** from **F-Droid** or the official Termux GitHub releases. *(The Play Store version is outdated and breaks `pkg` installs.)*
2. Open Termux and update packages + install Python 3:
   ```bash
   pkg update && pkg upgrade -y
   pkg install python -y
   ```
   *(The bridge script **`native_sf19_bridge.py`** has **zero pip dependencies** — standard Python 3 is all you need.)*

### 2. Grant Storage Access & Copy the Bridge Script
Give Termux permission to read your Android `Downloads` folder and copy `native_sf19_bridge.py` from the extracted extension:
```bash
termux-setup-storage
mkdir -p ~/engines
cp ~/storage/downloads/BahaGoat-Archieve-Beta-v1.0.0-Release/data/engine/native_sf19_bridge.py ~/engines/
cd ~/engines
```
*(If your extracted folder is inside another subfolder in Downloads, adjust the path in the `cp` command to wherever `native_sf19_bridge.py` is located.)*

### 3. Add Your Engine Binaries
Place any Android/ARM64 UCI chess engine binaries you want inside **`~/engines/`** (the **exact same folder** as `native_sf19_bridge.py`).

#### Quick option — install Termux's built-in Stockfish:
```bash
pkg install stockfish -y
ln -sf $(which stockfish) ~/engines/stockfish
```

#### Add other custom engines (PlentyChess, Reckless, Viridithas, Caissa, etc.):
Copy your downloaded ARM64/Android binaries from `Downloads` into `~/engines/`:
```bash
cp ~/storage/downloads/PlentyChess-8.0.0-android-neon ~/engines/
cp ~/storage/downloads/reckless ~/engines/
```
Then make everything in `~/engines/` executable:
```bash
chmod +x ~/engines/*
ls -l ~/engines
```

#### Auto-detected filenames
The bridge automatically scans `~/engines/` for any of these executable filenames:

| Engine Key | Accepted Filenames (any one) |
| :--- | :--- |
| `stockfish19` | `stockfish`, `stockfish-android-armv8`, `stockfish19` |
| `plentychess` | `PlentyChess-8.0.0-android-neon`, `plentychess-android-neon`, `PlentyChess`, `plentychess` |
| `reckless` | `Reckless`, `reckless`, `reckless-android` |
| `viridithas` | `viridithas-20-linux-aarch64-dotprod`, `viridithas-20-linux-aarch64-generic`, `Viridithas`, `viridithas` |
| `caissa` | `Caissa`, `caissa`, `caissa-android`, `caissa-aarch64-neon` |
| `torch` | `Torch`, `torch` |
| `lc0` | `lc0` |
| `triumviratus` | `Triumviratus`, `triumviratus` |
| `patricia` | `Patricia`, `patricia`, `patricia_5.1`, `patricia_5`, `patricia-android` |
| `alphazero` | `alphazero` |

### 4. Keep Termux Alive & Run the Bridge
Acquire a wake lock so Android doesn't put Termux to sleep, then launch the bridge:
```bash
termux-wake-lock
cd ~/engines
python3 native_sf19_bridge.py
```

The bridge listens locally on:
- **HTTP:** `http://127.0.0.1:8765`
- **WebSocket:** `ws://127.0.0.1:8765/ws`

*(Tip: Also go to Android **Settings → Apps → Termux → Battery → Unrestricted** so Android doesn't kill the bridge while you're in Quetta.)*

### 5. Play at Full Strength in Quetta
1. Leave Termux running in the background.
2. Open **Quetta**, go to Chess.com, and open **BahaGoat Archieve**.
3. Switch to the **`Custom`** tab and pick any engine (**Stockfish 19**, **Reckless**, **PlentyChess**, etc.).
4. The extension connects to `127.0.0.1:8765` automatically and runs your native engine at **full strength**.

When you're done playing, switch back to Termux, press **`Ctrl + C`** to stop the bridge, and optionally run `termux-wake-unlock`.

---

## Optional: Same Bridge on PC (Windows / Linux) & Mac (macOS)

The exact same `data/engine/native_sf19_bridge.py` works on desktop too (zero extra packages needed — just **Python 3**):

### Windows (Command Prompt / PowerShell)
```cmd
cd path\to\engines
set STOCKFISH_BIN=stockfish.exe
python native_sf19_bridge.py
```

### macOS / Linux (Terminal)
```bash
cd /path/to/engines
chmod +x *
python3 native_sf19_bridge.py
```

---

## Optional Bridge Tuning (Environment Variables)

Pass any of these before `python3 native_sf19_bridge.py`:

```bash
SF_THREADS=4 SF_HASH=256 SF_PORT=8765 SYZYGY_PATH=/path/to/syzygy python3 native_sf19_bridge.py
```

| Variable | Default | Description |
| :--- | :--- | :--- |
| `SF_THREADS` | CPU core count (or `4`) | CPU threads given to the engine |
| `SF_HASH` | `256` | Hash table size in MB |
| `SF_PORT` | `8765` | Local port for HTTP & WebSocket |
| `SYZYGY_PATH` | *(empty)* | Path to Syzygy tablebases folder |
| `STOCKFISH_BIN` | *(auto)* | Override Stockfish binary path |
| `PLENTYCHESS_BIN` | *(auto)* | Override PlentyChess binary path |
| `RECKLESS_BIN` | *(auto)* | Override Reckless binary path |
| `VIRIDITHAS_BIN` | *(auto)* | Override Viridithas binary path |
| `CAISSA_BIN` | *(auto)* | Override Caissa binary path |
| `TORCH_BIN` | *(auto)* | Override Torch binary path |
| `LC0_BIN` | *(auto)* | Override Lc0 binary path |
| `TRIUMVIRATUS_BIN` | *(auto)* | Override Triumviratus binary path |
| `PATRICIA_BIN` | *(auto)* | Override Patricia binary path |
| `ALPHAZERO_BIN` | *(auto)* | Override AlphaZero binary path |

---

## Troubleshooting

- **Extension says bridge is offline / not connecting:**
  - Make sure `python3 native_sf19_bridge.py` is still running in Termux / Terminal.
  - On Android, set Termux's battery usage to **Unrestricted** and run `termux-wake-lock`.
  - Verify the port isn't changed (default is `8765`).
- **Engine not detected:**
  - Run `ls -l ~/engines` to verify the filename matches the table above.
  - Make sure it has execute permission: `chmod +x ~/engines/<binary-name>`.
  - Make sure you downloaded the right architecture (**ARM64 / `android-armv8` / `aarch64`** for Android phones, **x86_64** for Windows/Linux PCs, **Apple Silicon** for M1–M4 Macs).
- **`Permission denied` or `bad interpreter` when running a binary:**
  - Don't run binaries directly from `/sdcard/` or `Downloads/` — Android mounts shared storage as `noexec`. Always copy them into Termux's home folder (`~/engines/`) first and run `chmod +x`.
- **Want to verify Termux works after a phone restart?**
  - You don't need to reinstall anything — just open Termux and run:
    ```bash
    termux-wake-lock && cd ~/engines && python3 native_sf19_bridge.py
    ```

---

## License & Credits
- Extension & Sandbox Mode by **BahaGoat** (`@b0hagoat` on TikTok).
- Stockfish is bundled for convenience; other native UCI chess engines (PlentyChess, Reckless, Viridithas, Caissa, Lc0, etc.) belong to their respective authors and are downloaded separately from their official releases.
