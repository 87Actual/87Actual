# 87Actual

**Purple-team systems builder. Open source first.**
Building sovereign infrastructure, from the ground station to the cloud: systems I can run, secure, and recover without asking anyone's permission.

**[Enter the lab →](https://lab.symbrook.io)**

---

### What I work on

| Domain | Focus |
| --- | --- |
| **Space** | Ground segment, satellite telemetry, orbital debris tracking (space domain awareness) |
| **AI and data** | Log pipelines that surface analysis for human verification, data synthesis for decisions |
| **Infrastructure** | Kubernetes, infrastructure as code, self-hosted platforms |
| **Cyber** | Zero trust, least privilege, automated response with guardrails |
| **Ed tech** | Tools that make technical learning stick |

I don't treat these as separate fields. The interesting problems sit where they meet.

---

### Current builds

| Project | What it proves | Status |
| --- | --- | --- |
| **Log-to-AI pipeline** | Logs flow into a local model that surfaces findings with cited evidence; a human verifies. Hardened against prompt injection through log content. | Planned |
| **Guarded responder** | Tiered automated incident response: reversible actions run automatically, high-impact ones wait for a human, a circuit breaker stops runaway automation. | Planned |
| **Ground station and debris tracking** | SatNOGS station plus orbit propagation and conjunction screening from the public catalog. | Planned |
| **Sovereign lab stack** | The full platform on open tools, provisioned as code and rebuildable from scratch. | Planned |

### Future builds

| Project | What it is |
| --- | --- |
| **Sentinel OS** | A Linux distribution built from Fedora. |
| **Ed tech platform** | Technical education built around hands-on practice. |

---

### The stack

| Job | Tool |
| --- | --- |
| Orchestration | Kubernetes (k3s) |
| Infrastructure as code | OpenTofu / Terraform |
| Containers | Podman |
| Secrets | OpenBao |
| Identity | Keycloak |
| Security monitoring | Wazuh |
| Metrics and dashboards | Prometheus, Grafana |
| Cloud | AWS |
| OS | Linux (Fedora Atomic) |

---

### How I build

- **Open source first.** If I can't inspect it, I can't fully trust it.
- **Least privilege by default.** Every identity gets only what its job needs.
- **Every automated action has an undo.** Tested, not assumed.
- **Document the failures.** What broke and how I fixed it is the most useful part of any write-up.

---

<sub>Commits are signed. Lab write-ups coming to lab.symbrook.io.</sub>
