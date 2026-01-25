---
notion-id: 2870c071-b6a1-8056-9428-f7912cfe3cb0
---

DLL sits bw Physical and N/w layer, responsible for transmission of data frames across physical links.

Implemented in H/W  adaptor → NIC(network interface card) : which receives datagram from N/W layer and creates frames.

## **Data Link Layer - Design Issues**

| **Design Issue** | **Main Purpose** | **Key Mechanisms** |
| --- | --- | --- |
| Services to Network Layer | Define service interface and reliability level | Unacknowledged/Acknowledged, Connectionless/Connection-oriented |
| Framing | Identify frame boundaries in bit stream | Byte count, Flag bytes with byte stuffing, Flag bits with bit stuffing, Physical coding violations |
| Flow Control | Match sender speed to receiver capacity | Feedback-based (Stop-and-Wait, Sliding Window), Rate-based |
| Error Control | Ensure reliable transmission | Error detection (CRC, Checksum), Error correction (Hamming), Sequence numbers |

### **1. Services Provided to Network Layer**

| **Feature** | **Unacknowledged Connectionless** | **Acknowledged Connectionless** | **Acknowledged Connection-Oriented** |
| --- | --- | --- | --- |
| Connection Setup | No connection established | No connection established | Logical connection is established before data transfer |
| Acknowledgement | No acknowledgement sent | Each frame is individually acknowledged | Each frame is acknowledged |
| Frame Independence | Each frame is independent | Each frame is independent | Frames are numbered and sequenced |
| Retransmission | No retransmission if frame is lost | Frame is retransmitted if acknowledgement not received within timeout | Frame is retransmitted if lost or corrupted |
| Reliability | Unreliable - no guarantee of delivery | Moderately reliable - ensures frame delivery but no ordering | Highly reliable - guaranteed delivery in correct order |
| Ordering Guarantee | No ordering guarantee | No ordering guarantee | Frames received exactly once in correct order |
| Duplicate Detection | No duplicate detection | No duplicate detection mechanism | Prevents duplicate frame acceptance |
| Overhead | Minimal overhead (fastest) | Moderate overhead | High overhead due to connection setup, maintenance, teardown |
| Best Used For | Low error-rate channels, real-time traffic where speed > reliability | Unreliable channels where acknowledgement is needed but connection overhead should be avoided | Long, unreliable links where reliability is critical |
| Examples | Ethernet, Voice over IP | WiFi (802.11), Wireless networks | Satellite links, Long-distance telephone circuits |
| Speed | Fastest | Moderate | Slowest |
| When to Use | When occasional frame loss is acceptable | When channel has higher error rates but connection setup is too expensive | When every frame must be delivered correctly and in order |
| Advantages | Fast communication, low overhead | More reliable than unacknowledged service without connection overhead | Highly reliable, ensures ordering and no duplication |
| Disadvantages | Unreliable, no guarantee of delivery | Moderate overhead due to acknowledgements | High overhead due to connection setup, maintenance, and teardown |

### **2. Framing**

Framing is the process of dividing the stream of bits from the network layer into manageable data units called frames.

**Purpose:** The receiver must be able to identify the start and end of each frame while using minimal channel bandwidth.

**Frame Structure:**

**Framing Methods:**

### **3. Flow Control**

Flow control regulates the data transmission rate to prevent a fast sender from overwhelming a slow receiver.

**Problem:**
 A receiving node may receive frames at a faster rate than it can process them. Without flow control, the receiver's buffer can overflow and frames get lost.

**Goal:** Prevent traffic congestion at the receiver side by matching sender's transmission rate to receiver's processing capacity.

| **Type** | **How It Works** | **Examples** | **Advantages** | **Disadvantages** |
| --- | --- | --- | --- | --- |
| Feedback-Based Flow Control | Receiver sends **feedback** to sender about readiness or buffer status. Sender transmits accordingly. | Stop-and-Wait (one frame at a time, wait for ACK), Sliding Window (send multiple frames up to window size) | Dynamically matches receiver capacity; prevents buffer overflow | Requires feedback channel; adds delays due to acknowledgments |
| Rate-Based Flow Control | Sender limits its data sending rate based on a **built-in protocol mechanism**, without receiver feedback.<br>Sender transmits at a predetermined rate that the receiver can handle | Real-time streaming (audio/video) | Simple implementation; no feedback overhead | Less adaptive to changes; may waste bandwidth if receiver can handle more |

### **4. Error Control**

Error control ensures reliable data transfer by detecting and possibly correcting transmission errors.

**Sources of Errors:** Signal attenuation, noise, interference during transmission.

**Three Aspects of Error Control:**

| **Aspect** | **What It Does** | **How It Works** | **Common Techniques** | **Use Cases** | **Quick Note** |
| --- | --- | --- | --- | --- | --- |
| a) Error Detection | Detects errors in transmitted frames | Adds redundant error detection bits to the frame trailer; receiver checks using these bits | Parity Check, Checksum, CRC (most powerful) | Used to detect corrupted frames | On error, receiver discards frame and may request retransmission |
| b) Error Correction | Detects and also corrects errors without retransmission | Uses extra redundant bits to locate and fix errors in the frame | Hamming Code, Reed-Solomon Code | Used where retransmission is costly or impossible (e.g., satellite communication) | Needs more redundant bits than detection |
| c) Duplication Prevention | Ensures duplicate frames are not accepted repeatedly | Uses sequence numbers in frame headers; receiver discards duplicates based on sequence number | Sequence numbering in ARQ protocols | Prevents duplicate frames when acknowledgements are lost | Helps reliable communication over unreliable links |

**Types of Errors**
An error is a condition when the receiver's information does not match with the sender's information. During transmission over physical channels, digital signals suffer from noise, **interference, attenuation, and distortion** that can introduce errors. 

**Single-Bit Error : **

**Burst Error**

## **Error Detection Codes**

Error-detecting codes are additional data (redundant bits) added to a given digital message to help detect if any error has occurred during transmission of the message. 

### **1. Simple Parity Check : **

**Even Parity:  **

In even parity, a parity bit value is added to make the total number of 1s in the data unit (including parity bit) an even number.

**Rule:**
If the data contains an odd number of 1s, the parity bit is set to 1 to make the total even. If the data already contains an even number of 1s,  the parity bit is set to 0.

- Data to send: 1100111 (contains five 1s - odd)
- Parity bit added: 1 (to make total 1s = 6, which is even)
- Transmitted data: 11001111

**Odd Parity: Same logic duhhh….**

**Can detect:** Single-bit errors only.

**Cannot detect:** If two bits are corrupted, the parity remains the same and errors go undetected.

**Overhead:** 1 bit per data unit regardless of data size, so overhead decreases as data size increases.

### **2. Two-Dimensional Parity Check (LRC - Longitudinal Redundancy Check)**

![[image.png]]


### **3. Checksum**

Checksum is an error detection method where the data is divided into equal-sized segments and all segments are added together to form a checksum value.




**Data to send:** 10101001 10111001 (two 8-bit segments)

**Sender's Calculation:**

```plain text
text  10101001
+ 10111001
-----------
 101000010  (9-bit result with carry)
+ 00000001  (add carry back - end around carry)
-----------
  01000011  (sum)
  
Checksum = 1's complement of sum = 10111100
```

**Transmitted data:** 10101001 10111001 10111100

**Receiver's Calculation:**

```plain text

  10101001
+ 10111001
+ 10111100 (checksum)
-----------
 111111111 (all 1s)

1's complement of 11111111 = 00000000 (all zeros → No error detected)
```

**Characteristics:**

**Can detect:** Single-bit errors, burst errors, some multiple-bit errors

**Cannot detect:** Errors where data bits are rearranged or errors that cancel out in checksum

**Used in:** IP, TCP, UDP protocols at higher layers

**Advantage:** Simple to implement, moderate error detection capability

**Disadvantage:** Weaker than CRC, cannot detect all error patterns

### **4. Cyclic Redundancy Check (CRC)**
