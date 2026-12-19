---
title: "Two Stores, the Same WiFi Gateway Address — Carrier-Managed Hotspots and Public-WiFi Risk"
date: 2026-09-27T10:00:00+09:00
tags:
  - security
  - network
  - wifi
  - evil-twin
  - cidr
  - privacy
summary: "Two branches of the same chain, tens of kilometres apart, showed the same gateway IP and netmask, and the same vendor prefix (OUI) in the gateway MAC. This separates what that observation supports from what it does not, sketches a plausible architecture, and covers public-WiFi risks like evil twins and missing client isolation — with defenses."
---

> 🇰🇷 **[이 글의 한국어판 →](/ko/posts/network-recon-public-wifi/)**

> **Type**: Measurement-based network-architecture analysis + public-WiFi threat/defense notes.
> **In one line**: The settings I saw at two stores fit **a WiFi the carrier manages with one standard configuration**, but two locations cannot show that the whole country is one network. Either way, users still have to plan for the classic public-network risks: evil twins and missing client isolation.

> ⚠️ **Scope & ethics**: The concrete observations below come mainly from **connecting normally with my own device and then inspecting my own interface, gateway, and neighbor cache** (passive). Active scanning / interception techniques are described conceptually, assuming a **network you own or are authorized to test**. Third-party device identifiers (names, full MACs) are anonymized.

---

## 1. Observation: Two Locations Tens of Kilometres Apart, One Gateway Address

I connected at two branches of the same chain (branch A and branch B) and checked the interface and gateway.

| Field | Branch A | Branch B | Difference |
| --- | --- | --- | --- |
| My IP | 172.30.A.x | 172.30.B.x | DHCP reassignment |
| Netmask | /12 | /12 | same |
| Gateway IP | 172.30.x.254 | 172.30.x.254 | same |
| Gateway MAC | (masked) | (masked) | **same OUI (first 3 bytes)** |

Parts of the addresses and the MACs are masked so the operator is not identified. The IP comes from DHCP, so it can change on each connection. What matched at both locations was **the gateway IP, the netmask, and the first three bytes of the gateway MAC (the vendor OUI)**. I did not record whether the full MAC matched.

So the observation supports this much: both stores use **equipment from the same vendor with the same addressing**. It cannot tell whether they share one gateway or each have their own identically configured box, because separate networks can reuse the same private IP addresses.

## 2. What the Netmask Tells Us

An IP is 32 bits, and the netmask (`/N`) sets how many leading bits are the "network label."

- **`/12`** = first 12 bits are network → `172.16.0.0 – 172.31.255.255`, about **1,048,576** addresses.
- **`/24`** = first 24 bits are network → e.g. `172.30.5.0 – 172.30.5.255`, **256** addresses.

`172.30.A.x` (branch A) and `172.30.B.x` (branch B) fall in **the same address range under `/12`**. The netmask I observed was `/12`, so that is as far as the evidence goes.

The different third octets might suggest that each location or address pool gets its own `/24` slice, but **that is a guess**. I saw only one address per location, and the netmask my device received was not `/24`.

## 3. Inference: What the Architecture Might Be

Chain stores often do not run their own WiFi; **a carrier installs and manages it**. Some carrier-managed WiFi deployments send store AP traffic to a central site. One architecture that fits the observation is sketched below. **It is an inference, not a configuration I verified.**

```
🌐 Internet
   ↑
Central core (inferred)
 [Wireless Controller WLC] [Central DHCP/AAA] [Shared gateway]
   ↑  Carrier backhaul · tunnel (e.g. CAPWAP / GRE)
   ↑
🏬 Branch A store AP   🏬 Branch B store AP     🏬 Hundreds of other stores
 172.30.A.x           172.30.B.x                  (not checked)
```

In this design, store APs are edge devices while the gateway, DHCP and authentication sit centrally, so every store shows the same gateway address. But **a separate, identically configured box in each store would look exactly the same.** Telling them apart would take the full gateway MAC, more locations, and a comparison of the outbound paths.

**What does handing it to a carrier buy?** Stores need no network staff of their own, and many stores are easier to manage with one configuration. It also makes it easier to offer a separate, encrypted SSID.

## 4. Why It Is Risky

**① A target for evil twins.** A device can treat any WiFi with the same name (SSID) and security type as a saved network and join it automatically. If an attacker stands up a fake AP imitating a widely used SSID, devices can join automatically. MAC addresses can be spoofed too, so **MAC alone cannot distinguish real from fake.** Evil-twin attack and detection has been studied extensively since 2005.

**② Client isolation and cleartext exposure.** If a managed hotspot does not enforce in-store client isolation, customers on the same segment can enumerate each other. Even with isolation on, devices broadcast **their names and shared-service info in cleartext via mDNS/Bonjour (UDP 5353)**. So isolation alone does not fully protect privacy.

## 5. Defenses — What a User Can Do

- **Use the secure SSID** — when a venue offers both an open and a secure SSID, use the secure one (encryption).
- **Always use a VPN** — tunneling makes it hard for a fake AP or another user on the network to read your traffic. It does not stop you from joining a fake AP.
- **Turn off auto-join** — disable "auto-join" for saved public WiFi to prevent auto-connecting to a fake AP.
- **Do sensitive work over cellular** — banking / internal access over LTE/5G when possible.
- **Check for HTTPS** — plaintext HTTP exposes content directly; HSTS blocks SSL stripping.

## 6. Methodology and Ethics

The concrete figures here come mainly from **connecting normally with my own device** and reading my own interface, gateway, and neighbor cache via `ifconfig`/`ip`/`arp` (passive). Active host enumeration (`nmap -sn`) and interception like ARP spoofing must only be done on **a network you own or are explicitly authorized to test**, and appear here only as concept. Third-party device identifiers, the gateway MAC and the operator's name are masked. Whether an active action is permitted is decided by **authorization, not capability**.

## Sources

- [Evil Twin Attack in Wi-Fi Networks: Evolution, Mutation Taxonomy, and Exposure Time Analysis (2005–2026), MDPI Electronics](https://doi.org/10.3390/electronics15153432)
- [DPETAs: Detection and Prevention of Evil Twin Attacks on Wi-Fi Networks, Springer](https://link.springer.com/chapter/10.1007/978-981-16-9012-9_45)
- [WPFD: Active User-Side Detection of Evil Twins, MDPI Applied Sciences](https://www.mdpi.com/2076-3417/12/16/8088)
- [Bypassing WiFi Client Isolation, Pulse Security](https://pulsesecurity.co.nz/articles/bypassing-wifi-client-isolation)
- [You're probably overestimating public Wi-Fi 'client isolation', dev.to](https://dev.to/lafine_systemsdesign/youre-probably-overestimating-public-wi-fi-client-isolation-2ao0)

---

*This post is a study/defense-oriented write-up and does not encourage unauthorized scanning or interception of others' networks or devices. It is not a vulnerability report against a specific operator, but a user-side understanding of public-WiFi architecture.*
