# Cybersecurity Lab Environment — 2026-12-06

> This is an environment snapshot from the latest recorded setup notes, not a claim that every component was re-tested on this date. Hardware, package versions, and mounts can change.

## Primary learning environment

- **OS:** Kali Linux, Xfce (bare-metal)
- **RAM:** approximately 15 GiB
- **Root filesystem:** approximately 110 GB total; the last recorded check showed about 86 GB free
- **Kernel:** `7.2.15+kali-amd64` (last recorded)
- **Data/lab storage:** the HDD volume labeled `CyberLab`, mounted at `/mnt/cyberlab`
- **User groups recorded:** `dialout`, `wireshark`, and `ollama`

The machine has also been used for Arch Linux XFCE/LTS experiments. Treat the Kali details above as the latest recorded Kali snapshot, not proof that Kali is the only installed or bootable OS.

## Windows / virtual lab

- **WSL2:** Ubuntu 24.04
- **Container lab:** Docker-based OWASP Juice Shop
- **Remote access:** Tailscale, used in an IT-approved setup

## Learning platforms and focus

- TryHackMe beginner SOC rooms
- HTB Academy
- Current documented roadmap milestone: **Week 7 — Nmap + Network Enumeration, Days 43–46 complete**
- Next documented study task: **Day 47 — review ports, services, and TCP states**

## Evidence and safety rules

1. Keep exercises on localhost, owned systems/VMs, or explicitly authorized targets.
2. Record the exact command, target/scope, timestamp, and unedited output for practical work.
3. Separate **observation**, **interpretation**, **uncertainty**, and **next verification step**.
4. Do not publish private IP/MAC details, credentials, tokens, or personal device identifiers unless there is a clear need and they have been sanitized.
5. Treat software versions, free-space values, mounts, and group membership as point-in-time observations; re-check before relying on them.

## Next action

Resume at Day 47. Do not mark Day 47 complete until the review and its evidence/recall notes are actually done.
