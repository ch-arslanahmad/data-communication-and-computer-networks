# Subnetting 

### Subnet Mask 
Subnet mask is simply a mask that tells which part tells the server/network and which part tells the individual devices on the network, implying the maximum number of devices in a network 
### CIDR notation 
CIDR notation is a short way to represent IP address with subnet mask. Like /24 means first 24 bits are for identifying network, remaining are 8 bits of addresses. 
192.168.1.0/24 
In binary: 1100 0000 . 1010 1000 . 0000 0001 . 0000 0000 
As you can see, in binary /24 in subnet tells that first 24 bits are for identifying network. The remaining are 8 bits. 
24 is in CIDR notation of subnet mask of 255.255.255.0.
```
 192.168.1.0 /24 
|__________| |__| 
IP Address | Subnet Mask 
```
This also helps in finding total usable hosts/addresses. 
