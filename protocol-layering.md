# Protocol Layering

Protocol layering **is modularity** applied to communication systems.

Each layer is a **module** with a clear role and interface.

- Layers above don’t need to know _how_ lower layers work.
- Layers below don’t need to know _why_ upper layers need data.

In data communication, “layering” is the modular design principle that separates concerns and simplifies complexity.

---

## Advantages of Protocol-Layering

Protocol layering enables us

- divide a complex task into several smaller and simpler tasks.
- due to modularity, easy to change/remove or add stuff to communication.
- easy to Use, Understand & Debug due to each layer doing their tasks only.
- some-where, not all layers or actions/functions and hence you use only certain layers for the task required. For example, a **router** uses:

  - **Physical layer** – for signal transmission
  - **Data Link layer** – for local frame delivery
  - **Network layer** – for routing packets between networks

Higher layers (Transport, Application) are not needed by routers, showing how layering simplifies design and operation. You will learn about these layers in detail later.

## Principles

### First Principle — Bidirectional capability

Each layer must handle **both directions** of communication.  
Example:

- Layer 3 (Network) sends data one way and receives data the other way.
- Layer 2 (Data Link) encrypts data when sending, decrypts when receiving.
- Layer 1 (Physical) transmits and receives signals.

→ So every layer must be able to “talk” and “listen.”

### Second Principle — Same-layer objects must match

Each layer on both ends must handle **the same type of data**.  
Example:

- Layer 3 ↔ Layer 3: both deal with _plain data_.
- Layer 2 ↔ Layer 2: both deal with _encrypted data_.
- Layer 1 ↔ Layer 1: both deal with _signals or mail pieces_.

→ So corresponding layers on each side must agree on what kind of data they handle and how like text, audio etc.

## Logical Connection

Even though layers on both ends are not directly connected, they basically interact with each other.

Like, for example, in the figure below, physically speaking, only _physical layer_ is physically connected.

Data-link, processes the data to be used for transmission by data like error, flow control, framing (adding headers), addressing (MAC in frame) etc

On the other hand, performs error checking and reversing operations of what data-link receiver layer did. So even though not physically, but they are interacting logically, hence logically connected like doing action based on what the previous one did of the same level, and this will work the same if roles were reversed.

![OSI-Layers](https://tlubbers.gitbooks.io/data-communications/content/img/ch2-logicalconnections.png)

[Now Learn: ( TCP/IP Layer — OSI Layers )](https://github.com/ch-arslanahmad/data-communication-and-computer-networks/blob/main/tcp-ip-vs-osi.md)

## Glossary

[[networks-fundamentals#Glossary]]
