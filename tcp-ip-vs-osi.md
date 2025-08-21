<h1 align = 'center'> OSI vs TCP/IP Model </h1>

**Layering:**
Layering is a technique in computer programming or networks, to divide a problem into small and manageable parts to solve, these manageable parts referred to as layers.
It is especially prevalent in networks.
I am going to explain the 2 most prevalent models in Networking,
- OSI Model
- TCP/IP Model
## OSI:
Open Systems Interconnection (OSI) is standard conceptual model/framework to understand & design network systems. 
It is divided into 7 layers: 
- Application Layer
- Data Link Layer
- Network Layer
- Transport Layer
- Series Layer
- Presentation Layer
- Application Layer

### 1. Application Layer

This simply deals with the physical realm, transmission of raw binary data in physical mediums like, cables, network switch etc. 

### 2. Data link layer: 

This deals with the node-to-node transmission connection, flow & protocol of the data in the network & rules on how data can be transferred across the physical medium effectively. 

### 3. Network layer:  

This layer deals with the transmission of data in the network functionally via routing and assigning logical addressing to nodes. 

### 4. Transport layer: 

This layer ensures transmission of data packets from source host to destination, where flow control, error detection and recovery are ensured so simple effective transport of the data in the network. 

### 5. Session layer:  

Session is a series of time a network is established between nodes. Session layer deals with sessions, it manages establishment and termination of sessions of different nodes. 

### 6. Presentation layer:  

This layer encrypts data and establishes data translation, transmission & compression of data via encoding while converting the data and each layer work into information/data that the application layer accepts. 

### 7. Application layer:  

Application layer implements the network and gives something that the end-user can use. It implements all the previous layers to make it something actionable, enabling file sharing and database & resource access using protocols like HTTPS for web, FTP for simple file transfer. 

#### Example -- WIFI: 

- **Physical Layer** - Wi-Fi Towers, Router & Modem for wireless connection
- Data link layer – Transmission of data within Wi-fi towers & between router and devices 

- **Network Layer** – Establishment of a local network using LAN via router 

- **Session Layer** – It establishes and managing internet sessions between users and sessions of users using a particular service (using a website). 

- **Transport Layer** – Managing the effective transmission of data from Wi-Fi towers to modem to router to the connected divides. 

- **Presentation Layer** - Converts the data into something that the application can understand. 

- **Application Layer** – Provides network services via HTTPS for web and FTP for file sharing and among many others (as HTTPS is the most popular). 