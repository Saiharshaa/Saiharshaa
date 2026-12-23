# Hi, I'm Sai Harsha

Computer Science & Business (AI specialisation) at NTU Singapore. I build Linux systems tooling, low-latency code
and automation, and I measure what I build: every project below ships its evaluation, failure cases and cost.

## Systems & latency

| Project | What it is |
|---|---|
| [latency-lab](https://github.com/Saiharshaa/latency-lab) | Linux tail-latency lab in C++20: lock-free SPSC ring, HDR-style histogram, 7 IPC transports and a tuning ladder (pinning, `SCHED_FIFO`, `mlockall`; quiet vs noisy host), plus `lowlat-audit`, an 18-check host tuner that emits a `tuned` profile. Spinning hands off in 125 ns and sleeping takes 11 µs; pinning makes blocking transports ~10× slower. |
| [sre-bench](https://github.com/Saiharshaa/sre-bench) | Can AI agents fix broken Linux servers? 20 validated faults on a systemd host (disk, inodes, units, limits, TLS, port conflicts) graded on root cause, durability and safety. 180 episodes; 9 of the first 11 "failures" turned out to be grader bugs. |
| [signalsd](https://github.com/Saiharshaa/signalsd) | Hardened systemd service that scores every S&P 500 8-K with an LLM and alerts within minutes. Event study on 25k filings: score vs move ρ = 0.36, 60% direction hit rate, an out-of-sample check, and an honest null on post-event alpha. |
| [counterparty-lab](https://github.com/Saiharshaa/counterparty-lab) | What does each FIX safeguard actually prevent? A FIX 4.4 session engine, broker simulator and fault-injecting proxy; 880 runs reconciled against the broker's books. Without gap detection a client lost fills while its session looked healthy; recovering from a lost message took 9 ms, noticing a silent line took 2.5 heartbeats. |
| [breakfix](https://github.com/Saiharshaa/breakfix) | The exchange's side of the same connection, in C++20 with no libraries: it writes to a journal before it answers, and a deterministic simulator breaks its network, disks and clocks from one seed. Over 4 million random storms without a lost order; 25 of 25 planted bugs found, where the official FIX session tests find 12. [Live demo](https://saiharshaa.github.io/breakfix/) |

## AI evaluation

| Project | What it is |
|---|---|
| [logsense](https://github.com/Saiharshaa/logsense) | LLM vs classical anomaly detection on labelled system logs (Loghub HDFS and BGL) with chronological splits and no label leakage. Haiku OR Isolation Forest reaches F1 0.83 with no labels, beating a supervised baseline; it holds up under log drift where template counts collapse. |
| [FYP](https://github.com/Saiharshaa/FYP) | Final-year research, in progress: can an LLM agent tell whether generated code is correct without ground truth? Verifiers are scored against execution on EvalPlus HumanEval+. |
| [SGtax-rag](https://github.com/Saiharshaa/SGtax-rag) | Cited answers to Singapore corporate tax questions from the Income Tax Act 1947 and IRAS e-Tax guides. Structure-aware chunking raised MRR@10 from 0.62 to 0.80. |

<details>
<summary>More</summary>

| Project | What it is |
|---|---|
| [sc4025-shopee-mvp](https://github.com/Saiharshaa/sc4025-shopee-mvp) | Shopee India prototype in React and TypeScript. As Tech Lead I built cart, checkout and the pricing engine. [Live demo](https://sc4025-shopee-mvp.vercel.app) |
| [photo-signals-review](https://github.com/Saiharshaa/photo-signals-review) | Review triage combining sentiment, issue tags and customer photos: 0.76 macro-F1, 90% of negative reviews caught. |

</details>

[LinkedIn](https://www.linkedin.com/in/saiharshav/)
