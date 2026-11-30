
# HTTP and HTTPS

## Status
🟡 In Progress

## 1. Definition

HTTP stands for Hypertext Transfer Protocol.

It is an application-layer protocol used for communication between clients and servers.

HTTP defines how requests and responses are structured and exchanged.

HTTPS is HTTP communication protected by TLS (Transport Layer Security).

TLS provides encryption, authentication, and integrity protection.

## 2. Why It Matters

Backend applications commonly expose APIs using HTTP.

Understanding HTTP and HTTPS is essential for:

- REST API development.
- Client-server communication.
- Authentication.
- API security.
- Request handling.
- Debugging network issues.
- Microservice communication.

## 3. How HTTP Works

HTTP follows a request-response communication model.

A client sends an HTTP request.

The server processes the request and returns an HTTP response.

```text
Client
   |
   | HTTP Request
   |
   v
Server
   |
   | Process Request
   |
   v
Database
   |
   | Query Result
   |
   v
Server
   |
   | HTTP Response
   |
   v
Client
```

HTTP does not require the server to expose its internal database structure.

The server controls how requests are processed.

## 4. HTTP Request Structure

An HTTP request contains several components.

### Request Line

Contains:

- HTTP Method
- Request Target
- HTTP Version

Example:

```http
GET /users/10 HTTP/1.1
```

### Headers

Provide metadata about the request.

Example:

```http
Host: api.example.com
Authorization: Bearer token
Accept: application/json
Content-Type: application/json
```

### Body

Contains optional data sent with the request.

Example:

```json
{
    "name": "Ali",
    "email": "ali@example.com"
}
```

Not every HTTP request needs a body.

## 5. HTTP Response Structure

An HTTP response contains:

- Status Line.
- Headers.
- Optional Body.

Example:

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

Response body:

```json
{
    "id": 10,
    "name": "Ali"
}
```

## 6. HTTP Methods

HTTP methods describe the intended operation.

### GET

Retrieves a resource.

```http
GET /users
```

### POST

Submits data, commonly to create a resource or trigger processing.

```http
POST /users
```

### PUT

Creates or replaces the state of a resource at the target URI.

```http
PUT /users/10
```

### PATCH

Applies a partial modification to a resource.

```http
PATCH /users/10
```

### DELETE

Requests deletion of a resource.

```http
DELETE /users/10
```

## 7. Safe and Idempotent Methods

### Safe Method

A safe method is not intended to modify the server's application state.

GET and HEAD are safe methods.

### Idempotent Method

An idempotent method produces the same intended effect when the same request is repeated.

Common idempotent methods:

- GET
- HEAD
- PUT
- DELETE
- OPTIONS

POST is not generally idempotent.

PATCH is not guaranteed to be idempotent; it depends on the operation's semantics.

## 8. HTTP Status Codes

Status codes indicate the outcome of an HTTP request.

### 1xx - Informational

The request has been received and processing continues.

### 2xx - Success

Examples:

- 200 OK
- 201 Created
- 202 Accepted
- 204 No Content

### 3xx - Redirection

Examples:

- 301 Moved Permanently
- 302 Found
- 304 Not Modified

### 4xx - Client Errors

Examples:

- 400 Bad Request
- 401 Unauthorized
- 403 Forbidden
- 404 Not Found
- 405 Method Not Allowed
- 409 Conflict
- 422 Unprocessable Content
- 429 Too Many Requests

### 5xx - Server Errors

Examples:

- 500 Internal Server Error
- 502 Bad Gateway
- 503 Service Unavailable
- 504 Gateway Timeout

## 9. HTTP Headers

Headers carry additional information.

Important request headers:

### Content-Type

Specifies the media type of the request body.

Example:

```http
Content-Type: application/json
```

### Accept

Indicates the media types the client can process.

### Authorization

Carries authentication credentials.

Example:

```http
Authorization: Bearer <token>
```

### Host

Identifies the target host in HTTP/1.1.

Important response headers:

### Content-Length

Specifies the message body length when applicable.

### Cache-Control

Defines caching behavior.

### Set-Cookie

Instructs the client to store cookies.

### Location

Specifies a target URI, commonly for redirects or newly created resources.

## 10. HTTP Versions

### HTTP/1.1

Common characteristics:

- Persistent connections by default.
- Text-based message syntax.
- Multiple requests can reuse a connection.
- Application-level request pipelining is possible but has limited practical use.

### HTTP/2

Important features:

- Binary framing.
- Multiplexing multiple streams over one connection.
- Header compression using HPACK.
- Stream prioritization mechanisms.

HTTP/2 commonly runs over TCP with TLS.

### HTTP/3

HTTP/3 uses QUIC instead of TCP.

QUIC runs over UDP and integrates TLS 1.3 security into its connection establishment.

It provides stream multiplexing and reduces some connection-related latency problems.

## 11. HTTP vs HTTPS

### HTTP

HTTP transfers application data without built-in TLS protection.

### HTTPS

HTTPS protects HTTP communication using TLS.

TLS provides:

1. Confidentiality through encryption.
2. Integrity protection.
3. Authentication through certificates.

## 12. How HTTPS Works

A simplified HTTPS connection:

1. Client connects to the server.
2. TLS handshake begins.
3. Server presents its certificate.
4. Client validates the certificate.
5. Client and server establish shared cryptographic keys.
6. Encrypted application data is exchanged.

```text
Client                     Server
   |                          |
   | ---- TLS Handshake ----> |
   |                          |
   | <--- Certificate ------- |
   |                          |
   | ---- Key Exchange -----> |
   |                          |
   |   Secure Connection      |
   |                          |
   | ==== HTTPS Request ====> |
   | <=== HTTPS Response ==== |
```

The exact handshake depends on the TLS version and configuration.

## 13. TLS Certificates

A TLS certificate binds a public key to an identity, such as a domain name.

Certificates are commonly issued by Certificate Authorities (CAs).

A client validates the certificate chain and checks whether the certificate is valid for the requested hostname.

Certificates have validity periods and must be renewed when necessary.

## 14. Cookies and Sessions

HTTP is fundamentally stateless.

Each request is independent at the protocol level.

Applications can maintain state using mechanisms such as:

### Cookies

Small pieces of data stored by the client and sent with matching requests.

### Server-side Sessions

The server stores session information and the client sends a session identifier.

### Tokens

A client sends a token, commonly through the Authorization header.

Example:

```http
Authorization: Bearer <access_token>
```

## 15. REST and HTTP

REST is an architectural style for designing networked applications.

REST APIs commonly use HTTP methods and status codes to represent resource operations.

Example:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /users | List users |
| GET | /users/10 | Retrieve a user |
| POST | /users | Create a user |
| PUT | /users/10 | Replace a user |
| PATCH | /users/10 | Update part of a user |
| DELETE | /users/10 | Delete a user |

Using HTTP does not automatically make an API RESTful.

REST includes additional architectural constraints.

## 16. Practical Python Example

Using requests:

```python
import requests

response = requests.get(
    "https://api.example.com/users",
    timeout=5
)

print(response.status_code)
print(response.json())
```

POST example:

```python
payload = {
    "name": "Ali",
    "email": "ali@example.com"
}

response = requests.post(
    "https://api.example.com/users",
    json=payload,
    timeout=5
)

print(response.status_code)
print(response.json())
```

The requests library handles HTTP communication and response processing.

## 17. Common Problems

### 400 Bad Request

The server cannot process the request because the request is invalid.

### 401 Unauthorized

Authentication is missing or invalid.

### 403 Forbidden

The server understands the request but refuses access.

### 404 Not Found

The requested resource cannot be found.

### 429 Too Many Requests

The client exceeded a rate limit.

### 500 Internal Server Error

An unexpected server-side failure occurred.

### 502 Bad Gateway

A gateway or proxy received an invalid response from an upstream server.

### 503 Service Unavailable

The server is temporarily unable to handle the request.

### 504 Gateway Timeout

A gateway or proxy did not receive a timely response from an upstream server.

### SSL/TLS Errors

Possible reasons:

- Expired certificate.
- Invalid certificate chain.
- Hostname mismatch.
- TLS configuration incompatibility.

## 18. Debugging Commands

Inspect HTTP response headers:

```bash
curl -I https://example.com
```

Send a GET request:

```bash
curl https://example.com
```

Send a POST request:

```bash
curl -X POST https://example.com/users \
-H "Content-Type: application/json" \
-d '{"name":"Ali"}'
```

Inspect TLS information:

```bash
openssl s_client \
-connect example.com:443 \
-servername example.com
```

## 19. Interview Questions

1. What is HTTP?
2. What is HTTPS?
3. What is the difference between HTTP and HTTPS?
4. What is TLS?
5. How does the TLS handshake work?
6. What is a TLS certificate?
7. What is the difference between GET and POST?
8. What is the difference between PUT and PATCH?
9. What are safe and idempotent methods?
10. What are HTTP status code categories?
11. What is the difference between 401 and 403?
12. What is the difference between HTTP/1.1, HTTP/2, and HTTP/3?
13. What is the difference between HTTP and REST?
14. Why is HTTP considered stateless?
15. How do cookies and tokens help maintain application state?

## 20. Review Checklist

- [ ] Understand HTTP request structure.
- [ ] Understand HTTP response structure.
- [ ] Understand HTTP methods.
- [ ] Understand safe and idempotent methods.
- [ ] Understand HTTP status codes.
- [ ] Understand HTTP headers.
- [ ] Understand HTTP/1.1.
- [ ] Understand HTTP/2.
- [ ] Understand HTTP/3.
- [ ] Understand TLS.
- [ ] Understand certificates.
- [ ] Understand HTTPS handshake.
- [ ] Understand cookies and sessions.
- [ ] Understand REST and HTTP.
- [ ] Debug requests using curl.
- [ ] Inspect TLS connections using OpenSSL.

## Related Topics

- TCP/IP
- DNS
- TCP Connections
- TLS
- REST APIs
- Authentication
- API Security
