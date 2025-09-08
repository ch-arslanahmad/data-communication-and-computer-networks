<h1 align=center>Explore PPTP, L2TP, IPsec, SSL/TLS tunneling</h1>

### VPN

VPN is Virtual Private network is a private network that makes you private & secure and routes traffic and makes you anonymous.

VPN networks are established primarily via tunneling protocols.

### Tunneling protocols

Tunneling protocols are protocols that provide a virtual link, tunnel for a connection between a device to a network and allowing transmission of data securely along the tunnel.

Some of the following tunneling protocols are:

#### PPTP

PPTP *(Point-to-Point Tunneling Protocol)* is a network protocol used to establish a secure VPN connection over the internet. It is now obsolete however, due to weakest encryption, you can even find tools to decrypt them, which are only a search away, however cheaper & easier to setup and is available in every VPN.

#### L2TP

*Layer 2 Tunnel Protocol* is an improved version of PPTP (offers double encapsulation), but is still unreliable on it's own, due to relating to PPTP, it does not have built-in security and hence requires **IPsec suite** for security.

Its primary role is not to encrypt data rather transfer data securely in a network tunnel and the encryption is handled by IPsec.

As it, by itself is not secure at all and requires IPsec to be securely usable and hence-why it is more complex and expensive to setup than PPTP.

#### IPsec

IPsec is an advanced tunneling protocol as it allows encryption of not only the message and data and tunnel but also the sender and receiver IP, it offers 2 modes:

- **Transport** – encryption of message only.
- **Tunnel** – encryption of everything including message and IP.

#### SSL/TLS tunneling

SSL (Secure Sockets Layer)/TLS (Transport Layer Security) are both essentially same protocols in which TLS is the more modern but the wording is used synonymously for a protocol that makes a secure connection between server and client. They are popular in web but can be used in VPNs. By using those on tunnels to encrypt data to provide a secure connection and it is also the modern protocol for VPNs and websites.
