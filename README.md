# Wireshark Port Scan Analysis (Network Security Lab)

## Summary
Analysis of a training packet capture (PCAP) in Wireshark. The traffic matches an Nmap SYN port scan: one host sends SYN packets to 1,000 different TCP ports on a single target, and no reply is recorded.

## Key Findings

| Measure | Value |
|---|---|
| Total packets | 2,004 (2,000 TCP SYN + 4 ARP) |
| Capture duration | 34.112 seconds |
| Scanning host | 192.168.100.103 |
| Target host | 192.168.100.102 |
| Unique destination ports | 1,000, each probed twice |
| Source ports used | 59660 and 59661 |
| Peak rate | About 100 packets per second |
| SYN-ACK or RST replies | 0 |

## Evidence

### 1. Flow Graph
SYN packets go to a different port each time, always in one direction.

![Flow Graph](1_Flow_Graph.png)

### 2. I/O Graph
The burst starts at about 13 seconds and stays near 100 packets per second until about 33 seconds.

![I/O Graph](2_IO_Graph.png)

### 3. Packet Comment
Frame 1992 is documented inside the capture as "Suspicious TCP SYN".

![Packet Comment](3_Packet_Comment.png)

## Interpretation
A single SYN packet is normal. The pattern is what stands out: one source, many ports, a steady rate and no completed handshake.

The missing replies could mean that a firewall dropped the packets, or that the capture recorded only one direction. The capture alone does not show which.

## Skills Practiced
- Custom columns, time formats, packet marking and packet comments
- Coloring rules and display filters
- I/O Graph, Flow Graph, Endpoints and Conversations
- Expert Information
- Exporting selected packets as evidence

## Useful Filters
```
ip.addr == 192.168.100.103 && tcp.flags.syn == 1
ip.addr == 192.168.100.103 && tcp.flags.reset == 1
```

## Files
- `Wireshark_Lab_Clean.docx`: the full lab report with answers and screenshots
- `1_Flow_Graph.png`, `2_IO_Graph.png`, `3_Packet_Comment.png`: the screenshots shown above

## Note
This is coursework based on a training capture supplied for the lab. The lab questions and instructions were written by the course instructor. The answers and analysis are mine.
