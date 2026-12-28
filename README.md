# ICMP Ping Diagnostics — Networking Foundations Lab

**Author:** Abdallah Al Lahham  
**Learning phase:** Networking fundamentals — completed before moving into practical Red Team training.  
**Status:** Completed foundational lab; documentation and evidence refined for portfolio publication.

## Project Overview

This project documents an early hands-on networking exercise focused on ICMP reachability testing and packet-level analysis with Wireshark. It represents part of my networking foundation before progressing into Red Team practical labs.

The project contains two related but separate activities:

1. **TryHackMe Ping task:** a Linux `ping` test to `8.8.8.8` in the *What is Networking?* room.
2. **Local Wireshark exercise:** inspection of ICMP Echo Request and Echo Reply traffic in a separate local test involving `1.1.1.1`.

The Wireshark capture is not a capture of the TryHackMe session.

## Skills Practiced

- ICMP Echo Request and Echo Reply.
- Linux `ping` command and packet-loss interpretation.
- RTT, TTL, and ICMP sequence fields.
- Wireshark display filters and packet inspection.
- IPv4 protocol fields and Ethernet framing.
- Evidence documentation and privacy-aware publishing.

## Lab Summary

| Item | Details |
|---|---|
| Learning platform | TryHackMe |
| Room | What is Networking? |
| Task | Ping (ICMP) |
| TryHackMe target | `8.8.8.8` |
| Command | `ping -c 4 8.8.8.8` |
| Separate Wireshark test | Local ICMP traffic involving `1.1.1.1` |
| Status | Completed |

## Verified Scope and Data-quality Note

The recorded TryHackMe summary reports four packets transmitted, four received, and 0% packet loss. However, the copied output contains inconsistent sequence numbers and per-packet RTT values that do not match the summary statistics. These inconsistencies are explicitly documented in the detailed report; exact timing values are not presented as independently verified.

The screenshots currently in the public repository are the original copies and still require the planned redaction. In particular, the TryHackMe completion flag and local network identifiers may remain visible in the existing image files until they are replaced. Do not treat the image-redaction task as completed.

## Project Documentation

- [Detailed README](icmp-ping-thm-lab/README.md)
- [Technical Report](icmp-ping-thm-lab/REPORT.md)
- [Evidence folder](icmp-ping-thm-lab/evidence/)
- [Transcribed ping output](icmp-ping-thm-lab/logs/ping-output.txt)
- [Project history](PROJECT_HISTORY.md)

## Evidence Preview

![TryHackMe Ping task — public redacted version](icmp-ping-thm-lab/evidence/tryHackme_lab.png)

## Project History

This networking lab was completed as part of my foundational learning before moving into practical Red Team training. It remains in the portfolio to show the progression from networking fundamentals to hands-on security testing.

## Ethical Scope

The activities were performed in the TryHackMe learning environment or on the author's own network. No unauthorized third-party systems were tested. Do not publish challenge flags, private network identifiers, raw packet captures containing unrelated traffic, or personal data.
