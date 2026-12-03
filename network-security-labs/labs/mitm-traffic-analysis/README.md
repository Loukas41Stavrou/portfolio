# What we could see in a test login

For this Radboud lab we looked at the same connection in Wireshark and mitmproxy. The question was what each tool could tell us about a login on the university's test network.

## What we observed

We used Nmap and the Linux interface details to identify the lab hosts. The exercise covered IPv4 forwarding, NAT and ARP, which helped us trace the path the packets took. In Wireshark we identified the TLS ClientHello and could inspect the connection metadata.

The proxy showed more. In the screenshot below you can see the login `POST`, the username and password field names, and the server's `200 OK` response. The host and field values are redacted.

![Redacted mitmproxy capture showing the test login and server response](mitm-redacted.png)

## What the capture tells us

The proxy could read the form submission in this setup. Seeing a TLS handshake in Wireshark, by itself, wouldn't explain that. Changing the local network path can bring traffic to a proxy, but the client still has to accept the TLS connection. Our report didn't establish why the client accepted the proxy certificate.

If I were investigating something similar, I'd check two things separately. For the traffic path, I'd look for unexpected changes in IP-to-MAC mappings. For TLS, I'd check hostname validation and which certificate authorities the client trusts. Those are follow-up checks I'd make based on the lab.
