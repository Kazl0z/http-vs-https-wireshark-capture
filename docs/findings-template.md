# Findings Report — HTTP vs HTTPS

## Lab details
- Date: [Enter]
- VM / OS: [Enter]
- Wireshark version: [Enter]
- tcpdump version: [Enter]
- Capture interface: [Enter]
- Authorized test environment: [Describe without sensitive details]

## HTTP capture
- Display filter: `http`
- Request type observed: [Enter]
- Were form field names visible? [Yes / No / Not applicable]
- General observation (do not include submitted values): [Enter]

## HTTPS capture
- Display filter: `tcp.port == 443`
- TLS version/details shown: [Enter]
- Was application data readable as HTTP plaintext? [Yes / No]
- General observation: [Enter]

## Comparison
| Feature | HTTP | HTTPS |
|---|---|---|
| Encryption in transit | Not provided by HTTP | Provided by TLS |
| Application content | May be readable | Encrypted |
| Integrity protection | Not provided by HTTP itself | Provided by TLS |
| Server authentication | Not provided by HTTP itself | TLS certificates help authenticate the server |

## Conclusion
[Summarize what your own captures demonstrated.]

## Evidence
- Sanitized screenshot filenames: [List]
- Sensitive-information check completed: [Yes / No]
