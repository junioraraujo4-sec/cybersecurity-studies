# 🌐 Networking Notes

## What is Networking?

- Network = two or more devices connected sharing information
- The internet is the biggest network in the world (a network of networks)

### Device Identifiers

| Identifier | Description |
|---|---|
| **IP Address** | Device address on the network (e.g. `192.168.1.10`) — can change |
| **MAC Address** | Physical identifier of the network card (e.g. `a4:c3:f0:85:ac:2d`) — usually fixed to the hardware, but can be changed. Phones and laptops use **random MAC addresses** for privacy |

### Ports (quick note)

- An IP finds the device; a **port** finds the service inside it
- Common ports: 22 (SSH), 53 (DNS), 80 (HTTP), 443 (HTTPS)

---

## Intro to LAN

- **LAN** = Local Area Network (home, office, school)

### Main Equipment

| Equipment | Function | Layer |
|---|---|---|
| **Hub** | Repeats every packet to all ports — old and insecure | Physical |
| **Switch** | Connects devices inside the same local network and sends each packet only to the right port | Data link (MAC) |
| **Router** | Connects different networks, links the LAN to the internet and forwards by IP | Network (IP) |
| **Access Point** | Enables wireless connection (Wi-Fi) | Data link |
| **Modem** | Converts the ISP signal (fiber/cable) and delivers internet to the router | Physical |
| **Firewall** | Allows or blocks traffic by rules; first line of defense, but only one | — |

### Client-Server Model

- **Client** asks for information or a service
- **Server** answers the request

### Network Topologies

| Topology | How it works | Status |
|---|---|---|
| **Star** ⭐ | All devices connect to a central point (switch) | Most used today |
| **Bus** 🔴 | All devices share one central cable | Old — if the cable breaks, everything stops |
| **Ring** 🟡 | Each device connects to the next in a circle | Old — unstable |

---

## Security Lessons

- A switch sends a packet only to the destination MAC. That is why a packet capture on one PC does not see the other PCs' traffic.
- Wi-Fi works like a switch: each device receives only its own unicast frames. Broadcast and
