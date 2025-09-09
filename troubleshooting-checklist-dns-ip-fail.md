# Create troubleshooting checklist for: DNS fail, IP conflict 
### DNS fail:
DNS fail is an error in which a DNS server is unable to translate a URL into an IP: 

It is mostly due to the following reasons: 
- #### Poor Internet Connection 
The failure may be due to poor internet connection given, to double check you can try opening any site or in the terminal, 
```
ping 8.8.8.8
```
If you get a reply, internet is working properly.
- #### Unreachable DNS or wrong DNS settings
Wrong Settings or DNS server IP added, hence double check that. 
- #### DNS server overloaded 
Server maybe overloaded with request (rare) but possible, try changing the DNS server to google, Cloudflare etc. 
To do that, go to terminal to type:
```navigation
ncpa.cpl
```
Then go to the Wifi/Ethernet Properties > Internet Protocol Version (TCP/IP).
Then change DNS according to your liking:
![Change DNS](img/DNS-change.png)
- #### Corrupted DNS cache
Sometimes, DNS cache causes corruption in DNS server, hence remove it.
Type in terminal with administrator access:
`ipconfig /flushdns`
- #### Check Firewall Settings
Check settings to see if DNS port 53 is not blocked.
Type the following in the terminal to get the setting:
`wf.msc`
Navigate to Inboud/Outbound rules to see if DNS port is blocked or no.

### IP Conflict
IP conflict happens when two IPs are assigned same IP and conflict is made when either of the request/recieve data.

As we know IP can be:
- Static
- Dynamic

In case of Dynamic, you can simply either do:
- #### Reboot Router
Sometimes simply rebooting router, solves the problem.
- #### Release, Renew IP
You can do that by the following command:
```
ipconfig /release
ipconfig /renew
```
In case of static, either:
- #### Convert IP to dynamic
This can be a temporary solution sometimes as some devices may require static IP like for server for instance. Hence the next option is better.
- #### Change the static IP
