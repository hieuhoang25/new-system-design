# HTTP/2 over TCP vs HTTP/3 over QUIC
HTTP/2 vs HTTP/3 looks like an HTTP upgrade. It’s actually a transport-layer rethink.
![alt text](image-213.png)
HTTP/2 fixed a big problem in HTTP/1.1: too many connections. It introduced multiplexing, allowing multiple requests and responses to share 