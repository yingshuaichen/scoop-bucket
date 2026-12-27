# AeroTest Windows Scoop Bucket

Official Windows Scoop bucket for **AeroTest** and the **Aero Open-Source Mobile Control Engines** (`aero-ios`, `aero-harmony`, `aero-android`).

[**`简体中文`**](./README.zh-CN.md)

## Install

```powershell
scoop bucket add aerotest https://github.com/yingshuaichen/scoop-bucket

# Full 3-platform Studio
scoop install aerotest

# Standalone Open-Source Engines
scoop install aero-ios
scoop install aero-harmony
scoop install aero-android

# Bary 3-Tier Rust 3D / CAD / Cinema Path-Tracing Engine (v2.5.0)
scoop install bary-lite   # Sub-850 KiB zero-GPU CPU path tracer + STEP/SVG + Slim MCP
scoop install bary        # 3.67 MiB DX12/Vulkan GPU path tracer + ReSTIR DI + MCP
scoop install bary-pro    # GPU path tracer + Intel OIDN 2.x loader
```
