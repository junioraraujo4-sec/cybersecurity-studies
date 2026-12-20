# 🦈 Wireshark Notes

**Wireshark** = packet analyzer. If Nmap is the census (who is there), Wireshark is the **camera**: it records what happened on the network.

> Capture only networks you own or are authorized to test. Capturing other people's traffic without permission is a crime.

## The window

- **Capture options** — choose the network interface: Wi-Fi, Ethernet, or a virtual adapter
- **Columns**: No., Time, Source, Destination, Protocol, Length, Info
- **Display filter** — the bar on top. It only hides packets; it does not delete them
- **Color rows** — TCP, DNS, ARP, TLS and others have different colors

## Filters I use

| Filter | What it shows |
|---|---|
| `dns` | Name lookups: which site a device tried to reach |
| `arp` | Devices asking "who has this IP?" — good for mapping the local network |
| `dhcp` | Which device got which IP from the router |
| `icmp` | Ping traffic |
| `tls.handshake.type == 1` | TLS Client Hello — the start of encrypted connections, with the site name |
| `ip.addr == 192.168.0.110` | Traffic to or from one device |
| `ip.src == 192.168.0.110` | Traffic from one device |
| `tcp.port == 443` | HTTPS traffic |
| `mdns \|\| ssdp \|\| nbns \|\| dhcp` | Local device names and discovery messages |
| `dns \|\| arp \|\| dhcp \|\| icmp` | Basic network noise, good for a first look |

The image of a filter is in the **green bar** of the window. If it turns **red**, the filter has a syntax error.

## DNS — the name of the site appears

When a device opens a site, it first asks DNS to translate the name to an IP:

```
192.168.0.110 → 192.168.0.100  DNS  Standard query   A example.com
192.168.0.100 → 192.168.0.110  DNS  Standard query response A 93.184.216.34
```

So even with a single device, `dns` shows **which domains** were requested.

A site usually has **several IPs** (load balancers, CDNs) — the same name may return different addresses.

## TLS and HTTPS

- Opening a website now uses **TLS 1.3** (port 443)
- The **Client Hello** is the first packet of the handshake. It carries the **SNI** — the site name
- After the handshake, everything is encrypted. Passwords, messages, pages: not visible
- That is why we see the *site*, not the *content*
- **QUIC** (HTTP/3) runs over UDP, not TCP. It also hides content, and in current Wireshark versions the SNI inside QUIC may not be readable

## Why I do not see other devices

- A **switch** delivers each unicast packet only to the destination port
- **Wi-Fi** works the same way for unicast
- Promiscuous mode does not override this in normal home networks
- Broadcast and discovery messages (ARP, mDNS, SSDP, DHCP) are visible, because they are sent to everyone
- To see phone traffic in Wireshark, connect your **own** phone to your Windows Mobile Hotspot and capture on the hotspot adapter (e.g. "Local Area Connection* X"). The PC then forwards the phone's traffic and sees it

## Home lab: hotspot

1. Turn on **Mobile Hotspot** in Windows settings
2. Connect your own phone to it
3. In Wireshark, capture on the hotspot adapter
4. Filter `dns` to see the sites requested by the phone
5. Filter `tls.handshake.type == 1` to see the encrypted connections and their server names
6. Stop the capture and keep only the packets you need (File → Export Specified Packets)

## What I learned

- ARP + DHCP reveal the local network: device IP ↔ MAC ↔ hostname
- DNS reveals the domain, not the page
- TLS 1.3 hides the content, but the SNI shows the destination site
- A sanitized screenshot is good portfolio material: hide your IPs, MACs and names first
