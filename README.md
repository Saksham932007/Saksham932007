# Saksham Kapoor

**Software Engineering Intern — Backend & Distributed Systems**  
Delhi, India · Graduating July 2027 · Open to 2027 SWE Internships

[LinkedIn](https://linkedin.com/in/sakshamkapoor-eng) · [Zenodo Research Study](https://zenodo.org/records/23295261) · [Email](mailto:sakshamkapoor810@gmail.com)

---

### Current Work

**Software Developer Intern @ Wadhwa Consultancy** *(Jul 2026 – Present)*

- **Backend APIs & Query Optimization:** Built 22+ REST endpoints and 7 PostgreSQL migrations across two NestJS/TypeScript backends; eliminated N+1 stock queries via bulk aggregation and reduced warranty API payloads by **55.6%** (`18 → 8` fields) and DB column reads by **66.7%** (`18 → 6` columns) via Prisma projections.
- **Fault Tolerance & Concurrency:** Engineered resilient external sync pipelines (15s timeouts, atomic `Prisma.$transaction` upserts, automatic PostgreSQL fallback caching) and eliminated stall-assignment race conditions with pessimistic row locking (`SELECT FOR UPDATE`).
- **Auth Security & Dynamic Schemas:** Implemented CSPRNG 6-digit OTP and 256-bit password-reset flows (5-min TTL, 5-attempt lockout, Azure Communication Services), 4-tier RBAC with session revocation, and a PostgreSQL JSONB form engine (12 field types).
- **Offline-First Mobile & Native Bridges:** Built a SQLite Stale-While-Revalidate caching engine (1-hour TTL, 7-day sync gating, 4–5/batch concurrency) and native Android (Kotlin) / iOS (Swift) bridges across 3 Flutter apps (5,000+ active users), cutting bundled asset footprints by **78.6%** and **71.6%**.

---

### Featured Engineering Projects

| Project | Stack | Highlights |
| :--- | :--- | :--- |
| [**RustRedis**](https://github.com/Saksham932007/RustRedis) | Rust, Tokio, Python, Azure, AWS SDK | ~3,500-line async Redis-compatible server (RESP2, pluggable mutex/sharded stores, AOF crash recovery, Pub/Sub, 8 telemetry collectors). Backed by the Zenodo empirical study [*"Cardinality Before Contention"*](https://zenodo.org/records/23295261) (**29,520** benchmark trials across **14 Azure VMs**) and **29.3M+** parser fuzzing runs. |
| [**KestrelCache**](https://github.com/Saksham932007/KestrelCache) | C#, .NET 9 | Persistent, Raft-replicated key-value store with interchangeable **Bitcask** and **LSM-tree** storage engines (WAL, memtables, SSTables, Bloom filters, MVCC snapshots), joint-consensus membership changes, and group-commit batching. Validated with **308** automated tests, crash-consistency checks, and **40% packet-loss** partition tests. |
| [**StratumOS**](https://github.com/Saksham932007/StratumOS) | C11, x86 Assembly, RISC-V 64 | From-scratch preemptive multitasking OS kernel and bootloader with PAE paging, copy-on-write `fork`/`exec`, 4-CPU SMP, hardware memory protections (`W^X`, `SMEP`/`SMAP`), and an `e1000` TCP/IP stack; verified via kernel assertions and syscall fuzzing. |

---

### Technical Stack

- **Languages:** TypeScript, JavaScript, Rust, C#, Python, C/C++, Dart, SQL
- **Backend & Databases:** Node.js, NestJS, PostgreSQL, Prisma, REST APIs, JWT/RBAC, Redis (RESP2 / Caching)
- **Cloud, DevOps & Observability:** Docker, Azure (Communication Services, VMs), AWS SDK, Linux, Git, Prometheus, Grafana
- **Mobile & Systems:** Flutter, Android (Kotlin `MethodChannel`), iOS (Swift), SQLite, Raft Consensus, Storage Engines (LSM-Tree, Bitcask), `libFuzzer`

---

### Background & Problem Solving

- **Competitive Programming:** CodeChef **4-Star** (Max Rating: 1971 · Global Rank: 1310 · Country Rank: 1084) · LeetCode (**404** problems solved)
- **Open Source:** Mentor, GirlScript Summer of Code *(Jul 2025 – Feb 2026)*
- **Education:** B.C.A. (AI & ML), Chaudhary Charan Singh University · Expected July 2027 (`8.2 / 10`)
