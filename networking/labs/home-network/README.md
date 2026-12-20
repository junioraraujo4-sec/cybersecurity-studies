# My home network diagram

Hands-on networking fundamentals exercise: I found out which devices are on my home network and drew how they connect.

![Diagram of my home network](rede-casa.svg)

## Why I did this project

I am learning networking and security from scratch, in practice. To understand how a network works, I first needed to see my own network: how many devices exist, how they connect and where the traffic goes. This is the result of that observation.

## How I found the devices

1. **`ipconfig /all`** — saw the details of my computer: IP, subnet mask, default gateway, DNS and the MAC address of the network adapters.
2. **`nmap -sn 192.168.190.0/24`** — listed the active hosts on the network, with the IP and MAC of each one.
3. **`ping -a`** and **`arp -a`** — tried to see the device names.
4. **MAC analysis** — checked the vendor prefix and noticed random MACs (devices that hide the vendor).
5. **Wireshark** — watched my computer's traffic and general network messages (ARP, mDNS, SSDP, DHCP) to understand what is possible to see without invading anyone's privacy.

## What each device does

| Device | What it does | Layer |
|---|---|---|
| Internet (ISP) | External network, not trusted | — |
| Modem | Receives the signal from the provider (fiber/cable) and delivers the internet to the router | Physical |
| Wi-Fi router | Hands out IPs (DHCP), resolves names (DNS), is the gateway and has a built-in firewall | Network |
| Access point | Wi-Fi emitter, inside the router itself | Data link |
| Notebook (Wi-Fi) | My computer connected to the wireless network | Data link |
| Phone 1 and Phone 2 | Family phones connected to Wi-Fi (they use a random MAC) | Data link |
| Smart device | Device connected to the Tuya platform (plug, bulb or camera) | — |
| Unknown 1 and Unknown 2 | Devices seen by Nmap that I could not identify | — |

## What I learned about security

- The **hub** repeated everything to every port, so anyone could listen to other people's traffic. The **switch** uses a MAC ↔ port table and delivers each packet only to its owner.
- **Wi-Fi** works in a similar way to a switch: each station receives only its own packets. That is why, in Wireshark, I see my PC's traffic and general messages (broadcast, ARP, mDNS), not the content of the phones.
- The **router has a built-in firewall**, but the firewall is only one of the defenses. On my network, the router panel is protected by a password.
- The **default gateway** is the IP of the router. Home devices talk to the router first; the router decides what goes out to the internet.
- **HTTPS/TLS** protects the content of connections. You can see *which* site was accessed through DNS and the handshake, but not what the person typed, the password or the message.
- **Random MAC**: modern phones change their MAC address so they do not reveal the vendor. It is a privacy feature.
- **Network diagram**: drawing the network helps to visualize the architecture and to think about where the points that need protection are.

## Privacy

The IP addresses of the machines, the MAC addresses and the real device names were replaced by generic labels. Only the private network range (`192.168.190.0/24`) is mentioned, because it does not identify anyone.

## Files

| File | Description |
|---|---|
| `rede-casa.drawio` | Editable diagram (open it in [draw.io](https://app.diagrams.net) or in VS Code with the Draw.io extension) |
| `rede-casa.svg` | Diagram image used in the README |
| `README.md` | This file |
