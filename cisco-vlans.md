How to make VLANs in Cisco Packet Tracer?

```terminal
configure t
vlan n
name vlan_name
exit
```

A **trunk** is a switch port configured to carry **traffic for multiple VLANs** between switches or between a switch and a router.
Key points:
1. **Purpose:**
    - Normal access ports carry traffic for **only one VLAN**.
    - Trunk ports can carry traffic for **many VLANs simultaneously**, allowing VLANs to span multiple switches.