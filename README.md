# Bla version (DV-v2rayN)

### A custom fork of v2rayN with added Fragment TLS features

A GUI client for Windows, Linux and macOS. Support [Xray](https://github.com/XTLS/Xray-core) and [sing-box](https://github.com/SagerNet/sing-box).

Based on [v2rayN](https://github.com/2dust/v2rayN) by 2dust.

---

## What's New in This Fork

- **Fragment TLS Type selection** — Choose between `fragment` (TLS record fragmentation) or `noise` (UDP padding) mask types
- **Fragment Length** — Configure fragment size range in bytes (e.g., 50-100)
- **Fragment Interval** — Configure delay between fragments in ms (e.g., 10-20)
- **Fragment Packets** — Select which packets to fragment: `tlshello` or `1-1` through `1-5`
- **Fragment Max Split** — Maximum number of fragments per packet (Xray only)
- Window title changed to **"Bla version"**

---

## Installation

### Step 1: Install .NET 10.0 Runtime

This build requires the .NET 10.0 Desktop Runtime. Download and install it from:

**https://dotnet.microsoft.com/download/dotnet/10.0**

Select **Desktop Runtime** for your platform (Windows x64 recommended).

### Step 2: Download Full v2rayN Release

Download the **complete v2rayN release** (which includes Xray core, sing-box core, and all required files) from the original repo:

**https://github.com/2dust/v2rayN/releases**

Download the latest `v2rayN-windows-64.zip` (or your platform version) and extract it to a folder.

### Step 3: Replace with Bla version

Download the `v2rayN-win-x64.zip` from our release:

**https://github.com/davoodtaba-glitch/DV-v2rayN/releases**

Extract the contents and **copy all files into the folder from Step 2**, replacing the existing files. This keeps all the core files (Xray, sing-box, geo files, etc.) while upgrading the GUI with fragment TLS features.

> [!TIP]
> **Why this approach?** The official v2rayN release includes Xray core, sing-box core, GeoIP/GeoSite files, and other resources (~200MB). This repo only contains the modified GUI build (~20MB). By downloading the full release first and then overlaying this build, you get everything you need in one place.

---

## Fragment TLS Settings

Enable fragment in **Settings > Core > Enable Fragment**, then configure:

| Setting | Description | Default |
|---------|-------------|---------|
| **Fragment Type** | `fragment` for TLS record fragmentation, `noise` for UDP padding | `fragment` |
| **Fragment Packets** | Which TLS records to fragment | `tlshello` |
| **Fragment Length** | Fragment size range in bytes | `50-100` |
| **Fragment Interval** | Delay between fragments in ms | `10-20` |
| **Fragment Max Split** | Max fragments per packet (0 = unlimited) | `0` |

---

## Supported Platforms

| Platform | x64 | x86 | arm64 |
|----------|-----|-----|-------|
| Windows  | ✅  | ✅  | ✅    |
| Linux    | ✅  | -   | ✅    |
| macOS    | ✅  | -   | ✅    |

---

## Credits

- Original project: [2dust/v2rayN](https://github.com/2dust/v2rayN)
- Core: [Xray-core](https://github.com/XTLS/Xray-core) / [sing-box](https://github.com/SagerNet/sing-box)
