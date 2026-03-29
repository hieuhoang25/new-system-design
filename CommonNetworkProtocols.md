# Common Network Protocols Every Engineer Should Know
![alt text](image-211.png)
At the foundation are transport protocols: TCP ensures reliable delivery, UDP prioritizes speed, and QUIC brings both worlds tgether over UDP.

On top of that, HTTP powers the web, TLS secures it, and DNS translates names into addresses.

Need remote access? Tha's SSH. File transfers? SFTP or SMB.

Real-time chat and media? WebSocket, WebRTC, and MQTT keep data flowing live.

For identity and access, OAuth and OpenID handle authorization and authentication.

In the backend, DHCP, NTP, ICMPv6, and LDAP quietly keep everything synchronized, addressed, and discoverable.

From simple emails(SMTP, IMAP) to encrypted VPNs(WireQuard, IPsec) these protocols form the invisible language the keeps the internet connected and secure.

# 8 Popular Network Protocols
![alt text](image-212.png)
1. FTP(File transfer protocol)
Uses separate control and data channels to upload and download fiels between a client and server.
2. TCP (Transmission Control Protocol) 
Establishes a reliable connection using a 3-way handshake (SYN, SYN+ACK, ACK) for accurate data delivery.
3. UDP (User Datagram Protocol)
Sends lightweight, connectionless packets (requests and responses) with minimal latency. Ideal for fast transmissions.
4. HTTP (HyperText Transfer Protocol)
Uses TCP to request and receive web resources (HTML, images) through HTTP requests and responses.
5. HTTP/3 (QUIC)
Built on top of UDP, it enables faster and more reliable connections by multiplexing data streams and reducing latency.
6. HTTPS (Secure HTTP)
Secures HTTP with encryption using public and session keys over a TCP connection, thereby protecting web data.
7. SMTP (Simple Mail Transfer Protocol)
Transfer emails from a sender to a recipient through an SMTP server. It is commonly used for email delivery.
8. WebSocket
Upgrades an HTTP connection to a full-duplex channel for real-time, bidirectional communication like live chats.