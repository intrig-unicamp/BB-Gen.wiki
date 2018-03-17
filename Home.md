Welcome to the BB-Gen wiki!
===

BB-Gen is simple CLI based packet crafter written in Python over Scapy library. It can natively crafts packets for different standard and custom protocols. It aims to create PCAP files to be used with a wide set of Traffic Generators (e.g., pktgen-dpdk, NFPA, TCPDUMP, etc.) helping network developers to validate the network and execute performance tests over the targets.

## Installation  
step 1: $ `sudo apt-get install git`  
step 2: $ `git clone https://github.com/intrig-unicamp/BB-Gen.git`  
step 3: $ `cd BB-Gen`    
step 4: $ `sudo ./dependencies.py`  
step 5: $ `python main.py`  

## BB-Gen supported protocols:

  - Ethernet
  - IPv4 / IPv6
  - UDP
  - TCP
  - GRE
  - VXLAN

Shortcuts
---------

### Get source

```bash
https://github.com/intrig-unicamp/BB-Gen.git
```

```bash
git@github.com:intrig-unicamp/BB-Gen.git
```

Team
---------
Fabricio E Rodriguez Cesen (frodri@dca.fee.unicamp.br)  
P Gyanesh Kumar Patra (gyanesh@dca.fee.unicamp.br)  
Christian Rodolfo Esteve Rothenberg (chesteve@dca.fee.unicamp.br)  

We are members of [INTRIG (Information & Networking Technologies Research & Innovation Group)](http://intrig.dca.fee.unicamp.br) at University of Campinas - Unicamp, SP, Brazil.