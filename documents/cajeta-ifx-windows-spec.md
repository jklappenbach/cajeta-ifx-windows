# cajeta-ifx-windows — Spec

**Status:** Draft. Requirements for the **Windows** backend of `ifx` (window / input / audio).
This is a requirements document (the *what* and *why*); the task breakdown is the plan.

## 1. Overview & why
`dev.cajeta.ifx.windows` is the Windows realization of the portable `ifx` contract
(`cajeta.ifx`). It FFI-binds Windows system APIs and registers `WindowBackend` / `AudioBackend` /
`InputBackend` implementations through `BackendRegistry`. The app codes once against `ifx`; this
library is selected at runtime on Windows (registry + probe + priority, with `CAJETA_IFX_*`
overrides). Umbrella design: the cajeta repo's `documents/cajeta-gfx/cajeta-gfx-spec.md` §9.

## 2. Capabilities (what it binds)
- **Window + Surface:** Win32 (HWND + window message pump); produces the opaque `Surface` the gfx swapchain pairs with
  `VK_KHR_win32_surface`.
- **Input:** Raw Input / XInput / GameInput — keyboard/mouse arrive via the window event queue; gamepads via the input
  API.
- **Audio:** WASAPI — output and capture.

> **Notes.** Desktop windowing; Vulkan native present (D3D12 a possible future surface backend).

## 3. Goals
- Implement the full `ifx` SPI for Windows behind the one portable API surface — no Windows concept
  leaks to callers.
- Register + `probe()`/`priority()` so the dispatcher binds it on Windows; honor `CAJETA_IFX_*`.
- Hand a correct opaque `Surface` to the gfx swapchain (`VK_KHR_win32_surface`).
- Track Windows API versioning **here**, isolated from the other backends.

## 4. Non-goals
- No portable-contract changes (those live in stdlib `ifx`).
- No graphics/render code — gfx owns the swapchain; this only supplies the `Surface`.
- No UI toolkit, input action-mapping, or audio mixing/DSP (engine / Glorias concerns).
- No codecs — capture/recording is the `cajeta-ifx-harness` backend + optional `VideoSink` providers.

## 5. References
- Umbrella design: `cajeta-gfx-spec.md` §9 (platform layer — §9.1 codegen-vs-HAL, §9.3 packaging,
  §9.4 binding model).
- Contract: `cajeta.ifx` — `Backend` / `WindowBackend` / `AudioBackend` / `InputBackend`.
- Selector: the `cajeta-ifx-backend` melt (target → backend).

---

## Appendix A — Vendor SDK details (2025-2026 research)

### Binding: pure C-ABI FFI (no shim, no JNI)
Win32 USER is flat C (use the `…W` wide entry points). **GameInput** and **XAudio2** are COM-style
vtable interfaces (HRESULT + ref-counting) needing no COM apartment registration; **WASAPI** is full
COM (`CoInitializeEx` + `CoCreateInstance`). The message pump has **thread affinity** — an `HWND` is
bound to its creating thread; run windowing/input on one thread, hand the `HWND` to the renderer.

### SDK reference
| Domain | Modern (headers/libs) | Legacy / fallback | Deprecated | Min OS |
|---|---|---|---|---|
| Window | Win32 `user32` (`CreateWindowExW`, `WndProc`) + Per-Monitor-v2 DPI | — | Windows App SDK (overkill for engine surfaces) | Win10 1703 (DPI v2) |
| Surface | `VK_KHR_win32_surface` (`vkCreateWin32SurfaceKHR`); DXGI flip-model for D3D12; HDR10 via DXGI | — | bitblt swap effects | — |
| Gamepad | **GameInput** (`GameInput.h`, NuGet + `GameInputRedist.msi`) — unified kbd/mouse/pad, impulse triggers, haptics | XInput (`xinput1_4`, 4 pads), Raw Input (`WM_INPUT`, hi-precision mouse) | DirectInput (`dinput8`) | **Win10 1903** |
| Audio out | **XAudio2 2.9** (`xaudio2.h`, in-box Win10+) | WASAPI shared event-driven (`IAudioClient3`, sub-10 ms) | DirectSound | Win10 |
| Low-latency / capture | **WASAPI** exclusive or shared event-driven; **loopback** (`AUDCLNT_STREAMFLAGS_LOOPBACK`) | — | DirectSound capture | Vista (IAudioClient3 = Win10) |

**Backend floor: Windows 10 1903** (set by GameInput). **Bundle the GameInput redist** in the installer.

### Capability support & gaps (vs spec §9.7)
- **Supported (strengths):** multiple/resizable windows, programmatic positioning, cursor warp,
  broad gamepad + rumble + impulse triggers/haptics, **exclusive low-latency audio**,
  **loopback/system-output capture**, **HDR10** present. The most feature-complete of the five targets.
- **Gaps/fallbacks:** none structural. Touch optional. WASAPI is the heaviest FFI surface (full COM).

### References
- GameInput: https://learn.microsoft.com/gaming/gdk/docs/features/common/input/overviews/input-overview
- Raw Input: https://learn.microsoft.com/windows/win32/inputdev/about-raw-input
- XAudio2: https://learn.microsoft.com/windows/win32/xaudio2/xaudio2-introduction
- WASAPI: https://learn.microsoft.com/windows/win32/coreaudio/wasapi · IAudioClient3: https://learn.microsoft.com/windows-hardware/drivers/audio/low-latency-audio
- `VK_KHR_win32_surface`: https://registry.khronos.org/vulkan/specs/latest/man/html/VK_KHR_win32_surface.html
- High-DPI: https://learn.microsoft.com/windows/win32/hidpi/high-dpi-desktop-application-development-on-windows

---

## Appendix B — Interop mechanism (direct C FFI)
**No shim, no JNI.** Win32 USER is flat C; GameInput/XAudio2 are COM-style vtables (C-callable, no
apartment registration); WASAPI is full COM (`CoInitializeEx`/`CoCreateInstance`). All bind through
Cajeta `@Native("symbol")` → C ABI. Callbacks (`WndProc`, audio callbacks) are C function pointers
Cajeta exports. The message pump has thread affinity (HWND ↔ creating thread). This is the simplest
of the five backends; the interop work is binding the headers, not bridging a language.
