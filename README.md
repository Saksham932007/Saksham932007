<div align="center">

<h1>Saksham Kapoor</h1>

<p>
  <strong>Software Engineering Intern — Backend &amp; Distributed Systems</strong><br>
  <sub>Delhi, India &nbsp;·&nbsp; B.C.A. (AI &amp; ML), Graduating July 2027 &nbsp;·&nbsp; Open to 2027 SWE Internships</sub>
</p>

<p>
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=15&duration=3200&pause=1100&color=F26B3A&center=true&vCenter=true&width=640&lines=Building+production+NestJS+%26+PostgreSQL+backends+for+5%2C000%2B+users;Engineering+Raft+consensus%2C+LSM-trees+%26+async+Rust+servers;Measuring+systems+under+load+%E2%80%94+29%2C520+Azure+VM+trials;Understand+the+layer+below." alt="Typing SVG" />
  </a>
</p>

<p>
  <a href="https://linkedin.com/in/sakshamkapoor-eng"><img src="https://img.shields.io/badge/LinkedIn-sakshamkapoor--eng-100F0D?style=for-the-badge&logo=linkedin&logoColor=F26B3A" alt="LinkedIn" /></a>
  <a href="https://zenodo.org/records/23295261"><img src="https://img.shields.io/badge/Zenodo_Study-DOI_10.5281-100F0D?style=for-the-badge&logo=zenodo&logoColor=F26B3A" alt="Zenodo Research Study" /></a>
  <a href="mailto:sakshamkapoor810@gmail.com"><img src="https://img.shields.io/badge/Email-sakshamkapoor810-100F0D?style=for-the-badge&logo=gmail&logoColor=F26B3A" alt="Email" /></a>
  <a href="https://www.codechef.com/"><img src="https://img.shields.io/badge/CodeChef-4★_1971_(Global_1310)-100F0D?style=for-the-badge&logo=codechef&logoColor=F26B3A" alt="CodeChef 4-Star" /></a>
  <a href="https://leetcode.com/"><img src="https://img.shields.io/badge/LeetCode-404_Solved-100F0D?style=for-the-badge&logo=leetcode&logoColor=F26B3A" alt="LeetCode" /></a>
</p>

<p>
  <img src="https://img.shields.io/github/followers/Saksham932007?style=flat-square&label=Followers&color=F26B3A&labelColor=171512" alt="GitHub Followers" />
  <img src="https://img.shields.io/github/stars/Saksham932007?affiliations=OWNER&style=flat-square&label=Total%20Stars&color=F26B3A&labelColor=171512" alt="GitHub Total Stars" />
  <img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fusers%2FSaksham932007&query=%24.public_repos&label=Public%20Repos&style=flat-square&color=F26B3A&labelColor=171512" alt="Public Repos" />
  <img src="https://img.shields.io/badge/CGPA-8.2%20%2F%2010-F26B3A?style=flat-square&labelColor=171512" alt="CGPA" />
</p>

</div>

---

### `01` // Engineering Telemetry & Verified Numbers

> Every metric below comes directly from production git audits, CI pipelines, or reproducible cloud benchmark artifacts.

<div align="center">

| Production Scale | API Payload Cut | DB Column Read Cut | Mobile Asset Cut |
| :---: | :---: | :---: | :---: |
| **`5,000+`**<br><sub>Active users · 3 Flutter apps</sub> | **`-55.6%`**<br><sub>18 → 8 fields (Prisma)</sub> | **`-66.7%`**<br><sub>18 → 6 columns queried</sub> | **`-78.6%`**<br><sub>14.02 → 3.00 MiB bundle</sub> |

| Cloud Benchmark Runs | Parser Fuzzing Runs | Cross-OS DB Tests | Kernel CI Assertions |
| :---: | :---: | :---: | :---: |
| **`29,520`**<br><sub>Trials across 14 Azure VMs</sub> | **`29.3M+`**<br><sub>RESP2 fuzz executions</sub> | **`308`**<br><sub>Linux · macOS · Windows CI</sub> | **`1,243`**<br><sub>Host · Kernel · QEMU CI</sub> |

</div>

---

### `02` // Visual Benchmarks & Architecture Graphs

#### Production Optimization Impact (`Wadhwa Consultancy`)

```mermaid
xychart-beta
    title "Measured Production Footprint & Query Reductions (%)"
    x-axis ["Edge Assets", "Nuuk Assets", "DB Columns", "API Payload"]
    y-axis "Reduction (%)" 0 --> 90
    bar [78.6, 71.6, 66.7, 55.6]
```

#### Empirical Research Finding — *"Cardinality Before Contention"* (`Zenodo DOI: 10.5281/zenodo.23295261`)

```mermaid
xychart-beta
    title "Throughput Impact across 29,520 Azure VM Trials (1.66x Ratio)"
    x-axis ["High-Cardinality Label (Cost)", "64-Way Sharded Map (Gain)"]
    y-axis "Percentage Points (pp)" 0 --> 1.0
    bar [0.87, 0.52]
```

#### Depth Across the Stack (Hardware → Production Cloud)

```mermaid
flowchart LR
    A["Hardware & Kernel<br/><b>StratumOS</b><br/>C11 · x86 Asm · RISC-V 64<br/>1,243 CI Assertions"]
    --> B["Storage & Consensus<br/><b>KestrelCache</b><br/>C# · .NET 9 · Raft<br/>LSM-Tree · Bitcask · 308 Tests"]
    --> C["Async Runtime & Study<br/><b>RustRedis</b><br/>Rust · Tokio · 14 Azure VMs<br/>29,520 Trials · 29.3M+ Fuzz"]
    --> D["Production Backend & Mobile<br/><b>Wadhwa Consultancy</b><br/>NestJS · PostgreSQL · Flutter<br/>22+ APIs · 5,000+ Users"]

    style A fill:#171512,stroke:#F26B3A,color:#F3EFE6
    style B fill:#171512,stroke:#F26B3A,color:#F3EFE6
    style C fill:#171512,stroke:#F26B3A,color:#F3EFE6
    style D fill:#171512,stroke:#F26B3A,color:#F3EFE6
```

---

### `03` // Production Engineering — Wadhwa Consultancy *(Jul 2026 – Present)*

- **Backend APIs & Query Optimization:** Engineered **22+ REST endpoints** and **7 PostgreSQL migrations** across two multi-tenant NestJS/TypeScript backends; eliminated N+1 stock queries via bulk aggregation and cut warranty API payloads by **55.6%** (`18 → 8` fields) and DB column reads by **66.7%** (`18 → 6` columns) via Prisma projections.
- **Fault Tolerance & Concurrency:** Built resilient warranty sync pipelines with **15s timeouts**, atomic `Prisma.$transaction` upserts, and automatic PostgreSQL fallback caching to prevent downtime; eliminated stall-assignment race conditions with pessimistic row locking (`SELECT FOR UPDATE`).
- **Auth Security & Dynamic Schemas:** Implemented CSPRNG 6-digit OTP and 256-bit password-reset flows (**5-min TTL**, **5-attempt lockout**, Azure Communication Services email delivery), **4-tier RBAC** with session revocation, and a PostgreSQL **JSONB form engine** (12 field types) eliminating multi-table joins.
- **Offline-First Mobile & Native Bridges:** Architected a SQLite Stale-While-Revalidate caching engine (**1-hour TTL**, **7-day sync gating**, **4–5/batch** concurrency) and native Android (`Kotlin MethodChannel`) / iOS (`Swift`) bridges for live IoT telemetry and BLE/Wi-Fi recovery across **3 Flutter apps** (**5,000+ active users**).
- **Client Latency & Asset Pruning:** Cut bundled binary asset sizes by **78.6%** (`14.02 → 3.00 MiB`) and **71.6%** (`1.86 MB → 529 KB`) via network-backed image caching and pruning, while cutting external weather/AQI calls with **30-min** and **24-hour** TTL caches.

---

### `04` // Flagship Systems Repositories

| Repository | Stack | Architecture & Verified Benchmarks | Links |
| :--- | :--- | :--- | :---: |
| [**RustRedis**](https://github.com/Saksham932007/RustRedis) | `Rust` `Tokio` `Azure` `AWS SDK` | ~3,500-line async Redis-compatible server (RESP2, mutex/sharded keyspace, AOF crash recovery, Pub/Sub, 8 telemetry collectors). Empirical study across **29,520 trials on 14 Azure VMs** (`0.87 pp` label cost vs `0.52 pp` sharding gain) & **29.3M+** parser fuzzing runs. | [![Repo](https://img.shields.io/github/stars/Saksham932007/RustRedis?style=flat-square&label=Stars&color=F26B3A&labelColor=171512)](https://github.com/Saksham932007/RustRedis)<br>[![Zenodo](https://img.shields.io/badge/Zenodo-Paper-171512?style=flat-square&logo=zenodo&logoColor=F26B3A)](https://zenodo.org/records/23295261) |
| [**KestrelCache**](https://github.com/Saksham932007/KestrelCache) | `C#` `.NET 9` `Raft` `LSM-Tree` | Persistent, Raft-replicated Redis-RESP key-value store with interchangeable **Bitcask** & **LSM-tree** engines (WAL, memtables, SSTables, Bloom filters, MVCC). **662K GET/s**, **392×** batched write throughput via group commit, **308** cross-OS tests, **40% packet-loss** partitions. | [![Repo](https://img.shields.io/github/stars/Saksham932007/KestrelCache?style=flat-square&label=Stars&color=F26B3A&labelColor=171512)](https://github.com/Saksham932007/KestrelCache) |
| [**StratumOS**](https://github.com/Saksham932007/StratumOS) | `C11` `x86 Asm` `RISC-V 64` `QEMU` | ~50K-line preemptive multitasking OS kernel & bootloader: PAE paging, CoW `fork`/`exec`, FAT16/VFS, 4-CPU SMP, `e1000` TCP/IP stack, `W^X`/`SMEP`/`SMAP`. **1,243** CI assertions, **40,000** malformed syscall fuzz runs, **63%** RISC-V 64 code reuse. | [![Repo](https://img.shields.io/github/stars/Saksham932007/StratumOS?style=flat-square&label=Stars&color=F26B3A&labelColor=171512)](https://github.com/Saksham932007/StratumOS) |

---

### `05` // Live Contribution & Activity Graphs

<div align="center">

<a href="https://github.com/Saksham932007">
  <img src="https://streak-stats.demolab.com/?user=Saksham932007&timezone=Asia%2FKolkata&background=100F0D&border=2A2722&stroke=2A2722&ring=F26B3A&fire=F26B3A&currStreakNum=F3EFE6&sideNums=F3EFE6&currStreakLabel=F26B3A&sideLabels=A39D90&dates=6F6A5F&border_radius=12" alt="GitHub Contribution Streak" />
</a>

<br/><br/>

<a href="https://github.com/Saksham932007">
  <img src="https://github-readme-activity-graph.ashutosh-dwivedi0710.workers.dev/graph?username=Saksham932007&bg_color=100F0D&color=A39D90&line=F26B3A&point=F3EFE6&area=true&area_color=F26B3A&title_color=F3EFE6&border_color=2A2722&radius=12&custom_title=Saksham%20Kapoor%20%E2%80%94%2031-Day%20Contribution%20Activity" alt="GitHub Activity Graph" />
</a>

</div>

---

### `06` // Technical Stack & Problem Solving

```text
Languages      :: TypeScript · JavaScript · Rust · C# · Python · C/C++ · Dart · SQL
Backend & DB   :: Node.js · NestJS · PostgreSQL · Prisma · REST APIs · JWT/RBAC · Redis (RESP2) · SQLite
Cloud & Obs    :: Docker · Azure (Communication Services, VMs) · AWS SDK · Linux · Git · Prometheus · Grafana
Mobile & Sys   :: Flutter · Android (Kotlin MethodChannel) · iOS (Swift) · Raft · LSM-Tree · Bitcask · libFuzzer
```

<div align="center">

| Track | Highlights |
| :--- | :--- |
| **Competitive Programming** | **CodeChef 4-Star** (Div 2 · Max Rating `1971` · Global Rank `1310` · Country Rank `1084`) · **LeetCode** (`404` Solved) |
| **Open Source & Community** | Open Source Mentor, **GirlScript Summer of Code** *(Jul 2025 – Feb 2026)* · Technical Event Lead, **GeekRoom** |
| **Education & Credentials** | **B.C.A. (AI & ML)**, CCSU *(Expected July 2027 · CGPA `8.2 / 10`)* · Google Cloud Gen AI Academy · HarvardX CS50W · OCI GenAI Pro |

</div>

---

<div align="center">
  <sub>Open to <strong>2027 Software Engineering Internships</strong> (Backend, Distributed Systems &amp; Infrastructure) — <a href="mailto:sakshamkapoor810@gmail.com">sakshamkapoor810@gmail.com</a></sub>
</div>
