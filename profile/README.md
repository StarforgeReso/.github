# StarForge Protocol

Open-source desktop companion, pure-Lua runtime, and community plugin ecosystem for **Blue Protocol: Star Resonance**.

> **Zero Memory Patching · Pure Lua & Managed Reflection · Stock-First Defaults**
>
> Every repository in this organization ships strictly pure-Lua plugins, managed reflection helpers, or offline tools—zero native DLL injectors, zero anti-cheat bypasses, and zero forced overrides of stock graphics, models, or animations.

## Core Repositories

| Repository | Description |
| --- | --- |
| **[starforge-studio](https://github.com/StarForgeProtocol/starforge-studio)** | Main desktop Studio app, F1 menu runtime, and 18 built-in pure-Lua plugins |
| **[StarForgePlugins](https://github.com/StarForgeProtocol/StarForgePlugins)** | Official plugin catalog (`plugins.json`) and community PR submission hub |
| **[StarForgePluginTemplate](https://github.com/StarForgeProtocol/StarForgePluginTemplate)** | GitHub Template repo with `plugin.json`, `main.lua`, and automated CI release ZIP packaging |

## First-Party Plugin Repositories

| Plugin Repo | Plugin ID | Description |
| --- | --- | --- |
| **[StarForgeCloudOutfitsPlugin](https://github.com/StarForgeProtocol/StarForgeCloudOutfitsPlugin)** | `starforge_cloud_outfits` | Opt-in Supabase Custom Outfits pack (additive Wardrobe slots, zero stock replacements) |
| **[StarForgeModuleLockerPlugin](https://github.com/StarForgeProtocol/StarForgeModuleLockerPlugin)** | `starforge_module_locker` | 5-slot `6/6/6` (Life Wave + DMG Stack) / `6/6/6/5` / `6/6/6/6` combo solver & chunked bag locker |
| **[StarForgeSmartTabTargetPlugin](https://github.com/StarForgeProtocol/StarForgeSmartTabTargetPlugin)** | `starforge_smart_tab_target` | Boss / Elite / Max-HP priority Tab targeting & lock-on focus tracker |
| **[StarForgeCameraUidStudioPlugin](https://github.com/StarForgeProtocol/StarForgeCameraUidStudioPlugin)** | `starforge_camera_uid_studio` | Photo Mode UID actor spawner with automatic exit cleanup & input recovery |
| **[StarForgePerfGuardPlugin](https://github.com/StarForgeProtocol/StarForgePerfGuardPlugin)** | `starforge_perf_guard` | Opt-in FPS presets (Stock / Low / Med / High / Max), Lua GC guard & stuck-key fix |

## Build Your Own Plugin in 2 Minutes

1. Click **Use this template** on **[StarForgePluginTemplate](https://github.com/StarForgeProtocol/StarForgePluginTemplate)** to create your own plugin repository.
2. Edit `plugin.json` and `main.lua` following the **[Plugin Development Guide](https://github.com/StarForgeProtocol/starforge-studio/blob/main/docs/PLUGIN_DEVELOPMENT.md)**.
3. Tag a release (`git tag v1.0.0 && git push --tags`) — GitHub Actions automatically audits your Lua code and attaches the ready-to-install `.zip` to your release.
4. Open a PR on **[StarForgePlugins](https://github.com/StarForgeProtocol/StarForgePlugins)** to list your plugin in the community catalog!
