# Network Protocols & Ports


## Whats are Network Ports?
- Ports are virtual endpoints that allows to communicate with each other over a network.
- A port is a 16-bit number and hence can have 65536 ports (2^16), these ports are connected to Internet Protocol (IP), hence every IP address can access every port.
- Ports may be called numeric identifiers of protocols (which are some functions, rulebook etc, that is standardized), these protocols and ports are known by every network or a specific network if the ports are for specifics.
    - Like Port 80 is for HTTP, which is like a guidebook function, extensively explained below: 

## Basic Protocols
A protocol is basically a set of instructions, functions or guidebook for how data should act i.e, transmitted, recieved, sent.
### HTTP: 

HTTP is a specific protocol that governs the rules of sending and requesting data, not actually sending data rather regulating the network to how to send and request data i.e., files, images using methods like (GET, POST), which will return status codes (200 OK, 404 Not Found) etc. It is called the language of the web however it is also present in some client- server communication servers. Its port is 80. 

### HTTPS: 

HTTPS is the secure version of the HTTP, and its port is 443. 

 

### FTP: 

File Transfer Protocol (FTP) is a specific protocol that deals with the communication of files, be it sharing, downloading, saving.
\
\
FTP is provided through an **FTP server** in which files is stored, and users have access of files like *read only / write only* or *full access* decided by the administrator.

As it deals with 2 things, data, files and users the main one being administrator.\
It has 2 ports for 2 different but essential parts of FTP: 

- 20 for Data 
- 21 for the Administrator. 

### DNS: 
Domain Naming System is a system that converts human readable address (domain/ URL) like google.com into machine understandable address also called IP address e.g., 8.8.8.8 for google.

To get a deep understanding of you need to know its record types & its actual working. 

### SSH: 
Secure Shell (SSH) is a cryptographic protocol used for using network services over an unsecured network.

- As its name suggests its specifically for security hence allows **authentication** for example familiar **GitHub SSH keys** which uses public key pair cryptography.
- It is not limited to encryption and includes to encryption of communication, remote access to components or devices like with GitHub SSH keys allows local access to a private repo.
    - As such generally, SSH is for server-client architecture.
- Its port is **22**. 
### RDP: 
Remote Desktop Protocol (RDP), as its name suggests used for remote access management however it is proprietary (a property of Microsoft). As such it is highly compatible with Windows GUIs but can handle GUIs generally, but with lower efficiency. 

RDP protocol allows access to remote devices with GUI, which has fairly simple authentication with username and password, allowing you to control a remote laptop for instance its mouse and keyboard.  

 
<h2 align = 'center'>Difference between SSH & RDP: </h2>

| **SSH**                                                   | **RDP**
|-----------------------------------------------------------|------------------------------------------------------|
| SSH is primarily CLI based.                               | RDP is primarily GUI based.                          |
| Not proprietorship                                        | Microsoft proprietorship                             |
| Based on public pair cryptography but can use passwords.  | Its authentication is simple username and password.  |
| Secure especially with public pair keys                   | Secure but less than SSH.                            |
