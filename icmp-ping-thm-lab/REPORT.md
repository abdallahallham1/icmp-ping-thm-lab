# Lab Report: ICMP Echo and Ping

## 1. Objective

Practice ICMP reachability testing and understand how Echo Request / Echo Reply packets appear in Wireshark. The evidence includes two separate exercises: a TryHackMe Ping task to `8.8.8.8` and a local Wireshark capture involving `1.1.1.1`.

## 2. Environment and scope

- Platform: TryHackMe — What is Networking? — Ping (ICMP) task.
- TryHackMe target: `8.8.8.8`.
- TryHackMe command: `ping -c 4 8.8.8.8`.
- Separate Wireshark exercise: local host to `1.1.1.1`.
- Scope: authorized training environment and the author's own network.

## 3. Procedure

The TryHackMe terminal command was:

```bash
ping -c 4 8.8.8.8
```

The `-c 4` option asks Linux `ping` to stop after four Echo Requests. A separate local ICMP test was inspected in Wireshark using the `icmp` display filter.

## 4. Observed TryHackMe results

The supplied terminal summary stated:

```text
4 packets transmitted, 4 received, 0% packet loss
rtt min/avg/max/mdev = 8.132/9.428/10.957/1.057 ms
```

The visible reply lines show `ttl=56`. The original evidence image may display the completion flag. A redacted replacement is planned but has not yet been uploaded.

## 5. Data-quality caveat

The transcribed terminal evidence contains two inconsistencies:

- Each of the four visible reply lines reports `icmp_seq=1`, rather than a normally increasing sequence number.
- The visible per-reply times (`9.92`, `8.97`, `7.38`, and `7.48` ms) do not agree with the summary statistics (`8.132 / 9.428 / 10.957 / 1.057 ms`).

Accordingly, the packet count and 0% loss are recorded as shown, but exact timing and sequence behavior should be verified with a fresh capture before being treated as validated measurements. No values have been silently corrected.

## 6. Separate Wireshark observation

The Wireshark evidence shows ICMP Echo Request and Echo Reply packets in a separate local test involving `1.1.1.1`. It is not the packet capture for the TryHackMe ping to `8.8.8.8`. The private local host IP and unique adapter identifier have been redacted in the public screenshots.

Useful filters:

```text
icmp
icmp.type == 8
icmp.type == 0
```

For ICMPv4, Echo Request is Type 8 / Code 0, Echo Reply is Type 0 / Code 0, and the IPv4 Protocol field value is 1. ICMP does not use TCP or UDP ports.

## 7. Analysis

The TryHackMe summary indicates that four requests were transmitted and four replies were received, with 0% packet loss during that short test. This supports ICMP reachability to `8.8.8.8` at the time of the exercise, subject to the output consistency caveat above. The separate Wireshark screenshots show ICMP request/reply traffic involving `1.1.1.1` and illustrate the IPv4 protocol field and packet framing. Neither result proves that every application service on the destination is available.

## 8. Learning-path context

This exercise belongs to the author's networking-fundamentals stage and was completed before progressing into practical Red Team training. It is retained in the portfolio to demonstrate the foundational networking work that preceded exploitation-focused labs.

## 9. Conclusion

The TryHackMe Ping task was completed, and a separate local Wireshark exercise provided packet-level visibility into ICMP traffic. The current original screenshots may expose the challenge flag, private host address, or network-adapter identifier. Redacted replacements are planned but have not yet been uploaded. The RTT/sequence discrepancy remains documented and should be resolved with a fresh capture before using the exact measurements as verified results.
