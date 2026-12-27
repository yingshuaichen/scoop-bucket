# AeroTest 官方 Windows Scoop Bucket

**AeroTest** 与 **Aero 开源移动底层控制引擎三叉戟**（`aero-ios`、`aero-harmony`、`aero-android`）的官方 Windows Scoop 软件源。

[**`English`**](./README.md)

## 安装

```powershell
scoop bucket add aerotest https://github.com/yingshuaichen/scoop-bucket

# 三端一体完整工作台
scoop install aerotest

# 独立开源底层控制引擎
scoop install aero-ios
scoop install aero-harmony
scoop install aero-android

# Bary 三档原生 Rust 3D / CAD / 电影级路径追踪渲染引擎 (v2.5.0)
scoop install bary-lite   # < 850 KiB 无 GPU 纯 CPU 路径追踪 + STEP/SVG + 精简 MCP
scoop install bary        # 3.67 MiB DX12/Vulkan GPU 路径追踪 + ReSTIR DI + MCP
scoop install bary-pro    # GPU 路径追踪 + Intel OIDN 2.x 降噪加载器
```
