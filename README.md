# mario_zig

A Mario-style platformer experiment, written for fun and learning. Not a multi-platform product.

The target environment is deliberately narrow: CachyOS (Arch-based), Wayland, OpenGL. Details for the window/input layer live in [DESIGN.md](DESIGN.md).

---

## Intent (read this if you come back cold)

This project stays as pure Zig as practical.

When something needs an algorithm, a data structure, or a capability that usually comes from a third-party library:

1. Understand how it works — the math, the protocol, the invariants. Read references, papers, or existing C sources as study material.
2. Write it in Zig here, in the smallest version that serves this game on this machine.
3. Reach for an external dependency only when reimplementing would be busywork — talking to a system library you can't replace, like Wayland, EGL, or libc — or when you decide the cost isn't worth it.

Studying GLFW, classic platformer math, or other codebases is encouraged. Copying them in as the permanent stack is not. Vendored C like `external/glfw` is here to read and compare against, not to become the architecture — unless you consciously decide otherwise.

The point is ownership and understanding. This isn't a purity contest, and it isn't a race to zero dependencies.

---

## What's in the repo

| Path | Role |
|------|------|
| `src/` | Game and library Zig code |
| `DESIGN.md` | Scoped plan for a GLFW-shaped Wayland + EGL layer in Zig |
| `external/glfw/` | Upstream GLFW submodule — study and compare, not the end goal |
| `build.zig` / `build.zig.zon` | Zig build |
| `flake.nix` / `.envrc` | Optional Nix + direnv toolchain |

---

## Building

Needs a recent Zig (see `minimum_zig_version` in `build.zig.zon`).

```bash
zig build
zig build run
zig build test
```

If you use the flake: `direnv allow` (or `nix develop`) for `zig` / `zls`.

---

## The docs

- [DESIGN.md](DESIGN.md) — window layer scope, milestones, what to ignore
- This README — why the project exists, and how to choose Zig vs. a dependency

Update them when intent or scope actually changes, not for every experiment.
