# 🔎 Nmap Notes

**Nmap** = Network Mapper. It is a network scanner.
Think of it as a **census**: it asks "who is on this network and what are they offering?"

> Only use Nmap on your own devices or on targets where you have written permission.

## 1. Host discovery — who is on the network?

```bash
nmap -sn 192.168.0.0/24
```

- `-sn` = no port scan, just check which hosts are online (ping scan)
- `/24` = the whole local network (254 possible addresses)
- Output shows each host's IP, MAC address and the hardware vendor
- Some devices block ping and do not appear. A MAC address is missing when the response did not include it (for example, across a router or VPN)

## 2. Port scan — what services are open?

```bash
nmap -sT -p 22,53,80,443,631,8009,9100 192.168.0.0/24
```

- `-sT` = TCP connect scan (does not need administrator privileges)
- `-p` = list of ports to test
- Useful home ports to recognize:

| Port | Service | Often found on |
|---|---|---|
| 22 | SSH | Linux machines, Raspberry Pi |
| 53 | DNS | Routers |
| 80 / 443 | HTTP / HTTPS | Routers, cameras, web config pages |
| 631 | IPP (printing) | Printers |
| 8009 | Cast | Chromecast / Google devices |
| 9100 | RAW printing | Printers |

## 3. Service and version detection

```bash
nmap -sV 192.168.0.101
```

- `-sV` tries to identify the service and its version on each open port
- Useful to know what a device is, but it sends more probes — keep it to your own lab

## 4. Reading the output

Typical line for a host:

```
Nmap scan report for 192.168.0.101
Host is up (0.0030s latency).
MAC Address: XX:XX:XX:XX:XX:XX (Unknown)
```

- **Host is up** → the device answered
- **MAC Address** → the physical address of the network card
- **(Unknown)** as vendor → the MAC is probably randomized
- Some lines have no MAC at all → it answered through the gateway or a virtual adapter

### MAC address: real or random?

Look at the **first block** of the MAC:

- Second character is **2, 6, A or E** → local/random MAC (privacy)
- Second character is **0, 4, 8 or C** → factory MAC (vendor is in the first 3 bytes)

| MAC example | Type |
|---|---|
| `A4:C3:F0:85:AC:2D` | Factory (A4 → second char = 4) |
| `06:91:D5:DF:2E:67` | Random (06 → second char = 6) |

## 5. Nmap vs Zenmap

- **Nmap** — the command-line tool, precise and always up to date
- **Zenmap** — a graphical interface for Nmap, easier to see the result of a scan

## What I learned with it

- `nmap -sn` on my home network showed all connected devices
- Comparing two scans, with one device disconnected, told me which IP belonged to which device
- A device with a random MAC cannot be named by its vendor, so I had to identify it by behavior (turning Wi-Fi off/on, checking network messages)
- Nmap is a **census**: it says who is there. It does not show what devices do on the internet — that is a packet capture job (see [wireshark.md](wireshark.md))
