# MAC Addresses vs IP Addresses (Extra Reading)

## 1. What are MAC and IP addresses?

Devices use two types of addresses to communicate over networks:

| | MAC address | IP address |
|---|---|---|
| Layer | Layer 2 (Data Link) | Layer 3 (Network) |
| Purpose | Identifies a network interface for delivery over the current network link. | Identifies a device's network location so data can be routed towards its destination. |
| Assigned to | Network interface | Network interface |
| Changes across networks? | Normally stays the same per interface. | A device's private IP normally changes when connecting to a different LAN. |

**Easy way to remember:**

- **IP address:** Where does the data ultimately need to go?
- **MAC address:** Which network interface should receive the data on the current network link?

### How are IP packets and frames related?

An IP packet (Layer 3) is carried inside a Layer 2 frame.

There are two common types of Layer 2 frames:

- **Ethernet frame:** Used for wired Ethernet connections.
- **Wi-Fi frame:** Used for wireless Wi-Fi connections.

Both carry IP packets and contain MAC addresses used for delivery over their respective network links.

### Why do we need MAC addresses?

Imagine Laptop A wants to send data to Laptop B across the internet.

- **IP address:** Identifies the ultimate destination (B).
- **MAC address:** Identifies the next device that should receive the frame on the current network link.

For example:

```mermaid
flowchart LR
    A["Laptop A"] -->|"Frame addressed to Router 1"| R1["Router 1"]
    R1 -->|"New frame addressed to Router 2"| R2["Router 2"]
    R2 -->|"New frame addressed to Router 3"| R3["Router 3"]
    R3 -->|"New frame addressed to B"| B["Laptop B"]
```

At each router:

1. The router examines the destination IP address to determine where the packet needs to go.
2. It determines the next hop.
3. It creates a new Layer 2 frame addressed to that next hop's MAC address.
4. The next router receives the frame and repeats the process.

**Key point:**

- The IP packet's source and destination IP addresses normally remain the same throughout routing.
- The MAC addresses change at each routed hop because a new Layer 2 frame is created for the next network link.

> **Nuance:** IP addresses normally stay constant across routed hops, but NAT can modify them. The diagram illustrates ordinary routing without NAT.

## 2. How do MAC and IP addresses work together?

### Case 1: Two devices communicating within the same LAN (wired Ethernet)

Assume:

- Laptop A and Laptop B are connected to the same LAN using Ethernet cables.
- A switch connects both laptops.
- No Wi-Fi AP (access point) is involved.

| | Laptop A | Laptop B |
|---|---|---|
| Private IP | `192.168.1.10` | `192.168.1.20` |
| MAC address | `AA:AA` | `BB:BB` |

**How communication works:**

1. A uses B's IP address (`192.168.1.20`) to identify the intended destination.
2. A uses ARP (Address Resolution Protocol) to find the MAC address associated with B's IPv4 address.
3. B replies with its MAC address (`BB:BB`).
4. A sends an Ethernet frame containing the IP packet:
   - **IP packet:**
     - Source IP: A's IP address.
     - Destination IP: B's IP address.
   - **Ethernet frame:**
     - Source MAC: A's MAC address.
     - Destination MAC: B's MAC address.
5. The switch forwards the frame to B based on B's MAC address.

**Important:** A standard Layer 2 switch does not change the source or destination MAC addresses.

**Note:** IPv6 uses Neighbor Discovery (NDP) instead of ARP to discover a device's MAC address.

### What if the LAN uses Wi-Fi instead?

Assume A and B are connected to the same Wi-Fi AP, which is usually built into the home router.

Wi-Fi uses Wi-Fi frames instead of Ethernet frames. The simplified delivery looks like this:

**First frame (A -> AP):**

- IP packet:
  - Source IP: A's IP address.
  - Destination IP: B's IP address.
- Wi-Fi frame:
  - Transmitter MAC: A's MAC address.
  - Receiver MAC: AP's MAC address.
  - Destination MAC: B's MAC address.

**Second frame (AP -> B):**

- IP packet: Still has A's IP as the source and B's IP as the destination.
- Wi-Fi frame:
  - Source MAC: AP's MAC address.
  - Destination MAC: B's MAC address.

The AP receives the first frame and forwards the IP packet to B in a new frame.

### Case 2: Two devices communicating across different networks

Assume Laptop A and Laptop B are connected to completely different networks, each with its own router. B must have a publicly reachable IP address or be reachable through something like a VPN.

**How communication works:**

1. A uses B's IP address as the destination.
2. A recognises that B is outside its LAN, so it sends the data to its default gateway (router).
3. A sends an Ethernet frame containing the IP packet:
   - **IP packet:**
     - Source IP: A's IP address.
     - Destination IP: B's IP address.
   - **Ethernet frame:**
     - Source MAC: A's MAC address.
     - Destination MAC: A's router's MAC address.
4. A's router forwards the IP packet towards B using its destination IP address.
5. At each routed hop, the Layer 2 frame is replaced with a new frame containing MAC addresses for the next network link.
6. When the data reaches B's LAN, the network equipment delivers it to B using B's MAC address.

**Key point:**

- IP allows routers to forward packets across different networks towards B.
- MAC addresses allow each frame to reach the next device on its network link.
- A's MAC address is only used on the first link (A to A's router). It is not used to directly reach B across the internet.

## 3. Why do IP addresses change while MAC addresses usually stay the same?

**IP addresses:**

- Private IP addresses are normally assigned through DHCP by the network's router.
- When a device connects to a different LAN, it normally receives a different private IP address because each LAN assigns its own addresses.

Example:

| | Home Wi-Fi | Hotel Wi-Fi |
|---|---|---|
| Laptop's private IP | `192.168.1.10` | `10.0.0.15` |

**MAC addresses:**

- Associated with a network interface, such as a laptop's Wi-Fi adapter.
- Normally stay the same when connecting to different networks.
- Can change if manually changed or randomised by the operating system for privacy.
- A device with multiple network interfaces, such as Wi-Fi and Ethernet, generally has a separate MAC address for each interface.

## 4. Summary

| | IP address | MAC address |
|---|---|---|
| Layer | Layer 3 | Layer 2 |
| Main purpose | Routes data towards its destination across networks. | Delivers frames over the current network link. |
| Same LAN | Identifies the intended destination. | Identifies the destination interface for frame delivery. |
| Different networks | Allows routers to forward packets across networks. | Identifies the next device on each network link. |
| Changes across networks? | Private IP normally changes. | Normally stays the same per interface. |

**Remember:**

- **IP = Where does the data ultimately need to go?**
- **MAC = Which device should receive the frame on this network link?**

We need both because IP addresses allow packets to travel across networks, while MAC addresses allow frames to be delivered over individual network links.
