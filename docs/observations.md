# Observations — HTTP and HTTPS

> These are expected protocol behaviours. Confirm them against your own capture before describing them as measured results.

## Part 1 — HTTP

**Question: What two pieces of information may be displayed in the HTML Form URL Encoded section?**

A typical form submission can display the submitted field names and their values (for example, a username field and a dummy test value). The exact fields depend on the form and capture. Do not record real credentials.

**Expected observation:** HTTP does not encrypt application content. Request details and form data may therefore be readable in Wireshark.

## Part 2 — HTTPS

**Question: What do you notice about the website URL?**

It begins with `https://`, indicating HTTPS rather than plain HTTP. Browsers commonly show a connection/security indicator as well.

**Question: What has replaced the HTTP section from the previous capture?**

Wireshark shows TLS protocol details (older versions may label this section “Secure Sockets Layer”). The HTTP request content is protected inside the encrypted TLS session rather than dissected as ordinary plaintext HTTP.

**Question: Is the encrypted application data in plaintext or readable format?**

No. TLS Application Data is encrypted and should not appear as readable HTTP form content in ordinary packet inspection. Some metadata, such as addresses, ports, timing, and packet sizes, may remain visible.

## Record your own capture
- HTTP request type observed: [Enter]
- Form field names observed (never values): [Enter]
- TLS version/details shown: [Enter]
- Differences from expected behaviour: [Enter]
