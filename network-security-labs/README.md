# Network security labs

I took Networks and Security at Radboud University in 2024–25 and finished the course with an 8/10. These notes are from one of our practical labs on the university’s test network.

## Looking at a test login in Wireshark and mitmproxy

In Wireshark we could see the TLS handshake. In mitmproxy we could see the fields from a test login and the server's response. Our report didn’t establish why the client accepted the proxy certificate. I’ve included the capture and the checks I’d make if I were looking into that question again.

[Read the lab notes and see the redacted capture](labs/mitm-traffic-analysis/README.md)
