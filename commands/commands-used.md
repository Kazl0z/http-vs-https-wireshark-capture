# Commands Used

Record only commands actually executed. Replace `INTERFACE` with the interface identified in your VM. Never record passwords, cookies, tokens, or submitted form values.

## Environment checks
```bash
ip address
ip -br address
tcpdump --version
wireshark --version
```

## HTTP capture
```bash
sudo tcpdump -i INTERFACE -s 0 -w http-lab.pcap
```

## HTTPS capture
```bash
sudo tcpdump -i INTERFACE -s 0 -w https-lab.pcap
```

- Actual interface used: [Enter]
- Command changes / errors: [Enter]
