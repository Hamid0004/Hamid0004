# Hamid Iqbal

**ZK Cryptography Engineer · Rust Systems · Blockchain Security**

[![GitHub](https://img.shields.io/badge/GitHub-Hamid0004-181717?style=flat-square&logo=github)](https://github.com/Hamid0004)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Hamid%20Iqbal-0A66C2?style=flat-square&logo=linkedin)](https://linkedin.com/in/hamid-iqbal-00223a233)
[![Email](https://img.shields.io/badge/Email-Contact-D14836?style=flat-square&logo=gmail)](mailto:hamidiqbal0004@gmail.com)

> **Building privacy-preserving systems where cryptography meets real-world software engineering.**

I am a Computer Science engineer focused on **Zero-Knowledge Proofs**, **Rust systems programming**, **cryptographic engineering**, and **blockchain security**.

My work is primarily centered around turning cryptographic research into practical systems — with an emphasis on **security**, **performance**, **privacy**, and **verifiability**.

---

## 👤 whoami

```
┌──────────────────────────────────────────────────────────┐
│                                                          │
│  Hamid Iqbal                                             │
│                                                          │
│  Focus      Zero-Knowledge Cryptography                  │
│             Rust Systems                                  │
│             Blockchain Security                           │
│             Privacy-Preserving Identity                   │
│                                                          │
│  Building   ZKAuth                                       │
│  Contributing  Flux · arkworks · RISC Zero               │
│  Research   ZK-based Mobile Identity                     │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

---

## 01 — Featured Work

### ZKAuth
**Zero-Knowledge Identity System for Android**

![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Plonky2](https://img.shields.io/badge/Plonky2-ZK-111111?style=flat-square)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin)

A privacy-preserving identity system designed to demonstrate how Zero-Knowledge Proofs can be deployed on real mobile hardware.

```
                 ┌──────────────────┐
                 │   Identity Data  │
                 └────────┬─────────┘
                          │
                    NFC / Credentials
                          │
                          ▼
                 ┌──────────────────┐
                 │   Rust ZK Engine │
                 │     Plonky2      │
                 └────────┬─────────┘
                          │
                     JNI / NDK
                          │
                          ▼
                 ┌──────────────────┐
                 │ Android Client   │
                 │ Kotlin / Compose │
                 └────────┬─────────┘
                          │
                    ZK Proof
                          │
                          ▼
                 ┌──────────────────┐
                 │    Verifier      │
                 └──────────────────┘
```

**Engineering Highlights:**
- ⚡ 39 ms proof generation
- ⚡ 8 ms proof verification
- 🔐 Rust-based ZK proof engine with Plonky2
- 📱 NFC ePassport integration (ICAO 9303 / BAC)
- 🔑 Poseidon hashing, Merkle trees, selective disclosure
- 🛡️ Anti-replay protection & Android KeyStore binding
- ⏱️ Constant-time operations & secret zeroization
- 🏗️ STRIDE threat modelling & JNI/NDK integration
- 🔄 GitHub Actions CI/CD with aarch64 cross-compilation

**Repository:** [github.com/Hamid0004/zkp-identity](https://github.com/Hamid0004/zkp-identity)

---

## 02 — Open Source Contributions

I contribute to projects working on program verification, cryptography, and zero-knowledge systems.

### Flux — Rust Refinement Types
**Merged Contribution**

Diagnosed and fixed a refinement-type checking issue involving pointer casts where verification metadata could be lost.

- Root-cause analysis & implementation
- Regression tests & full test-suite verification
- Maintainer review & merge

→ [PR #1704](https://github.com/flux-rs/flux/pull/1704)

### arkworks-rs / spongefish
**Merged Contribution**

Authored security-focused documentation around:
- Canonicalization attacks
- Fiat-Shamir transcript integrity
- Simulation extractability

→ [PR #169](https://github.com/arkworks-rs/spongefish/pull/169)

### RISC Zero
**Contribution Under Review**

Modernized deprecated `assert_cmd` usage across the test suite to align with the current Cargo API.

→ [PR #3769](https://github.com/risc0/risc0/pull/3769)

---

## 03 — Research

### ZKAuth: Privacy-Preserving Mobile Identity Verification Using Zero-Knowledge Proofs

Research focused on the practical deployment of ZK identity verification on mobile devices.

**Research Areas:**
```
Zero-Knowledge Proofs
        │
        ├── Mobile Proof Generation
        ├── Offline Verification
        ├── ePassport Integration
        ├── Privacy-Preserving Identity
        ├── Threat Modelling
        ├── Performance Benchmarking
        └── Cryptographic Security
```

**Status:** IEEE manuscript under revision for resubmission.

---

## 04 — Technical Stack

### Cryptography / ZK
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Plonky2](https://img.shields.io/badge/Plonky2-ZK-111111?style=flat-square)
![Plonky3](https://img.shields.io/badge/Plonky3-ZK-111111?style=flat-square)
![Zero-Knowledge](https://img.shields.io/badge/Zero--Knowledge-Cryptography-111111?style=flat-square)

**Keywords:** ZK-SNARKs · Fiat-Shamir · Merkle Trees · ECDSA · HKDF · Argon2id · Poseidon

### Systems
Rust · C++ · JNI · NDK · Cargo · aarch64 · Cross Compilation

### Blockchain
![EVM](https://img.shields.io/badge/EVM-Blockchain-627EEA?style=flat-square)

EVM · EIP-7702 · EIP-2929 · revm · reth · SP1 · RISC Zero

### Android
Kotlin · Jetpack Compose · Android KeyStore · NFC · ICAO 9303

### Security
STRIDE · Anti-Replay · Certificate Pinning · Constant-Time Operations · Zeroize

### Infrastructure
GitHub Actions · Docker · Node.js · REST APIs · Railway

---

## 05 — Engineering Philosophy

```
Cryptography
     ↓
Security Model
     ↓
Protocol Design
     ↓
Systems Implementation
     ↓
Benchmark
     ↓
Threat Model
     ↓
Verify
```

I care about the **entire lifecycle** of a cryptographic system — not only whether the mathematics works, but whether the implementation is **secure**, **measurable**, **maintainable**, and **deployable**.

---

## 06 — Current Focus

```
┌────────────────────────────────────────────┐
│                                            │
│  ZK Protocol Engineering                   │
│  Rust Cryptographic Systems                │
│  zkVM / ZK Infrastructure                  │
│  Privacy-Preserving Identity               │
│  Blockchain Security                       │
│  Formal / Program Verification             │
│  Open Source Cryptography                  │
│                                            │
└────────────────────────────────────────────┘
```

Currently going deeper into the intersection of:

**ZK × Rust × Cryptography × Systems × Blockchain**

---

## 07 — Selected Metrics

| Area | Result |
|------|--------|
| ZK Proof Generation | 39 ms |
| ZK Verification | 8 ms |
| Primary Systems Language | Rust |
| Flagship System | ZKAuth |
| Open Source Contributions | Flux · arkworks · RISC Zero |
| Research | IEEE manuscript |
| Academic Background | Computer Science |

---

## 08 — Let's Build

I'm interested in collaborating on technically demanding projects involving:

- 🔐 Zero-Knowledge Proofs
- 🛠️ zkVMs
- 🦀 Rust cryptography
- ⛓️ Blockchain infrastructure
- 🔒 Privacy-preserving protocols
- 🛡️ Security engineering
- ✅ Program verification
- 🔑 Decentralized identity

**If you're building infrastructure where privacy, correctness, and security matter, I'd be interested in talking.**

---

## 📊 GitHub Statistics

![GitHub stats](https://github-readme-stats.vercel.app/api?username=Hamid0004&show_icons=true&theme=dark)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=Hamid0004&layout=compact&theme=dark)

---

## 🔗 Connect

**GitHub:** [Hamid0004](https://github.com/Hamid0004)

**LinkedIn:** [Hamid Iqbal](https://linkedin.com/in/hamid-iqbal-00223a233)

**Email:** [hamidiqbal0004@gmail.com](mailto:hamidiqbal0004@gmail.com)

---

<div align="center">

> **privacy should be provable.**  
> **security should be engineered.**  
> **correctness should be verified.**

— Hamid Iqbal

[![GitHub followers](https://img.shields.io/github/followers/Hamid0004?style=social)](https://github.com/Hamid0004)

</div>
