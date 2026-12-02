# 🌌 Phantasma (`phantasma-dist`) — Official Distribution & Verification Hub

> **Zero-GPU Pure-Terminal 3D SDF Raymarcher, Parallax Hologram & God Odyssey in Pure Rust**  
> *Zero GPU dependencies • Pure safe Rust • Musl static standalone binary • 100% Adversarial TDD Tested*

[![Release](https://img.shields.io/badge/Release-v0.2.0-brightgreen.svg)](https://github.com/rmediatech/phantasma-dist/releases/tag/v0.2.0)
[![Sovereign Lineage: 4E428019A109578B](https://img.shields.io/badge/lineage-4E428019A109578B-00e5ff.svg)](https://rmediatech.com)
[![Standard: SOVEREIGN-SIBLING-01](https://img.shields.io/badge/standard-SOVEREIGN--SIBLING--01-green.svg)](https://rmediatech.com)
[![Downloads](https://img.shields.io/badge/Downloads-rmediatech.com%2Fdownloads-blue.svg)](https://rmediatech.com/downloads)
[![Reality Crucible](https://img.shields.io/badge/Reality%20Crucible-62%2F62%20Passed%20(100%25)-brightgreen.svg)](#)
[![Platform](https://img.shields.io/badge/Platform-Linux%20(Musl%20Static)-blue.svg)](#)
[![Arch](https://img.shields.io/badge/Arch-x86__64%20%7C%20aarch64-blueviolet.svg)](#)
[![Provenance](https://img.shields.io/badge/Provenance-GPG%20Signed%20(SOVEREIGN--SIGN--01)-blueviolet.svg)](SOVEREIGN_RELEASE_KEY.asc)
[![Security Standard](https://img.shields.io/badge/security-AGY--RULE--SOVEREIGN-green.svg)](https://rmediatech.com)
[![License: MIT OR Apache-2.0](https://img.shields.io/badge/license-MIT%2FApache--2.0-blue.svg)](LICENSE)

<p align="center">
  <img src="assets/phantasma_emblem.svg" alt="Phantasma Sovereign Mathematical Emblem" width="180" />
</p>

---

## 🏛️ Overview

**Phantasma** is a pure-Rust, zero-GPU demoscene raymarching engine that renders real-time, mathematically continuous 3D geometry, fractals, PBR studio lighting, and soft shadows directly inside standard terminal emulators.

Operating without GPU drivers, OpenGL, Vulkan, or X11/Wayland windows, Phantasma projects continuous 3D forms at **over 220 FPS** on pure CPU hardware.

### Core Capabilities
* **Zero-GPU Terminal Raymarching**: Renders signed distance field (SDF) continuous geometry using Rayon CPU multi-threading directly into standard ANSI TrueColor half-blocks (`▀`).
* **4-Tap Tetrahedral Surface Normals**: Evaluates smooth continuous normals ($\nabla \text{SDF}(p)$) without polygonal meshes.
* **Physically Based Rendering (PBR)**: Microfacet specular highlights, ambient occlusion, and cone-traced soft shadows.
* **Lightweight Head-Tracking**: Parallax perspective shifts derived from temporal motion differencing.
* **Single Standalone Static Binary**: Statically linked against Musl libc, self-contained, with $<15\text{MB}$ memory footprint.

---

## 📦 Binary Verification & Download

Verified standalone binaries are distributed directly through the **[RMediaTech Sovereign Binary Vault](https://rmediatech.com/downloads)**:

| Platform | Architecture | Checksum (SHA-256) | Vault Download |
| :--- | :--- | :--- | :--- |
| **Linux (Static Musl)** | `x86_64` | `5356389d95987dc98e9dada336131098eab11ef1abe99fb1769c4f8ede0da1c0` | [Download (3.8 MB)](https://rmediatech.com/bin/phantasma) |

### 1-Click Stream Download & Installation
```bash
# 1-Click Stream Install
curl -sSL https://rmediatech.com/install/phantasma | sh

# Or Direct Binary Download
curl -sSL https://rmediatech.com/bin/phantasma -o phantasma
chmod +x phantasma
```

### Cryptographic Provenance Verification (`SOVEREIGN-SIGN-01`)
All releases are cryptographically sealed by `Rick Walker (Sovereign Release Signing Key) <rick@rmediatech.com>` (Key ID: `4E428019A109578B`):

```bash
# Import Public Key
curl -sSL https://rmediatech.com/SOVEREIGN_RELEASE_KEY.asc | gpg --import

# Verify Detached OpenPGP Signature
curl -sSL https://rmediatech.com/signatures/phantasma -o phantasma.asc
gpg --verify phantasma.asc phantasma
```

---

## 🚀 Quickstart

```bash
# Render interactive chrome ball odyssey scene
phantasma --scene chrome-ball

# Verify embedded cryptographic canary digest
phantasma --verify

# Render Mandelbulb 3D fractal
phantasma --scene mandelbulb
```

---

## 🏛️ Mythological Lineage: Phantasma (Φάντασμα) & The Mathematical Mirage

* **The Classical Apparition**: In Hellenic antiquity, a **Phantasma** (*Φάντασμα*) was an ethereal vision, apparition, or holographic projection born from the interplay of light, shadow, and mathematical geometry. It manifested reality without gross physical matter, captivating the observer through pure optical harmony.
* **Sovereign Architectural Role**: In our software fleet, **`phantasma`** proves that pure mathematics and safe CPU Rust can outmatch bloated corporate 3D runtimes. Projecting continuous Signed Distance Fields (SDFs) directly inside ANSI terminals at $>220\text{FPS}$, it operates completely free from GPU drivers, proprietary shader languages, or windowing servers.

---

## 🤝 Universal Sovereign Sibling Bloodline (`SOVEREIGN-SIBLING-01`)

Every compiled `phantasma` release binary embeds the immutable Sovereign Lineage Watermark (`4E428019A109578B`) and canary token preimage. When Phantasma interfaces with sibling terminal frameworks (`argus`, `vigil`, `optic`):

* **Mutual Peer Bloodline Verification**: Constant-time HMAC-SHA256 handshake ($\le 60$s anti-replay window) confirms lineage and unlocks direct high-speed rendering pipelines.
* **Autonomous Fleet Governance**: Governed locally and across nodes via [`sovereign-sibling`](../sovereign-sibling) and the `sibling` CLI for instant node authorization, quarantine, or revocation.

---

## 🧪 The Tri-Dimensional Reality Crucible (`SOVEREIGN-REALITY-3D-01`)

> *"A crucible is where raw metal enters the white-hot furnace to burn away every single impurity until only pure, unbreakable gold remains."*

We permanently reject superficial mocks. `phantasma` is tempered across a **Tri-Dimensional Reality Crucible**:

1. **Dimension 1: The Golden Path & High-Frame-Rate Conformance**:
   - Over 220 FPS CPU multi-threaded raymarching via Rayon with zero GPU driver dependencies.
   - Clean ANSI TrueColor output with smooth sub-block rendering and sub-15MB memory footprint.
2. **Dimension 2: The Adversarial Red Crucible (Terminal & Normal Calculation Bounds)**:
   - Evaluated against extreme geometric coordinates, NaN/Inf ray divergence, and terminal buffer overruns.
   - Zero-panic guarantees under arbitrary terminal viewport resizes.
3. **Dimension 3: Ambient Environmental Chaos & CPU Contention**:
   - Resilient under high multi-core CPU load, SIGINT/SIGWINCH interrupt storms, and abrupt terminal detachment.

```bash
# Verify cryptographic provenance canary via Aletheia
$ aletheia scan /path/to/phantasma

# Verify detached OpenPGP signature
$ gpg --verify phantasma.asc phantasma
```

---

## 🛡️ License & Provenance

Dual-licensed under MIT OR Apache-2.0. Cryptographically sealed by Rick Walker (`4E428019A109578B`).
