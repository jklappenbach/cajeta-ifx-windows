# cajeta-ifx-windows — Plan

Derived from `cajeta-ifx-windows-spec.md`. Outline numbering `1` / `a` / `1`.
Checkbox legend: `[x]` done · `[~]` partial · `[ ]` not started.

## 1. Window + Surface backend
Windows window creation via Win32 (HWND + window message pump), producing the opaque `Surface` for `VK_KHR_win32_surface`.

   **TDD**
   a. [ ] `probe()` returns true under Windows, false elsewhere (env-forced).
   b. [ ] `createWindow` + `surfaceOf` yield a non-headless `Surface` with the requested extent.

   **Deliverables**
   a. [ ] `Win32WindowBackend implements WindowBackend` + self-registration.
   b. [ ] FFI bindings for Win32 (HWND + window message pump) (create / destroy / poll) + the surface handle.

   **Acceptance Criteria**
   a. [ ] A window opens on Windows and the gfx swapchain presents to its `Surface`.

## 2. Input
   **TDD**
   a. [ ] Synthetic Raw Input / XInput / GameInput events surface as `WindowEvent` / `InputDevice` state.

   **Deliverables**
   a. [ ] keyboard/mouse via the window queue; gamepads via Raw Input / XInput / GameInput.

   **Acceptance Criteria**
   a. [ ] Input round-trips on a real Windows device.

## 3. Audio
   **TDD**
   a. [ ] An output stream plays a known buffer; capture reads a known input.

   **Deliverables**
   a. [ ] `AudioBackend` over WASAPI (output + capture).

   **Acceptance Criteria**
   a. [ ] Audio output is audible / captured PCM matches a reference within tolerance.

## 4. Registration & dispatch
   **TDD**
   a. [ ] Registers at load; the dispatcher selects it on Windows; `CAJETA_IFX_*` override works.

   **Deliverables**
   a. [ ] static-init registration into `BackendRegistry`; `priority()` == 100.

   **Acceptance Criteria**
   a. [ ] On Windows with this library linked, `ifx` binds it with no app changes.

## Dependencies & sequencing
- Gated on the stdlib `cajeta.ifx` contract landing (`runtime/src/cajeta/ifx/`).
- The Surface/WSI hand-off is gated on the gfx swapchain (`cajeta.gpu.gfx`, spec Part GP-1 §4.2).
- Versioned independently of the other backends (own Windows API cadence).
