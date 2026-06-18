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

---

## Appendix A — Binding & capability-gap work (from vendor research)

### 5. Binding (pure C-ABI FFI)
   **Deliverables**
   a. [ ] Win32 USER FFI (`…W` entry points), message-pump thread-affinity handling.
   b. [ ] GameInput + XAudio2 COM-style vtable FFI; WASAPI full-COM init (`CoInitializeEx`).
   c. [ ] Installer bundles the `Microsoft.GameInput` redist (`GameInputRedist.msi`).

   **Acceptance Criteria**
   a. [ ] No Obj-C shim / no JNI; all three domains bound from Cajeta via FFI on a clean Win10 1903 box.

### 6. Capability coverage (vs spec §9.7)
   **Deliverables**
   a. [ ] `supports()` reports the Windows strengths: multi-window, positioning, cursor warp, rumble
      + impulse triggers/haptics (GameInput), exclusive low-latency + **loopback capture**, HDR10.
   b. [ ] WASAPI exclusive / `IAudioClient3` shared event-driven low-latency path; loopback capture.

   **Acceptance Criteria**
   a. [ ] No structural gaps; Windows is the feature-complete reference backend for the matrix.
