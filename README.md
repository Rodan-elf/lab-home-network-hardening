# Home Network Hardening Lab

## Overview

This lab documents the security hardening of a friend's home network built around a Swisscom router. The network had no LAN-connected devices > all traffic ran over two wireless networks (2.4 GHz and 5 GHz). Upon initial assessment, all devices >> including smartphones, laptops, and smart home appliances (oven, washing machine, etc.) were sharing the same wireless networks with no isolation between them.

The objective was to segment trusted personal devices from untrusted IoT appliances, harden access credentials, improve wireless security, and tighten the firewall policy.

> This was my first hands-on network hardening engagement on a real-world environment.

---

## Initial State > Findings

| Finding | Risk |
|--------|------|
| All devices (personal + IoT) on the same WLAN | Flat network > no lateral movement barrier |
| Default router admin IP unchanged | Reduces obscurity, easier to target |
| Weak or default credentials on router and WLANs | Trivial unauthorized access |
| WPA3 not enabled despite hardware support | Unnecessary exposure to known WPA2 vulnerabilities |
| No network separation for guest or IoT traffic | Any compromised appliance has direct access to personal devices |
| Firewall running in default (permissive) mode | Inbound attack surface unnecessarily wide |

---

## Actions Taken

### 1. Router Access Hardening
- Changed the default router admin IP address to a non-standard value to reduce predictability
- Replaced the admin password with a strong, randomly generated credential managed in **Bitwarden**

### 2. Wireless Network Reconfiguration

#### Trusted Networks (2.4 GHz and 5 GHz)
- Renamed both SSIDs to non-identifying names
- Disabled SSID broadcast on both networks (hidden)
- Replaced passwords with strong, randomly generated credentials via **Bitwarden**
- Enabled **WPA3** on both networks (was not enabled by default which was surprising for me)

#### Guest Network (IoT Isolation)
- Enabled the built-in guest WLAN
- Renamed the guest network to the original name of the principal 2.4 GHz SSID
- Set guest network to always broadcast (visible)
- Assigned a new password via **Bitwarden**
- All IoT devices (oven, washing machine, and other smart appliances) were reconnected to this network

### 3. Device Reassignment

| Device | Network |
|--------|---------|
| Laptop | Trusted 2.4 GHz (hidden) |
| Smartphone | Trusted 5 GHz (hidden) |
| Smart appliances (IoT) | Guest WLAN (broadcast, isolated) |

### 4. Firewall > Strict Mode

The firewall was switched from its default configuration to strict mode. The policy allows outbound-initiated traffic on known, necessary protocols and blocks unsolicited inbound connections.

**Permitted protocols:**

| Protocol | Port | Purpose |
|----------|------|---------|
| DNS | 53/UDP | Domain name resolution |
| DHCP | 67–68/UDP | IP address assignment |
| HTTP | 80/TCP | Unencrypted web traffic |
| HTTPS | 443/TCP | Encrypted web traffic |
| NTP | 123/UDP | Network time synchronization |
| IMAP (SSL) | 993/TCP | Encrypted email retrieval |
| SMTP (TLS) | 587/TCP | Authenticated email sending |
| DoH | 443/TCP | DNS over HTTPS |
| ICMP | - | Network diagnostics (ping, traceroute) |

All other unsolicited inbound traffic is blocked by default.

### 5. WPA3 Enforcement

WPA3 was not enabled by default on the Swisscom router despite the hardware supporting it. It was enabled across all three wireless networks. WPA3 provides stronger encryption and protection against offline dictionary attacks compared to WPA2.

---

## Result

| Area | Before | After |
|------|--------|-------|
| Network segmentation | Flat >> all devices shared | Personal and IoT traffic isolated |
| Admin credentials | Default / weak | Strong, Bitwarden-managed |
| WLAN credentials | Default / weak | Strong, Bitwarden-managed |
| SSID visibility | All broadcast | Trusted networks hidden, guest visible |
| Wireless encryption | WPA2 | WPA3 |
| Firewall | Default permissive | Strict mode, protocol allowlist |

---

## Reflection

The most surprising finding was that **WPA3 was disabled by default** on a 2025 modern consumer router >> meaning the hardware was capable of stronger security but shipped in a weaker configuration out of the box. This reinforced that default states should never be trusted, even on recent hardware.

The guest network inversion >> repurposing the guest WLAN as the IoT network and giving it the original visible SSID > was an effective way to transparently migrate IoT devices without reconfiguring each one manually, while simultaneously hiding the real trusted networks from casual visibility.

This was my first real-world network hardening engagement and the most valuable takeaway was that meaningful security improvements do not always require advanced tooling, disciplined configuration and a clear segmentation strategy go a long way.

---

## Post-Engagement Analysis

After reviewing the work completed, several weaknesses and missing controls were identified. This section documents them as part of an honest assessment of the engagement.

### Identified Weaknesses

**SSID hiding does not constitute a security control.**
When a device attempts to connect to a hidden network, it actively broadcasts the SSID name in its probe requests. Any passive Wi-Fi scanner in the vicinity will reveal the network name within seconds. SSID hiding provides superficial obscurity at best and should not be considered a protective measure. The trusted networks remain hidden for convenience but are not relied upon as a security layer.

**WPA3 may be running in transition mode.**
Consumer routers (including Swisscom hardware) typically default to WPA2/WPA3 mixed mode to preserve compatibility with older devices, even when WPA3 is enabled. In transition mode, WPA2 downgrade attacks remain theoretically possible. The router configuration should be reviewed to determine whether WPA3-only mode is available and feasible given the current device inventory.

**HTTP outbound traffic remains permitted.**
Port 80/TCP is included in the current firewall allowlist. For a personal home network in 2025, outbound plain HTTP is largely unnecessary > the vast majority of web traffic runs over HTTPS. Blocking port 80 outbound would eliminate the possibility of unencrypted traffic leaving the network. The main exception is certain IoT devices that still use HTTP for cloud communication or firmware updates, which is itself a behavior worth knowing about.

**Router firmware updated?**
An unpatched router retains all known vulnerabilities in its current version regardless of any other configuration changes applied. Verifying and updating firmware should be treated as a prerequisite step in any hardening operation.

**Guest network client isolation.**
Consumer router implementations of guest networks vary significantly. Some allow lateral communication between guest devices even when isolation is advertised. AP isolation (client isolation) on the guest WLAN should be explicitly verified in the Swisscom interface rather than assumed to be active.

**IoT device-level hardening.**
Segmenting IoT devices onto the guest network prevents them from reaching personal devices, but the appliances themselves were not hardened. Smart home devices commonly ship with default credentials and rarely receive firmware updates. A compromised IoT device on an isolated segment cannot pivot to the laptop or phone, but it can still exfiltrate data externally or be enrolled into a botnet. Default credentials should be changed and firmware updated on each device where the interface allows it.

### Missing Controls

**No DNS filtering is in place.**
There is currently no visibility into domain resolution activity on any network segment. A DNS filtering solution >> either self-hosted (Pi-hole) or cloud-based with no hardware requirement (NextDNS) would provide blocking of known malware domains and trackers and a query log that makes anomalous device behavior visible. This is particularly relevant for IoT devices, which are known to communicate with unexpected external destinations.

**No ongoing monitoring mechanism exists.**
The hardening performed represents a point-in-time improvement. There is currently no process to detect new devices joining the network, configuration regressions introduced by firmware updates, or anomalous device behavior over time. A minimal recurring practice (such as a monthly review of the router's connected device list and a periodic network scan) would provide basic detection capability going forward.

### Risk Summary

| Item | Priority |
|------|----------|
| Verify WPA3-only mode (not transition) | High |
| Update router firmware | High |
| Confirm guest AP isolation is active | High |
| Harden IoT device credentials and firmware | High |
| Block outbound HTTP (port 80) | Medium |
| Deploy DNS filtering | Medium |
| Establish periodic monitoring routine | Medium |
| Treat SSID hiding as obscurity only, not security | Low |
