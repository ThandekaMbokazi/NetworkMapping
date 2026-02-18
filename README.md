# NetworkMapping
# Home Network Mapping & Connectivity Analysis

**Course:** The Bits and Bytes of Computer Networking  
**Focus:** Networking Layers, IP Addressing, ICMP, and Troubleshooting

---

## 1. Project Overview
This project serves as a comprehensive technical case study into the fundamentals of **local area networking (LAN)** and the **TCP/IP protocol suite**. In a modern computing environment, understanding how data moves from a local host to a destination is critical for troubleshooting and security.

### Core Objectives:
* **Logical Mapping:** Translating physical hardware connections into a logical **Network Topology** (Star Topology).
* **Host Identification:** Utilizing the Command Line Interface (CLI) to extract critical network parameters.
* **Connectivity Validation:** Implementing the **ICMP (Internet Control Message Protocol)** via the `ping` command.
* **Performance & Latency Analysis:** Identifying potential bottlenecks like wireless interference or hardware states.

---

## 2. Visualizing the Network (Topology)
In networking, a **Star Topology** means every device connects to one central "hub." In this environment, that hub is the **Wireless Router**.

### Network Diagram
<img width="1024" height="1024" alt="image" src="https://github.com/user-attachments/assets/b20c4654-c90a-46e4-8d40-89b6b6bf5717" />


* **Host PC (Asus):** Primary testing station (IP: 192.168.8.16).
* **Smartphone:** A local wireless device used to verify internal communication (IP: 192.168.8.5).
* **Default Gateway:** The router acting as the "doorway" to the internet (IP: 192.168.8.1).
* **Smart TV:** An endpoint used to analyze failure states (IPs: 192.168.8.15 / 192.168.8.17).

---

## 3. Investigating the Host Configuration
To understand the network, I used the `ipconfig` command to identify critical addressing parameters.

| Component | Technical Value | Simple Explanation |
| :--- | :--- | :--- |
| **IPv4 Address** | `192.168.8.16` | My computer's specific name on this network. |
| **Subnet Mask** | `255.255.255.0` | Defines the boundaries of my local network (Class C). |
| **Default Gateway** | `192.168.8.1` | The IP address of my Router. |

### IPConfig Screenshot

<img width="743" height="185" alt="image" src="https://github.com/user-attachments/assets/f648e470-cc62-4896-ad90-7f449d4bb072" />


---

## 4. Connectivity Testing with Ping (ICMP)
The `ping` command uses the **ICMP** protocol to check if another device is reachable at the Network Layer (Layer 3).

### Test A: Default Gateway (Success)
* **Target IP:** `192.168.8.1`
* **Result:** **Success** (0% Packet Loss).
* **Analysis:** Average latency of **4ms** confirms a stable, high-speed connection to the router.
### Gateway Ping
<img width="724" height="176" alt="image" src="https://github.com/user-attachments/assets/43122504-e392-4f89-b72f-525fe03fd733" />


### Test B: Local Smartphone (Success)
* **Target IP:** `192.168.8.5`
* **Result:** **Success** (0% Packet Loss).
* **Analysis:** High latency spikes (up to 764ms) suggest wireless interference or device power-saving states.
  ### Smartphone Ping
<img width="566" height="212" alt="image" src="https://github.com/user-attachments/assets/e618100a-8d99-4e8b-9f0d-42d6f6dddd90" />


### Test C: External Connectivity (Google DNS)
* **Target IP:** `8.8.8.8`
* **Result:** **Success** (0% Packet Loss).
* **Analysis:** Confirms the router is correctly performing NAT and routing traffic to the internet.
  ### External Ping
<img width="859" height="220" alt="image" src="https://github.com/user-attachments/assets/ba17adcf-ce48-478e-8388-1f34ca0723c0" />


---

## 5. Troubleshooting Case Study: Smart TV Failures
Analyzing two distinct error messages allowed for a deeper understanding of the OSI model.

### Error 1: Request Timed Out (Ethernet)
* **Target IP:** `192.168.8.15`
* **Observation:** 100% packet loss.
* **Diagnosis:** This is a **Layer 3** timeout. The path to the IP is known, but the device did not respond—likely due to being powered off or a disconnected cable.

<img width="700" height="138" alt="image" src="https://github.com/user-attachments/assets/0e06b395-5171-455c-a537-d2beb484038e" />


### Error 2: Destination Host Unreachable (Wireless)
* **Target IP:** `192.168.8.17`
* **Observation:** Reply from local host (`192.168.8.16`).
* **Diagnosis:** This is a **Layer 2 (Data Link)** failure. The PC could not map the IP to a MAC address in the ARP table, indicating the device is not present on the local segment.

<img width="647" height="140" alt="image" src="https://github.com/user-attachments/assets/905440c4-f4ab-4145-882b-2fe758e84c4d" />



---

## 6. Deep Dive: The OSI Model in Action
This project provided hands-on experience across the lower layers of the OSI model:

* **Layer 1 (Physical):** Assessing Wi-Fi signals and cable connectivity.
* **Layer 2 (Data Link):** Diagnosing ARP mapping issues ("Host Unreachable").
* **Layer 3 (Network):** Testing end-to-end reachability via **IPv4** and **ICMP**.

---

## 7. Final Conclusion
This project demonstrated that networking is a balance of correct addressing, gateway routing, and physical connectivity. By correlating technical errors with OSI layers, I successfully diagnosed the performance characteristics and routing failures of this environment.
