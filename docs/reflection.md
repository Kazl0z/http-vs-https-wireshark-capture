# Reflection Questions

## 1. What are the advantages of using HTTPS instead of HTTP?
HTTPS uses TLS to encrypt data exchanged between the browser and website, helping prevent others on the network from reading sensitive information in transit. TLS also provides integrity protection to help detect tampering and server authentication through certificates, helping the browser verify the intended domain. HTTP does not provide these protections by itself.

## 2. Are all websites that use HTTPS considered trustworthy?
No. HTTPS protects the connection; it does not guarantee that a website is honest, legitimate, accurate, or harmless. A deceptive website can also use a valid certificate. Users should still check the domain name, the source of the link, and whether the site is appropriate to trust.

## Key takeaway
HTTP can expose application data in readable form. HTTPS protects application data in transit with TLS, but users must still evaluate the website itself.
