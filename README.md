# 🏛️ SovereignLedger (`sovereign-ledger-dist`) — Official Distribution & Verification Hub

> **Immutable BLAKE3 Merkle Mountain Range (MMR) Ledger, Zero-Knowledge Per-Field AEAD & Time-Travel Provenance Engine**  
> *Zero cloud dependencies • Pure safe Rust • Musl static standalone binary • 100% Adversarial TDD Tested*

[![Release](https://img.shields.io/badge/Release-v0.2.0-brightgreen.svg)](https://github.com/rmediatech/sovereign-ledger-dist/releases/tag/v0.2.0)
[![Downloads](https://img.shields.io/badge/Downloads-rmediatech.com%2Fdownloads-blue.svg)](https://rmediatech.com/downloads)
[![TDD Tests](https://img.shields.io/badge/TDD%20Tests-32%2F32%20Passed%20(100%25)-brightgreen.svg)](#)
[![Platform](https://img.shields.io/badge/Platform-Linux%20(Musl%20Static)-blue.svg)](#)
[![Arch](https://img.shields.io/badge/Arch-x86__64%20%7C%20aarch64-blueviolet.svg)](#)
[![Provenance](https://img.shields.io/badge/Provenance-GPG%20Signed%20(SOVEREIGN--SIGN--01)-blueviolet.svg)](SOVEREIGN_RELEASE_KEY.asc)
[![Security Standard](https://img.shields.io/badge/security-AGY--RULE--SOVEREIGN-green.svg)](https://rmediatech.com)
[![License: MIT OR Apache-2.0](https://img.shields.io/badge/license-MIT%2FApache--2.0-blue.svg)](LICENSE)

<p align="center">
  <img src="assets/sovereign_ledger_emblem.svg" alt="SovereignLedger Mathematical Emblem" width="180" />
</p>

---

## 🏛️ Overview

**SovereignLedger** is an enterprise-grade, zero-cloud cryptographic immutable ledger engineered for micro-provenance event anchoring, tamper-evident audit chains, and non-repudiable system telemetry. Engineered as a high-concurrency, in-process authority ledger in safe Rust, it eliminates blockchain mining, external tokens, and cloud dependencies while delivering microsecond cryptographic guarantees.

### Core Capabilities
* **BLAKE3 Merkle Mountain Range (MMR)**: Evaluates append-only leaves into an immutable cryptographic hash chain at multi-gigabyte-per-second SIMD speeds with logarithmic inclusion proofs.
* **5W1H Micro-Provenance Envelope**: Every recorded transaction leaf captures structured contextual metadata (*Who, What, Where, Why, How, When*) with monotonic ULID keys.
* **Zero-Knowledge Field-Level AEAD**: Encrypts sensitive transaction fields (PII, session tokens, audit payloads) using authenticated ChaCha20-Poly1305 encryption.
* **Ed25519 Authority Verification**: Replaces slow public mining with deterministic asymmetric Ed25519 digital signatures.
* **Single-Schema SQLite WAL Storage**: Backed by a pristine, single-schema SQLite WAL engine rebuildable in atomic sub-second execution with zero migration spaghetti.
* **Single Standalone Static Binary**: Statically linked against Musl libc with zero external runtime dependencies.

---

## 📦 Binary Verification & Download

Verified standalone binaries are distributed directly through the **[RMediaTech Sovereign Binary Vault](https://rmediatech.com/downloads)**:

| Platform | Architecture | Checksum (SHA-256) | Vault Download |
| :--- | :--- | :--- | :--- |
| **Linux (Static Musl)** | `x86_64` | `5c3c9da934be7151c32109f6b8589807986a13e55524a3d18b9094cf462cf379` | [Download (6.9 MB)](https://rmediatech.com/bin/sovereign-ledger) |

### 1-Click Stream Download & Installation
```bash
# 1-Click Stream Install
curl -sSL https://rmediatech.com/install/sovereign-ledger | sh

# Or Direct Binary Download
curl -sSL https://rmediatech.com/bin/sovereign-ledger -o sovereign-ledger
chmod +x sovereign-ledger
```

### Cryptographic Provenance Verification (`SOVEREIGN-SIGN-01`)
All releases are cryptographically sealed by `Rick Walker (Sovereign Release Signing Key) <rick@rmediatech.com>` (Key ID: `4E428019A109578B`):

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

## 🛡️ License & Provenance

Dual-licensed under MIT OR Apache-2.0. Cryptographically sealed by Rick Walker (`4E428019A109578B`).
