# Part 2: How devices connect to the internet

## 8. Network interface

A network interface is the connection point that allows a device to communicate with a network.

There are two types:

- **Physical**: Actual hardware, such as a Wi-Fi adapter or Ethernet port.
- **Virtual**: Software-created interface, such as a VPN or WSL network interface.

## 9. Connecting devices within a LAN

Devices connect to a LAN through network equipment:

- **Switch**: Connects wired devices within a LAN and forwards data to the intended device.
- **Wi-Fi access point (AP)**: Allows wireless devices to connect to a LAN over Wi-Fi. Usually built into a home router.

## 10. DHCP (Dynamic Host Configuration Protocol)

Automatically assigns IP addresses and other network settings to devices when they join a network.

Example: When your laptop connects to your home Wi-Fi, your router's DHCP service assigns it a private IP address.

## 11. Router

Connects different networks and forwards data based on destination IP addresses.

Example: Your home router connects your home LAN to the internet.

## 12. NAT (Network Address Translation)

Allows multiple devices on a private LAN to share one public IP address when accessing the internet.

Example:

- Your laptop has a private IP address.
- Your router has a public IP address.
- NAT translates your laptop's private IP address to the router's public IP address for outgoing internet traffic.
- When a response arrives, the router uses its connection-tracking information to forward it to the correct device.

## 13. How a browser accesses a website

The following sequence brings these concepts together:

```mermaid
sequenceDiagram
    participant U as User
    participant B as Browser
    participant D as DNS
    participant R as Home Router
    participant S as Web Server
    U->>B: Enter google.com
    B->>D: Find IP address for google.com
    D-->>B: Return server IP address
    B->>R: Send HTTP request to Google's IP
    R->>R: NAT translates private IP to public IP
    R->>S: Forward request over the internet
    S-->>R: Return website resources
    R->>R: NAT maps response to laptop
    R-->>B: Forward response
    B->>B: Render the web page
```

Important concepts:

- **HTTP (Hypertext Transfer Protocol)**: Protocol browsers and web servers use to communicate.
- **HTTPS (HTTP Secure)**: Secure version of HTTP that encrypts communication using TLS.
- **Request**: Browser asks the server for a resource, such as a web page.
- **Response**: Server returns the requested resource, such as HTML, CSS or JavaScript.
- **Rendering**: Browser processes the returned HTML, CSS and JavaScript to display the web page.

Note: The diagram is intentionally simplified. DNS lookups may use cached results, and HTTPS adds a TLS handshake before the browser sends its HTTP request.

We'll cover MAC addresses vs IP addresses, and how devices deliver data to each other within a LAN, in a separate document.
