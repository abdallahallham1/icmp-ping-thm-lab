# GitHub Publishing Notes — ICMP Ping Lab

## Public repository contents

- Root `README.md` — project overview and learning history.
- `icmp-ping-thm-lab/README.md` — detailed technical documentation.
- `icmp-ping-thm-lab/REPORT.md` — technical report.
- `icmp-ping-thm-lab/evidence/` — four redacted screenshots.
- `icmp-ping-thm-lab/logs/ping-output.txt` — transcribed terminal output with a documented consistency caveat.

## Publishing safety

- The current public screenshots redact the TryHackMe completion flag, local host IP, and network-adapter identifier.
- The actual flag value is not included in the current files.
- The `private/` directory is excluded by `.gitignore`.
- Raw packet captures (`.pcap` and `.pcapng`) are excluded because they can contain unrelated network traffic or identifiers.
- Do not upload payloads, credentials, private keys, or unredacted evidence.

## Repository history

The earlier project version is retained in Git history to preserve the original learning timeline. The current working tree is intended to contain sanitized public evidence. Older commits may still contain earlier versions of files; GitHub commit history is public in a public repository.

## Technical accuracy

The TryHackMe Ping exercise to `8.8.8.8` and the separate local Wireshark capture involving `1.1.1.1` must not be described as a single capture. The original RTT/sequence inconsistency remains documented and should be verified with a fresh test before exact timing values are used as confirmed measurements.
