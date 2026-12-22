# VulkanMod ARM64 Libs

ARM64 Linux native libraries (`liblwjgl_vma.so` and `libshaderc.so`) packaged as a client-side Fabric asset mod for running **VulkanMod** on Android launchers.

## Tested Launchers
- **MojoLauncher**
- **CS Launcher Plus**
- **MJLauncher**

## Usage & Setup
1. Place `vulkanmod-arm64-libs-1.0.0.jar` in your `mods/` folder alongside **VulkanMod**.
2. Enable **Use system Vulkan driver** in your launcher settings.
3. If you experience UI/menu flickering or artifacts on Mali GPUs, try disabling **Indirect Draw** in VulkanMod's settings.

> **Note:** Newer Minecraft versions (1.21.11+) require a GPU driver with **Dynamic Rendering** (`VK_KHR_dynamic_rendering`) support.

## Contents
The jar contains no Java code—only the native `.so` binaries laid out for LWJGL's ARM64 Linux classpath:
```text
linux/arm64/org/lwjgl/
├── vma/liblwjgl_vma.so
└── shaderc/libshaderc.so
