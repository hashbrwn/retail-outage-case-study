# Retail IT Outage: Incident Investigation Case Study

<p align="center">
  <img src="https://img.shields.io/badge/Type-Incident%20Investigation-ff4a1c" />
  <img src="https://img.shields.io/badge/Tools-PowerShell%20%7C%20ipconfig%20%7C%20ping%20%7C%20nslookup-111111" />
  <img src="https://img.shields.io/badge/Focus-Help%20Desk%20Methodology-0b5d63" />
</p>

A real-world help desk case study based on an IT disruption I experienced while working at a national furniture retailer in Canada. Store internet access and internal company systems were disrupted from Black Friday through the following Tuesday. This write-up reconstructs what happened, separates confirmed facts from guesses, documents the network diagnostics I ran afterwards, and lays out how a help desk technician should investigate this kind of outage.

> **Privacy note:** The employer, store location, internal IP addresses, internal DNS names and any staff details have been removed or replaced. Nothing here comes from confidential company documentation.

---

## Skills demonstrated

- Incident investigation and timeline reconstruction
- Network troubleshooting with `ipconfig`, `ping` and `nslookup` in Windows PowerShell
- Isolating problems by layer: workstation, LAN, WAN/ISP, DNS and application
- Separating evidence from assumptions in technical documentation
- Writing a professional incident report

---

## 1. Background

| | |
|---|---|
| **Environment** | Retail store network (point-of-sale, internal company systems, staff workstations) |
| **Start** | Around Black Friday |
| **End** | The following Tuesday |
| **Duration** | Roughly 5 days to a week |
| **Impact** | Internet connectivity and internal company systems at my store |
| **Scope** | Possibly multiple locations (not confirmed) |
| **Root cause** | Not publicly confirmed |
| **Status** | Resolved: systems returned to normal |

My role in the store is not in IT. I experienced the outage as an employee, and I later used what I learned in my IT training to investigate it and practise structured troubleshooting.

---

## 2. Evidence: what is confirmed and what is not

A good incident report never mixes facts with guesses. I sorted everything into five categories.

### ✅ Confirmed observations (what I saw myself)
- Store systems and internet access were disrupted starting around Black Friday.
- Normal operation returned around the following Tuesday.
- Weeks later, a store workstation had a normal network configuration and could reach its gateway and resolve DNS names (see Section 4).

### 🧠 My recollections (likely, but unverified)
- The disruption affected both internet access and internal company systems.
- I suspected the problem was company-wide, not just my store.
- I do **not** know whether the whole store connection was down the entire time, or whether separate systems failed at different times.

### 📰 External reports (public, not official)
- A public customer complaint described point-of-sale problems at another location of the same retailer during the same period, and said staff told them other stores were affected.
- Third-party outage trackers showed problems with the retailer's website around November 27–28.

These support the idea of a wider problem, but they are not official, and they may not share the same cause.

### 🔍 Technical hypotheses (possible causes, none confirmed)
See Section 6.

### 🧪 Tests that would have helped during the outage
See Section 5.

---

## 3. Timeline (reconstructed)

| When | What happened | Source |
|---|---|---|
| Around Nov 27 (Black Friday) | Store internet and internal systems start having problems | My observation |
| Nov 27–28 | Outage trackers show problems with the retailer's website | External report |
| Following days | Customer at another location reports point-of-sale problems and is told other stores are affected | External report |
| Following Tuesday | Systems return to normal at my store | My observation |
| A few weeks later | I run network diagnostics on a store workstation | My test results |

---

## 4. Diagnostics I ran (after the outage)

> ⚠️ These tests were run **a few weeks after** the outage, when everything was working. They show what a healthy network looks like. They are **not** evidence of what caused the outage.

All commands were run in Windows PowerShell on a store workstation. Internal addresses are replaced with placeholders.

### A. Check the computer's own network settings
```powershell
ipconfig
```
| Result | Value |
|---|---|
| IPv4 address | `10.x.x.x` (private) |
| Subnet mask | `255.255.255.0` (/24) |
| Default gateway | `10.x.x.1` |
| DNS suffix | `[company domain]` |

**What it means:** The workstation had a private IP, a subnet mask and a default gateway, so it was properly configured by the network. If it had shown a `169.254.x.x` address instead, that would mean it couldn't get an address from DHCP.

### B. Can the computer reach the router?
```powershell
ping 10.x.x.1
```
**Result:** Replies received ✅

**What it means:** The workstation, its cable or Wi-Fi, and the local network (LAN) were working. The computer could reach its "exit door" to other networks.

### C. Can the computer reach the internet by IP address?
```powershell
ping 8.8.8.8
```
**Result:** Request timed out ❌

**What it means:** No replies came back from Google's public DNS server. This does **not** prove the internet was down. Many corporate networks block ping (ICMP) traffic leaving the network on purpose, as a security policy, while normal web traffic still works. A better test of internet access would be opening a website or running `Test-NetConnection google.com -Port 443`.

### D. Can the computer turn names into IP addresses?
```powershell
nslookup google.com
```
**Result:** Returned Google's IP address ✅

**What it means:** Name lookups were working. On a corporate network, the answer may come from the company's own internal DNS servers, so this proves DNS works but doesn't on its own prove the workstation can reach the internet.

### Summary
| Layer | Test | Result |
|---|---|---|
| Workstation | `ipconfig` | ✅ Valid configuration |
| Local network (LAN) | `ping` gateway | ✅ Reachable |
| Internet by IP | `ping 8.8.8.8` | ❌ No reply (possibly ICMP blocked by policy; not confirmed) |
| DNS | `nslookup google.com` | ✅ Working |

---

## 5. How I would troubleshoot this outage if it happened again

The goal is to find **which layer** is broken, starting with the closest and simplest thing and moving outward.

```mermaid
flowchart TD
    A[User reports: systems or internet not working] --> B{One user or many?}
    B -- One user --> C[Check that workstation: cable, Wi-Fi, restart, ipconfig]
    B -- Many users / whole store --> D[Run ipconfig on an affected PC]
    D --> E{IP starts with 169.254?}
    E -- Yes --> F[DHCP problem: DHCP server or the path to it. Escalate to network team]
    E -- No --> G{Can you ping the default gateway?}
    G -- No --> H[Local network problem: switch, router or cabling. Check equipment, escalate]
    G -- Yes --> I{Does nslookup work?}
    I -- No --> J[DNS problem: check DNS server settings, try ipconfig /flushdns, escalate]
    I -- Yes --> K{Can you load a public website?}
    K -- No --> L[WAN / ISP or firewall problem: check provider status, escalate]
    K -- Yes --> M{Do internal company apps work?}
    M -- No --> N[Application or company server problem: check status page, escalate to app team]
    M -- Yes --> O[Problem may be resolved or intermittent: document and monitor]
```

### Commands for each layer

| Command | What it tests | What a bad result tells you |
|---|---|---|
| `ipconfig /all` | The PC's IP, gateway, DNS servers, DHCP status | `169.254.x.x` = no DHCP; blank gateway = misconfigured |
| `ping 127.0.0.1` | The PC's own network stack | Failure = problem with this computer's network setup |
| `ping <gateway>` | Reaching the router on the local network | Failure = cable, Wi-Fi, switch or router problem |
| `nslookup <name>` | DNS name lookups | Failure = DNS server down or unreachable |
| `tracert <site>` | Every hop between the PC and a destination | Shows where along the path traffic stops |
| `Test-NetConnection <site> -Port 443` | Whether a website's HTTPS port is reachable, even when ping is blocked | Failure = firewall, ISP or remote server problem |
| `ipconfig /release` + `/renew` | Requests a fresh IP from DHCP | Still `169.254.x.x` = DHCP unreachable |

### Questions a help desk technician should ask first
1. **Scope:** Is it one person, the whole store, or other stores too?
2. **What exactly fails:** Internet, internal apps, point-of-sale, phones, or everything?
3. **When did it start**, and did anything change (updates, power outage, new equipment)?
4. **Is there a known incident?** Check the company status page or IT announcements before troubleshooting further.

---

## 6. Possible causes and how to confirm or rule them out

| Hypothesis | Evidence that would support it | Evidence against it / how to rule it out |
|---|---|---|
| ISP or telecom outage | Store gateway reachable but nothing beyond it; ISP confirms an outage | Other stores on different ISPs also affected |
| Corporate network failure | Many stores lose internal systems at once; VPN or WAN links down | Only one store affected |
| DNS or DHCP failure | `169.254` addresses, or `nslookup` failing while ping by IP works | Normal `ipconfig` and DNS results during the outage |
| Central login / authentication failure | Users can't sign in to apps, but the network itself works | Logins still work |
| Company-wide application or server outage | Network tests pass, but company apps and point-of-sale fail everywhere | Apps work at other locations |
| Security incident | Official company notice; systems taken offline on purpose | No official notice (do not assume this without evidence) |

**Conclusion:** With the information available, I can't confirm a root cause. The public reports point toward a problem wider than one store, which fits a corporate network, application or provider issue better than a single-store hardware failure. Confirming it would need the company's internal incident report.

---

## 7. What I learned

- **Scope first.** "Is it just me or everyone?" changes the entire investigation.
- **Work outward layer by layer.** PC, then local network, then DNS, then internet, then applications.
- **A failed ping is not proof.** Many networks block ICMP. Confirm with a test that uses normal web traffic, like `Test-NetConnection <site> -Port 443` or opening a website, before concluding the internet is down.
- **Tests only describe the moment they run.** Results from a healthy network weeks later can't explain a past outage.
- **Keep facts and guesses separate** in every report, and never claim a cause without evidence.
- **Know when to escalate.** A multi-store outage is beyond a single store's help desk. The job is to gather clear information and pass it to the right team quickly.

---

*Part of my IT support portfolio. See my other projects at [github.com/hashbrwn](https://github.com/hashbrwn).*
