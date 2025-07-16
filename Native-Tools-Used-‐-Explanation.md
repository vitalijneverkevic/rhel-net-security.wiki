# Native RHEL Tools for Traffic Visibility and Containment

## Context: Why Native Tools Only?

All VMs in this lab—and in the real customer environment—run **Red Hat Enterprise Linux 8 (RHEL 8)**. This version is:

- **Stable and long-lived**: Common in financial institutions where long-term support, predictability, and regulatory compliance matter more than the latest features.
- **Fully supported without Extended Life Support (ELS)**: As of today, RHEL 8 is still within its regular support lifecycle.
- **Security-governed**: Installing third-party monitoring software is not allowed without deep review cycles, making built-in tooling essential.

Therefore, all tooling in this project uses **only software available in standard RHEL 8 repositories**. These are pre-vetted, signed, and can be installed with `dnf` under normal security policies.

---

## Tool 1: `ss` – Socket Statistics

### What it does:

- Lists all open and listening ports
- Shows protocol (TCP/UDP), local and remote IPs, and the owning process name + PID

### Why it's relevant:

- Helps you understand **what services are exposed**
- Reveals any unexpected listeners (e.g., forgotten dev daemons)

### Example:

```bash
ss -tulpan
```

---

## Tool 2: `conntrack` – Connection Tracking

### What it does:

- Provides real-time events for all **new and closed connections**
- Shows 5-tuple: source/destination IPs and ports, protocol, connection state

### Why it's relevant:

- Captures **transient flows** that a snapshot like `ss` would miss
- Useful for auditing **outbound connections** from the VM

### How to use:

```bash
dnf install -y conntrack-tools
conntrack -E -o id,new,xml
```

---

## Tool 3: `iptables` (or `nftables`) – Built-In Host Firewall

### What it does:

- Blocks, allows, or logs traffic based on port/proto/IP/state rules
- Supports logging (via `LOG` or `NFLOG`) and counters for auditing

### Why it's relevant:

- Enforces a **deny-by-default policy** after baseline collection
- Allows for logging unexpected packets and updating the policy

### Example:

```bash
iptables -A INPUT -p tcp --dport 443 -j ACCEPT
iptables -A INPUT -j LOG --log-prefix "DROP: "
iptables -P INPUT DROP
```

---

## Tool 4: `lsof -i` – List Open Files (Network Sockets)

### What it does:

- Lists network sockets opened by processes
- Shows protocol, IPs, ports, and process ownership

### Why it's relevant:

- Cross-check which process opened each network socket
- Useful when correlating `conntrack` flows with local services

### Example:

```bash
lsof -i -Pn
```

---

## Tool 5: eBPF (via BCC tools like `tcpconnect`, `tcplife`)

### What it does:

- Observes low-level syscalls (`connect()`, socket close) in real time
- Tags each connection with the exact process binary and arguments

### Why it's relevant:

- Reveals **which process made an outbound connection**
- Extremely useful when outbound traffic looks suspicious

### How to install & run (optional):

```bash
dnf install -y bcc bcc-tools python3-bcc
/usr/share/bcc/tools/tcpconnect
```

---

## Tool 6: `tcpdump` (optional) – Deep Packet Capture

### What it does:

- Captures full packets on an interface
- Can write `.pcap` files or print headers inline

### Why it's relevant:

- Used only for **short-term forensic capture** if a suspicious flow is observed
- Not used for long-term logging (too heavy)

### Example:

```bash
tcpdump -i eth0 -nn port 443
```

---

## Summary Table

| Tool         | Purpose                             | Common Usage                         |
| ------------ | ----------------------------------- | ------------------------------------ |
| `ss`         | Snapshot of open/listening ports    | Inventory of exposed services        |
| `conntrack`  | Live view of network flows          | Outbound flow monitoring             |
| `iptables`   | Enforce/monitor host-level firewall | Allow known ports, drop the rest     |
| `lsof -i`    | Process-socket mapping              | Who owns which connection            |
| `tcpconnect` | eBPF process-level flow visibility  | Identify binary behind outbound flow |
| `tcpdump`    | Deep packet inspection (optional)   | Forensics, protocol debugging        |

All of these tools are **available in RHEL 8 official repositories** and require no third-party software.

They compose a lightweight, auditable, host-based visibility stack suitable for risk-averse environments such as financial institutions.

In this lab, we’ll demonstrate how to chain these tools together to collect data, baseline expected behavior, and enforce host firewall rules accordingly.

