# 📖 Glossary

Acronyms and terms I keep forgetting, in plain words.

| Term | Meaning |
|---|---|
| **IP** | Internet Protocol — the address of a device on a network; can change |
| **MAC** | Media Access Control — the physical address of a network card; normally fixed, can be randomized |
| **LAN** | Local Area Network — a local network (home, office) |
| **WAN** | Wide Area Network — a network covering a large area, like the internet |
| **ISP** | Internet Service Provider — the internet company |
| **Gateway** | The router's IP; the exit door of the local network |
| **DHCP** | Protocol that gives IP addresses to devices automatically |
| **DNS** | Domain Name System — turns names (example.com) into IP addresses |
| **ARP** | Address Resolution Protocol — finds the MAC address of a known IP on the local network |
| **ICMP** | Protocol used by `ping` to test connectivity |
| **TCP / UDP** | Two transport protocols: TCP is reliable and ordered (web, email); UDP is fast and connectionless (DNS, video, QUIC) |
| **Port** | A numbered door inside a device where a service listens (22 SSH, 80 HTTP, 443 HTTPS) |
| **Packet** | A small piece of data traveling on the network, with the sender and receiver |
| **Header** | The control information at the start of a packet (source, destination, flags) |
| **HTTP / HTTPS** | Web protocols; HTTPS is HTTP inside TLS (encrypted) |
| **TLS** | Transport Layer Security — encrypts connections; TLS 1.3 is the current version |
| **Client Hello** | First message of a TLS connection; includes the site name (SNI) |
| **SNI** | Server Name Indication — the site name sent during the TLS handshake |
| **QUIC** | New transport protocol used by HTTP/3, runs over UDP |
| **mDNS / SSDP / NBNS** | Local discovery protocols: devices announcing names and services on the network |
| **Hub / Switch / Router / Access Point / Modem** | See [notes.md](notes.md) |
| **Firewall** | Filters traffic by rules — allows or blocks |
| **Nmap** | Network scanner — "who is on the network and which ports are open" |
| **Zenmap** | Graphical interface for Nmap |
| **Wireshark** | Packet analyzer — records and shows network traffic |
| **OUI** | The first 3 bytes of a factory MAC, which identify the vendor |
| **Random MAC** | A temporary MAC used for privacy; second hex character is 2, 6, A or E |
| **Port scan** | Testing which ports are open on a host |
| **SOC** | Security Operations Center — the team that monitors and responds to incidents |
| **SIEM** | Security Information and Event Management — platform that collects and correlates logs |
| **Penetration test** | Authorized simulation of an attack to find weaknesses |
| **Broken Access Control** | A flaw where a restricted page or action is accessible without permission |
