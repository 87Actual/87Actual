# 87Actual

**Purple-team systems builder. Open source first.**
Building tools that people can run, inspect and trust on their own machines, without asking anyone's permission.

I started building software in July 2026. The three projects below are the first to graduate from learning
builds into products headed for a real download. Their early history is kept, unedited, on an
`archive/2026-pre-graduation` branch in each repo, because the mistakes are part of the record.

**[Enter the lab →](https://lab.symbrook.io)**

---

### Shipped

| | Project | The problem it takes on |
| --- | --- | --- |
| <img src="https://raw.githubusercontent.com/87Actual/Xinul/main/docs/screenshots/plan.png" width="260" alt="Xinul's migration plan view"> | **[Xinul](https://github.com/87Actual/Xinul)**<br><sub>Rust · Tauri · Linux</sub> | Commercial operating systems come with telemetry, and what keeps people on them is the cost of switching. Xinul scans a folder and tells you exactly what breaks on Linux, file by file and line by line, before you commit. It never runs, changes or uploads anything. |
| <img src="https://raw.githubusercontent.com/87Actual/Chiron-ACODEmy/main/docs/screenshots/today.png" width="260" alt="Chiron's Today view"> | **[Chiron-ACODEmy](https://github.com/87Actual/Chiron-ACODEmy)**<br><sub>Electron · React · local-first</sub> | Self-directed learning is scattered across courses, sites and certificates. Chiron turns it into a plan, a knowledge base and evidence of skill, with an assistant that answers from your own records offline. Live AI is opt-in and shows what leaves the device first. |
| <img src="https://raw.githubusercontent.com/87Actual/Furdelance/main/docs/screenshots/module.png" width="260" alt="A Furdelance module"> | **[Furdelance](https://github.com/87Actual/Furdelance)**<br><sub>Rust · Tauri · Docker sandbox</sub> | Learners practise writing code but almost never reading it, which is the real job once a model writes the first draft. Every module hands you broken code to diagnose first, then runs what you write in an offline, locked-down container. A model never decides whether it works. |

All three build, pass their tests and run on Linux as of December 2026. Downloadable releases are next.

---

### How I build

- **Open source first.** If I can't inspect it, I can't fully trust it.
- **Least privilege by default.** Every identity gets only what its job needs.
- **Every automated action has an undo.** Tested, not assumed.
- **Document the failures.** What broke and how I fixed it is the most useful part of any write-up.
- **AI builds, a human decides.** These projects were built largely by AI coding agents working under written
  plans, reviews and approval gates that I set and enforce. Each repo says so, and keeps the record.

---

### What I work on

Space (ground segment, satellite telemetry, debris tracking) · AI and data (pipelines that surface findings
for human verification) · Infrastructure (self-hosted, rebuildable from code) · Cyber (zero trust, automated
response with guardrails) · Ed tech (tools that make technical learning stick).

I don't treat these as separate fields. The interesting problems sit where they meet.

### Next

| Project | What it proves | Status |
| --- | --- | --- |
| **Log-to-AI pipeline** | Logs flow into a local model that surfaces findings with cited evidence; a human verifies. Hardened against prompt injection through log content. | Planned |
| **Guarded responder** | Tiered automated incident response: reversible actions run automatically, high-impact ones wait for a human, a circuit breaker stops runaway automation. | Planned |
| **Ground station and debris tracking** | SatNOGS station plus orbit propagation and conjunction screening from the public catalog. | Planned |

---

<sub>Lab write-ups at lab.symbrook.io.</sub>
