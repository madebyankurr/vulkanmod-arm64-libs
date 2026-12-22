# VulkanMod ARM64 Libs

ARM64 Linux native libraries (`liblwjgl_vma.so` and `libshaderc.so`) packaged as a client-side Fabric asset mod for running **VulkanMod** on Android launchers.

## Features
- **Android-focused packaging** — bundles the missing ARM64 Linux LWJGL natives (`vma` and `shaderc`) required by VulkanMod on Android.
- **No Java code / zero runtime overhead** — pure asset jar with no entrypoints or mixins.
- **Tested on ARM Mali GPUs** — verified running smoothly with VulkanMod on Android hardware (including Exynos 1380 / Mali-G68).

## Tested Launchers
- **MojoLauncher**
- **CS Launcher Plus**
- **MJLauncher**

## Usage & Setup
1. Install **Fabric Loader** (`>=0.16.0`) and **VulkanMod** in your Android launcher instance.
2. Drop `vulkanmod-arm64-libs-1.0.0.jar` into your instance's `mods/` folder.
3. Enable **Use system Vulkan driver** in your launcher settings.
4. Launch the game.

### Troubleshooting
- **UI/menu flickering or visual artifacts (Mali GPUs):** Open VulkanMod's settings and disable **Indirect Draw**.
- **Crashes on Minecraft 1.21.11+:** Newer versions require a GPU driver with **Dynamic Rendering** (`VK_KHR_dynamic_rendering`) support. If your device driver lacks it, update your driver or stick to an older compatible version.
- **Reporting crashes:** Please share your full crash log (for example via [mclo.gs](https://mclo.gs)) along with your device model, GPU, launcher name, and Minecraft version on the [Issues](https://github.com/madebyankurr/vulkanmod-arm64-libs/issues) page.

## Contents
The jar contains no Java code—only the native `.so` binaries laid out for LWJGL's ARM64 Linux classpath alongside `fabric.mod.json`, `LICENSE`, and the mod icon:

```text
vulkanmod-arm64-libs-1.0.0.jar
├── fabric.mod.json
├── LICENSE
├── assets/
│   └── vulkanmod-arm64-libs/
│       └── icon.png
└── linux/
    └── arm64/
        └── org/
            └── lwjgl/
                ├── vma/
                │   └── liblwjgl_vma.so
                └── shaderc/
                    └── libshaderc.so
```

## Upstream Sources
This repository is for packaging and distribution only. The bundled native binaries correspond to the following upstream open-source projects:
- **LWJGL 3:** https://github.com/LWJGL/lwjgl3
- **Vulkan Memory Allocator (VMA):** https://github.com/GPUOpen-LibrariesAndSDKs/VulkanMemoryAllocator
- **shaderc:** https://github.com/google/shaderc

## Links
- **Source Code:** https://github.com/madebyankurr/vulkanmod-arm64-libs
- **Issues & Bug Reports:** https://github.com/madebyankurr/vulkanmod-arm64-libs/issues

## License
Packaging metadata and repository files are licensed under the **MIT License**. Upstream native libraries remain under their respective open-source licenses.
