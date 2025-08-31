<h1 align = "center">Explain NAT and PAT with diagrams</h1>

## NAT
Network Address Translation is a networking process which in essence allows translation from private to public and public to private IP.

IPv4 has **32-bit address**, each of which is divided into 4 octets (4*8), which means 4294967296 or 4.2 billion unique addresses, which cannot handle the rapidly increasing IPv4 usage, utimately fueling **IPv4 exhaustion problem**.

- It is primarily used with IPv4 and originally designed and made to solve the _IPv4 fundamental problem_.

![NAT Image](img/NAT_Concept.png)


Here’s how it works: 


```
192.168.1.1 <-> 220.192.1.5
``` 

Now for understanding, for a private IP of network to communicate with other public IP, router is assigned a public IP, which converts the private IP into the public to communicate with the destination and any data toward the host is converted from public to private IP. 

There is also **Dynamic NAT** which simply gives a public IP to every private IP to a pool of public IPs available, still 1 to one, however mapping is temporary. 


>[!NOTE]
> In normal NAT, there can only be conversion from private to public or vice versa, hence why plain version is very limited, hence why multiple private IPs are used.

However there is also a limitation in Dynamic PAT.
Suppose, we have:  
|Users| Available IP |
| -- | -- |
| 192.168.1.11 | 220.192.1.2 |
| 192.168.1.12 | 220.192.1.5 |
| 192.168.1.13 | -- (Empty) |
	
In this,list as you can see the last User IP would not get a public IP only due to limited pool of public IPs. 
This is prevalent in homes, where your router gives one public IP to the network, and assigns private IP to anyone in the house who is connected, this is PAT, a common type of NAT. 

### PAT


Port Address Translation (PAT) is the most common form/type of NAT. It allows assigning of a public IP to a router & router provides private IPs and assigns it as a port in the public IP. 

So, if basically, if this is router IP: 

    200.192.1.5 

& these are the following IP in a network: 

|IP|Port|
|--|--|
192.168.1.11 | 123 |
192.168.1.12 | 453 |

It will be to the router as  
```
192.168.1.11 <-> 200.192.1.5:0123 

192.168.1.12 <-> 200.192.1.5:0453 
```


So, a user session can be mapped via ports, so if that user asks for some data, it is received to the one requesting it only. 


![PAT Concept](img/PAT_Concept.png)

As you can see in the image, that, 2 devices can have the same port number, as their own IP is unique, so it does not cause problems. 


#### Test NAT behavior using public/private IP checker 
This is the private IP of the Wi-Fi: 

(To see private IP: Navigate to Wi-Fi settings.) 


![Setting Preview](img/Wifi-Settings.png)


Now to see public IP, you simply need to see online `findmyIP` websites. 

Either that or run the following command: 

``` 

curl ifconfig.me 

``` 

![Curl command output](img/curl_command.png)