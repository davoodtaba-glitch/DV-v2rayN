# v2rayN Fragment TLS — Anti-Censorship Proxy Client with Xray & sing-box

### v2rayN with built-in TLS Fragment / Noise — Bypass DPI, Deep Packet Inspection & Internet Censorship

**v2rayN Fragment** is a custom build of the popular [v2rayN](https://github.com/2dust/v2rayN) proxy client with **built-in TLS record fragmentation** and **UDP noise padding** — essential features for bypassing Deep Packet Inspection (DPI), firewalls, and internet censorship.

Supports [Xray-core](https://github.com/XTLS/Xray-core), [sing-box](https://github.com/SagerNet/sing-box), and other cores. Works on Windows, Linux, and macOS.

---

## Why v2rayN Fragment?

Standard v2rayN does not include easy-to-use fragment TLS settings. This fork adds:

- **TLS Record Fragmentation** — Split TLS ClientHello packets into smaller fragments to bypass DPI systems that inspect packet size
- **UDP Noise Padding** — Add random noise to UDP traffic to disguise protocol signatures
- **Configurable Fragment Length & Interval** — Fine-tune fragment size (bytes) and delay (ms) for optimal censorship bypass
- **Fragment Packets Selection** — Choose which TCP packets to fragment: `tlshello`, `1-1` through `1-5`
- **Fragment Max Split** — Control maximum fragments per packet (Xray only)

### Who needs this?

- Users in countries with internet censorship (Iran, China, Russia, etc.)
- Anyone behind corporate or ISP firewalls that block VPN/proxy traffic
- Users whose v2rayN connections are being detected and blocked by DPI
- Anyone looking for a reliable anti-censorship proxy solution

---

## Installation Guide

### Step 1: Install .NET 10.0 Desktop Runtime (Required)

This build requires the **.NET 10.0 Desktop Runtime**. Download and install it from:

**https://dotnet.microsoft.com/download/dotnet/10.0**

Select **Desktop Runtime** for your platform (Windows x64 recommended).

### Step 2: Download Full v2rayN Release (With Cores)

Download the **complete official v2rayN release** which includes Xray core, sing-box core, GeoIP/GeoSite databases, and all required files:

**https://github.com/2dust/v2rayN/releases**

Download the latest `v2rayN-windows-64.zip` (or your platform version) and extract it to any folder.

> This step is important — the official release contains all the core binaries (Xray, sing-box), geo data files, and other resources you need.

### Step 3: Override This Fragment Build

Download `v2rayN-win-x64.zip` from this release:

**https://github.com/davoodtaba-glitch/DV-v2rayN/releases**

Extract the contents and **copy all files into the folder from Step 2**, replacing the existing files. This keeps all core files while upgrading the GUI with fragment TLS features.

> [!TIP]
> **Recommended approach:** Download the full v2rayN release first (includes all cores and geo files), then override this build on top. You get the complete experience with added fragment TLS support.

---

## How to Use Fragment TLS

1. Open v2rayN, go to **Settings > Core**
2. Enable **Fragment**
3. Click the settings icon next to Fragment to configure:

| Setting | Description | Default |
|---------|-------------|---------|
| **Fragment Type** | `fragment` (TLS record fragmentation) or `noise` (UDP padding) | `fragment` |
| **Fragment Packets** | Which TLS records to fragment | `tlshello` |
| **Fragment Length** | Fragment size range in bytes (e.g., `50-100`) | `50-100` |
| **Fragment Interval** | Delay between fragments in ms (e.g., `10-20`) | `10-20` |
| **Fragment Max Split** | Max fragments per packet (0 = unlimited) | `0` |

### Tips for Bypassing DPI

- Start with default settings (`fragment`, `tlshello`, `50-100`, `10-20`)
- If connections are still blocked, try `1-3` or `1-5` for Fragment Packets
- Reduce Fragment Length to `10-50` for stricter DPI environments
- Use `noise` type for UDP-heavy traffic or when fragment alone is not enough

---

## Related Projects

| Project | Description |
|---------|-------------|
| [v2rayN](https://github.com/2dust/v2rayN) | Original v2rayN proxy client |
| [Xray-core](https://github.com/XTLS/Xray-core) | Xray proxy core with VLESS, Trojan, Shadowsocks support |
| [sing-box](https://github.com/SagerNet/sing-box) | Universal proxy platform |
| [v2rayNG](https://github.com/2dust/v2rayNG) | Android version of v2ray |

---

## Supported Platforms

| Platform | x64 | x86 | arm64 |
|----------|-----|-----|-------|
| Windows  | ✅  | ✅  | ✅    |
| Linux    | ✅  | -   | ✅    |
| macOS    | ✅  | -   | ✅    |

---

## Keywords

v2rayN, v2rayN fragment, v2ray fragment TLS, Xray fragment, TLS record fragmentation, bypass DPI, deep packet inspection bypass, anti-censorship, internet freedom, proxy client, VPN alternative, GFW bypass, Iran internet, China firewall, Russia internet censorship, TLS fingerprint, traffic obfuscation, anti-blocking, free internet access, VLESS, Trojan, Shadowsocks, sing-box, Xray-core, v2ray client, proxy with fragment, fragment noise, UDP padding, internet censorship bypass tool

---

## Credits

- Original project: [2dust/v2rayN](https://github.com/2dust/v2rayN)
- Core: [Xray-core](https://github.com/XTLS/Xray-core) / [sing-box](https://github.com/SagerNet/sing-box)
