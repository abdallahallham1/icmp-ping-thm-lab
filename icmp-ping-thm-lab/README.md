# ICMP Ping Diagnostics — TryHackMe Lab

A practical networking exercise focused on ICMP Echo Request / Echo Reply, the Linux `ping` utility, and packet inspection using Wireshark.

> **Scope:** This repository documents two related but separate exercises: a TryHackMe task pinging `8.8.8.8`, and a local Wireshark capture of ICMP traffic involving `1.1.1.1`. The Wireshark capture is **not** a capture of the TryHackMe session.

## Learning objectives

- Explain ICMP and distinguish Echo Request from Echo Reply.
- Run a limited number of ICMP probes from Linux.
- Interpret packet counts, packet loss, RTT, TTL, and sequence information.
- Inspect ICMP traffic and IPv4 fields in Wireshark.
- Understand the difference between local Ethernet framing and routed IP traffic.

## Exercise 1 — TryHackMe Ping task

| Item | Value |
|---|---|
| Platform | TryHackMe |
| Room | What is Networking? |
| Section | Ping (ICMP) |
| Target | `8.8.8.8` |
| Command | `ping -c 4 8.8.8.8` |
| Status | Completed |

The `-c 4` option limits the Linux `ping` utility to four Echo Requests. The supplied terminal summary reports 4 packets transmitted, 4 received, and 0% packet loss during this short test. The original screenshot may display the room completion flag. A redacted replacement is planned but has not yet been uploaded.

### Output consistency note

The original terminal evidence contains discrepancies:

1. All four displayed reply lines show `icmp_seq=1`, whereas sequence numbers would normally increase.
2. The individual displayed response times (`9.92`, `8.97`, `7.38`, and `7.48` ms) do not match the summary RTT statistics (`8.132/9.428/10.957/1.057 ms`).

These values are retained as recorded and are **not** presented as independently verified timing measurements. A fresh capture should be collected before making claims about exact RTT or sequence progression.

## Exercise 2 — Local Wireshark ICMP capture

The Wireshark screenshots show a separate local test involving ICMP Echo Request and Echo Reply traffic between the author's local host and `1.1.1.1`. The local host address and unique network-adapter identifier have been redacted in the public screenshots.

Useful Wireshark display filters:

```text
icmp
icmp.type == 8
icmp.type == 0
```

For ICMPv4, Echo Request is Type 8 / Code 0, Echo Reply is Type 0 / Code 0, and the IPv4 Protocol field value is 1. ICMP does not use TCP or UDP port numbers.

### Fields reviewed

- IPv4 source and destination addresses.
- ICMP Type and Code.
- ICMP Identifier and Sequence Number, where displayed.
- IPv4 TTL and packet timestamps.
- Ethernet framing on the captured local link.

## Results and interpretation

- The TryHackMe task demonstrates successful ICMP reachability to `8.8.8.8` during the recorded exercise.
- The separate Wireshark capture shows ICMP request/reply packets in a local test involving `1.1.1.1`.
- Successful ICMP replies establish reachability for that protocol at the time of capture; they do not prove that every application service is available.
- A missing ICMP reply does not prove that a host is offline; filtering, routing, or rate limiting may suppress ICMP.

## Evidence

The four screenshots below are redacted public copies. The unredacted TryHackMe completion flag, local host address, and network-adapter identifier are not included in the current public files.

### 1. TryHackMe task and ping output

![TryHackMe Ping task](evidence/tryHackme_lab.png)

### 2. Wireshark ICMP packet list

![Wireshark ICMP packet list](evidence/wireshark.png)

### 3. IPv4 header detail

![Wireshark IPv4 header detail](evidence/wireshark_1.png)

### 4. Frame and interface detail

![Wireshark frame detail](evidence/wireshark_2.png)

## Protocol notes

- ICMP is carried inside IP and does not use TCP/UDP ports.
- RTT is the elapsed time for a request/reply exchange, not a one-way delay.
- A received TTL is the value observed in the returning IP packet; without knowing its initial TTL, it cannot establish the exact path length.
- Ethernet source/destination addresses describe the local link; routers rebuild Layer 2 framing for each next hop.

## Security perspective

**Assessment context:** ICMP can support host reachability checks in an authorized assessment, but it should be correlated with service enumeration and other evidence.

**Defensive context:** Defenders can baseline normal ICMP activity and investigate unusual volume or unexpected sources. Correlate packet observations with firewall logs, asset inventory, DHCP/IPAM, and other telemetry before attributing activity.

## Learning-path context

This project was completed during the networking-fundamentals stage, before the author moved into practical Red Team labs. It is retained as an example of the foundational network knowledge built before progressing to exploitation-focused exercises.

## Repository structure

```text
icmp-ping-thm-lab/
├── README.md
├── REPORT.md
├── GITHUB_UPLOAD.md
├── .gitignore
├── logs/
│   └── ping-output.txt
└── evidence/
    ├── README.md
    ├── tryHackme_lab.png
    ├── wireshark.png
    ├── wireshark_1.png
    └── wireshark_2.png
```

## Ethical practice

Use network testing only on systems you own or have explicit authorization to assess. Do not publish challenge flags, private network identifiers, packet captures containing unrelated traffic, or personal data.
