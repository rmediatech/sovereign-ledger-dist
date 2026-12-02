# 🏛️ SovereignLedger Engineer-to-Engineer Changelog (`SOVEREIGN-CHANGELOG-E2E-01`)

All notable architectural changes to `sovereign-ledger` are documented in this file from engineers to engineers.

## [0.3.0] - 2026-12-02

### Added & Re-Engineered (`SOVEREIGN-CHANGELOG-E2E-01`)
- **Unified `sovereign-telemetry` SST Integration**:
  - Wired unified `sovereign-telemetry` SST engine into `sovereign-ledger` MMR anchoring and audit endpoints.
  - Published fresh stripped static Musl `x86_64` binary dual-signed under `4E428019A109578B`.

## [0.2.0] - 2026-11-07

### Added & Re-Engineered (Ground-Floor v0.2.0 Upgrade)
- **`[Crypto/MMR]` Append-Only BLAKE3 Merkle Mountain Range (`crates/ledger-crypto/src/mmr.rs`)**:
  - *Root Cause Dissection*: Linear hash chains ($B_n \to B_{n-1}$) require $O(N)$ full-chain scans to prove that historical block $k$ belongs to tip $N$, creating verification bottlenecks as audit logs scale into millions of events.
  - *Architectural & Mathematical Resolution*: Engineered `MerkleMountainRange` decomposing $N$ historical blocks into $\text{popcnt}(N)$ perfect binary sub-trees ("mountains") and bagging their peaks right-to-left (`bag_peaks`) into a canonical 256-bit `mmr_root`. `MmrProof::verify` enforces strict bit-decomposition invariants on `total_leaves` and `leaf_index` to prove historical inclusion in $O(\log N)$ time without database reads.
  - *Empirical Verification*: Verified across chain lengths $N \in [1, 37]$ and 5 adversarial tamper classes in `tests/adversarial_mmr_cipher_timetravel_tests.rs` (`test_mmr_exhaustive_multi_mountain_proofs_and_adversarial_tampering`).
- **`[Crypto/AEAD]` Zero-Knowledge Per-Field Encryption & Blind Commitments (`crates/ledger-crypto/src/field_cipher.rs`)**:
  - *Root Cause Dissection*: Storing sensitive operator identities (`who`), network coordinates (`where_location`), and JSON payloads in plaintext exposes confidential telemetry to anyone inspecting the ledger, while encrypting the entire block prevents external auditors from verifying Merkle roots.
  - *Architectural & Mathematical Resolution*: Implemented domain-separated BLAKE3-XOF stream encryption with constant-time verified keyed-BLAKE3 MAC tags (`ENCv1:<nonce>:<ct>:<tag>:<commit>`) bound to Associated Authenticated Data (`event_type:subsystem:<field_name>`). Embedded a zero-knowledge blind commitment (`FieldDisclosureProof`) enabling selective single-field disclosure to auditors without exposing the 256-bit `FieldCipherKey`.
  - *Empirical Verification*: Verified against field-slot transplantation, AAD context spoofing, bit-flips, and forged disclosures in `test_adversarial_per_field_aead_aad_transplantation_and_selective_disclosure`.
- **`[State/Time-Travel]` Point-in-Time Historical Query Engine (`crates/ledger-storage/src/time_travel.rs`)**:
  - *Root Cause Dissection*: Incident forensics requires reconstructing the exact state of the ledger, subsystem event counts, and MMR root as of a specific nanosecond timestamp $T$ or block height $H$.
  - *Architectural & Mathematical Resolution*: Implemented `LedgerDbPool::time_travel_query` supporting `TimeTravelHorizon::AtHeight(H)` and `AtTimestampNs(T)`, returning a `TimeTravelSnapshot` with reconstructed `mmr_root_at_horizon` and verified `tip_inclusion_proof`, alongside `sanitize_audit_field` to strip ANSI CSI/OSC sequences and neutralize spreadsheet formula injection (`=`, `+`, `-`, `@`).
  - *Empirical Verification*: Verified in `test_time_travel_point_in_time_reconstruction_and_sanitization` and `test_server_mmr_prove_and_time_travel_endpoints_with_encrypted_fields`.
