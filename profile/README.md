# StarForge Protocol

Open-source desktop companion, pure-Lua runtime, and community plugin ecosystem for **Blue Protocol: Star Resonance**.

> **Zero Memory Patching · Pure Lua & Managed Reflection · Stock-First Defaults**
>
> Every public repository in this organization ships strictly pure-Lua plugins, managed reflection helpers, or offline tools—zero native DLL injectors, zero anti-cheat bypasses, and zero forced overrides of stock graphics, models, or animations. Optional native tooling lives in the private **[starforge-utilities](https://github.com/starforgereso/starforge-utilities)** repo for the private Studio client.

## Core Repositories

| Repository | Description |
| --- | --- |
| **[starforge-studio](https://github.com/starforgereso/starforge-studio)** | Main desktop Studio app, F1 menu runtime, and 18 built-in pure-Lua plugins |
| **[StarForgePlugins](https://github.com/starforgereso/StarForgePlugins)** | Official plugin catalog (`plugins.json`) and community PR submission hub |
| **[StarForgePluginTemplate](https://github.com/starforgereso/StarForgePluginTemplate)** | GitHub Template repo with `plugin.json`, `main.lua`, and automated CI release ZIP packaging |

## First-Party Plugin Repositories

| Plugin Repo | Plugin ID | Description |
| --- | --- | --- |
| **[StarForgeCloudOutfitsPlugin](https://github.com/starforgereso/StarForgeCloudOutfitsPlugin)** | `starforge_cloud_outfits` | Opt-in Supabase Custom Outfits pack (additive Wardrobe slots, zero stock replacements) |
| **[StarForgeModuleLockerPlugin](https://github.com/starforgereso/StarForgeModuleLockerPlugin)** | `starforge_module_locker` | 5-slot `6/6/6` (Life Wave + DMG Stack) / `6/6/6/5` / `6/6/6/6` combo solver & chunked bag locker |
| **[StarForgeSmartTabTargetPlugin](https://github.com/starforgereso/StarForgeSmartTabTargetPlugin)** | `starforge_smart_tab_target` | Boss / Elite / Max-HP priority Tab targeting & lock-on focus tracker |
| **[StarForgeCameraUidStudioPlugin](https://github.com/starforgereso/StarForgeCameraUidStudioPlugin)** | `starforge_camera_uid_studio` | Photo Mode UID actor spawner with automatic exit cleanup & input recovery |
| **[StarForgePerfGuardPlugin](https://github.com/starforgereso/StarForgePerfGuardPlugin)** | `starforge_perf_guard` | Opt-in FPS presets (Stock / Low / Med / High / Max), Lua GC guard & stuck-key fix |

## Private Client Utilities (Private)

The private StarForge Studio client ships with an extra **Utilities** tab that exposes the private toolkit maintained in **[starforge-utilities](https://github.com/starforgereso/starforge-utilities)** *(private repository — organization members only)*:

| Utility | Description |
| --- | --- |
| **Runtime Injector** | Deploys a Lua mod pack next to `BPSR.exe` and injects `BPSRModLoader.dll` via `CreateRemoteThread` + `LoadLibraryW` (MinHook il2cpp / `LuaLooper::Update`) |
| **ACE-Free Stub (ACE Strip)** | Replaces the stock ACE-booting `BPSR.exe` with a tiny Unity stub; keeps the original as `BPSR.exe.ace` for one-click restore |
| **Vanilla ↔ Modded Profile Switcher** | MD5-verified stock restore so the official launcher and ACE see a clean client; ~1 s restore of the modded snapshot |
| **Model & Weapon Injector** | Pure-Python `.glb` / `.gltf` / `.obj` importer for weapon, attack VFX and pet bundles (LOD0–LOD3, immutable backups) |
| **ReShade Shader Sandbox** | One-click ReShade 6.8 add-on suite + 172 shaders + Unity reversed-Z depth setup |
| **Anti-Clip Physics Tuner** | Rukhanka / ECS DynamicBone collider injection for hair, skirts, capes, ribbons and sleeves |
| **Developer Activation** | SHA-256 keyed Developer Mode that unlocks the private client utilities |

Each utility is shown as a live status card in the client (loader state, stub state, profile, ReShade install, activation) with one-click actions such as **Launch & inject**, **Install ACE-free stub**, **Restore stock exe** and **Switch to Vanilla**.

## Build Your Own Plugin in 2 Minutes

1. Click **Use this template** on **[StarForgePluginTemplate](https://github.com/starforgereso/StarForgePluginTemplate)** to create your own plugin repository.
2. Edit `plugin.json` and `main.lua` following the **[Plugin Development Guide](https://github.com/starforgereso/starforge-studio/blob/main/docs/PLUGIN_DEVELOPMENT.md)**.
3. Tag a release (`git tag v1.0.0 && git push --tags`) — GitHub Actions automatically audits your Lua code and attaches the ready-to-install `.zip` to your release.
4. Open a PR on **[StarForgePlugins](https://github.com/starforgereso/StarForgePlugins)** to list your plugin in the community catalog!
