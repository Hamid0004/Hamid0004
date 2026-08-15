<!-- GitHub Profile README: Hamid Iqbal (Hamid0004) -->

<div align="center">

# Hamid Iqbal

**Zero-Knowledge Cryptography Engineer | Rust Systems | Blockchain Security**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/hamid-iqbal-00223a233)
[![GitHub](https://img.shields.io/badge/GitHub-Hamid0004-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Hamid0004)
[![Email](https://img.shields.io/badge/Email-hamidiqbal0004%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:hamidiqbal0004@gmail.com)
[![IEEE](https://img.shields.io/badge/IEEE_Paper-Under_Review-00629B?style=flat-square&logoColor=white)](https://github.com/Hamid0004/zkp-identity)
[![Open Source](https://img.shields.io/badge/Open_Source-Contributions-2EA44F?style=flat-square)](https://github.com/Hamid0004)

</div>

---

Final-year Computer Science student working on privacy-preserving identity systems, applied cryptography, and systems programming. I write production-ready Rust code ranging from ZK circuits to native Android integrations.

* **Current Project:** [**ZKAuth**](https://github.com/Hamid0004/zkp-identity): on-device zero-knowledge identity verification for Android using Plonky2, NFC passport reading (ICAO 9303), and native Rust via JNI.
* **Benchmarks:** Generates proofs in **39 ms** and verifies in **8 ms** on mid-range Android devices.
* **Research:** First author on an IEEE paper covering privacy-preserving mobile verification (under peer review).
* **Open Source:** Contributing fixes and docs to **[flux-rs](https://github.com/flux-rs/flux)**, **[arkworks-rs](https://github.com/arkworks-rs)**, and **[risc0](https://github.com/risc0/risc0)**.
* **Education:** BS Computer Science, Hazara University, Pakistan (CGPA 3.66/4.0, Class of 2026).
* **Events:** World Bank Group Youth Summit delegate (2024, 2026).
* **Get in touch:** `hamidiqbal0004@gmail.com` | [LinkedIn](https://linkedin.com/in/hamid-iqbal-00223a233)

---

**Featured Project: ZKAuth**

> A practical, privacy-first mobile identity protocol built from scratch.

<div align="center">

[![ZKAuth](https://img.shields.io/badge/Project-ZKAuth-0F2A47?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Hamid0004/zkp-identity)
[![Proof Time](https://img.shields.io/badge/Proof_Gen-39ms-2EA44F?style=for-the-badge)]()
[![Verify Time](https://img.shields.io/badge/Verify-8ms-2EA44F?style=for-the-badge)]()
[![Status](https://img.shields.io/badge/Status-IEEE_Under_Review-00629B?style=for-the-badge)]()

</div>

| Component | Technical Implementation |
|:---|:---|
| **Proof System** | Built in Rust with Plonky2 for sub-40 ms on-device execution. Uses Poseidon hashing, SHA-256, HKDF, and Argon2id. |
| **Native Integration** | JNI bridge linking Rust to Kotlin and Jetpack Compose, using constant-time checks and `zeroize` for memory cleanup. |
| **Data Flow** | Reads biometric passports via NFC (ICAO 9303 BAC), generates Poseidon commitments, and supports selective attribute disclosure via Merkle trees. |
| **Security** | STRIDE threat model, replay-protected QR payloads signed with ECDSA, and Android KeyStore biometric authentication. |
| **Applications** | Passwordless logins, bot detection (ZK CAPTCHA alternative), and offline peer-to-peer verification. |
| **Optimization** | Automated CI/CD with ABI splitting and R8 shrinking to keep the build under 30 MB. |

---

**Open Source Work**

| Project | Contribution | Status |
|:---|:---|:---:|
| [**flux-rs / flux**](https://github.com/flux-rs/flux/pull/1704) | Fixed a type-checking bug where raw pointer casts (`*const T` to `*mut T`) dropped refinement metadata during `NonNull::new()` checks. Added regression tests. | ![Merged](https://img.shields.io/badge/PR-Merged-2EA44F?style=flat-square) |
| [**arkworks-rs / spongefish**](https://github.com/arkworks-rs/spongefish/pull/169) | Documented security requirements for `check_eof`, detailing canonicalization edge cases, Fiat-Shamir integrity, and simulation extractability. | ![Merged](https://img.shields.io/badge/PR-Merged-2EA44F?style=flat-square) |
| [**risc0 / risc0**](https://github.com/risc0/risc0/pull/3769) | Updated test helpers to the newer `assert_cmd::cargo::cargo_bin` interface to avoid build directory path mismatches. | ![Under Review](https://img.shields.io/badge/PR-Under_Review-FFA500?style=flat-square) |

---

**Skills & Stack**

| Area | Tools & Technologies |
|:---|:---|
| **Cryptography & ZK** | Plonky2, Plonky3, ZK-SNARKs, Poseidon, Merkle Trees, Fiat-Shamir, SP1 zkVM, RISC Zero |
| **Languages** | Rust, C++, Kotlin, Python, JavaScript, Java |
| **Mobile & Systems** | Android NDK, JNI, Jetpack Compose, Android KeyStore, NFC (ICAO 9303 BAC), aarch64 cross-compilation |
| **System Security** | STRIDE Threat Modeling, Anti-Replay Design, Constant-Time Primitives, Memory Scrubbing (`zeroize`) |
| **Tooling & Infra** | Linux, Git, Cargo Workspaces, GitHub Actions, Docker, PostgreSQL, SQLite, Railway |

---

**Activity & Stats**

<div align="center">

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=Hamid0004&show_icons=true&theme=dark&hide_border=false&count_private=true&cache_seconds=1800)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=Hamid0004&layout=compact&hide_border=false&theme=dark&langs_count=8&cache_seconds=1800)

</div>

<div align="center">

![GitHub Streak](https://github-readme-streak-stats.herokuapp.com/?user=Hamid0004&theme=dark&hide_border=false)

</div>

---

<div align="center">

**GitHub Activity Metrics**

[![Public Repos](https://img.shields.io/badge/dynamic/json?label=Public%20Repos&query=public_repos&url=https%3A%2F%2Fapi.github.com%2Fusers%2FHamid0004&color=0F2A47&style=flat-square)](https://github.com/Hamid0004?tab=repositories)
[![Followers](https://img.shields.io/github/followers/Hamid0004?style=flat-square&color=0F2A47&label=Followers)](https://github.com/Hamid0004?tab=followers)
[![Total Stars](https://img.shields.io/badge/dynamic/json?label=Total%20Stars&query=%24.public_repos&url=https%3A%2F%2Fapi.github.com%2Fusers%2FHamid0004%2Frepos&color=0F2A47&style=flat-square)](https://github.com/Hamid0004)

</div>

---

<div align="center">

Feel free to reach out if you want to collaborate on Rust systems, applied zero-knowledge proofs, or open-source tools.

<br/>

[![Profile Views](https://komarev.com/ghpvc/?username=Hamid0004&color=0F2A47&style=flat-square&label=Profile+Views)](https://github.com/Hamid0004)
[![GitHub followers](https://img.shields.io/github/followers/Hamid0004?style=flat-square&color=0F2A47&label=Followers)](https://github.com/Hamid0004?tab=followers)
[![GitHub User's stars](https://img.shields.io/github/stars/Hamid0004?style=flat-square&color=0F2A47&label=Total+Stars)](https://github.com/Hamid0004)

</div>