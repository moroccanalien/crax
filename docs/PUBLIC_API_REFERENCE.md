# CRAX Networking Ecosystem: Public API Reference Manual

**CRAX Systems Programming Language**  
*Motto: Control, Lightness, Security*  
*Target: Linux x86_64 | Package Extension: `.crx`*  
*License: Proprietary (All Rights Reserved)*

---

## 1. `crax-net`

Core network address formats, protocol enums, and host resolution.

```crax
#add "standard_library/crax-net/crax-net.crx";
```

### Enums
- `AddressFamily`: `AF_INET = 2`, `AF_INET6 = 10`, `AF_UNIX = 1`
- `SocketType`: `SOCK_STREAM = 1`, `SOCK_DGRAM = 2`, `SOCK_RAW = 3`
- `IPProtocol`: `IPPROTO_TCP = 6`, `IPPROTO_UDP = 17`, `IPPROTO_RAW = 255`
- `NetworkError`: `ERR_OK = 0`, `ERR_SOCKET_CREATE = 1`, `ERR_BIND = 2`, `ERR_LISTEN = 3`, `ERR_CONNECT = 4`, `ERR_SEND = 5`, `ERR_RECV = 6`, `ERR_TIMEOUT = 7`, `ERR_TLS_HANDSHAKE = 8`

### Functions
- `net_resolve_ip(str host) -> str`: Resolves a hostname (e.g. `"google.com"`) to an IPv4 dotted-quad string.
- `net_port_is_valid(int port) -> bool`: Validates that a TCP/UDP port is within `[1, 65535]`.
- `net_is_valid_ipv4(str ip) -> bool`: Checks whether an IP string is a valid non-empty address.

---

## 2. `crax-socket`

POSIX socket lifecycle, options configuration, and non-blocking I/O.

```crax
#add "standard_library/crax-socket/crax-socket.crx";
```

### Functions
- `socket_open(int family, int socket_type, int protocol) -> int`: Creates an endpoint for communication. Returns socket file descriptor `fd >= 0` or negative error code.
- `socket_close_fd(int fd) -> int`: Flushes and releases the socket descriptor.
- `socket_bind_listen(str host, int port, int backlog) -> int`: Creates, binds, and configures a TCP listener socket.
- `socket_accept_client(int server_fd) -> int`: Accepts an incoming client connection on a listening socket.
- `socket_connect_timeout(str host, int port, int timeout_ms) -> int`: Connects to a remote host with an enforced timeout.
- `socket_send_bytes(int fd, str data) -> int`: Transmits raw byte buffer over socket.
- `socket_recv_bytes(int fd, int max_len) -> str`: Receives up to `max_len` bytes.
- `socket_sendto_bytes(int fd, str data, str host, int port) -> int`: Transmits UDP datagram to target destination.
- `socket_recvfrom_bytes(int fd, int max_len) -> str`: Reads incoming UDP datagram.
- `socket_set_opt_timeout(int fd, int timeout_ms) -> int`: Configures `SO_RCVTIMEO` and `SO_SNDTIMEO`.
- `socket_set_opt_reuseaddr(int fd, int enable) -> int`: Enables or disables `SO_REUSEADDR`.
- `socket_set_opt_nonblocking(int fd, int enable) -> int`: Sets non-blocking flags via `fcntl`.
- `socket_shutdown_fd(int fd, int how) -> int`: Shuts down read/write channels (`SHUT_RD=0`, `SHUT_WR=1`, `SHUT_RDWR=2`).

---

## 3. `crax-tcp`

TCP client streams and robust listener infrastructure.

```crax
#add "standard_library/crax-tcp/crax-tcp.crx";
```

### Functions
- `tcp_connect_stream(str host, int port, int timeout_ms) -> int`: Opens a reliable TCP stream connection.
- `tcp_send_all(int stream_fd, str data) -> int`: Transmits full payload over stream.
- `tcp_recv_data(int stream_fd, int max_len) -> str`: Reads data stream chunk.
- `tcp_close_stream(int stream_fd) -> int`: Gracefully closes stream.
- `tcp_create_listener(str host, int port, int backlog) -> int`: Binds TCP server listener.
- `tcp_accept_stream(int listener_fd) -> int`: Accepts pending incoming connection.

---

## 4. `crax-udp`

Connectionless datagram client and server abstractions.

```crax
#add "standard_library/crax-udp/crax-udp.crx";
```

### Functions
- `udp_create_socket() -> int`: Instantiates UDP socket descriptor (`AF_INET`, `SOCK_DGRAM`).
- `udp_bind_socket(str host, int port) -> int`: Binds UDP socket to local address and port.
- `udp_send_datagram(int fd, str data, str host, int port) -> int`: Sends UDP packet.
- `udp_recv_datagram(int fd, int max_len) -> str`: Receives UDP datagram payload.
- `udp_close_socket(int fd) -> int`: Closes UDP socket.

---

## 5. `crax-dns`

RFC 1035 UDP DNS Query Engine. Performs real binary wire packet queries over UDP Port 53.

```crax
#add "standard_library/crax-dns/crax-dns.crx";
```

### Enums
- `DnsRecordType`: `DNS_A = 1`, `DNS_NS = 2`, `DNS_CNAME = 5`, `DNS_SOA = 6`, `DNS_MX = 15`, `DNS_TXT = 16`, `DNS_AAAA = 28`

### Functions
- `dns_query_record(str domain, int record_type, str dns_server) -> str`: Raw RFC 1035 wire query.
- `dns_lookup_a(str domain, str dns_server) -> str`: Queries IPv4 A record (returns e.g. `"173.194.202.138"`).
- `dns_lookup_aaaa(str domain, str dns_server) -> str`: Queries IPv6 AAAA record.
- `dns_lookup_cname(str domain, str dns_server) -> str`: Queries CNAME canonical alias.
- `dns_lookup_mx(str domain, str dns_server) -> str`: Queries MX mail exchange preference.

---

## 6. `crax-http`

HTTP/1.1 Client & Micro-Server protocol parser.

```crax
#add "standard_library/crax-http/crax-http.crx";
```

### Enums
- `HttpStatus`: `HTTP_OK = 200`, `HTTP_CREATED = 201`, `HTTP_MOVED_PERMANENTLY = 301`, `HTTP_FOUND = 302`, `HTTP_BAD_REQUEST = 400`, `HTTP_UNAUTHORIZED = 401`, `HTTP_FORBIDDEN = 403`, `HTTP_NOT_FOUND = 404`, `HTTP_INTERNAL_SERVER_ERROR = 500`, `HTTP_BAD_GATEWAY = 502`

### Functions
- `http_client_get(str host, int port, str path) -> str`: Executes HTTP GET request.
- `http_client_post(str host, int port, str path, str body, str content_type) -> str`: Executes HTTP POST request with payload and Content-Type header.
- `http_client_request(str method, str host, int port, str path, str headers, str body) -> str`: Custom HTTP request.
- `http_get_status_code(str response) -> int`: Extracts numeric status code (e.g. `200`, `301`, `404`).
- `http_get_header_value(str response, str header_name) -> str`: Extracts header value (e.g. `"Server"`, `"Location"`).
- `http_get_body_content(str response) -> str`: Extracts message body after `\r\n\r\n` boundary.

---

## 7. `crax-tls` & `crax-cert`

TLS 1.3 cryptographic transport engine backed by native OpenSSL.

```crax
#add "standard_library/crax-tls/crax-tls.crx";
#add "standard_library/crax-cert/crax-cert.crx";
```

### Functions
- `tls_session_connect(str host, int port, int timeout_ms) -> int`: Performs full TLS 1.3 handshake with SNI support. Returns TLS session handle `> 0`.
- `tls_session_send(int handle, str data) -> int`: Encrypts and transmits record payload over TLS 1.3.
- `tls_session_recv(int handle, int max_len) -> str`: Decrypts and returns TLS record payload.
- `tls_session_close(int handle) -> int`: Sends TLS close_notify alert and cleans up session context.
- `tls_session_get_info(int handle) -> str`: Returns active protocol version, cipher suite, subject, and issuer.
- `tls_session_verify(int handle, str hostname) -> bool`: Verifies peer X.509 certificate trust chain and hostname.
- `cert_validate_hostname(str cert_subject, str expected_host) -> bool`: Checks subject matching.
- `cert_calculate_fingerprint(str cert_raw_bytes) -> str`: Calculates SHA-256 fingerprint hash of certificate.

---

## 8. `crax-https`

Secure encrypted HTTPS client over TLS 1.3.

```crax
#add "standard_library/crax-https/crax-https.crx";
```

### Functions
- `https_client_get(str host, int port, str path) -> str`: Executes secure HTTPS GET request over TLS 1.3 on port 443.
- `https_client_post(str host, int port, str path, str body, str content_type) -> str`: Executes secure HTTPS POST request.
- `https_client_request(str method, str host, int port, str path, str headers, str body) -> str`: Custom HTTPS request.

---

## 9. `crax-websocket`

RFC 6455 WebSocket client protocol with framing and masking.

```crax
#add "standard_library/crax-websocket/crax-websocket.crx";
```

### Enums
- `WebSocketOpcode`: `WS_OP_CONTINUATION = 0`, `WS_OP_TEXT = 1`, `WS_OP_BINARY = 2`, `WS_OP_CLOSE = 8`, `WS_OP_PING = 9`, `WS_OP_PONG = 10`

### Functions
- `websocket_connect(str host, int port, str path) -> int`: Negotiates HTTP 101 Switching Protocols upgrade. Returns connected WebSocket descriptor.
- `websocket_send(int ws_fd, str message) -> int`: Sends RFC 6455 client masked text frame (`FIN=1`, `Opcode=1`).
- `websocket_recv(int ws_fd) -> str`: Receives unmasked WebSocket payload frame.
- `websocket_ping(int ws_fd) -> int`: Sends RFC 6455 ping control frame.
- `websocket_close(int ws_fd, int code) -> int`: Sends close frame with status code and closes socket.

---

## 10. `crax-proxy`

HTTP CONNECT and RFC 1928 SOCKS5 Proxy Tunneling.

```crax
#add "standard_library/crax-proxy/crax-proxy.crx";
```

### Enums
- `ProxyType`: `PROXY_HTTP = 1`, `PROXY_SOCKS4 = 2`, `PROXY_SOCKS5 = 3`

### Functions
- `proxy_connect_http(str proxy_host, int proxy_port, str target_host, int target_port) -> int`: Establishes HTTP CONNECT tunnel. Returns tunneled file descriptor.
- `proxy_connect_socks5(str proxy_host, int proxy_port, str target_host, int target_port) -> int`: Negotiates SOCKS5 handshake (No Auth + Connect command) and returns tunneled socket.

---

## 11. `crax-packet` & `crax-netdiag`

Low-level packet header inspection and network diagnostics.

```crax
#add "standard_library/crax-packet/crax-packet.crx";
#add "standard_library/crax-netdiag/crax-netdiag.crx";
```

### Functions
- `packet_validate_ipv4(str summary) -> str`: Validates IPv4 header checksum (RFC 1071) and field bounds.
- `packet_validate_tcp(str summary) -> str`: Validates TCP segment flags (SYN, ACK, FIN, RST).
- `packet_validate_udp(str summary) -> str`: Validates UDP datagram header.
- `netdiag_ping_host(str host, int port, int count) -> str`: Measures live TCP SYN-ACK RTT latency in milliseconds.
- `netdiag_scan_ports(str host, int start_port, int end_port, int timeout_ms) -> str`: Scans a range of target ports and reports open endpoints.
- `netdiag_list_interfaces() -> str`: Enumerates active local network interfaces (e.g. `lo`, `eth0`) and IPv4 addresses via `getifaddrs`.

---

## 12. `crax-crypto`

Cryptographic digests, constant-time operations, CSPRNG entropy.

```crax
#add "standard_library/crax-crypto/crax-crypto.crx";
```

### Functions
- `crypto_sha256(str input) -> str`: Computes 256-bit SHA-256 digest hex string.
- `crypto_sha3_256(str input) -> str`: Computes SHA3-256 digest.
- `crypto_hmac_sha256(str key, str message) -> str`: Computes HMAC-SHA256 authentication tag.
- `crypto_constant_time_equals(str a, str b) -> bool`: Constant-time string comparison (immune to side-channel timing attacks).
- `crypto_secure_random_hex(int len) -> str`: Generates cryptographically secure random hexadecimal entropy string.
- `crypto_secure_random_range(int min, int max) -> int`: Generates unbiased random integer in range `[min, max]`.

---

## 13. `crax-auth` (Enterprise Security & Authentication Layer)

Standards-compliant authentication primitives (RFC 6750, RFC 7617, RFC 7519, RFC 2104, NIST SP 800-63B / SP 800-132).

```crax
#add "standard_library/crax-auth/crax-auth.crx";
```

### Enums & Status Codes
- `AuthScheme`: `AUTH_NONE = 0`, `AUTH_BEARER = 1`, `AUTH_BASIC = 2`, `AUTH_API_KEY = 3`, `AUTH_HMAC_SIG = 4`, `AUTH_JWT = 5`
- `AuthStatus`:
  - `AUTH_SUCCESS = 0`: Operation completed and verified successfully.
  - `AUTH_ERR_MISSING_HEADER = 1`: Authentication header missing or empty.
  - `AUTH_ERR_INVALID_SCHEME = 2`: Header does not match expected scheme.
  - `AUTH_ERR_INVALID_TOKEN = 3`: Malformed token structure.
  - `AUTH_ERR_SIGNATURE_MISMATCH = 4`: Cryptographic signature verification failed.
  - `AUTH_ERR_EXPIRED = 5`: Token or request timestamp expired.
  - `AUTH_ERR_NOT_YET_VALID = 6`: Token not valid yet (`nbf` in future).
  - `AUTH_ERR_REPLAY_DETECTED = 7`: Replay attack detected via nonce cache.
  - `AUTH_ERR_INSUFFICIENT_ENTROPY = 8`: Token fails minimum length or entropy.
  - `AUTH_ERR_UNSUPPORTED_ALGORITHM = 9`: Token algorithm not in configured allowlist.
  - `AUTH_ERR_ALG_NONE_REJECTED = 10`: Critical `alg: none` exploit attempt blocked.
  - `AUTH_ERR_REVOKED = 11`: Token explicitly revoked in CRL registry.
  - `AUTH_ERR_INVALID_ISSUER = 12`: Expected issuer does not match `iss` claim.
  - `AUTH_ERR_INVALID_AUDIENCE = 13`: Expected audience does not match `aud` claim.
  - `AUTH_ERR_INSUFFICIENT_SCOPE = 14`: Required permission scope not present.
  - `AUTH_ERR_INSECURE_TRANSPORT = 15`: Insecure transport (HTTPS required).

### Structured Groups
- `AuthToken`: `{ str token_value; str subject; str issuer; str audience; str scopes; int issued_at; int not_before; int expires_at; bool is_valid; int status_code; }`
- `AuthSignature`: `{ str signature; str nonce; int timestamp; str canonical_string; bool is_verified; int status_code; }`
- `AuthBasicCredentials`: `{ str username; str password; bool is_valid; int status_code; }`
- `ApiKeyMetadata`: `{ str key_id; str key_hash; str prefix; str scopes; int created_at; int expires_at; bool is_active; int status_code; }`

### 1. RFC 6750 Bearer Tokens & Revocation
- `auth_bearer_header(str token) -> str`: Creates canonical HTTP `Authorization: Bearer <token>\r\n` header.
- `auth_extract_bearer_token(str header) -> str`: Extracts token payload from header (case-insensitive `Bearer ` prefix, returns `""` if invalid).
- `auth_validate_bearer_token_entropy(str token, int min_len) -> bool`: Validates token character set and minimum entropy length.
- `auth_generate_bearer_token(int bytes_len) -> str`: Generates CSPRNG random hex bearer token.
- `auth_revoke_token(str token_id) -> bool`: Adds token ID to the thread-safe in-memory CRL revocation store.
- `auth_is_token_revoked(str token_id) -> bool`: Checks whether token ID has been revoked.
- `auth_has_scope(str token_scopes, str required_scope) -> bool`: Validates word-bounded permission scope presence.

### 2. RFC 7617 HTTP Basic Authentication & Password Storage
- `auth_basic_header(str user, str pass) -> str`: Creates canonical `Authorization: Basic <base64(user:pass)>\r\n` header.
- `auth_extract_basic_user(str header) -> str`: Decodes Basic Auth header and extracts username.
- `auth_extract_basic_pass(str header) -> str`: Decodes Basic Auth header and extracts password.
- `auth_verify_basic(str header, str expected_user, str expected_pass) -> bool`: Verifies credentials in constant time.
- `auth_hash_password(str password, str salt, int iterations) -> str`: Computes PBKDF2-HMAC-SHA256 hash (100,000 iterations NIST SP 800-63B).
- `auth_verify_password(str password, str salt, int iterations, str expected_hash) -> bool`: Verifies password against PBKDF2 hash in constant time.
- `auth_mask_secret(str secret) -> str`: Masks sensitive credentials for safe diagnostics and log emission.

### 3. RFC 2104 Canonical Request Signing & Anti-Replay Defense
- `auth_canonical_request(str method, str path, str query, int timestamp, str nonce, str body_hash) -> str`: Formats 6-part canonical request string (`METHOD\nPATH\nQUERY\nTIMESTAMP\nNONCE\nBODY_HASH`).
- `auth_sign_request_canonical(str secret, str method, str path, str query, int timestamp, str nonce, str body) -> str`: Computes HMAC-SHA256 signature over 6-part canonical request.
- `auth_sign_request(str secret, str method, str path, int timestamp, str nonce, str body) -> str`: Convenience signing with empty query string.
- `auth_verify_request_canonical(str secret, str method, str path, str query, int timestamp, str nonce, str body, str signature, int current_time, int max_skew) -> int`: Verifies canonical request signature in constant time, validates timestamp skew, and checks anti-replay sliding window nonce cache. Returns structured `AuthStatus` code.
- `auth_verify_request_signature(str secret, str method, str path, int timestamp, str nonce, str body, str signature, int current_time, int max_skew) -> bool`: Boolean wrapper for request verification.
- `auth_generate_api_signature(str api_secret, str payload) -> str`: Computes HMAC-SHA256 tag over payload.
- `auth_verify_api_signature(str api_secret, str payload, str provided_sig) -> bool`: Constant-time signature verification.

### 4. RFC 7519 JSON Web Token (JWT) Engine
- `auth_create_jwt_token(str secret, str subject, str issuer, int exp_timestamp) -> str`: Creates standard signed JWT (`header.payload.signature`).
- `auth_create_jwt_token_full(str secret, str kid, str subject, str issuer, str audience, int exp_timestamp, int nbf_timestamp) -> str`: Creates full claims JWT including `kid`, `aud`, and `nbf`.
- `auth_verify_jwt_token(str secret, str token, int current_time) -> bool`: Boolean signature and `exp` verification.
- `auth_verify_jwt_token_claims(str secret, str token, str expected_issuer, str expected_audience, int current_time) -> int`: Full cryptographic and claims verification. Rejects `alg: none` (`AUTH_ERR_ALG_NONE_REJECTED` = 10), checks `exp` (5), `nbf` (6), `iss` (12), `aud` (13), and HMAC signature (4).
- `auth_extract_jwt_subject(str token) -> str`: Untrusted extraction of `sub` claim.
- `auth_extract_jwt_issuer(str token) -> str`: Untrusted extraction of `iss` claim.
- `auth_extract_jwt_audience(str token) -> str`: Untrusted extraction of `aud` claim.
- `auth_extract_jwt_expiration(str token) -> int`: Untrusted extraction of `exp` timestamp.
- `auth_extract_jwt_not_before(str token) -> int`: Untrusted extraction of `nbf` timestamp.
- `auth_extract_jwt_algorithm(str token) -> str`: Untrusted extraction of header `alg` field.

### 5. NIST SP 800-63B Secure API Key Management
- `auth_generate_secure_api_key(str prefix) -> str`: Generates 32-byte CSPRNG random hex API key with custom prefix.
- `auth_hash_key(str api_key, str salt) -> str`: Computes salted HMAC-SHA256 key hash for secure persistence.
- `auth_verify_api_key(str api_key, str salt, str expected_hash) -> bool`: Constant-time API key verification.

### 6. Entropy & Time Utilities
- `auth_generate_crypto_nonce(int len) -> str`: Generates alphanumeric cryptographic nonce.
- `auth_current_unix_time() -> int`: Returns current POSIX epoch time in seconds.
