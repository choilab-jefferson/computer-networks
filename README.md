# computer-networks

## Computer Networks with Python

Layered architecture, IPv4 CIDR subnetting, TCP/UDP, sockets, routing, HTTP/DNS, AIMD, and HMAC.

> **Copyright & Open License:** All text, Python code, exercises, and generated figures in this repository are **newly authored original works** prepared for open public release. No third-party textbook text, publisher figures, vendor lab manuals, or student records are included.
> - Code: **MIT License** · Narrative & diagrams: **CC BY 4.0**
> - Web Lecture Notes: [https://qradiomics.com/courses/computer-networks/#lecture-notes](https://qradiomics.com/courses/computer-networks/#lecture-notes)
> - *Historical curriculum reference: VSU CSCI 445 / 545 (Fall 2020)*


### Module 1 — Architecture & Addressing

| Chapter | What you learn |
|---|---|
| [Layered Architecture](Chapter01_Layered_Architecture_and_Encapsulation.ipynb) | PDU encapsulation & header overhead |
| [IPv4 & CIDR Subnetting](Chapter02_IP_Addressing_and_Subnetting.ipynb) | `ipaddress` module, splitting `/24` into `/26` |

### Module 2 — Transport & Sockets

| Chapter | What you learn |
|---|---|
| [TCP vs. UDP](Chapter03_Transport_Layer_TCP_and_UDP.ipynb) | 16-bit checksum, 3-way handshake |
| [Loopback Socket Echo](Chapter04_Socket_Programming_Loopback.ipynb) | Real offline TCP server/client on `127.0.0.1` |

### Module 3 — Routing & Application Layer

| Chapter | What you learn |
|---|---|
| [Bellman–Ford Routing](Chapter05_Routing_and_Distance_Vector.ipynb) | Iterative distance-vector convergence |
| [HTTP & DNS Concepts](Chapter06_Application_Layer_HTTP_and_DNS.ipynb) | HTTP/1.1 parser & TTL-aware DNS cache |

### Module 4 — Congestion Control & Security

| Chapter | What you learn |
|---|---|
| [Congestion Control (AIMD)](Chapter07_Congestion_Control_AIMD.ipynb) | TCP slow start & sawtooth `cwnd` plot |
| [Message Authentication (HMAC)](Chapter08_Message_Authentication_HMAC.ipynb) | HMAC-SHA256 & constant-time compare |

## Running the notebooks

**Google Colab is the primary target.** Click any badge below to open and run directly in your browser with no local setup.

| Chapter | |
|---|---|
| Module 1: Layered Architecture | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/computer-networks/blob/main/Chapter01_Layered_Architecture_and_Encapsulation.ipynb) |
| Module 1: IPv4 & CIDR Subnetting | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/computer-networks/blob/main/Chapter02_IP_Addressing_and_Subnetting.ipynb) |
| Module 2: TCP vs. UDP | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/computer-networks/blob/main/Chapter03_Transport_Layer_TCP_and_UDP.ipynb) |
| Module 2: Loopback Socket Echo | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/computer-networks/blob/main/Chapter04_Socket_Programming_Loopback.ipynb) |
| Module 3: Bellman–Ford Routing | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/computer-networks/blob/main/Chapter05_Routing_and_Distance_Vector.ipynb) |
| Module 3: HTTP & DNS Concepts | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/computer-networks/blob/main/Chapter06_Application_Layer_HTTP_and_DNS.ipynb) |
| Module 4: Congestion Control (AIMD) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/computer-networks/blob/main/Chapter07_Congestion_Control_AIMD.ipynb) |
| Module 4: Message Authentication (HMAC) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/computer-networks/blob/main/Chapter08_Message_Authentication_HMAC.ipynb) |

Local execution:

```bash
git clone https://github.com/choilab-jefferson/computer-networks.git
cd computer-networks
pip install -r requirements.txt
jupyter lab
```
