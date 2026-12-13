# BitPatch for IGI-2: Covert Strike

[![Version](https://img.shields.io/badge/Release-v1.0%20Latest-brightgreen.svg)](https://github.com/Zaidi-45/BitPatch/releases/latest)
[![License: Proprietary](https://img.shields.io/badge/License-Proprietary%20Freeware-red.svg)](LICENSE.md)

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=40&pause=1800&color=6090EE&center=true&vCenter=true&width=600&height=60&lines=BITMASTERS%E2%84%A2;BACK+TO+NOSTALGIA" alt="Bitmasters Motto" />
</p>

**BitPatch** is the premier, GOG-compliant multiplayer patch and engine wrapper for *Project I.G.I.-2: Covert Strike*. BitPatch safely hooks into the game engine via a local `wsock32.dll` to restore multiplayer functionality and provides essential stability, security, and anti-cheat fixes for modern 64-bit operating systems (Windows 10 & Windows 11).

> [!IMPORTANT]
> **Master Server Notice (OpenSpy Shutdown)**
>
> OpenSpy permanently shut down its public master servers in December 2026. As a result, the in-game **Internet server list** in `v1.0` will currently appear empty.
>
> - **Still Working:** Direct IP connections, LAN play, and all BitPatch anti-cheat, anti-crash, and modern OS fixes remain fully functional.
> - **Status:** In-game server browsing will be fixed in an upcoming BitPatch update as soon as we migrate to a verified, stable master server.

---

## 📥 Download & Installation

[![Download BitPatch](https://img.shields.io/badge/Download-BitPatch%20v1.0%20(.zip)-007bff?style=for-the-badge&logo=github)](https://github.com/Zaidi-45/BitPatch/releases/latest)

1. Download **`BitPatch-v1.0.zip`** from the official [Releases Tab](https://github.com/Zaidi-45/BitPatch/releases/latest).
2. Extract all contents of the `.zip` archive directly into your main IGI-2 game folder (where `igi2.exe` is located).
3. Allow Windows to overwrite existing files when prompted.
4. Launch `igi2.exe` normally and navigate to **Multiplayer** (use **Direct IP** to join active servers until the master server update is released).

### ⚠️ Antivirus & False-Positive Notice

Because BitPatch uses DLL proxying (`wsock32.dll`) to intercept multiplayer sockets and deploys low-level x86 memory hooks to patch 20-year-old engine crashes, **antivirus engines flag it as a heuristic false positive** (often labeled generically as `HackTool`, `Gen:Variant.Yogi`, or `Malware.AI`).

<details>
<summary><b>Why does my antivirus flag BitPatch? (Click to expand)</b></summary>

- **DLL Proxying / Sideloading:** BitPatch restores multiplayer without modifying original game files on disk. It loads alongside `igi2.exe` via Windows dynamic link library proxying (`wsock32.dll`). Security suites flag unknown custom DLL proxies by default.
- **Engine Memory Patching:** To fix game-breaking memory corruptions (such as `0xCDCDCDCD` heap crashes, buffer overflows, and FPU stack faults), BitPatch allocates safe memory caves (`PAGE_EXECUTE_READWRITE`) and hooks game instructions in RAM.
- **Legacy Trainer Heuristics:** The `Yogi` detection tag used by several scanners is a 20-year-old signature for *I.G.I.-2* memory trainers. Because BitPatch hooks the exact same game addresses to *block* cheats and trainers, heuristic scanners mistake the mitigation for the exploit.
- **No Code-Signing Certificate:** BitPatch is a non-commercial, community-led freeware modification. Commercial Authenticode certificates cost hundreds of dollars annually, meaning new binary hashes must establish cloud reputation over time.

**How to run BitPatch cleanly:**
1. Check the official SHA-256 hash in our GitHub Release notes.
2. If your browser or Windows Defender blocks the download, add an exclusion for the IGI-2 directory or select **Keep / Allow on device**.
3. For questions or manual binary auditing, open a ticket in the [Issues Tab](https://github.com/Zaidi-45/BitPatch/issues).
</details>

---

## 🎮 Core Features

### 🛡️ Anti-Cheat & Security
- **Exploit Blocking:** Patches known trainer exploits including Invisible Mode, Fast Lockpick, Super Jump, Rapid Fire, Infinite Ammo, and Deviance.
- **Thermal Hack Prevention:** Completely eliminates modified thermal wallhacks.
- **Server Exploit Protection:** Mitigates Luigi Auriemma vulnerabilities (gshboom, format string attacks, fake player floods).

### ⚙️ Anti-Crash & Stability
- **Weapon Limit Fix:** Resolves weapon limits across all maps using an internal FIFO queue architecture ([Watch Demo Video](https://www.youtube.com/watch?v=FFVoCPwVJgg)).
- **Desynchronization Fixes:** Patches death animation desyncs, null pointer reads, and ghost entity cascading crashes.
- **Server Stability:** Fixes floating-point triggers and Z-coordinate limits that crash dedicated servers.

### 🎯 Gameplay & Client Enhancements
- **Modern OS Compatibility:** Pre-configured with dgVoodoo 2 wrappers to eliminate DirectDraw resolution crashes and visual artifacts on Windows 10/11.
- **Submerged Firing:** Unlocks the ability to fire weapons while submerged in water.
- **Free-Camera / Third-Person:** Toggleable in-game via `Left Alt + Right Alt`.
- **Beta Voice Lines:** Dedicated radio keybindings mapped to `Alt + T` and `Alt + I`.
- **UI Restoration:** Restores the original animated menu system from *Project I.G.I.*

> 📋 **Looking for complete patch notes?** View the full version-by-version technical changelog in the [Releases Tab](https://github.com/Zaidi-45/BitPatch/releases).

---

## 🎬 In-Game Features & Previews

<div align="center">
  <h3>Classic IGI-1 Animated Menu Restoration</h3>
  <p><i>BitPatch natively restores the iconic Project I.G.I. animated interface inside IGI-2: Covert Strike.</i></p>
  <br/>
  <img src="https://github.com/user-attachments/assets/f56f50b4-6aae-49a3-81ed-2d643a7fe31b" alt="IGI-1 Animated Menu Restoration" width="580" style="max-width: 100%; border-radius: 8px;" />
</div>

<br />

<div align="center">
  <h3>Free-Camera & Third-Person Perspective</h3>
  <p><i>Inspect custom maps, capture cinematic angles, and navigate freely in real time.</i></p>
  <p><b>Toggle Keybind:</b> <code>Left Alt</code> + <code>Right Alt</code></p>
  <br/>
  <img src="https://github.com/user-attachments/assets/3c5b8e10-df04-43cd-b580-176e008c13c4" alt="BitPatch Free-Cam Mode" width="580" style="max-width: 100%; border-radius: 8px;" />
</div>

<br />

<div align="center">
  <h3>Technical Demonstration: Weapon Limit Fixed</h3>
  <p><i>Showcasing the internal FIFO queue preventing crashes during intensive multiplayer firefights.</i></p>
  <br/>
  <a href="https://www.youtube.com/watch?v=FFVoCPwVJgg">
    <img src="https://github.com/user-attachments/assets/cbaae221-06fd-4306-8cef-06156c5ba3f2" alt="Dev Diaries [1]: Weapon Limit Fixed!" width="580" style="max-width: 100%; border-radius: 8px;" />
  </a>
  <br/><br/>
  <p>
    <a href="https://www.youtube.com/watch?v=FFVoCPwVJgg">
      <img src="https://img.shields.io/badge/Watch_on_YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube" />
    </a>
  </p>
</div>

---

## 🔒 Exploit Mitigations in Action

<div align="center">
  <p><i>Strict server-side validation: local memory tampering and trainer injections are actively dropped by the host.</i></p>
</div>

<br />

<div align="center">
  <h4>Invisible Mode Exploitation <code>BLOCKED</code></h4>
  <p>Neutralizes memory exploits where clients spoof spectator states to kill opponents without being seen.</p>
  <img src="https://github.com/user-attachments/assets/2559b48f-fe04-4b0f-b7e0-ed568dd11dfe" alt="Invisible Mode Exploit" width="600" style="max-width: 100%; border-radius: 6px;" />
</div>

<br />

<div align="center">
  <h4>Thermal Vision Wallhacks <code>BLOCKED</code></h4>
  <p>Eliminates modified optics routines that force thermal shaders through geometry, buildings, and terrain.</p>
  <img src="https://github.com/user-attachments/assets/58d99c42-4992-4f54-8718-77654d9ef41e" alt="Thermal Wallhack" width="600" style="max-width: 100%; border-radius: 6px;" />
</div>

<br />

<div align="center">
  <h4>Super Jump & Physics Manipulation <code>BLOCKED</code></h4>
  <p>Clamps airborne velocity and enforces Z-axis limits to prevent out-of-bounds map traversal.</p>
  <img src="https://github.com/user-attachments/assets/058e9fef-264a-4eda-b06d-a0bc13d6adde" alt="Super Jump Hack" width="600" style="max-width: 100%; border-radius: 6px;" />
</div>

---

## 🛒 Required Game Version
This patch is fully compatible and heavily optimized for the official [GOG.com release of I.G.I. 2: Covert Strike](https://www.gog.com/en/game/i_g_i_2_covert_strike). We recommend a clean, unmodified installation to avoid third-party script conflicts.

---

## ⚖️ License & Legal

BitPatch binaries and configurations are proprietary freeware distributed under the terms of the [BitPatch End User License Agreement (EULA)](LICENSE.md).

> **Note on Source Code:** BitPatch is closed source to protect the integrity of the anti-cheat verification routines and maintain fair multiplayer server environments.

**Legal Disclaimer:** Project I.G.I.-2: Covert Strike is the registered trademark of its respective copyright holders. BitPatch is an independent community restoration project and is not affiliated with, sponsored by, or endorsed by Innerloop Studios, Codemasters, or GOG. This repository contains no base game executable binaries or proprietary level packages.

**Attribution & Usage Policy:** You are free to utilize and reference this patch for community servers and modding initiatives. However, you **MUST** provide clear, visible credit to **Team Bitmasters** and include a direct link back to this GitHub repository. Decompiling, reverse engineering, bypassing anti-cheat modules, or re-uploading modified binaries under another name is strictly prohibited.

---
*Developed and maintained by Team Bitmasters (2012–2026).*

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:111827,100:6090EE&height=160&section=footer&text=TEAM%20BITMASTERS&fontSize=38&fontColor=ffffff&fontAlignY=65" width="100%" alt="Team Bitmasters Footer" />
</p>
