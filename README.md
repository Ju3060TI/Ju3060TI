# Ju3060TI

**Systems programming · Real-time graphics · Local AI inference**

I build software from the ground up — no framework overhead, no cloud dependencies,
no abstractions I didn't write myself. Current focus: a local multi-agent coding
runtime (N2 MoE Studio) and a custom Vulkan voxel engine (MaJuTiKi).

---

## Focus Areas

| Area | What I'm building |
|---|---|
| **Local AI** | N2 MoE Studio — autonomous coding factory, multi-agent orchestration, MoE routing, low-latency IPC |
| **Game Dev / Graphics** | MaJuTiKi — custom C# 14 / .NET 10 / Vulkan engine, infinite procedural voxel worlds |
| **Shaders** | SolisLite — modular real-time shader family (GLSL / Slang) |
| **Web (archived)** | Mörser-Karl GX sandbox shell, Flarechat — offline, pending migration |

---

## Projects

### NERON AI & N2 MoE Studio
Local, autonomous coding factory. Specialized coding agents built on the Qwen-Flash
line (currently Qwen 3.8 Flash, scaling to future generations) write, test and ship
software entirely on local hardware.

**Architecture roadmap**
- `N2 MoE Studio` — the runtime: multi-agent engine, MoE routing, inter-process memory management
- `N2 (ANI)` — specialized coding agents running inside the factory
- `N1 (AGI)` — next architecture tier for generalized reasoning
- `N0 (ASI)` — long-horizon research vision for scaled autonomous systems

**Stack:** Rust · CUDA · IPC · Qwen · Local AI Agents

### MaJuTiKi & Custom Engine
Flagship sandbox game, moved off Unreal Engine onto a fully custom engine.
Infinite procedural voxel worlds with no loading screens and constant memory
footprint, powered by the in-house **Blocks** voxel tech and **SolisLite** shaders.

**Stack:** C# 14 · .NET 10 · Vulkan · GLSL · Slang

### SolisLite Shader Family
Modular real-time shaders on a shared, optimized lighting core. Surface models
are swappable without touching the core; variants scale by hardware budget.

**Stack:** GLSL · Slang · Vulkan

### MaJuTiKi: Hollow Creek
Smaller spin-off used to test mechanics, atmosphere and engine features in
isolation before they land in the main game.

### Archived / Offline
- **Mörser-Karl GX** — isolated, sandboxed browser shell for private web apps (HTML/CSS/JS)
- **Flarechat** — real-time chat platform (groups, friends, private mode); offline pending host migration

---

## Public Presence

Core repositories, the `Solis-Shader-Licence`, and documentation are public on GitHub.
Everything else is either in active development or archived.

---

## Contact

- GitHub: [@Ju3060TI](https://github.com/Ju3060TI)
- Email: [ju3060ti@gmail.com](mailto:ju3060ti@gmail.com)
