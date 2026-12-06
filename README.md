<div align="center">

# VIctory-MA

**Native x86-64 Xbox Series X|S Compatibility Layer for Windows — Performance, Frame Generation & Stability Edition**

*Maintained by MahanYTT · Forked from trustno1-coder/VIctory-NVIDIA · Built on foxhound & VIctory*

[Quick Start](#quick-start) · [Recommended Setup](#recommended-setup-checklist) · [What VIctory-MA Adds](#what-victory-ma-adds) · [GPU & Frame Gen Matrix](#gpu--frame-generation-support) · [Controls & F1 Menu](#in-game-controls--menus) · [Install](#install)

</div>

---

**VIctory-MA** runs a supported Xbox Series X|S title's **own x86-64 executable natively on Windows** — no CPU emulation. It maps the title image directly into the host process, translates Xbox D3D12.X calls to PC DirectX 12, recompiles RDNA2 (GFX10) shaders to PC DXIL on the fly, and layers on **NVIDIA DLSS Super Resolution**, **NVIDIA Reflex**, **DLSS Frame Generation / Multi Frame Generation (2x–6x)** via NVIDIA Streamline, **AMD FidelityFX FSR 3 & FSR 4**, opt-in **Hardware / Software Ray Tracing**, native 1:1 mouse/keyboard & DualSense support, an in-game **F1 settings menu**, and a live **F3 telemetry panel**.

> **Asset & Legal Policy:** This repository and its releases contain **no game files, executables, shaders, or assets**, and no proprietary NVIDIA or AMD SDK binaries. You must supply your own legally obtained dump of the supported Xbox Series build (`v1.0.2.1`). This project is not affiliated with or endorsed by the title's developer/publisher, Microsoft, NVIDIA, or AMD.

---

## Table of Contents

- [Quick Start](#quick-start)
- [Recommended Setup Checklist](#recommended-setup-checklist)
- [GPU & Frame Generation Support](#gpu--frame-generation-support)
- [What VIctory-MA Adds](#what-victory-ma-adds)
- [In-Game Controls & Menus](#in-game-controls--menus)
- [Steam & Controller Setup](#starting-through-steam)
- [Known Limitations](#known-limitations)
- [License](#license)

---

## Quick Start

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [VIctory-MA-x64.exe](../../releases) | Place beside `game_scarlett_master.exe` in your game dump folder → double-click |
| **Linux x64** | [VIctory-MA-Linux-x64.run](../../releases) | `chmod +x` → run installer |

- *(NVIDIA users, once)* Raise NVIDIA's shader heap from `512 MB` to `2,048 MB` — either directly inside the game via **F1 → NVIDIA SHADER HEAP** (press **Enter / A** to open the Windows Administrator prompt automatically), or from an Administrator PowerShell prompt:
  ```powershell
  .\victory.exe nv-profile --mb 2048
  ```
  *(Check anytime with `.\victory.exe nv-profile --status`; revert with `.\victory.exe nv-profile --remove`.)*
- If Windows SmartScreen warns on an unsigned binary: **More info → Run anyway**.
- On the first launch of a new shader-translator build or driver, `victory.exe` precompiles shaders and pipelines with a live splash window so gameplay avoids cold-compile stutter (cached under `%LOCALAPPDATA%\victory\warmed`).

### System Requirements

| Component | Minimum / Baseline | Recommended |
| --- | --- | --- |
| **OS** | Windows 10 1909+ x64 (with Agility SDK) | Windows 11 x64 |
| **CPU** | x86-64 with AVX2 | 8+ cores, strong single-thread performance |
| **RAM** | 16 GB (use **Series S** profile + large SSD pagefile) | **32 GB+** (with 32 GB+ or system-managed SSD pagefile) |
| **GPU** | DirectX 12 **SM 6.6** + **Mesh Shaders (`D3D12_OPTIONS7`)** — NVIDIA RTX 20+ or AMD RX 6000+ (GTX 10 lacks mesh shaders) | 12–16 GB+ VRAM with **Resizable BAR enabled** (RTX 40/50 for DLSS FG/MFG; RX 6000/7000/9000 for FSR 3/4) |
| **Storage** | SSD with your own dump of supported Xbox Series build (`v1.0.2.1`, containing `game_scarlett_master.exe`) | Fast NVMe SSD with **40+ GB free** for shader cache, temp mirrors & pagefile |

### Moving Cache & Save Storage to Another Drive

Settings, saves, shader caches, logs, and fetched SDKs default to `%LOCALAPPDATA%\victory`. To move them:

```powershell
setx VICTORY_HOME "E:\VIctory Data"
```

Open a new PowerShell window and run `.\victory.exe config` to confirm the active `cache_dir` and `data_dir`. Always use an absolute path outside any git repository. `VICTORY_CACHE_DIR` and `VICTORY_DATA_DIR` override `[paths]` in `victory.toml`, which in turn override `VICTORY_HOME`.

### Picking a Specific GPU (Multi-GPU Systems)

```powershell
$env:VICTORY_ADAPTER = 'RTX 5070 Ti'
.\victory.exe
```

Matches the first hardware adapter containing the string (case-insensitive). Verify the chosen GPU on the `host device on the card` line in the play log.

---

## Recommended Setup Checklist

These four steps eliminate the most common causes of low FPS, held textures, and shader OOM errors:

1. **Enable Resizable BAR + Above 4G Decoding in BIOS**: Without ReBAR, the CPU cannot directly map card upload heaps (`supported=false` in the log) and falls back to slower staging copies every frame.
2. **Raise the NVIDIA driver shader heap (`victory.exe nv-profile --mb 2048`)** and stay on a recent driver (**621.01+** recommended on NVIDIA). The default `512 MB` driver heap can trigger `0x887A0005` / `0x887A0006` pipeline failures during heavy scenes.
3. **Provide enough Windows commit headroom**: Keep your Windows virtual memory on **System managed size** on an SSD with **40+ GB free** (or set a custom size of **32,768 MB+**) and close memory-heavy background apps (browsers, streaming studios) before launching.
4. **Match profile & upscaler preset to your GPU / RAM**:
   - **16 GB RAM or 8 GB VRAM**: Use **Series S** in F1 (`victory.exe` warns automatically if launching Series X on ≤ 18 GB RAM).
   - **Entry RTX 40 cards (e.g. RTX 4060)**: Try DLSS CNN presets (`auto` / `e`) in F1 if Transformer preset `k` increases GPU frame time.
   - **High-RAM systems (32–64 GB with large pagefile)**: Pass `victory.exe play --keep-memory` if you want to disable default untouched working-set trimming.

---

## GPU & Frame Generation Support

Upscaler and Frame Generation options are **automatically gated per detected GPU (`GpuCaps`)** in both the launcher and the F1 menu to prevent unsupported combinations:

| GPU Family | Upscaler | Allowed `FRAME GEN TYPE` | Frame Gen Multiplier | Default `FRAME GEN TYPE` |
| --- | --- | --- | --- | --- |
| **NVIDIA GeForce RTX 50** | DLSS Super Resolution | `DLSS` | **2x–6x** (live in F1) | `DLSS` |
| **NVIDIA GeForce RTX 40** | DLSS Super Resolution | `DLSS` | **2x** | `DLSS` |
| **NVIDIA GeForce RTX 20 / 30** | DLSS Super Resolution | `AUTO` | **Off** (upscaling only) | `AUTO` |
| **AMD Radeon RX 9000 (RDNA 4)** | FSR | `FSR 3`, `FSR 4` | **2x** | `FSR 4` |
| **AMD Radeon RX 5000 / 6000 / 7000 & RDNA 3.5** | FSR | `FSR 3` | **2x** | `FSR 3` |
| **NVIDIA GTX / AMD Radeon RX 500** | FSR | `AUTO` | **Off** | `AUTO` |
| **Intel Arc / other SM 6.6 GPUs** | FSR | `AUTO`, `FSR 3` | **2x** | `AUTO` |

- At startup, the overlay banner and console show which upscaler and frame generator are active (and why if unavailable).
- **Hardware-Accelerated GPU Scheduling (HAGS)** must be enabled in Windows Graphics Settings for NVIDIA DLSS Frame Generation.
- **SDK downloads (on demand, never bundled)**:
  - **NVIDIA Streamline / DLSS (~70 MB)**: Offered once on first launch, or run `victory.exe get-dlss`. Verified against NVIDIA Authenticode signatures.
  - **AMD FidelityFX / FSR 3 & FSR 4 (~85 MB)**: Offered when needed on AMD / FSR setups, or run `victory.exe get-fsr`. Fetches `amd_fidelityfx_loader_dx12.dll`, `amd_fidelityfx_framegeneration_dx12.dll`, and `amd_fidelityfx_upscaler_dx12.dll` (verified against AMD Authenticode signatures and SHA-256).
  - **Microsoft D3D12 Agility SDK (~22 MB, Windows 10 only)**: Windows 10's inbox D3D12 stops at Shader Model 6.5 while translated shaders require **SM 6.6**; offered automatically on Windows 10, or run `victory.exe get-d3d12`. Windows 11 uses its built-in runtime (existing `D3D12\D3D12Core.dll` versions are auto-detected).

---

## What VIctory-MA Adds

VIctory-MA tracks upstream VIctory-NVIDIA and layers performance engineering, memory/VRAM management, multi-vendor compatibility, and ray-tracing hardening measured on live NVIDIA and AMD hardware:

### CPU Submission & Frame Pacing
- **Lock-free parallel refresh sifting (`VICTORY_FRONT_SIFT`, `VICTORY_FLUSH_SIFT`)**: Snapshots write-watch `ahead` ranges once per flush and sifts unchanged buffers lock-free across worker threads before `watch::ask_ahead`, cutting per-frame `JOURNAL` lock contention.
- **MRU `Batch::ahead` & single-pass `FrontBuilder`**: Tracks pre-refreshed spans in a `CleanSpanCache` (single-hash inserts, 1-entry MRU hit path, deferred 64 KiB page-range invalidation on CPU `Step::Copy` writes instead of clearing every span) and eliminates the intermediate `Vec<Touch>` materialisation pass in `refresh_front`.
- **Pipelined async submit & thin-list execution**: Unbounded live batching, lock-free wakeups, pipelined present drains (`VICTORY_ASYNC_SUBMIT`), `VICTORY_STATE_CACHE` wiring for thin command lists, and batched hoist ordering.
- **GPU-offloaded buffer compares & sharded watch journal**: Offloads ≥ 1 MiB exact views and late buffers to GPU compare, shards the write-watch port journal (`VICTORY_PORT_JOURNAL`), coalesces `heap_twin` queries, merges indirect batch tables & `card_steps` staging copies (`VICTORY_CARD_STEPS_JOIN`), and batches relay/land dirty-page readbacks.
- **Known-pipeline boot prefetch & Reflex integration**: Faster startup loading of cached pipelines (`host-pipelines.bin`), NVIDIA Reflex low-latency pacing without thrashing, and `VICTORY_FG_LIMIT_FPS=0` when uncapped (`--fps 1000`).

### Memory, VRAM & Texture Park Engineering
- **Automatic parked-texture eviction & compaction (`VICTORY_PARK_EVICT`)**: Releases cold mapped parked copies and wakes `slot_evict` when shared GPU memory fills, raising parked-block compaction from `35%` to `50%` under waste so textures do not stall during long play sessions.
- **Smarter commit & low-RAM park gates**:
  - Lowers the default physical park floor (`1,024 → 256 MiB`) on `≤ 20 GiB` RAM hosts that have `≥ 8 GiB` free instant pagefile commit so 16 GB PCs do not deadlock texture streaming.
  - Admits **at most one `64 MiB` parked block per pass** when instant commit dips below the default floor while physical RAM is `≥ 4 GiB` free, instant commit is `≥ 512 MiB`, and a system-managed pagefile can grow by `≥ 2 GiB` — avoiding false lockouts while printing a one-shot warning with pagefile guidance if commit truly runs dry.
- **Non-blocking memory sweeps & pool drops**: Incremental background working-set trim (`victory-trim`) with hysteresis and sustained-pressure gating, async retired pool drops (`victory-pool-drop`), size-indexed pool free ranges, `VICTORY_TEX_PARK_LESS_SETTLE`, fullest-fit `pagebuf` packing, partial `WRITE_COMBINED` carving, `4 GiB` disk-free guard for file-backed CPU mirrors, and budget-aware Frame Generation VRAM headroom.

### AMD & NVIDIA Hardware Compatibility
- **Strict per-GPU Frame Generation & upscaler gating (`GpuCaps`)**: Prevents mismatched NVIDIA/AMD backends and invalid multipliers at launch and inside F1.
- **Built-in `victory nv-profile` command**: Configures NVIDIA's driver shader heap (`0x001ABC0F`) directly without third-party profile editors, and warns on launch when the default `512 MB` heap is active.
- **AMD RDNA 4 (RX 9000) & multi-vendor fixes**: Removes varying early returns before `GroupMemoryBarrierWithGroupSync()` in built-in FXC indirect clamp shaders (fixing black-screen gameplay with menus visible on RX 9070 XT), plus the RDNA 4 DXIL raw-buffer pipeline crash workaround.
- **Resilient, switch-aware shader preloader**: Caps default warm worker processes on AMD (`4`) and lower-RAM PCs (`3` on `≤ 18 GiB`, `6` on `≤ 26 GiB`), detects driver TDR / device removal (`0x887A0005` / `0x887A0020`) to retry with backoff without poisoning `warm-bad.txt`, refuses to stamp incomplete preloads done, and hashes active shader switches (`VICTORY_HW_RT`, `VICTORY_EXACT64`, etc.) into the warmup mark.

### Hardware Ray Tracing Hardening *(Opt-In)*
- **Stability & VRAM reservation**: Addresses `0x887A0006` device removals via committed BLAS refits (`VICTORY_HW_RT_REFIT_COMMITTED`), 4-class fullest-fit `BlasHeapPool`, `LeasePool` trimming, `VICTORY_HWRT_MIN_T` guard, unspent HWRT VRAM reserve (`VICTORY_HW_RT_PARK_RESERVE`), and a loading-screen on-card texture block cap on `≤ 18 GiB` GPUs so GDDR stays reserved for render targets and BVHs.
- **Console rendering & shader accuracy**: Fixes descriptor/geometry flags, `OMSetSampleMaskX` resets, `RAYQUERY` lowering, and keeps `VICTORY_DESERIALIZE_COMPUTE` off by default to avoid gray-screen frames.

### Stability, Telemetry & UX
- **Zero dropped draws on descriptor pressure**: Unparks `SharedTables` after every in-flight landing and checks `find_same` before waiting.
- **Clear OOM recovery (`DriverOom`)**: Trims spare chunks on transient `0x8007000e` pipeline creation failures and reports driver OOM accurately instead of blaming the commit floor.
- **Cleaner logs on all rigs**: `LongFrames` adapts its baseline after 30 consecutive steady slow frames (ignoring `≥ 500 ms` freezes) so slower CPUs stop spamming thousands of `a long frame:` blocks while real hitches remain visible; hot texture-room messages throttle on powers of two.
- **Polished F1 menu & preload UX**: Scroll clamping, safe PowerShell `-EncodedCommand` deferred restarts, live switches, redesigned preload progress UI, automatic Series X warning on `≤ 18 GiB` RAM, and CalVer `vYYYY.MM.DD-ma.N` build versions embedded into `--version` and F3 without churning `Cargo.lock`.

<details>
<summary><strong>Upstream VIctory-NVIDIA & foxhound foundation included in this tree</strong></summary>

- **Series X at native 2560x1440** (or 1080p→1440p / 4K) and **Series S** profiles (with two-plane UI composition and movable faces).
- **DLSS Super Resolution** (selectable models `J`/`K`/`L`/`M`/`auto`) and **DLSS Frame Generation / Multi Frame Generation (2x–6x)**, switchable live in-game once armed.
- **AMD FSR 3 Frame Generation (2x)** and **FSR 4** on RDNA 4 (`--fg-type fsr4`).
- **In-game F1 settings menu** (live toggles, controller navigation, key rebinding, save export/import, live Gray Shadow Lift) and **F3 telemetry panel** (FPS, FG FPS, GPU/CPU busy time, draws, RAM/VRAM).
- **Lifted 30 FPS cap**, GPU-side memory comparison (`VICTORY_CARD_STEPS`), open-water dark-block fix (`VICTORY_WATER_LIGHT`), indirect lighting & reflection estimates, HDR NaN scrub (`VICTORY_NAN_SCRUB`), native 1:1 mouse/keyboard + DualSense/XInput/HID pad support, and Windows sleep/display keep-awake while using a controller.

</details>

---

## In-Game Controls & Menus

| Key | Action |
| --- | --- |
| **F1** | Open/close the settings menu (arrow keys + Enter, or mouse hover/click/scroll; controller nav via `VICTORY_MENU_PAD=menu` or `1` for L3+R3). Configures DLSS/FSR, Frame Gen, Ray Tracing, FPS cap, console profile, Gray Shadow Lift, `VEHICLE AUTO-CENTER`, controls, save export/import, and key bindings. **SAVE AND RESTART NOW** cleanly relaunches and **SAVE AND CLOSE GAME** saves and exits. |
| **F3** | Toggle the live telemetry overlay (FPS, FG FPS, frame times, draws, GPU/CPU busy %, RAM/VRAM). |
| **F8** | Toggle vehicle camera auto-center bypass live (`VICTORY_VEHICLE_AUTO_CENTER=1` or **F1 → VEHICLE AUTO-CENTER** re-enables stock centering). |
| **F9** | Manually toggle mouse cursor capture. |
| **`[` / `]`** | Decrease / increase mouse sensitivity by 15%. |
| **Alt + Enter** | Toggle borderless fullscreen. |

- **Pads**: Xbox (XInput) pads, PlayStation 4 and 5 DualSense/DualShock pads, and generic HID / DirectInput pads (buttons configurable via `victory.exe pads` and `VICTORY_PAD_BUTTONS=`; `VICTORY_GENERIC_PADS=0` / `VICTORY_DUALSENSE=0` disable them).
- **Native 1:1 mouse aiming & keyboard controls** (`VICTORY_NATIVE_MOUSE=1` by default; `=0` falls back to `VICTORY_MOUSE_CAPTURE` / **F1 → MOUSE AND KEYBOARD** with `bindings.ini`). Full reference below.

<details>
<summary><strong>Full Mouse, Keyboard, DualSense, HID Pad & F1 Controller Navigation Reference</strong></summary>

#### Input Modes (`F1 → CONTROLS`)
- **Auto**: Mixed keyboard/mouse and controller input.
- **Prompts follow F1 settings only**: Xbox button prompts by default, keyboard prompts when `CONTROLS` is `KEYBOARD` or `MOUSE AND KEYBOARD` is on (animated hold prompts keep original icons; custom `bindings.ini` keeps gamepad icons).
- **Gamepad**: XInput with native Sony HID fallback when XInput is absent.
- **DualSense (Native)**: Reads DualSense and DualSense Edge over USB or Bluetooth directly, even if a virtual XInput pad is present.

#### Native 1:1 Mouse & Keyboard (`VICTORY_NATIVE_MOUSE=1` default; `=0` uses `bindings.ini`)
- **Camera & UI**: Raw mouse deltas drive 1:1 camera radians with native ADS/zoom scaling and auto-release the cursor in Pause, Map, Shop/Modal UI, and the F1 menu (click back in to re-lock without firing).
- **On foot / aircraft**: `WASD` move/pitch, `LMB` = RT (fire), `RMB` = LT (aim), `MMB` / `H` / `Ctrl` = R3, `Shift` / `F` = L3, `Space` / `Enter` = A, `R` / `Backspace` = B, `X` / `Y`, `Q` = LB, `E` = RB, `Esc` = Menu, `Tab` = View, Arrows = D-pad (`IJKL` + `Z`/`C` also act as right stick/triggers without a controller).
- **Radial wheel (`Q`)**: Mouse selects sectors; scroll wheel cycles sub-slot items (`VICTORY_WHEEL_SCROLL_INVERT=1` inverts scroll).
- **Driving**: `W` = RT (throttle), `S` = LT (brake/reverse), `A`/`D` steer, `LShift`/`LCtrl` pitch (bikes/boats), `Space` = A, `E` = RB (handbrake), `F` = L3 (horn), `MMB` = R3 (look behind), `RMB` = LB / `LMB` = RB when the wheel is closed.
- **Tuning switches**: `VICTORY_MOUSE_SENS` (default `0.0015`), `VICTORY_MOUSE_INVERT_Y=1`, `VICTORY_WHEEL_SENS` (default `0.008`), `VICTORY_WHEEL_SCROLL_INVERT=1`, `VICTORY_VEHICLE_AUTO_CENTER=1`, `VICTORY_NATIVE_MOUSE=0`.

#### F1 Menu Controller Navigation
- Set `VICTORY_MENU_PAD=menu` (navigate F1 with slot-0 D-pad, `A`/Cross to select, `B`/Circle to go back) or `VICTORY_MENU_PAD=1` (also toggles F1 via `L3+R3` pressed within 250 ms).

#### Generic HID / PlayStation / Custom Pads
- Xbox (XInput), PS4/PS5, and generic HID DirectInput controllers work out of the box (an attached XInput pad takes priority; `VICTORY_GENERIC_PADS=0` or `VICTORY_DUALSENSE=0` disables HID/PS pads if a wheel or flight stick drifts the camera).
- Remap button indices by running `victory.exe pads` and adding `VICTORY_PAD_BUTTONS=3,2,4,1,5,6,7,8,9,10,11,12` to `victory-settings.txt`.

</details>

---

## Starting Through Steam

<details>
<summary><strong>Steam Overlay & Steam Input Setup (Stadia / Generic Controllers)</strong></summary>

- **Using the release binary (`victory.exe`):** Add `victory.exe` (located inside your dump folder) directly via **Games → Add a Non-Steam Game → Browse** with empty Launch Options.
- Enable **Steam Input** (and **Generic Gamepad Configuration Support** for Stadia/HID pads) under **Steam → Settings → Controller**, and ensure **F1 → MOUSE AND KEYBOARD (`VICTORY_MNK`)** is turned off when playing with a controller.

</details>

---

## Known Limitations

- **Ray tracing (off by default)**: Replaced by fast indirect light and reflection estimates. **F1 → RAY TRACING** (`SOFTWARE` / `HARDWARE`) is experimental, triggers a separate shader preload when toggled, consumes substantially more VRAM/GPU time, and can still exhibit visual artifacts (especially on foliage/windows).
- **NVIDIA RTX 20 / 30 series**: Locked to **DLSS Super Resolution upscaling only** (`FRAME GEN TYPE = AUTO`, Frame Generation `OFF`) for stability.
- **Focus requirement for Frame Generation**: Generated frames only present while the game window is focused, and take ~1 second to engage after a live toggle.
- **Resizable BAR strongly recommended**: Running with ReBAR off in BIOS disables CPU-mapped VRAM upload heaps and noticeably hurts CPU submission time.
- **Tight pagefiles / low RAM**: Even with free physical RAM visible in Task Manager, Windows commit exhaustion pauses texture streaming. Expand your SSD pagefile and use **Series S** on 16 GB PCs.
- **Upstream base caveats**: Heat-haze and face-relocation passes are left out by default (`VICTORY_LEAVE_OUT`), and heavy scenes can still hitch briefly while streaming newly seen assets.

---

## License

Licensed under **GPL-3.0-or-later**, matching VIctory, foxhound, and VIctory-NVIDIA. The single non-covered binary table file (`crates/victory-formats/src/bcpack-tables.bin`) is documented in docs/asset-policy.md.
