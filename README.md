# 🏛️ SovereignLedger (`sovereign-ledger-dist`) — Official Distribution & Verification Hub

> **Immutable BLAKE3 Merkle Mountain Range (MMR) Ledger, Zero-Knowledge Per-Field AEAD & Time-Travel Provenance Engine**  
> *Zero cloud dependencies • Memory-safe native engine • Static standalone native binary • 100% Adversarial TDD Tested*

[![Release](https://img.shields.io/badge/Release-v0.3.0-brightgreen.svg)](https://github.com/rmediatech/sovereign-ledger-dist/releases/tag/v0.3.0)
[![Sovereign Lineage: 4E428019A109578B](https://img.shields.io/badge/lineage-4E428019A109578B-00e5ff.svg)](https://rmediatech.com)
[![Downloads](https://img.shields.io/badge/Downloads-rmediatech.com%2Fdownloads-blue.svg)](https://rmediatech.com/downloads)
[![Reality Crucible](https://img.shields.io/badge/Reality%20Crucible-32%2F32%20Passed%20(100%25)-brightgreen.svg)](#)
[![Platform](https://img.shields.io/badge/Platform-Linux%20(Static%20x86_64)-blue.svg)](#)
[![Arch](https://img.shields.io/badge/Arch-x86__64%20%7C%20aarch64-blueviolet.svg)](#)
[![Provenance](https://img.shields.io/badge/Provenance-GPG%20Signed%20(SOVEREIGN--SIGN--01)-blueviolet.svg)](SOVEREIGN_RELEASE_KEY.asc)
[![Security Standard](https://img.shields.io/badge/security-AGY--RULE--SOVEREIGN-green.svg)](https://rmediatech.com)
[![License: MIT OR Apache-2.0](https://img.shields.io/badge/license-MIT%2FApache--2.0-blue.svg)](LICENSE)

<p align="center">
  <img src="assets/sovereign_ledger_emblem.svg" alt="SovereignLedger Mathematical Emblem" width="180" />
</p>

---

## 🏛️ Overview

**SovereignLedger** is an enterprise-grade, zero-cloud cryptographic immutable ledger engineered for micro-provenance event anchoring, tamper-evident audit chains, and non-repudiable system telemetry. Engineered as a high-concurrency, in-process authority ledger as a memory-safe native engine, it eliminates blockchain mining, external tokens, and cloud dependencies while delivering microsecond cryptographic guarantees.

### Core Capabilities
* **BLAKE3 Merkle Mountain Range (MMR)**: Evaluates append-only leaves into an immutable cryptographic hash chain at multi-gigabyte-per-second SIMD speeds with logarithmic inclusion proofs.
* **5W1H Micro-Provenance Envelope**: Every recorded transaction leaf captures structured contextual metadata (*Who, What, Where, Why, How, When*) with monotonic ULID keys.
* **Zero-Knowledge Field-Level AEAD**: Encrypts sensitive transaction fields (PII, session tokens, audit payloads) using authenticated ChaCha20-Poly1305 encryption.
* **Ed25519 Authority Verification**: Replaces slow public mining with deterministic asymmetric Ed25519 digital signatures.
* **Single-Schema SQLite WAL Storage**: Backed by a pristine, single-schema SQLite WAL engine rebuildable in atomic sub-second execution with zero migration spaghetti.
* **Single Standalone Static Binary**: Statically linked against static libc with zero external runtime dependencies.

---

## 📦 Binary Verification & Download

Verified standalone binaries are distributed directly through the **[RMediaTech Sovereign Binary Vault](https://rmediatech.com/downloads)**:

| Platform | Architecture | Checksum (SHA-256) | Vault Download |
| :--- | :--- | :--- | :--- |
| **Linux (Static x86_64)** | `x86_64` | `1f319c1aee00d47d62a53da439a6a7ddc3ad84b55118d6ada1d2a3993913b8d2` | [Download (5.7 MB)](https://rmediatech.com/bin/sovereign-ledger) |

### 1-Click Stream Download & Installation
```bash
# 1-Click Stream Install
curl -sSL https://rmediatech.com/install/sovereign-ledger | sh

# Or Direct Binary Download
curl -sSL https://rmediatech.com/bin/sovereign-ledger -o sovereign-ledger
chmod +x sovereign-ledger
```

### Cryptographic Provenance Verification (`SOVEREIGN-SIGN-01`)
All releases are cryptographically sealed by `RMediaTech LLC (Sovereign Release Signing Key) <support@rmediatech.com>` (Key ID: `4E428019A109578B`):

```bash
# Import Public Key
curl -sSL https://rmediatech.com/SOVEREIGN_RELEASE_KEY.asc | gpg --import

# Verify Detached OpenPGP Signature
curl -sSL https://rmediatech.com/signatures/sovereign-ledger -o sovereign-ledger.asc
gpg --verify sovereign-ledger.asc sovereign-ledger
```

---

## 🚀 Quickstart

```bash
# Append a verified deployment audit record
sovereign-ledger append --event-type "DEPLOY_GATE_PASSED" --payload '{"version":"0.2.0"}' --verify

# Audit full chain integrity from Genesis to tip
sovereign-ledger audit --full

# Generate cryptographic Merkle inclusion proof
sovereign-ledger proof --block-id 42
```

---

## 🏛️ Mythological Lineage: Ma'at (مات) & The Scales of Cosmic Truth

* **The Nilotic Balance of Truth**: In ancient Egyptian Nilotic tradition, **Ma'at** represented cosmic truth, universal balance, justice, and unshakeable mathematical order. Before entering eternity, every deed was weighed upon the golden scales of Ma'at against her sacred feather. If a single feather tipped or a single falsehood was recorded, the entire inscription crumbled.
* **Sovereign Architectural Role**: In our software fleet, **`sovereign-ledger`** serves as the immutable Merkle cryptographic audit scales. Every state mutation, API token minting, security elevation, and financial event appends to a BLAKE3 hash-chained Merkle Mountain Range (MMR). Any historical alteration, deleted row, or altered byte invalidates the linear cryptographic chain across the fleet.

---

## 🔐 Tamper-Evident Provenance & Authenticated Ingress

Every release binary is built deterministically with embedded cryptographic build provenance and dual-signed (`SHA256SUMS` + OpenPGP) so operators can verify binary authenticity before execution. Service-to-service endpoints support constant-time HMAC-authenticated ingress with anti-replay protection.
---

## 🧪 The Tri-Dimensional Reality Crucible (`SOVEREIGN-REALITY-3D-01`)

> *"A crucible is where raw metal enters the white-hot furnace to burn away every single impurity until only pure, unbreakable gold remains."*

We permanently reject superficial mocks. `sovereign-ledger` is tempered across a **Tri-Dimensional Reality Crucible**:

1. **Dimension 1: The Golden Path & High-Throughput Conformance**:
   - Multi-gigabyte-per-second BLAKE3 SIMD hash chaining with sub-millisecond atomic append-only leaf commits.
   - Clean, zero-allocation log query projections with structured 5W1H provenance metadata.
2. **Dimension 2: The Adversarial Red Crucible (Tamper Invalidation)**:
   - Evaluated against adversarial tampering batteries: bit-flip corruption of historical leaves, forged Ed25519 signatures, out-of-order replay attacks, and raw payload injections.
   - Any single altered historical byte instantly breaks the root Merkle hash.
3. **Dimension 3: Ambient Environmental Chaos & Storage Physics**:
   - Resilient against dirty power cuts and SIGKILL aborts via SQLite WAL atomic commits and zero-deadlock concurrency.

```bash
# Verify cryptographic release provenance
$ gpg --verify SHA256SUMS.asc SHA256SUMS && sha256sum -c SHA256SUMS --ignore-missing

# Verify detached OpenPGP signature
$ gpg --verify sovereign-ledger.asc sovereign-ledger
```

---

## 🛡️ License & Provenance

Dual-licensed under MIT OR Apache-2.0. Cryptographically sealed by RMediaTech LLC (`4E428019A109578B`).
