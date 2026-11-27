# Ashley Victory

Ashley Victory is a Windows-focused NVIDIA performance fork of VIctory for Xbox Series X|S compatibility research. It is tuned for 8 GB NVIDIA GPUs and 16 GB system-memory PCs, with a practical Series S profile, DLSS, and DLSS Frame Generation support.

> **Source-only project.** This repository contains compatibility-layer source code only. It does not contain game files, content archives, shaders, keys, caches, or copyrighted game assets. Use it only with a dump you are permitted to use.

## What makes this fork different

| Area | Ashley Victory change |
| --- | --- |
| Shader compatibility | Includes PR #117 scalar `s_bitcmp` lowering and the conservative final version of PR #109 for cube-image descriptor data. |
| NVIDIA pipeline | Uses NVIDIA Streamline to enable DLSS and DLSS Frame Generation on supported RTX GPUs. |
| Frame Generation defaults | Starts at **x2** (one generated frame per rendered frame), the broadly supported DLSS-G mode. F1 settings can override it. |
| Memory behaviour | Keeps the low-VRAM texture, staging-pool, upload-pool, and snapshot-pool work from VIctory-NVIDIA-Lite. |
| Launcher | `Play-VIctory.cmd` uses `victory play`, so the F1 settings overlay and NVIDIA runtime are initialized correctly. |

## Requirements

- Windows 10 or Windows 11, x64
- NVIDIA RTX GPU with a current driver
- 16 GB system memory and an SSD recommended
- Rust and Visual Studio Build Tools with **Desktop development with C++** to build from source

## Build

```powershell
git clone https://github.com/AshleyVLT/Ashley-Victory-Nvidia.git
cd Ashley-Victory-Nvidia
cargo build --release --locked -p victory
```

The build produces `target\release\victory.exe`.

## Do I need `victory.exe`?

**Yes, to run a title.** `victory.exe` is the compatibility-layer executable that launches and hosts the title.

**No, do not commit it to Git.** It is a generated release artifact. Build it with the command above, or obtain it from a future GitHub Release. Keeping generated binaries, caches, game files, and local settings out of the repository makes the fork auditable and reproducible.

## Run

Place the built `victory.exe` beside `game_scarlett_master.exe`, then use the launcher:

```powershell
.\Play-VIctory.cmd
```

The launcher starts the Series S profile with these fallbacks:

- 1080p scene output to 1440p
- DLSS Performance
- DLSS Frame Generation x2
- 120 FPS cap

The F1 overlay persists user preferences and takes precedence over the launcher defaults. Use F3 for live performance, draw-call, and memory statistics.

## DLSS and Frame Generation

NVIDIA's Streamline, DLSS, and DLSS-G DLLs are not bundled in this repository. Fetch them from NVIDIA's official source once:

```powershell
.\target\release\victory.exe get-dlss
```

Before launching a title, verify the installed runtime and GPU support:

```powershell
.\target\release\victory.exe upscaler-check
```

On RTX hardware where DLSS-G reports a maximum of one generated frame, use **Frame Generation x2**. Higher multipliers are not supported by that runtime and will be disabled.

## Credits

Ashley Victory builds on VIctory, XCL, [VIctory-NVIDIA](https://github.com/trustno1-coder/VIctory-NVIDIA), [VIctory-RDNA](https://github.com/XaviFortes/VIctory-RDNA), and the wider compatibility-layer community.
