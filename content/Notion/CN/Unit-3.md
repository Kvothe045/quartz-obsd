---
notion-id: 2a80c071-b6a1-808e-b859-d20b4a8c542f
---

### Network Traffic

Network traffic refers to the amount of data moving across a network at any given time. It consists of packets being transmitted between source and destination.

<!-- Column 1 -->
![[image 1.png]]

<!-- Column 2 -->
![[image 2.png]]

## Congestion

: Congestion occurs when **load on network > capacity of network**

**Load**: Number of packets sent to network (demand)

**Capacity**: Number of packets network can handle (supply)

<!-- Column 1 -->
### Cause of Congestion:

**1. High Traffic Volume**

**2. Insufficient Resources**

**3. Slow Processing**

**4. Bursty Traffic Nature**

<!-- Column 2 -->
### Effects of Congestion

1. Packet Loss
2. Increased Delay
3. Reduced Throughput
4. Congestion Collapse

Congestion control refers to techniques and mechanisms that can either prevent congestion, before it happens, or remove congestion, after it has happened. 

In general, we can divide congestion control mechanisms into two broad categories:
**Open-loop congestion control (prevention)
Closed-loop congestion control (removal).**

### Open-Loop Congestion Control

5. **Retransmission Policy:** If the sender feels that a sent packet is lost or corrupted, the packet needs to be retransmitted.
6. **Window Policy:** Large windows can flood the n/w. selective-repear better than go-back-n
7. **Acknowledgment Policy:** If the receiver does not acknowledge every packet it receives, it may slow down the sender and help prevent congestion. 
8. **Discarding Policy:** A good discarding policy by the routers may prevent congestion and at the same time may not harm the integrity of the transmission
9. **Admission Policy:** Check resources before accepting. Accepting more connections than network can handle.Switches in a flow should first check the resource requirement of a network flow before transmitting it further.

### Closed-Loop Congestion Control

10. **Backpressure:**** **Congested node stops accepting packets from upstream node
11. **Choke Packet:** A choke packet is a packet sent by a node to the source to inform it of congestion. 
12. **Implicit Signaling-**** **In implicit signaling, there is no communication between the congested nodes and the source. The source guesses that there is congestion in a network. 
13. **Explicit Signaling****- **In explicit signaling, if a node experiences congestion it can explicitly sends a packet to the source or destination to inform about congestion.

![[image 3.png]]


### Congestive-avoidance algorithms (CAA)

Implemented at the TCP layer as the mechanism to avoid congestive collapse in a network.

### LEAKY-BUCKET

<!-- Column 1 -->
### TOKEN-BUCKET

**Token Bucket** allows **bursts** of traffic up to a maximum capacity while maintaining an average rate over time. Tokens are added to a fixed-capacity bucket at a constant rate; each packet consumes tokens to be transmitted — if tokens are available, the packet is sent immediately; otherwise, it's dropped or queued.

Think of tokens as **permission slips** or **tickets**:

- You receive **new tickets at a fixed rate** (e.g., 5 tickets/second)
- You can **accumulate tickets** (up to maximum capacity)
- Each request **requires 1 ticket** to proceed
- If you have accumulated tickets, you can send a **burst** of requests immediately
- If you run out of tickets, you must **wait** for new ones

<!-- Column 2 -->

![[image 4.png]]

**Unlike Leaky Bucket** (which enforces a constant output rate), Token Bucket allows **flexibility**—idle periods accumulate credit for future bursts

| **Aspect** | **Token Bucket** | **Leaky Bucket** |
| --- | --- | --- |
| Output Rate | Variable (bursty) | Constant (smooth) |
| Burst Handling | Allows bursts up to capacity | No bursts, queues packets |
| Idle Credit | Accumulates tokens for future bursts | No credit accumulation |
| Bucket Holds | Tokens (permissions) | Packets (data) |
| Overflow | Tokens discarded | Packets dropped |
| Use Case | API rate limiting, QoS | Traffic shaping, smoothing |
| Flexibility | High (burst + avg control) | Low (only avg control) |

---

## TRANSPORT LAYER

It provides **end-to-end communication** between processes running on different hosts, ensuring that data is delivered from source to destination reliably and efficiently. 

Also, the Transport Layer provides **both inter-host AND intra-host (same machine) communication ⇒ via the loop-back address(127.0.0.1).**

The Network Layer (Layer 3) handles **host-to-host** delivery using IP addresses, but it doesn't distinguish between different processes or applications running on the same host. The Transport Layer fills this gap by providing:

- **Process-to-process delivery** (not just host-to-host)
- **Reliable data transfer** with error detection and correction
- **Flow control** to prevent receiver overload
- **Multiplexing and demultiplexing** to support multiple applications simultaneously
- **Segmentation and reassembly** of large messages

** **

| **Aspect** | **Network Layer (Layer 3)** | **Transport Layer (Layer 4)** |
| --- | --- | --- |
| Delivery scope | Host-to-host delivery | Process-to-process delivery |
| Addressing | Uses IP addresses | Uses port numbers |
| Reliability | Best-effort, unreliable | Can provide reliability (TCP) or unreliability (UDP) |
| Data unit | Packets | Segments (TCP) or Datagrams (UDP) |
| Error handling | Basic error detection | Comprehensive error detection and correction |
| Flow control | No end-to-end flow control | Provides end-to-end flow control |
| Examples | IP, ICMP, ARP | TCP, UDP |

### Roles & Responsibilities of T/P layer

14. **Service Point Addressing:** Identifies the correct process using port numbers
15. **Segmentation and Reassembly:**
16. **Connection Control:** Manages connection-oriented (TCP) or connectionless (UDP) communication
17. **Flow Control:** 
18. **Error Control:** Ensures complete message delivery without errors through retransmission
19. **Multiplexing/Demultiplexing:** Allows multiple processes to share the network simultaneously
20. **Congestion Control:** Prevents network congestion by controlling sender's transmission rate

### Services Provided to Upper Layer (V. IMP. 5 marker)

**1. Segmentation and Reassembly:**

**2. Connection Establishment, Maintenance, and Termination**

**3. Flow Control**

**4. Error Detection and Correction**


**5. Multiplexing and Demultiplexing**

### **Elements of Transport Protocols**

21. **Protocol Ports**
    - T/P L uses ports to differentiate between different communication endpoints on a network device
    - Ports identify specific processes/applications on a host.
    - Ports allow multiple network services to operate simultaneously on the same device.
    - Combined with IP address, port creates a unique **socket** for process-to-process communication

22. **Segment Structure** 
    - T/P L encapsulates data in segments for transmission.
    - A **segment** consists of two parts:
**Header:** Contains control information (ports, sequence numbers, checksums, etc.)
**Data (Payload):** Actual application data being transported
    - **TCP Segment:** Variable header (20-60 bytes) + data
    - **UDP Datagram: **Fixed header (8 bytes) + data

23. **Sequence Numbers**
    - Uniquely identifies each byte of data in a TCP connection.
    - used to ensure that data segments are received and reassembled in the correct order.

24. **Acknowledgments (ACKs)**
    - **Confirms successful receipt of data segments⇒ **sent by the receiver to inform the sender that  data has been received successfully.

25. **Flow Control Mechanisms**
    - prevent the sender from overwhelming the receiver with data, → regulates data flow
    - rest above
26. **Error Detection and Correction**
**Detection:**
**Correction (TCP only):**

27. **Connection Establishment and Termination**
<!-- Column 1 -->
**TCP 3-Way Handshake (Establishment):**
![[image 5.png]]

<!-- Column 2 -->
**TCP 4-Way Termination:**
![[image 6.png]]

### **Addressing (IP + Port)**

Addressing allows data to be correctly routed and delivered to the intended recipient, enabling communication between different devices on a network

**Complete Addressing:**

- **IP address (Network Layer):** Identifies the host/machine (32-bit for IPv4, 128-bit for IPv6)
- **Port number (Transport Layer):** Identifies the process/application on that host (16-bit)

**Socket = IP address + Port number**

- Example: `192.168.1.10:8080` is a socket (IP=192.168.1.10, Port=8080)

### **Flow Control**

**Receiver-Based Flow Control:**

**Sliding Window Protocol**

### **Buffering**

- Buffering involves temporarily storing data in a buffer or memory area before it is processed or transmitted.
- Buffering helps improve network performance by decoupling data generation from data transmission and processing.
- It also provides a means to handle temporary spikes in data traffic without causing packet loss or congestion.
**Send Buffers (at sender)**
**Receive Buffers (at receiver)**


## TCP vs UDP

| **Feature** | **TCP** | **UDP** |
| --- | --- | --- |
| Connection Type | Connection-oriented (3-way handshake required) | Connectionless (no setup) |
| Reliability | Reliable (ACKs, retransmissions) | Unreliable (no guarantees) |
| Ordering | Ordered delivery guaranteed | No ordering, datagrams may arrive out of order |
| Speed | Slower (due to overhead) | Faster (minimal overhead) |
| Header Size | Variable (20-60 bytes) | Fixed (8 bytes) |
| Flow Control | Yes (sliding window) | No |
| Congestion Control | Yes (AIMD, slow start) | No |
| Error Checking | Yes (checksum + retransmission) | Yes (checksum only, no correction) |
| Data Unit | Segment | Datagram |
| Broadcasting | Not supported | Supported |
| Overhead | High | Low |
| Use Cases | HTTP, HTTPS, FTP, SMTP, SSH, Telnet | DNS, DHCP, TFTP, SNMP , VoIP, streaming |
| Best For | Applications requiring reliability and order | Applications requiring speed and real-time performance |

### TCP( Transmission Control Protocol)

- The TCP connection primitive is known as the socket.
- TCP provides the end-to-end reliable connection that IP alone cannot support.
- A socket may be viewed as a bi-directional pipe between two hosts.
- Connecting a socket requires a destination IP address and a port number.

<!-- Column 1 -->
**2 segments:**

![[image 7.png]]

<!-- Column 2 -->

**TCP Data Segment**

The minimum payload size for a TCP data segment is 0 bytes, meaning that the packet only contains the TCP header and no data.This is known as a “header-only” packet, and is used for various TCP control messages, such as SYN and FIN packets.

**TCP Header Segment**

- The TCP header typically consists of 20 bytes of important information.
    - **Source Port****: ** 16-bit field identifies the source port number of the application
    - **Destination Port**: 16-bit field identifies the destination port number of the application .
    - **Sequence Number:** This 32-bit field is used to keep track of the order of the data being transmitted.
    - **Acknowledgment Number:** This 32-bit field is used to confirm that segments have been received successfully.
    - **Header Length:** This 4-bit field indicates the length of the header in 32-bit words.
    - **Reserved: **Reserved for future use.(set to 0)
    - **Flags:**
        - **URG:** Urgent data present
        - **ACK:** Acknowledgment field is valid
        - **PSH:** Push data to application immediately
        - **RST:** Reset connection
        - **SYN:** Synchronize sequence numbers (connection establishment)
        - **FIN:** Finish—no more data (connection termination)
    - **Window Size:** This 16-bit field indicates the maximum amount of data that the receiving device can receive in a single segment. 
    - **Checksum:** This 16-bit field contains a checksum that is used to detect errors in the data transmission.
    - **Urgent Pointer:** This 16-bit field is used in conjunction with the URG flag to indicate the location of the urgent data within the frame.
    - **Options:** variable-length field ⇒ provides additional info about the data transmission. It can contain information about the maximum segment size, the window scaling factor, timestamps, and other important parameters.

## **TCP Operation**

<!-- Column 1 -->
**Connection Establishment (3-Way Handshake):**

<!-- Column 2 -->
![[image 8.png]]

**Data Transfer:**

<!-- Column 1 -->
**Connection Termination (4-Way Handshake):**

<!-- Column 2 -->
![[image 9.png]]

### UDP (USER DATAGRAM PROTOCOL)

- UDP is an unreliable transport protocol but it uses IP services which provides best effort delivery mechanism.
- Unreliable → easy processing → no acks
- good for data flowing in 1-Direction

![[image 10.png]]

28. **Source Port  -** This 16 bits information is used to identify the source port of the packet.
29. **Destination Port  -** This 16 bits information, is used identify application level service on destination machine.
30. **Length  -** Length field specifies the entire length of UDP packet (including header). It is 16-bits field and minimum value is 8-byte, i.e. the size of UDP header itself.
31. **Checksum ** - This field stores the checksum value generated by the sender before sending. IPv4 has this field as optional so when checksum field does not contain any value it is made 0 and all its bits are set to zero.

<!-- Column 1 -->

## **UDP Operation**

**Sending Data:**

**Receiving Data:**

<!-- Column 2 -->

![[image 11.png]]

### Applications

32. Domain Name Services
33. Simple Network Management Protocol
34. Trivial File Transfer Protocol
35. Routing Information Protocol
36. Kerberos


---

<!-- Column 1 -->
ADV

| **TCP** | **UDP** |
| --- | --- |
| Reliable delivery | Faster speed |
| Error correction | Lower overhead (8-byte header) |
| Ordered packets | Supports broadcast/multicast |
| Flow control | Simpler implementation |
| Congestion control | Better for real-time apps |
| Data integrity guaranteed | No connection setup delay |

| **TCP** | **UDP** |
| --- | --- |
| HTTP/HTTPS (web browsing) | DNS (domain name lookup) |
| FTP (file transfer) | DHCP (IP assignment) |
| SMTP/IMAP (email) | VoIP (voice calls) |
| SSH/Telnet (remote login) | Video streaming |

<!-- Column 2 -->
DIS-ADV

| **TCP** | **UDP** |
| --- | --- |
| Slower | Unreliable (no delivery guarantee) |
| Higher overhead (20-60 byte header) | No error correction |
| Connection setup required (3-way handshake) | No flow control |
| No broadcast/multicast | No congestion control |
| More complex | Packets can be lost |
| Higher latency | Out-of-order delivery |

**Use TCP when:**

- Data accuracy is critical
- Order matters
- You need guaranteed delivery
- Examples: File downloads, web pages, emails, database queries

**Use UDP when:**

- Speed is more important than reliability
- Real-time communication is needed
- Occasional data loss is acceptable
- Broadcasting/multicasting required
- Examples: Live streaming, gaming, voice/video calls, DNS lookups

---

## APPLICATION LAYER

## DNS

Heirarchial naming sysatem ⇒ translates human-readable domain name onto IP address, via distributed database/

TCP/IP  uses ip add, human prefers name, thus DNS.

**NAME SPACE TYPES**

**1. Flat Name Space: **Names without structure→just a seq of characters→no organisation→not scalable

**2. Hierarchical Name Space: **Names with structrue→ made of multiple parts→seperated by dots→ unique/organisable/scalable.

![[image 12.png]]


### **Label**

- Each node has a **label** (string, max 63 characters)
- Children of same node must have **different labels** → guarantees uniqueness
- Root label is null

### **Domain Name**

- **Full domain name:** Sequence of labels separated by dots, read from node **up to root**
- **Always ends with null label** (last character is dot)
- **Example:** `www.example.com.` (note the trailing dot - usually hidden)

### **Domain**

- A **subtree** of the domain name space
- Named after the **node at the top** of subtree

### **DNS in Internet **

DNS is a protocol that can be used in different platforms. In the Internet, the domain name space (tree) is divided into three different sections:


### **DNS Resolution**

**Name-address resolution:** Mapping a name to address or address to name

**Resolver**

- **DNS client** that hosts use to query DNS servers
- Accesses **closest DNS server** with mapping request
- If server doesn't know, it either:
    - **Refers** resolver to other servers, or
    - **Asks** other servers on behalf of resolver
<!-- Column 1 -->
        ### **1. Recursive Resolution**
        - Client asks for **final answer** from DNS server
        - Server **must** provide complete answer
        - Server queries other servers if needed, on behalf of client
        - Response travels back through chain to client
        ### **2. Iterative Resolution**
        - If server is authoritative, it sends answer
        - If not, it returns **IP address of next server** to query
        - **Client** does the work of querying each server


<!-- Column 2 -->
![[image 13.png]]



![[image 14.png]]


<!-- Column 1 -->
**Non-Repudiation**

- Guarantees sender **can't deny** sending message
- Guarantees receiver **can't deny** receiving message

**Integrity**

- Ensures message **not altered** during transmission

**Message Digest**

- Text represented as **single string of digits**
- Created using **one-way hash function**
- Encrypting digest with private key = **digital signature**


<!-- Column 2 -->
![[image 15.png]]


## SNMP** ****(Simple Network Management Protocol)**

**Protocol** for **monitoring and managing network devices** (routers, switches, servers, firewalls, printers) in IP-based networks.

### **SNMP Components**

**1. SNMP Manager (NMS - Network Management System)**

**2. SNMP Agent**

**3. Managed Devices**

**4. Management Information Base**


<!-- Column 1 -->
**SNMP Characteristics**

37. Monitors network
38. Detects network faults
39. Configures remote devices
40. Standardized way to collect info from various manufacturers


<!-- Column 2 -->
**SNMP Advantages**

41. Easy to implement
42. Agents widely implemented
43. Minimal agent-level overhead
44. Robust and extensible
45. Polling approach good for LAN-based managed objects

<!-- Column 3 -->
**SNMP Limitations**

46. Doesn't scale well
47. No object-oriented data view
48. No standard control definition
49. Many implementation-specific (private MIB) extensions
50. High communication overhead due to polling

<!-- Column 4 -->


### **SNMP Operations/Messages**

**1. GetRequest**

- Simply **retrieves data** from SNMP agents
- Manager → Agent: "Give me CPU usage"

**2. GetNextRequest**

- Gets **value of next variable** in MIB tree
- Used to traverse MIB sequentially

**3. SetRequest**

- Manager **sets value** of object on agent
- Example: Change device hostname

**4. Response**

- Agent's reply to GET/SET requests
- Contains requested data or confirmation

**5. Trap**

- **Unsolicited message** sent by agent
- Not requested by manager
- **Example:** Link failure, high CPU, disk full

**6. Inform Request**

- Added in **SNMPv2c**
- Determines if manager **received the trap**
- Acknowledged trap

---

![[image 16.png]]

**Workflow:**

51. **SNMP Manager** sends **GET request** to Agent (e.g., "What's CPU usage?")
52. **Agent** checks **MIB** for CPU usage object
53. **Agent** responds with data
54. **Manager** may send **SET request** to change config (e.g., update hostname)
55. If important event occurs (e.g., link failure), **Agent** sends **TRAP** to Manager

<!-- Column 1 -->
### **DNS Applications**

56. **Website Access** (domain to IP resolution)
57. **Email Routing** (MX records)
58. **Load Balancing** (multiple IPs for one domain)
59. **CDN Optimization** (geographically distributed servers)
60. **Domain Aliasing** (CNAME records)

<!-- Column 2 -->
### **SNMP Applications**

61. **Network Device Monitoring** (CPU, memory, bandwidth)
62. **Fault Detection & Alerts** (traps for failures)
63. **Bandwidth Usage Tracking**
64. **Remote Configuration** (SET requests)
65. **Inventory Management** (device discovery)

---

**Q1: What is a DNS zone?**

**Q2: What is TTL in DNS?**

**Q3: How does DNS work?**

**Q1: How does SNMP work?**

**Q2: What are SNMP versions? **

---

## **EMAIL (Electronic Mail)**

Email is a **store-and-forward service** that enables users to send, receive, and store digital messages over the internet or intranet.

**EMAIL Working-4-Step Process:**

66. **User composes email** in User Agent (email client)
67. **SMTP server receives** email from sender (Mail Transfer Agent)
68. **SMTP forwards** to recipient's mail server
69. **Recipient retrieves** via POP3 or IMAP

<!-- Column 1 -->
### **Email Arch/itecture Components**

**1. User Agent (UA)**

**2. SMTP (Simple Mail Transfer Protocol)**

**3. Mailbox Server**

**4. POP3/IMAP**

<!-- Column 2 -->
![[image 17.png]]

**Structure**

| **Protocol** | **Function** | **Port** | **Usage** |
| --- | --- | --- | --- |
| SMTP | Send email | 25/465/587 | Outgoing mail transfer |
| POP3 | Download email | 110/995 | One-time retrieval |
| IMAP | Sync email | 143/993 | Multi-device access & sync |

| **Aspect** | **SMTP** | **POP3** | **IMAP** |
| --- | --- | --- | --- |
| Purpose | Send email | Download email | Sync email |
| Direction | Outgoing | Incoming | Incoming |
| Storage | Server forwards | Local (downloads) | Server (syncs) |
| Multi-device | N/A | ❌ No | ✅ Yes |
| Offline access | N/A | ✅ Yes | Partial |
| Server space | N/A | Freed after download | Occupies server |

## [https://www.perplexity.ai/search/teach-in-detail-but-to-the-poi-5WdVnrkSRrOACIqjSGDmLQ#3](https://www.perplexity.ai/search/teach-in-detail-but-to-the-poi-5WdVnrkSRrOACIqjSGDmLQ#3)

## FTP (File Transfer Protocol)

- Transfers files between client and server over TCP/IP.
- Uses two connections: Control (Port 21) for commands, Data (Port 20 or dynamic) for files.
- Modes: Active (server initiates data connection), Passive (client initiates).
- Commands: USER, PASS (auth), LIST (files), RETR (download), STOR (upload), QUIT.
- Not secure by default; use FTPS or SFTP for encryption.

## WWW (World Wide Web)

- Interlinked hypertext documents accessed via browsers.
- Uses HTTP/HTTPS protocol over the Internet.
- Components: Web browser, Web server, URLs, HTML content.
- HTTP is stateless request-response; HTTPS adds encryption (SSL/TLS) for security.

## Authentication Basics

- Verifies user/device identity to control network access.
- Methods: Passwords, biometrics, security tokens, two-factor (2FA), certificates, single sign-on (SSO), multi-factor (MFA).
- Key terms: Encryption (to ciphertext), decryption (back to plaintext), non-repudiation, integrity, message digest.

## Digital Signatures

- Authenticates message origin and integrity via cryptographic signatures.
- Sender creates a hash of the message, encrypts it with private key → digital signature.
- Receiver decrypts signature with sender’s public key and compares hash of received message.
- Ensures authenticity and prevents tampering.

## Firewalls

- Network security devices filtering traffic based on predefined rules.
- Actions: Accept (allow), Reject (block with error), Drop (block silently).
- Types:
    - Packet Filtering: Checks IP, ports, protocol.
    - Stateful Inspection: Tracks connection states for smarter filtering.
    - Software: Installed locally or in cloud.
    - Hardware: Physical device protecting endpoints.
    - Application Layer: Filters by application protocols, acts as proxy.
    - Next Generation Firewalls (NGFW): Deep packet inspection, SSL/SSH inspection.
    - Proxy Service: Gateway filtering at application level.
    - Circuit Level Gateway: Session-layer filtering, does not inspect packet content.

---

## Quick Mnemonics

| Topic | Mnemonic/Tip |
| --- | --- |
| Email Protocols | SMTP-Send, POP3-One time, IMAP-Multi-device sync |
| FTP Connections | 21-Control, 20-Data; Passive mode → client initiates |
| WWW | HTTP stateless, HTTPS secure (Port 443) |
| Authentication | MFA = Password + Token + Biometrics |
| Digital Signature | Hash message → encrypt with private key → verify with public key |
| Firewall Actions | Accept, Reject (error), Drop (no reply) |
