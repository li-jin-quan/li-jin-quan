<h1 align="center">👋 Hi, I'm Li Jinquan (李金泉)</h1>
<h3 align="center">🛡️ Security Engineer · 🤖 AI-native Builder · 🦀 Rust · 11 yrs in software engineering</h3>

<p align="center">
  <a href="https://github.com/li-jin-quan"><img src="https://img.shields.io/badge/GitHub-li--jin--quan-181717?style=flat-square&logo=github&logoColor=white"></a>
  <a href="https://github.com/sonos/tract/pulls?q=is%3Apr+author%3Ali-jin-quan+is%3Amerged"><img src="https://img.shields.io/badge/sonos%2Ftract-4%20security%20PRs%20merged-4C9F38?style=flat-square&logo=rust&logoColor=white"></a>
  <img src="https://img.shields.io/badge/Upstream%20PRs-31%20%C2%B7%2016%20merged-blueviolet?style=flat-square">
  <img src="https://img.shields.io/badge/GHSA-2%20advisory%20credits-4C9F38?style=flat-square&logo=github">
  <img src="https://img.shields.io/badge/CVE-CVE--2026--115909-red?style=flat-square">
  <img src="https://img.shields.io/badge/RUSTSEC-5%20advisories%20authored-4C9F38?style=flat-square&logo=rust&logoColor=white">
  <a href="https://t.me/vuln7_lab"><img src="https://img.shields.io/badge/Telegram-%40vuln7__lab-26A5E4?style=flat-square&logo=telegram&logoColor=white"></a>
</p>

<p align="center">
  📄 <a href="https://github.com/li-jin-quan/resume">View my Resume</a> · <a href="https://li-jin-quan.github.io/resume/">Online Preview</a>
</p>

---

## 📬 Contact

- **Telegram (fastest)** — [@vuln7_lab](https://t.me/vuln7_lab)
- **Email** — `18617339965@163.com`
- **Resume** — [github.com/li-jin-quan/resume](https://github.com/li-jin-quan/resume) (PDF + online preview)

Building something in AI security, or need a second pair of eyes on a Rust / ML supply-chain
issue? DM me on Telegram — I read everything, and I answer security reports first.

---

## 🛡️ About Me

Offensive-security-minded engineer who builds and breaks systems for a living — then ships the fixes.

- 🕵️ **Security researcher** — independent audits of the Rust AI/ML supply chain: **31 upstream PRs** submitted (CWE-770 / CWE-190 / CWE-248 class), of which **16 are merged** — 4 in `sonos/tract`, 1 in `huggingface/hf-hub`, 1 in `huggingface/candle`, 1 in `zip-rs/zip2`, 1 in `tracel-ai/burn`, 1 in `daac-tools/vibrato`, 2 in `contentauth/c2pa-rs`, 5 advisories in `rustsec/advisory-db` — and 11 are under review (five are non-security: one unmaintained advisory, one advisory mirroring an already-public CVE, one feature, one test-only change, one documentation-only). Every one is a substantive change to upstream code, not a typo fix — see the list below. Two published GitHub Security Advisories carry my credit: one as **reporter** ([GHSA-6ffw-f7m6-gpxj](https://github.com/sonos/tract/security/advisories/GHSA-6ffw-f7m6-gpxj), `sonos/tract`), one as **remediation developer** ([GHSA-q7v9-x93c-xqv3](https://github.com/zip-rs/zip2/security/advisories/GHSA-q7v9-x93c-xqv3), `zip-rs/zip2`). Plus a full private-disclosure cycle on `eazip`: report → maintainer fix → signed credit in the release notes → RUSTSEC advisory authored.
- 🌐 **International bounty experience** — registered researcher on HackerOne (`0xNuoyaArk`) and Immunefi (Web3 / smart-contract security); familiar with report writing and triage workflows end to end.
- 🦀 **Rust deep-diver** — using Rust since 2016; strong on ownership, borrowing, `unsafe`, FFI, and system-level security.
- 🤖 **AI-native** — private LLM deployment, AI coding assistants, RAG-based customer service, DevSecOps.
- 🏗️ **10+ years** experience since 2016: chip test systems, security tooling, microservices architecture.
- 🌱 Building an **AI Security** venture — guardrails, red-team automation, secure-by-design AI products.
- 💬 Ask me about **Rust · Web3 security · AI security · DevSecOps · Reverse engineering**.

---

## 🚀 Open-Source Security Work

### Merged — 16 PRs across 8 repositories

| PR | What it fixes |
|---|---|
| [#202](https://github.com/huggingface/hf-hub/pull/202) | `huggingface/hf-hub` — `download_file_to_bytes` pre-allocated its buffer from the server-declared `Content-Length` / `X-Linked-Size` header *before* reading a single body byte, so an untrusted endpoint could drive the allocation (CWE-770). Merged 2026-09-16 — my first merged PR in HuggingFace |
| [#2766](https://github.com/sonos/tract/pull/2766) | `Harden read_tensor against untrusted NNEF string lengths` — untrusted length fields drove unchecked allocations (CWE-770) |
| [#2795](https://github.com/sonos/tract/pull/2795) | `fix(data): check tensor shape arithmetic before allocation` — overflow in shape math before the allocation (CWE-190 / CWE-770) |
| [#2796](https://github.com/sonos/tract/pull/2796) | `fix(tensorflow): return errors instead of panicking` — malformed `TensorProto` panicked instead of erroring (CWE-248) |
| [#2814](https://github.com/sonos/tract/pull/2814) | `Add missing sign checks on loader dims casts` (onnx / tflite) — negative dims became huge `usize` after the cast |
| [#984](https://github.com/zip-rs/zip2/pull/984) | `zip-rs/zip2` — a symlink entry with a huge **declared** size drove `with_capacity` before a single byte was read (CWE-770). Merged through GitHub's merge queue on 2026-09-14 and shipped in `9.0.0` — it became the fix behind [GHSA-q7v9-x93c-xqv3](https://github.com/zip-rs/zip2/security/advisories/GHSA-q7v9-x93c-xqv3) / [CVE-2026-115909](https://osv.dev/vulnerability/CVE-2026-115909) |
| [#5667](https://github.com/tracel-ai/burn/pull/5667) | `tracel-ai/burn` — `MnistDataset::read_images` sized its buffer from an item count read straight out of the file header, before reading a single payload byte: `u32::MAX` × 784 asks the allocator for ~3.29 TiB up front (CWE-770). It surfaces as an allocation error, so `catch_unwind` never sees it. Counts are now capped at the split size. Merged 2026-09-14; **not in a release yet** |
| [#167](https://github.com/daac-tools/vibrato/pull/167) | `daac-tools/vibrato` — `matrix.def` declared a connection-matrix size that was allocated up front, so a ~1 KB dictionary could reserve gigabytes (CWE-770 / CWE-400). The allocation now tracks what the file actually contains. Merged 2026-10-03 |
| [#3962](https://github.com/huggingface/candle/pull/3962) | `huggingface/candle` — the `.npy` header's declared `header_size` drove the header buffer allocation *before* any payload byte was read (CWE-770): a **14-byte file** triggered a 1 GiB pre-allocation and could abort the process. The allocation is now bounded by the bytes actually present. Merged 2026-11-26 by the maintainer |
| [#2662](https://github.com/contentauth/c2pa-rs/pull/2662) | `contentauth/c2pa-rs` — **regression test only, not a security fix**: covers signing with a certificate that has no `Organization` attribute. Merged 2026-10-29 |
| [#2665](https://github.com/contentauth/c2pa-rs/pull/2665) | `contentauth/c2pa-rs` — **documentation only**, requested by the maintainer during review of #2664: records that a missing *and* a non-UTF-8 `Organization` attribute both become `None`. Merged 2026-10-30 |
| [#3451](https://github.com/rustsec/advisory-db/pull/3451) | `rustsec/advisory-db` — **advisory authorship, not a code fix**: authored the RUSTSEC advisory documenting the `zip` symlink unbounded-allocation issue (CVE-2026-115909 / GHSA-q7v9-x93c-xqv3; assigned **RUSTSEC-2026-0429**, patched in `9.0.0`; the underlying fix is #984 above). Merged 2026-11-02 |
| [#3554](https://github.com/rustsec/advisory-db/pull/3554) | `rustsec/advisory-db` — **advisory authorship, not a code fix**: authored the RUSTSEC advisory documenting the `eazip` symlink-target validation issue on Windows (**RUSTSEC-2026-0503**, CVSS 7.9, patched in `0.2.7`; see the eazip disclosure cycle below). Merged 2026-11-12 within ~2.5 hours of submission |
| [#3719](https://github.com/rustsec/advisory-db/pull/3719) | `rustsec/advisory-db` — **advisory authorship, not a code fix**: mirrors DataDog's already-public GHSA / CVE-2026-54788 (unbounded W3C `tracestate` parsing, CWE-770) into RustSec for `cargo audit`; assigned **RUSTSEC-2026-0660**, patched in `0.3.3`. Merged 2026-12-08 |
| [#3734](https://github.com/rustsec/advisory-db/pull/3734) | `rustsec/advisory-db` — **advisory authorship, not a code fix**: mirrors the upstream-published GHSA / CVE-2026-18140 (unbounded recursion in `aws-smithy-json`, CWE-674) into RustSec for `cargo audit`; assigned **RUSTSEC-2026-0661**, patched in `0.62.7`. Merged 2026-12-09 |
| [#3741](https://github.com/rustsec/advisory-db/pull/3741) | `rustsec/advisory-db` — **advisory authorship, not a code fix**: mirrors the upstream-published GHSA / CVE-2026-144412 (oversized UDP datagram stops Windows reception in `gotatun`, CWE-755) into RustSec for `cargo audit`; assigned **RUSTSEC-2026-0663**, patched in `0.10.0`. Merged 2026-12-10 |

**[GHSA-q7v9-x93c-xqv3](https://github.com/zip-rs/zip2/security/advisories/GHSA-q7v9-x93c-xqv3)** — **High 7.5**, published 2026-10-22. I'm credited as the **remediation developer** (the reporter and finder are `kirk-baird` and `secstant-sigp` — credit where it's due). It covers the symlink branch of `ZipArchive::extract_internal()`, which allocated its buffer from the declared size before reading any entry data (CWE-400 / CWE-789): a 112-byte archive aborts the extracting process with SIGABRT. My PR #984 is the fix; patched in `9.0.0`. **CVE-2026-115909** was assigned on 2026-10-26 and picked up by OSV on 2026-10-27.

### eazip — private report, full disclosure cycle

**[a1phyr/eazip](https://github.com/a1phyr/eazip)** — found that `validate_symlink()` checked the symlink's *name* where its *target* was intended, so symlink targets containing backslash or NUL bytes passed validation. On Windows a crafted archive could create symlinks that resolve outside the extraction directory (zip-slip class, CVSS 7.9, privilege-escalation).

- **2026-11-06** — privately reported to the maintainer with a minimal reproduction.
- **2026-11-09** — maintainer confirmed, fixed and shipped `0.2.7`. The release notes carry a signed credit: *"Thanks @li-jin-quan for reporting it!"*
- **2026-11-12** — with the maintainer's blessing I authored the RUSTSEC advisory myself: [PR #3554](https://github.com/rustsec/advisory-db/pull/3554) merged into `rustsec/advisory-db` within ~2.5 hours, assigned **[RUSTSEC-2026-0503](https://github.com/rustsec/advisory-db/blob/main/crates/eazip/RUSTSEC-2026-0503.md)**.


<details>
<summary><b>Under review — 11 PRs across upstream projects</b> (click to expand)</summary>

| Repo | PR | What it fixes | Size |
|---|---|---|---|
| huggingface/candle | [#3970](https://github.com/huggingface/candle/pull/3970) | ggml: unbounded allocations from untrusted values | +126 |
| huggingface/candle | [#3961](https://github.com/huggingface/candle/pull/3961) | pickle: unbounded allocation in binary protocol | +53 |
| rustsec/advisory-db | [#3338](https://github.com/rustsec/advisory-db/pull/3338) | RUSTSEC unmaintained advisory for finalfusion (CWE-770) — maintainer engaged upstream privately | +43 |
| not-fl3/nanoserde | [#172](https://github.com/not-fl3/nanoserde/pull/172) | `DeBin` vs untrusted length prefixes | +110 |
| finalfusion/finalfusion-rust | [#203](https://github.com/finalfusion/finalfusion-rust/pull/203) | format readers vs untrusted length prefixes | +272 |
| ExpHP/npyz | [#84](https://github.com/ExpHP/npyz/pull/84) | `read_header` vs untrusted `header_size` | +16 |
| zurawiki/tiktoken-rs | [#166](https://github.com/zurawiki/tiktoken-rs/pull/166) | `_decode_native_and_split` out-of-bounds | +62 |
| jturner314/ndarray-npy | [#106](https://github.com/jturner314/ndarray-npy/pull/106) | `try_reserve_exact` instead of chunked reads, so an unallocatable declared shape errors instead of aborting | +256 / −19 |
| future-agi/agent-command-center-sdk | [#9](https://github.com/future-agi/agent-command-center-sdk/pull/9) | *documentation-only: stale repo links and dead URLs across 17 files (maintainer-invited)* | 17 files |
| KeeperHub/agentic-wallet | [#40](https://github.com/KeeperHub/agentic-wallet/pull/40) | *feature work (MCP pre-execution tool), not a security fix* | +202 |
| KeeperHub/cli | [#114](https://github.com/KeeperHub/cli/pull/114) | *test fix (Windows `HOME` / `USERPROFILE` isolation), not a security fix* | +31 / −13 |

These are all awaiting maintainer review — none has been merged yet.

Four PRs were **closed without merging**.

One was [zip2#992](https://github.com/zip-rs/zip2/pull/992) (legacy decoders reserved from the *declared* uncompressed size). The maintainer preferred [#991](https://github.com/zip-rs/zip2/pull/991), which **caps** the pre-allocation rather than removing it, for performance. Fair call — #991 is the better fix.

The other was [c2pa-rs#2664](https://github.com/contentauth/c2pa-rs/pull/2664): an OCSP response saying `good` outside its validity window was reported as `revoked`. The maintainers decided that is exactly what C2PA 2.4 §15.9.2 requires, so it is not a bug in the SDK. I read the spec text myself and they are right — so I closed the code question there and took the underlying one upstream: [c2pa-org/specifications#131](https://github.com/c2pa-org/specifications/issues/131).

A third was [rten#1467](https://github.com/robertknight/rten/pull/1467) (`fix(protobuf): avoid unbounded allocation in ValueReader::read_length`) — closed by the maintainer under the repo's policy on AI-generated contributions, not on the code's merits. Listed for the record.

The fourth, RustSec [#1686](https://github.com/RustSec/rustsec/pull/1686), is the duplicate-closure story in the next section.

</details>

### RustSec / cargo-audit — found independently, closed as duplicate

I found a panic in `rustsec_refs_imported()`: malformed OSV reference URLs hit a hard-coded
byte-slice plus `.expect()`, crashing `cargo-audit` / `cargo-deny` for downstream users.
My fix ([#1686](https://github.com/RustSec/rustsec/pull/1686)) replaced it with
`strip_prefix()` + `filter_map()` and added unit tests (+79 / −5, no behaviour change for
valid input).

A community fix ([#1683](https://github.com/RustSec/rustsec/pull/1683)) had already been filed,
so mine was **closed as a duplicate — it was never merged**. #1683 is still open upstream, so
the bug itself remains unfixed today.

Listed for the record. The merged work is the PRs listed above.

---

## 🧩 Reverse Engineering

[`crackmes-writeups`](https://github.com/li-jin-quan/crackmes-writeups) — crackmes.one
challenges (Windows x86-64 Rust binaries) solved by **static analysis** with `pefile` +
`capstone`.

- 1 ✅ solved · 1 ✅ proven unsolvable-as-shipped (AES-256-GCM container fully recovered and
  documented) · 1 ⏳ in progress

I publish the unsolved one on purpose. A portfolio that only shows wins is not a portfolio,
it's marketing.

---

## 🛠️ Tech Stack

**Languages**
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)

**Security**
![tract](https://img.shields.io/badge/sonos%2Ftract-4%20merged-4C9F38?style=flat-square&logo=rust&logoColor=white)
![hf-hub](https://img.shields.io/badge/huggingface%2Fhf--hub-1%20merged-4C9F38?style=flat-square&logo=huggingface&logoColor=white)
![zip2](https://img.shields.io/badge/zip-rs%2Fzip2-1%20merged-4C9F38?style=flat-square&logo=rust&logoColor=white)
![burn](https://img.shields.io/badge/tracel--ai%2Fburn-1%20merged-4C9F38?style=flat-square&logo=rust&logoColor=white)
![vibrato](https://img.shields.io/badge/daac--tools%2Fvibrato-1%20merged-4C9F38?style=flat-square&logo=rust&logoColor=white)
![candle](https://img.shields.io/badge/huggingface%2Fcandle-1%20merged-4C9F38?style=flat-square&logo=huggingface&logoColor=white)
![c2pa-rs](https://img.shields.io/badge/contentauth%2Fc2pa--rs-2%20merged-4C9F38?style=flat-square&logo=rust&logoColor=white)
![rustsec](https://img.shields.io/badge/rustsec%2Fadvisory--db-5%20merged-4C9F38?style=flat-square&logo=rust&logoColor=white)
![GHSA](https://img.shields.io/badge/GHSA-2%20advisory%20credits-4C9F38?style=flat-square&logo=github)
![CVE](https://img.shields.io/badge/CVE-CVE--2026--115909-red?style=flat-square)
![OWASP](https://img.shields.io/badge/OWASP-Top%2010-000000?style=flat-square)
![Web3](https://img.shields.io/badge/Web3-Smart%20Contract%20Audit-F16822?style=flat-square&logo=ethereum&logoColor=white)
![DevSecOps](https://img.shields.io/badge/DevSecOps-CI%2FCD%20Integrated-FF6F00?style=flat-square)

**AI / Backend / Frontend**
![LLM](https://img.shields.io/badge/LLM-Private%20Deploy-412991?style=flat-square&logo=openai&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-Customer%20Service-FF6F00?style=flat-square)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=spring&logoColor=white)
![Vue](https://img.shields.io/badge/Vue-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

---

## 🧠 Building

> **An AI Security venture** — *guardrails, red-team automation, and secure-by-design AI products.*

I think like an attacker (white-hat) and build like an engineer — the combination AI security actually needs.

---

<p align="center">
  <i>Security isn't a feature — it's a mindset.</i>
</p>
