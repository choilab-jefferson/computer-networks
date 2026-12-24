# computer-networks

## Computer Networks with Python

A hands-on, notebook-based open course covering layered architecture, IPv4 CIDR subnetting, TCP/UDP, loopback socket programming, Bellman–Ford distance vector routing, HTTP/DNS parsing, congestion control (AIMD), and HMAC security.

> **Copyright & Open License:** All text, Python code, exercises, and simulations in this repository are **newly authored original works** prepared for open public release. No third-party textbook text, publisher figures, or student records are included.
> - Code: **MIT License**
> - Narrative & diagrams: **CC BY 4.0**
> - Course page: [https://qradiomics.com/courses/computer-networks/](https://qradiomics.com/courses/computer-networks/)
> - *Historical curriculum reference: VSU CSCI 445 / 545 (Fall 2020)*

| Chapter | What you learn |
|---|---|
| [1. Layered Architecture & Encapsulation](Chapter01_Layered_Architecture_and_Encapsulation.ipynb) | OSI vs. TCP/IP stack, PDU framing, header overhead |
| [2. IPv4 Addressing & CIDR Subnetting](Chapter02_IP_Addressing_and_Subnetting.ipynb) | ipaddress module, network/broadcast, subnet splitting |
| [3. Transport Layer: TCP vs. UDP](Chapter03_Transport_Layer_TCP_and_UDP.ipynb) | Checksum integrity, 3-way handshake state machine, RTT |
| [4. Socket Programming (Loopback Echo)](Chapter04_Socket_Programming_Loopback.ipynb) | Real TCP client/server on 127.0.0.1 using Python sockets |
| [5. Routing: Bellman–Ford (Distance Vector)](Chapter05_Routing_and_Distance_Vector.ipynb) | Iterative routing table convergence across routers |
| [6. Application Layer: HTTP & DNS Concepts](Chapter06_Application_Layer_HTTP_and_DNS.ipynb) | Parsing raw HTTP/1.1 messages and simulating a DNS cache |
| [7. Congestion Control & Security Basics](Chapter07_Network_Security_and_Congestion.ipynb) | TCP AIMD cwnd simulation and HMAC message authentication |

## Running the notebooks

**Google Colab is the primary target.** Click any badge below to open and run directly in your browser with no local setup.

| Chapter | |
|---|---|
| 1. Layered Architecture & Encapsulation | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/computer-networks/blob/main/Chapter01_Layered_Architecture_and_Encapsulation.ipynb) |
| 2. IPv4 Addressing & CIDR Subnetting | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/computer-networks/blob/main/Chapter02_IP_Addressing_and_Subnetting.ipynb) |
| 3. Transport Layer: TCP vs. UDP | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/computer-networks/blob/main/Chapter03_Transport_Layer_TCP_and_UDP.ipynb) |
| 4. Socket Programming (Loopback Echo) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/computer-networks/blob/main/Chapter04_Socket_Programming_Loopback.ipynb) |
| 5. Routing: Bellman–Ford (Distance Vector) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/computer-networks/blob/main/Chapter05_Routing_and_Distance_Vector.ipynb) |
| 6. Application Layer: HTTP & DNS Concepts | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/computer-networks/blob/main/Chapter06_Application_Layer_HTTP_and_DNS.ipynb) |
| 7. Congestion Control & Security Basics | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/computer-networks/blob/main/Chapter07_Network_Security_and_Congestion.ipynb) |

Local execution is also supported:

```bash
git clone https://github.com/choilab-jefferson/computer-networks.git
cd computer-networks
pip install -r requirements.txt
jupyter lab
```
