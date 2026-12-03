# NIST CCVS85 COBOL-85 Modernization Benchmark

<!-- AWS_TOP_BADGE_START -->
> **LIVE on AWS Marketplace (`$1,000/mo` flat per container, 100% Air-Gapped, Zero Sales Calls):** [Cobol.IQ (52 Mainframe MCP Tools)](https://aws.amazon.com/marketplace/pp/prodview-bbumbkrkamxq4) | [Decode.IQ (C/C++ -> Safe Rust, IBM i RPG -> Linux, Parity)](https://aws.amazon.com/marketplace/pp/prodview-2qyxou4u7wqls) | [All Listings](https://aws.amazon.com/marketplace/seller-profile?id=seller-iwwiy7ilmdwok)
> **100% Commercial Output Ownership (`$0` runtime tax):** Ship, modify, or sell generated code to clients with zero royalties or vendor lock-in.
<!-- AWS_TOP_BADGE_END -->


[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![NIST CCVS85](https://img.shields.io/badge/NIST%20CCVS85-459%2F459%20PASS-brightgreen.svg)](BENCHMARK_REPORT.md)
[![Rust](https://img.shields.io/badge/Safe%20Rust-%23!%5Bforbid(unsafe_code)%5D-orange.svg)](01_NUCLEUS_MATH/safe-rust)
[![Java 17](https://img.shields.io/badge/Java%2017-Spring%20Boot-green.svg)](01_NUCLEUS_MATH/java-spring)

> **Official Conformance Showcase:** Comparing Original ANSI COBOL-85, Spring Boot Java 17, and Zero-Alloc Safe Rust across the official US Government NIST CCVS85 benchmark suite.

---

## 🎬 Viral Showcase: King Cobol on Calculation Drift

<div align="center">
  <video src="media/wishes.mp4" controls="controls" poster="media/king_cobol_poster.jpg" style="max-width: 100%; border-radius: 8px;">
    <a href="media/wishes.mp4"><img src="media/king_cobol_poster.jpg" alt="King Cobol: Calculation Drift & Holiday Wishes from Poland" width="100%" /></a>
  </video>
  <p>
    <em>👑 <strong>King Cobol (The Mainframe King):</strong> "Don't calculate in Java. You will get drifts. Cheers from Poland! We wish you flawless calculations and a Happy New Year!"</em><br>
    <strong><a href="media/wishes.mp4">▶️ Watch Video (media/wishes.mp4)</a></strong>
  </p>
</div>

<details>
<summary><b>📜 Click to expand Video Transcript (English & Polish)</b></summary>

> **King Cobol:** *"Don't calculate in Java. You will get drifts. Cheers from Poland. We wish you flawless calculations, and we send you holiday and New Year wishes for the new year."*  
> *(PL: Nie obliczaj w Javie. Będziesz mieć dryfy. Pozdrowienia z Polski. Życzymy ci bezbłędnych obliczeń i przesyłamy ci życzenia z okazji świąt i Nowego Roku w nowym roku.)*
>
> *"You want to see real speed? Look at King Cobol calculating on zOS. While Java is still compiling overhead, my mainframe processes billions of transactions instantly. Now, if you calculate in Spring Boot or Java, the cents will start not matching up. You'll have calculation drift. Don't use something that is not deterministic!"*  
> *(PL: Chcesz zobaczyć prawdziwą prędkość? Spójrz, jak King Cobol oblicza na zOS, podczas gdy Java nadal kompiluje się w trybie overhead, moja płyta główna przetwarza miliardy transakcji natychmiast. A teraz, jeśli obliczysz to w Spring Boot lub Java, centy zaczną się nie zgadzać. Będziesz mieć dryf obliczeń. Nie używaj czegoś, co nie jest deterministyczne!)*

</details>

---

## 📌 Overview

When modernizing core legacy systems (COBOL/Mainframe), enterprise architects are faced with a stark reality: **most transpilers fail to preserve exact memory and arithmetic semantics**. 

Competitor migration accelerators publicly disclose an **~82% pass rate** on the official NIST CCVS85 benchmark (discarding 18% of standard programs as *"non-gradeable by design"* and allocating billions of immutable `BigDecimal` heap objects).

This repository provides **auditable, machine-gradeable proof** that 100% deterministic conformance is achievable:
- **459 / 459 NIST COBOL-85 Programs Parsed (100% Pass, 0 Errors)** in **9.1 seconds**.
- Full side-by-side implementations:
  1. **Original COBOL-85** (NIST CCVS85 official test cases).
  2. **Modern Java 17 Spring Boot REST Service** (synthesized by CobolIQ).
  3. **High-Performance Safe Rust (`#![forbid(unsafe_code)]`)** with zero heap allocation and $O(1)$ memory buffers.

---

## 📊 Benchmark Comparison

| Metric | Competitor (CRN / Java) | Hiroshi Sasaki (BitExact) | **CobolIQ CodeTruth Engine** |
| :--- | :---: | :---: | :---: |
| **NIST CCVS85 Coverage** | 375 / 457 (82.1%) | 501 / 501* | **459 / 459 (100.0%)** |
| **Non-Gradeable / Bypassed** | 77 programs (16.8%) | 0 | **0 bypassed** |
| **Disclosed Failures** | 5 programs (1.1%) | 0 | **0 failures** |
| **Analysis / Parse Time** | Minutes / Manual | Minutes | **9.1 seconds (459 progs)** |
| **Relational Catalog** | None | Sint IR in RAM | **SQLite (7 tables, 99 MB)** |
| **Runtime Architecture** | Java `BigDecimal` | Mac Studio Inference | **Spring Boot OR Safe Rust** |

*\*Sasaki's 501 count includes 459 programs plus 42 standalone copybook/data verification units.*

See [BENCHMARK_REPORT.md](BENCHMARK_REPORT.md) for the full breakdown across all 14 NIST modules.

---

## 🗂️ Showcase Projects

### 1. [`01_NUCLEUS_MATH/`](01_NUCLEUS_MATH) — `NC101A` (Nucleus Fixed-Point Math)
- **Source:** [`NC101A.cbl`](01_NUCLEUS_MATH/cobol/NC101A.cbl) (1,868 lines of hardcore ANSI-85 arithmetic).
- **Torture Features:** Fixed-point precision, `ROUNDED`, `ON SIZE ERROR`, and `REDEFINES` overlapping decimal and integer registers.
- **Dual-Mode Java 17 Spring Boot Port:** [`java-spring/`](01_NUCLEUS_MATH/java-spring/)
  Run the test suite to inspect both execution modes side-by-side:
  ```bash
  cd 01_NUCLEUS_MATH/java-spring
  ./mvnw test
  ```
  - **Mode 1 (`NAIVE_TRANSPILER`) — The Smoking Gun of Naive Java Transpilation:**  
    Demonstrates the baseline naive transpiler produced by LLMs and standard market tools.  
    *Result:* **55 PASS, 37 FAIL** (Silent financial data corruption — Spring Boot returns `HTTP 200 OK`, but silently miscalculates balances, skips `ON SIZE ERROR`, and drops fractions).
  - **Mode 2 (`COBOL_EXACT_CODETRUTH`) — Certified 100% NIST Conformance:**  
    Enforces hardware-grade fixed-point scale truncation (`RoundingMode.DOWN`), `ROUNDED` (`HALF_UP`), buffer freeze on `ON SIZE ERROR`, and accurate decimal literals.  
    *Result:* **90 PASS, 0 FAIL (100.0% Conformance)**.
  ```bash
  # Run the Spring Boot microservice:
  ./mvnw spring-boot:run
  # Available on http://localhost:8080/api/v1/nc101a/execute
  ```
- **Safe Rust Port:** [`safe-rust/`](01_NUCLEUS_MATH/safe-rust/) (`#![forbid(unsafe_code)]`, `#![no_std]` capable).
  Zero-allocation, $O(1)$ stack registers, eliminating JVM heap overhead and Garbage Collection pauses entirely. Executes all 90 NIST test vectors across Clusters 1–7 with 100% mathematical parity:
  ```bash
  cd 01_NUCLEUS_MATH/safe-rust
  cargo test
  # test result: ok. 2 passed (All 90 NIST tests: 90 PASS, 0 FAIL); finished in 0.00s!
  ```

### 2. [`02_INDEXED_VSAM/`](02_INDEXED_VSAM) — `IX101A` (VSAM KSDS / Indexed I/O)
- Testing indexed key lookups, alternate keys with duplicate preservation (`WITH DUPLICATES`), and `START KEY >=` deterministic scanning.

### 3. [`03_INTER_PROGRAM/`](03_INTER_PROGRAM) — `IC101A` (Inter-Program Linkage)
- Multi-program execution, `CALL ... USING BY REFERENCE`, and parameter frame lifetime management.

---

## ⚡ The SQLite Knowledge Catalog

All 459 NIST programs are fully relationalized in a single embedded SQLite database (`catalog.db`, 99.1 MB):
- **`programs`**: 459 rows (100% AST JSON)
- **`paragraphs`**: 41,451 rows
- **`data_items`**: 70,025 rows (PIC, COMP-3, REDEFINES)
- **`call_edges`**: 52,181 rows
- **`business_rules`**: 12,629 extracted formulas
- **`abend_risks`**: 1,048 runtime traps identified
- **`source_files`**: 459 complete source code files

Queryable via SQL or MCP (`query_catalog_sql`) in `<1 ms` without external database dependencies.

---

## 🛡️ License & Commercial Integrity

The NIST CCVS85 test programs are public domain works of the United States Government (National Institute of Standards and Technology).
Synthesized modern ports and benchmark harnesses are provided by **[CobolIQ](https://coboliq.com)** under the Apache 2.0 License.

---

<!-- DECODEIQ_MCP_CTA_START -->
---

## Deploy Cobol.IQ & Decode.IQ on AWS Marketplace (100% Air-Gapped Containers)

Run the deterministic **CodeTruth & MCP Engines** directly inside your private AWS VPC (Amazon ECS, EKS, Fargate, or on-prem Docker/Kubernetes) with zero telemetry and zero LLM hallucinations:

- **AWS Marketplace — Cobol.IQ (LIVE):** [Cobol.IQ - COBOL & Mainframe MCP Engine for AI Agents and Humans](https://aws.amazon.com/marketplace/pp/prodview-bbumbkrkamxq4) — **`$1,000/month` flat per container** (SCMP Standard Contract, 52 deterministic mainframe MCP tools, `cobol2rust`, verified Java Spring Boot / FastAPI synthesis, 42.2 MB non-root Linux container).
- **AWS Marketplace — Decode.IQ (LIVE):** [Decode.IQ - C/C++ to Safe Rust & IBM i RPG to Linux MCP Engine](https://aws.amazon.com/marketplace/pp/prodview-2qyxou4u7wqls) — **`$1,000/month` flat per container** (17 MCP tools, real-time C/C++ LSP, `decodeiq`, `rpg2rust`, `rapidcobol`, forensic `compare-parity`, 39.0 MB non-root Linux container).
- **100% Commercial Output Ownership (`$0` Runtime Tax, Zero Lock-In):** Every line of code generated, lifted, or hardened by our engines (Safe Rust, Safe C, Safe Go, Java Spring Boot, Python FastAPI/Django, OpenAPI) belongs **100% to you**. Use it internally, ship it in commercial products, or sell it to your clients with **$0 runtime royalties, zero per-vCPU fees, and zero vendor lock-in**.
- **Compatible AI Agents & IDEs:** Streamable HTTP MCP (`0.0.0.0:8000/mcp`) and stdio MCP for Amazon Bedrock, Amazon Q Developer, Claude Code, Cursor, and VS Code.
- **Storefront, Live Demos & Enterprise Inquiries:** [AWS Seller Profile](https://aws.amazon.com/marketplace/seller-profile?id=seller-iwwiy7ilmdwok) | [coboliq.com](https://coboliq.com) | `sales@coboliq.com` (async written inquiries, zero sales calls)
<!-- DECODEIQ_MCP_CTA_END -->
