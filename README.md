# cajeta-ifx-windows

`dev.cajeta.ifx.windows` — the **Windows** backend for **ifx**, the Cajeta interface-framework
facade for window / input / audio. It implements the `ifx` backend SPI by FFI-binding Windows system
APIs and registers itself so the `ifx` dispatcher selects it at runtime on Windows.

Part of the Cajeta graphics stack: stdlib **`ifx`** owns the portable, write-once contract; this
repo is one **optional, vendor-versioned backend**, pulled in (target-conditionally) via the
**`cajeta-ifx-backend`** melt. App code never imports this directly — it codes against `ifx`.

## What it binds
- **Window / surface:** Win32 (HWND + window message pump) → `VK_KHR_win32_surface`
- **Audio:** WASAPI
- **Input:** Raw Input / XInput / GameInput

> **Notes.** Desktop windowing; Vulkan native present (D3D12 a possible future surface backend).

## Status
**v0.1 — library skeleton** (cajeta build-tool project). No implementation yet — see
[`documents/`](documents/) for the spec and plan.

## Build
```sh
cajeta build      # emits the .cja library
cajeta test       # unit tests
```

## License
MIT © 2026 Julian Klappenbach. See [LICENSE](LICENSE).
