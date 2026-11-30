
# TCP/IP Networking

## Status
🟡 In Progress

## 1. Definition

TCP/IP is a family of networking protocols that enables communication between devices across networks.

It defines how data is addressed, transmitted, routed, and received.

TCP/IP is the foundation of communication across the Internet.

## 2. Why It Matters

Backend applications communicate with many external systems:

- Databases.
- Message Brokers.
- REST APIs.
- Microservices.
- External services.

Understanding TCP/IP helps developers investigate:

- Connection failures.
- Network latency.
- Packet loss.
- Timeouts.
- Port conflicts.
- Communication problems between services.

## 3. TCP/IP Layers

The TCP/IP model is commonly represented using four layers.

### 3.1 Application Layer

Provides protocols used by applications.

Examples:

- HTTP
- HTTPS
- DNS
- SMTP
- SSH

### 3.2 Transport Layer

Provides communication between processes.

Main protocols:

- TCP
- UDP

TCP provides reliable, ordered byte-stream communication.

UDP provides datagram-based communication without TCP's built-in delivery and ordering guarantees.

### 3.3 Internet Layer

Responsible for logical addressing and routing packets between networks.

Main protocol:

- IP

Other important protocols include ICMP.

### 3.4 Network Access Layer

Handles communication over the local network and physical transmission technologies.

Examples:

- Ethernet
- Wi-Fi

## 4. TCP/IP Communication Flow

Consider a client sending an HTTP request to a server.

```text
Application
     |
   HTTP
     |
   TCP
     |
    IP
     |
 Ethernet / Wi-Fi
     |
   Network
```

At the receiving side, the process is reversed.

Each layer adds its own protocol information during transmission.

This process is called encapsulation.

## 5. TCP

TCP stands for Transmission Control Protocol.

TCP provides:

- Reliable delivery.
- Ordered byte-stream communication.
- Error detection.
- Retransmission of lost data.
- Flow control.
- Congestion control.

TCP establishes a connection before application data is exchanged.

## 6. TCP Three-Way Handshake

TCP uses a three-way handshake to establish a connection.

### Step 1: SYN

Client sends a SYN packet to request a connection.

### Step 2: SYN-ACK

Server acknowledges the request and sends its own SYN.

### Step 3: ACK

Client acknowledges the server's response.

```text
Client                    Server
   |                         |
   | ------ SYN -----------> |
   |                         |
   | <---- SYN + ACK ------- |
   |                         |
   | ------ ACK -----------> |
   |                         |
   |    Connection Ready     |
```

After the handshake, both sides can exchange TCP data.

## 7. TCP Connection Termination

TCP commonly uses FIN and ACK messages to close a connection.

A typical graceful termination involves four segments:

1. One side sends FIN.
2. The other side acknowledges with ACK.
3. The other side sends its own FIN.
4. The first side acknowledges with ACK.

TCP may also terminate a connection using RST in certain situations.

## 8. TCP vs UDP

| Feature | TCP | UDP |
|---|---|---|
| Connection-oriented | Yes | No |
| Reliable delivery | Yes | No built-in guarantee |
| Ordered delivery | Yes | No |
| Retransmission | Yes | No built-in retransmission |
| Flow control | Yes | No TCP-style flow control |
| Overhead | Higher | Lower |

TCP is commonly used for:

- HTTP/1.1
- HTTP/2
- Database connections
- RabbitMQ
- Kafka client connections

UDP is commonly used for:

- DNS queries in many cases
- Real-time communication
- Streaming
- QUIC transport

## 9. IP Address

An IP address identifies a network interface for communication at the IP layer.

Two common versions:

### IPv4

Example:

```text
192.168.1.10
```

IPv4 uses 32-bit addresses.

### IPv6

Example:

```text
2001:db8::1
```

IPv6 uses 128-bit addresses.

## 10. Port

A port identifies an application endpoint within a host's transport-layer communication.

Examples:

| Service | Common Port |
|---|---|
| HTTP | 80 |
| HTTPS | 443 |
| SSH | 22 |
| PostgreSQL | 5432 |
| MySQL | 3306 |
| Redis | 6379 |
| RabbitMQ AMQP | 5672 |
| RabbitMQ Management | 15672 |
| Kafka | 9092 |

A connection endpoint is commonly identified using an IP address and port, along with its transport protocol.

## 11. Socket

A Socket is a programming interface for network communication.

In TCP, a connected socket represents one endpoint of a connection.

A TCP connection is identified by its protocol and the combination of source and destination IP addresses and ports.

Example in Python:

```python
import socket

client = socket.socket(
    socket.AF_INET,
    socket.SOCK_STREAM
)

client.connect(("127.0.0.1", 5432))
```

Here:

- AF_INET selects IPv4.
- SOCK_STREAM selects a stream socket, commonly TCP.
- connect() attempts to establish a connection.

This example only establishes a TCP connection. It does not implement the PostgreSQL protocol.

## 12. DNS

DNS stands for Domain Name System.

DNS translates domain names into IP addresses.

Example:

```text
api.example.com
       |
      DNS
       |
  203.0.113.10
```

Applications commonly use DNS to locate remote services.

DNS resolution may involve caches at different layers.

## 13. Latency and Timeout

### Latency

The time required for data to travel between endpoints.

### Timeout

A maximum waiting period configured by an application or network operation.

For example:

```python
client.settimeout(5)
```

This sets a five-second timeout for applicable socket operations.

A timeout does not necessarily mean the server is unavailable. It may also indicate congestion, packet loss, slow processing, or network issues.

## 14. Common Networking Problems

### Connection Refused

The destination host is reachable, but the connection is rejected.

Possible reasons:

- No service is listening on the port.
- The service is not accepting connections.
- A firewall actively rejects the connection.

### Connection Timeout

A connection attempt does not complete within the configured timeout.

Possible reasons:

- Firewall rules.
- Network routing problems.
- Unreachable host.
- Packet filtering.

### Connection Reset

An established connection is unexpectedly reset.

### DNS Resolution Failure

The application cannot resolve the requested hostname.

### Port Already in Use

Another process is already listening on the requested port.

## 15. Debugging Commands

Check listening ports:

```bash
lsof -i :5432
```

Test TCP connectivity:

```bash
nc -vz localhost 5432
```

Resolve DNS:

```bash
nslookup example.com
```

Inspect routing:

```bash
traceroute example.com
```

Inspect network interfaces:

```bash
ifconfig
```

## 16. Interview Questions

1. What is TCP/IP?
2. Explain the TCP/IP layers.
3. What is TCP?
4. What is UDP?
5. What is the three-way handshake?
6. How does TCP terminate a connection?
7. What is an IP address?
8. What is a port?
9. What is a socket?
10. What is DNS?
11. What is the difference between connection refused and connection timeout?
12. What is the difference between latency and timeout?

## 17. Review Checklist

- [ ] Understand TCP/IP layers.
- [ ] Understand TCP.
- [ ] Understand UDP.
- [ ] Understand TCP three-way handshake.
- [ ] Understand TCP termination.
- [ ] Understand IPv4 and IPv6.
- [ ] Understand ports.
- [ ] Understand sockets.
- [ ] Understand DNS.
- [ ] Understand latency and timeout.
- [ ] Diagnose connection problems.

## Related Topics

- HTTP/HTTPS
- TLS
- REST APIs
- Database Connections
- Connection Pool
- Message Brokers
