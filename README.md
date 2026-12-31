# Wireshark Lab: Examine HTTP and HTTPS Traffic

A practical project based on the supplied lab, comparing unencrypted HTTP traffic with HTTPS traffic protected by TLS.

## Objectives
- Capture HTTP and HTTPS traffic with tcpdump.
- Open captures in Wireshark and apply protocol filters.
- Inspect HTTP request details and TLS Application Data.
- Explain the benefits and limitations of HTTPS.

## Environment
- VM / OS: [Enter]
- Wireshark version: [Enter]
- tcpdump version: [Enter]
- Capture interface: [Enter]
- Date: [Enter]

## Repository map
- `docs/lab-workflow.md` — workflow and commands.
- `docs/observations.md` — expected observations and lab questions.
- `docs/reflection.md` — completed reflection answers.
- `docs/findings-template.md` — record your actual results.
- `commands/commands-used.md` — command log.
- `evidence/README.md` — screenshot guidance.

## Safety and privacy
Use only an instructor-provided lab, local test service, or system you are authorized to test. Use dummy data only. Never capture or publish real passwords, account credentials, cookies, tokens, or personal information. Keep raw PCAP files private; publish only reviewed, sanitized screenshots. HTTPS protects data in transit but does not prove a website is trustworthy.

## Checklist
- [ ] Record VM and tool versions.
- [ ] Identify the correct capture interface.
- [ ] Capture controlled HTTP traffic using dummy data.
- [ ] Inspect HTTP packets in Wireshark.
- [ ] Capture HTTPS traffic without signing into a personal account.
- [ ] Apply `tcp.port == 443` and inspect TLS Application Data.
- [ ] Complete findings using your own capture.
- [ ] Add sanitized screenshots and check for secrets.
