# Zig window layer (GLFW-shaped, one machine)

A personal Zig port of the parts of [GLFW](https://www.glfw.org/) that matter for this project. It copies how GLFW is structured, not everything it ships — so it's not a drop-in replacement, and it doesn't try to be portable or shippable.

The goal is to understand GLFW by rebuilding its seams, get a Wayland + OpenGL loop that feels like GLFW, and come away able to read upstream with less mystery.

Reference tree: `external/glfw` (submodule). When behavior is unclear, read that before reaching for blog posts.

For project-wide intent — the pure-Zig preference, what this repo is for — see [README.md](README.md).

---

## Target machine

| | |
|---|---|
| OS | CachyOS (Arch-based) |
| Session | Wayland only |
| GPU | Whatever is installed (NVIDIA here); no vendor-specific code |
| Graphics | OpenGL via EGL (Wayland's normal path, not GLX) |

If it happens to run on another Linux/Wayland box, nice. Nothing here is designed for that.

---

## What to copy from GLFW

Copy the structure and the split of responsibilities. Skip the full public API and the pile of backends.

GLFW divides roughly into:

1. Core — init, windows, input, errors, the API shape apps call
2. Platform — OS-specific window and input (`wl_*` on Wayland)
3. Context — how a GL (or other) context is created (`egl_context` on Wayland)

This port keeps that three-way split in Zig modules. Naming can echo GLFW (`init`, `window`, `input`, `wl`, `egl`) so side-by-side reading stays easy.

What this port does not copy:

- ABI compatibility with `libglfw`
- Every `glfw*` function
- Every backend GLFW ships (X11, Win32, Cocoa, Vulkan, OSMesa, null)
- The gamepad database, clipboard olympics, or every Wayland protocol GLFW lists

---

## Out of scope

- X11 / GLX, and dual-backend runtime selection
- Windows / macOS
- Vulkan
- The full joystick/gamepad stack
- Multi-window and multi-monitor polish beyond one game window
- Every compositor edge case
- NVIDIA-specific workarounds or optimus hacks

When in doubt, cut the feature.

---

## In scope (v1)

Enough to clear the screen and eventually run a platformer frame:

1. Connect to the Wayland display and bind the essentials (compositor, wm_base / xdg-shell, seat, …).
2. One xdg-shell toplevel window (map, configure/ack, close).
3. Keyboard + pointer through the seat; keys via xkbcommon.
4. An EGL surface on the Wayland window, an OpenGL context, swap buffers.
5. A poll / wait loop (Wayland fd + timeout), quitting on close or a key.
6. Basic framebuffer / window size, so resize doesn't silently break GL.

Later, only if the game needs them: cursor modes, content scale, vsync knobs, raw relative pointer, and so on.

---

## System dependencies

Not vendored. Install with the rest of the CachyOS toolchain.

| Package (Arch names) | Use |
|----------------------|-----|
| `wayland` | client protocol + link |
| `wayland-protocols` | XML for xdg-shell, etc. |
| `libxkbcommon` | keymap / keysyms |
| `mesa` or your GL/EGL stack | `libEGL`, `libGL` (or equivalent) |
| `egl-wayland` | often required for EGL on Wayland (incl. NVIDIA) |
| `wayland-scanner` | generate protocol code at build time (or commit generated output) |

Not required: `libX11`, Xrandr, GLX, Vulkan SDK.

OpenGL is not a link dependency of the window core the way it is in GLFW: create the window and EGL context, then load GL however the app prefers (Zig bindings, a small loader you write, etc.).

---

## Mapping to the GLFW tree

A reading guide, not a file-for-file rewrite checklist.

### Read (library)

| GLFW | Role for this port |
|------|--------------------|
| `include/GLFW/glfw3.h` | API ideas; pick a subset |
| `src/internal.h`, `platform.h` | How core talks to a backend |
| `src/init.c`, `window.c`, `input.c`, `monitor.c` | Core lifecycle (skim; implement less) |
| `src/wl_*.c`, `wl_platform.h` | Wayland backend |
| `src/egl_context.c` | EGL + GL context |
| `src/posix_poll.c`, `posix_time.c`, `posix_thread.c`, `posix_module.c` | Wait, time, small POSIX bits as needed |
| `src/linux_joystick.*` | Skip for v1 |
| `deps/wayland/*.xml` | Start with `wayland.xml` + `xdg-shell.xml`; add protocols only when stuck |

### Ignore for the library

`x11_*`, `glx_*`, win32, cocoa, most of `deps/` (glad, nuklear, stb, … — demos and tests only).

### Build reference

Root + `src/CMakeLists.txt` show how backends are gated. On Linux, X11 and Wayland are options rather than an always-compile-everything default. This project is permanently Wayland-on, X11-off.

---

## Suggested Zig layout

Names are suggestions; keep the boundaries even if the paths change.

```text
src/
  main.zig              # game / demo entry
  glfw_ish/             # or window/, platform/ — one package
    root.zig            # public surface you actually export
    error.zig           # error codes / last error string
    init.zig            # init / terminate
    window.zig          # window object + hints you support
    input.zig           # key/mouse state, callbacks or polling
    wl/
      display.zig       # connect, registry, globals
      window.zig        # surfaces, xdg toplevel
      seat.zig          # pointer + keyboard
    egl.zig             # display, config, context, swap
    poll.zig            # wait on wayland fd
```

Rule of thumb: core types don't drag Wayland details into every file; `wl` and `egl` implement the platform bits the core calls. That's the GLFW lesson worth keeping.

Protocol code: generate from XML into something like `src/glfw_ish/wl/protocol/`. Gitignore the generated files or commit them — pick one and stick to it.

---

## API shape (minimal)

Don't promise a full `glfw3.h`. Something in this neighborhood is enough:

- `init` / `terminate`
- `createWindow` / `destroyWindow`
- `windowShouldClose` / `setWindowShouldClose`
- `pollEvents` / `waitEvents` (or one combined "frame tick")
- `getFramebufferSize` (and/or window size)
- `makeContextCurrent` / `swapBuffers` / `swapInterval`
- key/mouse query, or a few callbacks

Errors: Zig `error` sets plus an optional human string for EGL/Wayland failures. GLFW's "last error" idea is handy when debugging compositors.

---

## Implementation milestones

Order matters; each step should be runnable.

1. Wayland hello — display connect, registry, empty xdg window, close works.
2. Input — keyboard quit (e.g. Escape); pointer position optional.
3. EGL + clear — color clear each frame, swap.
4. Resize — configure events update wl_egl_window / viewport; no black hole after a drag.
5. Hook into the game — game loop owns update/render; this package owns platform.

Only after that: polish (title, cursor, DPI, vsync edge cases).

Oracle: keep `external/glfw` buildable. When behavior is weird, write the same tiny demo against C GLFW and compare.

---

## Design choices (so future-you remembers)

- **One backend, compile-time.** No runtime "pick X11 or Wayland."
- **EGL only** for GL on Wayland.
- **Subset API.** Add a function only when the game needs it, or when reading upstream makes the hole obvious.
- **Compositor diversity isn't a goal.** If it works on your session (whatever CachyOS ships), that's enough.
- **Contribution mindset.** When GLFW docs or code are unclear, note it; minimal repros against C GLFW are how you get good at contributing later.
- **Fun over schedule.** Scope creep is the only real failure mode.

---

When the first window clears green, this document has done its job. Update the milestones here only when the scope actually changes.
