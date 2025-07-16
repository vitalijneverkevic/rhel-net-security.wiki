# Challenge: Rapid Host‑Based Network Hardening on RHEL with Native Tools

## Executive Summary

A Red Team engagement against one of our financial customer’s **smaller / lower‑tier network segments** demonstrated a successful penetration path. Those systems include a group of **RHEL virtual machines built and operated by another internal team**, with limited documentation and unknown network exposure. While the networking group designs and schedules longer‑term segmentation and perimeter controls, the Blue Team has been tasked with delivering a **time‑boxed, host‑level containment and visibility solution** that can be rolled out quickly and safely.

**Key idea:** Use *only* tooling available from standard RHEL repositories (no 3rd‑party agents) to observe real traffic over a short baseline window, derive a minimal allow‑list, and then enforce a **deny‑by‑default iptables (or nftables) policy** that permits only what was observed and approved.

---

## Why This Matters (Financial / Regulated Context)

Financial institutions face strict change‑control, software provenance, and audit requirements. Installing commercial or open‑source 3rd‑party monitoring stacks on production servers can trigger lengthy review cycles. Meanwhile an exposed network segment represents an immediate lateral‑movement risk. A **native‑tool, low‑friction** response lets security reduce attack surface *now* without waiting on procurement or architectural redesign.

---

## Problem Characteristics

- **Unknown service inventory:** We do not know which daemons are listening, which outbound services are required, or what peers consume these services.
- **Opaque traffic patterns:** Frequency, directionality, protocol mix (TCP/UDP), and port usage are undocumented.
- **Shared ownership / legacy build:** VMs were provisioned by a different team; application owners may be unavailable or uncertain.
- **Strict software controls:** Only Red Hat–signed packages already approved for production may be used.
- **Need for rapid rollback:** Any containment control must be quickly reversible if we inadvertently block a business‑critical flow.

---

## Interim Objective

Within a defined **observation window (e.g., 3–7 days)**, capture live network activity per VM using RHEL‑native telemetry; reduce that telemetry to a reviewed **allow‑list of required ports / protocols (and optionally peer IP ranges)**; then apply a host firewall that **drops all non‑baseline traffic** and logs exceptions for follow‑up.

---

## Data Collection & Baseline Workflow

**Phase 1 – Select Telemetry Tools**\
Choose from core RHEL utilities (no external agents):

- `ss`, `lsof` – snapshot open/listening sockets w/ owning PID.
- `conntrack -E` – stream new/closed connections for 5‑tuple + byte counts.
- iptables / nftables **LOG** or **NFLOG** targets – capture unexpected hits.
- Optional eBPF (BCC tools such as `tcpconnect`, `tcplife`) – map processes to outbound connections.

**Phase 2 – Observe**\
Run lightweight collectors (cron/systemd timers) and append results to a local, rotation‑controlled log on each VM, e.g. `/var/log/net-baseline/flows.log`.

**Phase 3 – Normalize & Curate**\
Parse logs into a canonical flat file (newline‑delimited):

```
# Port/Proto lines; comments ignored
443/tcp
65000/udp
3306/tcp
```

Optionally maintain structured metadata (YAML/JSON) when peer IPs are important:

```yaml
- port: 3306
  proto: tcp
  allowed_src: [10.20.30.0/24]
- port: 443
  proto: tcp
  allowed_dst: [api.vendorbank.com]
```

**Phase 4 – Review & Approve**\
Security + app owner sign‑off (two‑person rule) before enforcement.

**Phase 5 – Enforce**\
Generate iptables (or nftables) policy from the allow‑list:

1. Accept loopback + established/related.
2. Accept each approved port/proto (+ optional src/dst match).
3. Default chain policy: DROP.
4. Log drops for drift detection.

**Phase 6 – Monitor & Iterate**\
Watch logs for newly blocked flows; update allow‑list; re‑apply in controlled cycles.

---

## Lab Reference Environment

To make the challenge reproducible we model the customer scenario with **three RHEL VMs**:

| Host            | Role                | Example Services                               | Notes                                          |
| --------------- | ------------------- | ---------------------------------------------- | ---------------------------------------------- |
| **app‑srv**     | Front‑end / web     | `httpd` on 80/443; periodic outbound API pings | Simulates externally reachable workload.       |
| **backend‑srv** | Data tier           | `mariadb` on 3306                              | Receives traffic only from app‑srv (expected). |
| **control‑box** | Ops / security node | Ansible, parsing scripts, collection jobs      | Pushes allow‑list & firewall to other hosts.   |

Traffic generation scripts in the lab create predictable flows (web ↔ db, outbound HTTPS) so you can see discovery → enforcement in minutes.

---

## End‑State Demonstration

After running the baseline collection:

1. `allowed_ports.txt` (and optional peer map) exists on control‑box.
2. Ansible playbook renders & applies host firewall rules across app‑srv and backend‑srv.
3. Legitimate application flows continue working.
4. All other inbound/outbound attempts are dropped & logged, providing visibility into stray or malicious activity.

---

## Deliverables From This Challenge

- Repeatable **collection scripts** and/or systemd timer units.
- Canonical **allow‑list file format** + sample data.
- **Ansible automation** to distribute allow‑lists and enforce iptables/nftables.
- **Rollback playbook** for emergency un‑block.
- Example logs & dashboards demonstrating before/after exposure.

---

## Safety & Rollback Notes

Always capture the current rules before enforcing:

```bash
iptables-save > /var/backups/iptables.$(date -Iseconds)
```

Include a tested rollback playbook that flushes rules and restores the saved state. In regulated environments, archive both the observed telemetry and the approved baseline for audit.

---

## Visual Flow (copy into slide / README)

```
[RHEL VM] --ss/conntrack--> flows.log --parser--> allowed_ports.txt --Ansible--> iptables baseline (default DROP)
```

---

### Next Steps (Beyond the Challenge)

- Expand to nftables & firewalld integration.
- Add peer IP intelligence (internal vs external subnets).
- Feed drop logs to SIEM for alerting.
- Automate periodic re‑baselining.

---

**This page defines the challenge context that the rest of the GitHub project—and the accompanying demo lab—addresses.**

