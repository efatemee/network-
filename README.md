<h1 align="center">🌐 Network : ACL & VLAN </h1>

<p align="center">
  <b>A practical sandbox for mastering network segmentation and traffic control.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Networking-Cisco%20Packet%20Tracer-blue?style=for-the-badge&logo=cisco">
  <img src="https://img.shields.io/badge/Security-Threat%20Detection-red?style=for-the-badge&logo=shield">
  <img src="https://img.shields.io/badge/Status-Lab%20Complete-success?style=for-the-badge">
</p>

---

## 🎯 About the Project
This repository serves as a functional lab environment for network engineering students. It demonstrates the **foundational marriage of Layer 2 segmentation (VLANs) and Layer 3 traffic policing (ACLs)**. 

The goal is simple: **Organize the network, then secure it.**

## 🏗️ Technical Architecture
*   **VLANs:** Used to partition broadcast domains, ensuring that IT, Finance, and User departments remain logically isolated.
*   **ACLs:** Implemented to enforce security policies using **First-Match Logic** (top-down processing).

---

## 🛡️ Security Intelligence: Monitoring the "Matches"
ACLs are not just gatekeepers; they are your **silent sensors**. By monitoring the **Match Hit Counts** on your ACL rules, you gain real-time visibility into network anomalies.

### How to use "Matches" for Attack Detection:
*   **Reconnaissance Detection:** If you see a sudden, rapid spike in `matches` on a `deny` rule , it is a clear indicator that an external actor or compromised host is **scanning your network** for vulnerabilities.
*   **Policy Violation:** If a rule intended for "Admin access" shows matches from a "Guest VLAN" range, it signals a potential lateral movement attempt.
*   **Proactive Response:** An ACL hit count is your early warning system. While a firewall *blocks* the attack, the `match` counter tells you an attack is *happening*.

> **💡 Diagnostic Command:** Run `show access-lists` frequently. If you see unexpected matches incrementing, your "deny" rules are successfully protecting you—but they are also telling you that someone is knocking on your doors.

---

## 📁 Repository Map
| Asset | Description |
| :--- | :--- |
| `ACL.pkt` | Interactive topology for Cisco Packet Tracer. |
| `ACL+VLAN.pdf` | Documentation, design logic, and subnetting breakdown. |

---

## 🚀 How to Validate
Once you have loaded the topology, verify the policy enforcement using these commands:

1. **Check Segmentation:** `show vlan brief`
2. **Analyze Traffic Matches:** `show access-lists` 
   *(Watch the hit counters carefully while pinging/scanning to detect policy violations)*
3. **Verify Routing:** `show ip interface brief`

---

<p align="center">
  <sub>Built with ❤️ for Network Engineering</sub>
</p>
