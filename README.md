<p align="center">
  <img src="docs/media/banner.webp" alt="Horizon: the game you know, rebuilt in Rust" width="100%">
</p>

# Minecraft: Java Edition 26.4.1 in Rust — offline, no account

**Horizon** is Minecraft: Java Edition rewritten in Rust: one native program, no Java while you
play, the same worlds and rules. This fork removes sign-in entirely, so the game opens as an offline
player — no Microsoft account, no login screen, no session, no internet check.

It reads the Minecraft files you already have, from the official launcher or any third-party one
(Prism, MultiMC, SKLauncher, TLauncher, ATLauncher, Modrinth App, HMCL…). Nothing is signed in. The
only thing it downloads from Mojang is the matching server jar, and only when it is not already on
the machine.

Not an official Minecraft product — see [Licence](#licence).

## Requirements

| | Needed for | Version |
| --- | --- | --- |
| **Minecraft: Java Edition** | The game files to prepare | 26.4.1, installed once by any launcher |
| **Java** | Preparing resources, once | JDK 25 with `javac` |
| **Python 3 + tkinter** | The launcher window | Any current Python 3 |
| **Rust** | Building from source only | 1.95 or newer |

Java is not used to play. Linux also needs ALSA and a working Vulkan driver.

## Setup from source (Linux or macOS)

**1. Install the tools.**

```sh
# Rust
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
. "$HOME/.cargo/env"

# JDK 25 — macOS (Temurin is auto-detected; Homebrew needs the PATH line)
brew install --cask temurin@25
# or: brew install openjdk@25 && export PATH="/opt/homebrew/opt/openjdk@25/bin:$PATH"

# JDK 25 — Debian/Ubuntu
sudo apt install openjdk-25-jdk

# Python with tkinter — Debian/Ubuntu (macOS: brew install python-tk)
sudo apt install python3-tk

# Windows: rustup-init.exe (https://rustup.rs), Temurin 25 (https://adoptium.net/?specification=25),
# and the python.org installer with "tcl/tk and IDLE" ticked. Run the launcher with `py -3 tools\launcher.py`.
```

Check: `rustc --version` (1.95+), `java -version`, `javac -version`, `python3 -c "import tkinter"`.

**2. Clone the repo.**

```sh
git clone https://github.com/arman0824/horizon.git
cd horizon
```

**3. Open the launcher.**

```sh
# Linux / macOS
./tools/launcher.sh

# Windows (PowerShell / cmd)
py -3 tools\launcher.py
```

**4. Press Play.** The window finds Minecraft automatically; use **Browse…** if it does not.

- On a fresh clone the game is not built yet, so it asks **Build the game** — click **Yes**.
- The build takes 5–15 minutes the first time; the window stays open and shows its progress. It
  happens once.
- Then it finds or downloads the 26.4.1 server jar, prepares the game files and copies the sounds,
  and opens the game. No account, no sign-in, nothing to click through.

Later Plays start in seconds and repair only what changed. If you have 6–8 GB RAM, tick
**Low-memory device** before the first build.

Prebuilt archives are available for Linux x86_64 and Windows x86_64; on other systems, build from
source as above.

## No compiler? Download the prebuilt build

Use this on a 4 GB (or memory-limited) machine, or any machine that should not compile: nothing
compiles, so the memory a build needs is never touched. You still need Java 25 (with `javac`) and
Python 3 + tkinter; only Rust is skipped.

**1. Download** the archive for your machine **and `SHA256SUMS`** from
[Releases](https://github.com/arman0824/horizon/releases/latest):

| Machine | Archive | Open it with |
| --- | --- | --- |
| Linux x86_64 (glibc 2.35 and newer) | `horizon-linux-x86_64.tar.gz` | `./tools/launcher.sh` |
| Windows x86_64 | `horizon-windows-x86_64.zip` | `Start Horizon.bat` |

**2. Check the download.** In the folder holding both files:

```sh
sha256sum -c SHA256SUMS --ignore-missing
```

Or in PowerShell:

```powershell
Get-FileHash .\horizon-windows-x86_64.zip -Algorithm SHA256
```

The hash must match the archive's line in `SHA256SUMS`.

**3. Extract it** to a folder you keep (for example `~/Games/horizon`):

```sh
tar xzf horizon-linux-x86_64.tar.gz
cd horizon-linux-x86_64
```

On Windows, right-click the `.zip` → **Properties** → tick **Unblock** → **Apply**, then
**Extract All**, and open the extracted folder. Opening `Start Horizon.bat` from inside the zip's
preview does not work. The programs are unsigned, so SmartScreen may say "Windows protected your
PC" on the first run: **More info** → **Run anyway**.

**4. Open the launcher.**

```sh
./tools/launcher.sh              # Linux
```

```bat
Start Horizon.bat                :: Windows, or double-click it
```

**5. Press Play.** There is no build step: it finds or downloads the 26.4.1 server jar, prepares the
game files, copies the sounds, and opens the game. Later Plays start in seconds.

The launcher's **Download prebuilt** button does the same thing from inside the app: it picks the
archive for this machine, verifies its SHA-256 and installs the programs.

<details>
<summary>What the archive contains</summary>

```
horizon-linux-x86_64/   (or horizon-windows-x86_64/)
  target/fast/horizon-client[.exe]      the game
  target/fast/horizon-prepare[.exe]     reads your Minecraft files
  target/fast/horizon-ctl[.exe]         command-line control (optional)
  tools/launcher.py
  tools/launcher.sh                     the window (Linux)
  tools/play-offline.sh                 the same thing in a terminal (Linux)
  Start Horizon.bat                     the window (Windows)
  mods/horizon/src/test/java/           exporter sources, compiled once on first prepare
  research-lock.json                    the Minecraft 26.4.1 files it checks
  README.md, LICENSE, LICENSES/
```

It holds no Minecraft jars, assets or sounds — those stay on your machine.
</details>

## Launcher fields

| Field | What it does |
| --- | --- |
| **Minecraft folder** | Where your launcher installed Minecraft; found automatically |
| **Server file** | The 26.4.1 `server.jar`, read once to build the game's data |
| **Worlds & settings** | Saves, `options.txt`, player name and logs (default `~/horizon-game`) |
| **Copy the sounds too** | On by default, about 380 MB from your own files; off means silence |
| **Low-memory device** | One compiler job and a 1 GB Java heap for 4–8 GB machines; on automatically below 8 GB |
| **Add mod… / Add shader pack… / Add resource pack…** | Copies a mod or pack into the game folder and shows where to turn it on |
| **Installed mods…** | Turns content mods on or off, and opens the mods and packs folders |
| **Download prebuilt** | Installs this machine's release archive, no compilation (Linux and Windows x86_64) |
| **Prepare game files** | Runs preparation again |
| **Play** | Builds (first time) and prepares if needed, then starts the game |

## Mods, shader packs and resource packs

They live in the game folder (**Worlds & settings**, `~/horizon-game` by default). The launcher
has one button per kind; each copies the files and opens the right folder.

| | Button | Folder | Choose it in game |
| --- | --- | --- | --- |
| Content mods (`.hmod`) | **Add mod…** | `horizon-mods/` | **Options → Mods** (read-only list) |
| Shader packs | **Add shader pack…** | `shaderpacks/` | **Options → Horizon Settings → Shader Packs** |
| Resource packs | **Add resource pack…** | `resourcepacks/` | **Options → Resource Packs** |

- **Add mod…** turns a content mod on. A mod copied in by hand is off until you tick it in
  **Installed mods…**.
- Shader packs can be Horizon packs (`.hshader`, or a folder with `horizon-shaders.toml`) or the
  classic `shaders/` layout. Resource packs are normal zips with `pack.mcmeta`.
- **Fabric and NeoForge jars do not run**: they need Java, which Horizon does not use. Native
  (code) mods have to be built into the game; this launcher does not install them.
- Changes apply the next time you press **Play**. Asset and data changes can reload live; mods
  that add blocks, items or world generation need the restart.
- **Browse Mods** in game downloads from the Horizon registry, so it needs internet; **Add mod…**
  works offline.

## Terminal instead of the launcher

The launcher does the same work as these commands:

```sh
cargo build --profile fast -p horizon-game -p horizon-prepare
./target/fast/horizon-prepare --prepare --server-jar ~/Downloads/server.jar   # sounds included
./tools/play-offline.sh
```

`--no-sounds` skips the sounds; `--complete` also fails if anything is still missing.

```sh
./tools/play-offline.sh --creative               # creative mode
./tools/play-offline.sh --seed 1234              # a chosen seed
./tools/play-offline.sh --world "New World"      # an existing world
./tools/play-offline.sh --name Steve             # a chosen player name
./target/fast/horizon-client --help              # every option
```

If a third-party launcher rewrote Minecraft's version file, the launcher notices and downloads
Mojang's own `26.4.1.json` automatically. By hand:

```sh
mkdir -p .local/minecraft/26.4.1
curl -o .local/minecraft/26.4.1/manifest.json \
  https://piston-meta.mojang.com/v1/packages/2e78ccd27d8b41f8450ba452a9d47689ee544578/26.4.1.json
shasum -a 1 .local/minecraft/26.4.1/manifest.json   # 2e78ccd27d8b41f8450ba452a9d47689ee544578
```

## What this fork changes

One commit (`6b82ad3`) removes the sign-in surface and nothing else:

- `--session-file`, `--session-stdin` and `HORIZON_SESSION_FILE` are refused as unknown options.
- `HORIZON_ACCOUNT_SESSIONS` is gone; split-screen players are offline too.
- The Microsoft sign-in and upstream's launcher are not built.

The engine is untouched, so vanilla's differential tests keep their meaning. You get single player,
LAN worlds, offline-mode servers, content mods, resource and shader packs, `horizon-ctl`, and a
start with no account round-trip.

**Limits:** online-mode servers refuse this build, Mojang skins and capes do not load, and Play with
Friends is unavailable. None of that changes how the game plays.

Details: [docs/forking.md](docs/forking.md) · upstream: [horizon-rust/horizon](https://github.com/horizon-rust/horizon)

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `is not a 26.4.1 version file Horizon knows` | Your launcher rewrote it; Horizon downloads Mojang's copy automatically |
| `No 26.4.1 server jar` | The launcher downloads it; by hand, pass `--server-jar PATH` |
| `prepared game files are missing` | Press **Play**, or run the terminal commands above |
| `--session-file: unknown option` | Expected — this fork signs nobody in |
| A server refuses you with `invalidSession` | It is online-mode; this fork cannot join it |
| The window does not open | `./tools/launcher.sh --self-test` names the cause; usually Python without tkinter |
| The build is killed / `Killed` | Out of memory. On 4 GB, use the prebuilt archive. On 6–8 GB, tick **Low-memory device** and retry. Logs: `.local/logs/build-*.log` |
| The game is silent | Run `./target/fast/horizon-prepare sounds` from the repo root, or re-prepare with **Copy the sounds** ticked |
| Items missing in a modded world | The mod's files were not present when you prepared |

## Licence

Horizon is MIT-licensed, © Ludovic Marie and [its contributors](https://github.com/horizon-rust/horizon/graphs/contributors);
this fork keeps that licence and attribution. It contains no Mojang code or assets: it reads the
files you already have and prepares them locally into `.local/`.

NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.
Minecraft is a trademark of Mojang Synergies AB; its code and assets belong to Mojang and Microsoft
under the [Minecraft EULA](https://www.minecraft.net/en-us/eula).
