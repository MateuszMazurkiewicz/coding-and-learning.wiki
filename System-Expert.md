Notes:

### [3] Client-Server Model

Port (communication endpoint):
22: Secure Shell
53: DNS lookup
80: HTTP
443: HTTPS

DNS:
Domain Name System - describes the entities and protocols involved in the translation from domain names to IP Address. Typically, machines make a DNS query to well known entity which is responsible for returning the IP address of requested domain name in the response.

### [4] Network Protocols:

IP: _internet protocol_, IP packet (information unit) - header (source & destination IP address), payload (data), max 2^16 bytes
TCP: _transmission control protocol_, TCP packet inside IP packet, 
HTTP: request-response paradigm

### [6] Latency And Throughput:

Latency: how long it takes? 
read 1 MB from memory: 250 us < read 1 MB from SSD: 1000us < send 1MB 1Gbps network (no distance): 10k us < read 1MB from HDD: 20k us < 
packet (very small) CA -> Netherlands -> CA: 150 us

Throughput: how much work can be performed in given amount of time?
eg. requests per second RPS

### [6] Availability:

system fault tolerance, odds of server or service being up and running at any point of time
availability - percentage of up time per year (in nines)
99% - 87.7 h down (two nines)
99.9% 8.8 h (three nines)

5 nines - gold standard
High Availability - min. 5 nines

SLA service-level-agreement (on service availability) 
SLO service-level-objective (SLA are made of one or multiple SLOs)

Redundancy might prevent system failures - multiplying parts. 
Passive redundancy - all parts work at the same time
Active redundancy - only some parts work while other wait to replace failed ones






