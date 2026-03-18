# Cisco Packet Tracer

A **router** connects multiple networks and routes data **between** them. It ensures that data from one network can reach another, enabling communication **within** and **across** networks.

> [!NOTE]
> For understanding, If there is only one network (a single LAN), devices can communicate directly **through cables, switches, or hubs**—no router is required.

Each **port** on a router connects to a **different network**.

The router’s job is to **decide where to send data** based on:

- **Which port** the data arrived on.
- **Destination IP address** inside the data.

Hence, the _physical connection (which port is used)_ helps define **direction**.

However, when you connect to it physically, it does not automatically understand that the connection is made via this port and hence you use/enable this port. which you configure manually.

In short:

- **Ports = physical paths.**
- **Routing table = logic that chooses the path.**

For example,
Configure Router to enable/use `GigabitEthernet0/0` port.

```
en // enable can do configuration

Converts Router -> Router#

Configure terminal -> config t

Router (config)#

Interface GigabitEthernet 0/0 - This may change based on portname

no shutdown
```



#### Accessing CLI Modes

| Mode                 | Prompt                 | Access Method                      | Purpose                                                  |
| -------------------- | ---------------------- | ---------------------------------- | -------------------------------------------------------- |
| **User EXEC**        | `Router>`              | Default mode after boot            | Basic view-only commands (no changes)                    |
| **Privileged EXEC**  | `Router#`              | `enable`                           | Advanced show/debug commands, entry to config mode       |
| **Global Config**    | `Router(config)#`      | `configure terminal`               | Set global router parameters (hostname, passwords, etc.) |
| **Line Config**      | `Router(config-line)#` | `line console 0` or `line vty 0 4` | Configure console or remote access lines                 |
| **Interface Config** | `Router(config-if)#`   | `interface g0/0`                   | Configure a specific interface’s IP or status            |
