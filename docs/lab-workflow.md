# Lab Workflow

## 1. Prepare the workstation
Start your authorized lab VM and identify the network interface:

```bash
ip address
ip -br address
tcpdump --version
wireshark --version
```

Record the interface and tool versions in `../commands/commands-used.md`. Do not assume the interface is named `enp0s3`.

## 2. Capture HTTP traffic
Use only an approved training site or local test service. If submitting a form, use dummy values that are not used on any real account. Never submit real credentials.

Replace `INTERFACE` with the interface you identified:

```bash
sudo tcpdump -i INTERFACE -s 0 -w http-lab.pcap
```

Generate the approved HTTP test traffic, then stop tcpdump with `Ctrl+C`. Open the capture in Wireshark and apply the display filter:

```text
http
```

Inspect a relevant request (such as POST if your test generated one). You may observe form field names and values in an unencrypted HTTP request. Do not copy sensitive values into your report.

## 3. Capture HTTPS traffic
Start a new capture:

```bash
sudo tcpdump -i INTERFACE -s 0 -w https-lab.pcap
```

Visit an approved HTTPS page. For this exercise, simply load the page; do not sign in to a personal account while capturing. Stop the capture with `Ctrl+C`.

Open the capture in Wireshark and apply:

```text
tcp.port == 443
```

Select a TLS Application Data packet. The application payload should be encrypted rather than readable as ordinary HTTP content.

## 4. Evidence and troubleshooting
Save only sanitized screenshots in `../evidence/`. Keep raw captures private. If no packets appear, verify the selected interface and ensure the capture started before generating traffic. If your HTTPS connection uses QUIC/UDP rather than TCP, use an instructor-approved TCP/TLS test if the exercise specifically requires TCP port 443.
