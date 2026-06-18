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
