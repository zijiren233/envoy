# TLCP Passthrough E2E Verification

This document records the end-to-end verification for TLCP ClientHello parsing in
`tls_inspector` and SNI-based TCP passthrough routing.

## Environment

Repository paths:

```text
<repo>
<repo>/envoy/envoy
```

Test workspace:

```text
<workdir>
```

GmSSL:

```text
GmSSL with TLCP support
```

Envoy version:

```text
./envoy-static  version: <envoy-revision>/1.27.7/Modified/DEBUG/BoringSSL
```

## Build

The build used the Envoy build image as the base:

```text
envoyproxy/envoy-build-ubuntu:86873047235e9b8232df989a5999b9bebf9db69c
```

The local build image added linker tools required for this build:

```dockerfile
FROM envoyproxy/envoy-build-ubuntu:86873047235e9b8232df989a5999b9bebf9db69c
USER root
RUN apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y binutils lld && rm -rf /var/lib/apt/lists/*
```

Build command:

```bash
docker run --rm -u 1000:1000 \
  -e USER=envoybuild \
  -e HOME=/tmp/bazelhome \
  -e XDG_CACHE_HOME=/tmp/bazelhome/.cache \
  -v <repo>:/repo \
  -v <bazel-cache>:/tmp/bazelhome \
  -w /repo/envoy/envoy \
  <local-envoy-build-image> \
  bash -lc "bazel build //source/exe:envoy-static \
    --define wasm=disabled \
    --@envoy//bazel:http3=False \
    --jobs=32 \
    --copt=-Wno-error=overloaded-virtual \
    --host_copt=-Wno-error=overloaded-virtual \
    --copt=-Wno-error=dangling-reference \
    --host_copt=-Wno-error=dangling-reference \
    --copt=-Wno-error=redundant-move \
    --host_copt=-Wno-error=redundant-move \
    --linkopt=-fuse-ld=lld \
    --color=no \
    --curses=no"
```

Build result:

```text
Target //source/exe:envoy-static up-to-date:
  bazel-bin/source/exe/envoy-static
INFO: Build completed successfully
```

The binary was copied to:

```text
<workdir>/envoy-static
```

## Implementation Basis

The TLCP parser in `tls_inspector` is intentionally aligned with Envoy's
existing TLS path and listener-filter read contract.

Envoy listener-buffer behavior:

- `ActiveTcpSocket` calls the listener filter and, when the filter returns
  `StopIteration`, asserts that the current buffer length is smaller than
  `maxReadBytes()`.
- `ActiveTcpSocket` grows the listener buffer only when the filter increases
  `maxReadBytes()`.
- `ListenerFilterBufferImpl` peeks from the socket and reuses the configured
  capacity until `resetCapacity()` is called.

Envoy TLS inspector behavior:

- The normal TLS path feeds the available bytes to BoringSSL.
- BoringSSL returns `SSL_ERROR_WANT_READ` when the ClientHello is incomplete.
- On `SSL_ERROR_WANT_READ`, Envoy doubles `requested_read_bytes_` up to
  `max_client_hello_size`.

TLCP behavior from open-source GM implementations:

- GmSSL defines TLCP protocol version `0x0101`, a 5-byte record header, a
  16 KiB plaintext record limit, and a 4-byte handshake header.
- GmSSL emits TLCP ClientHello with record version `0x0101`, handshake version
  `0x0101`, and TLS-style fields: random, session_id, cipher_suites,
  compression_methods, and extensions.
- GmSSL uses extension `0` for SNI and extension `16` for ALPN in TLCP
  ClientHello.
- Tongsuo's NTLS code reads the 4-byte handshake header first, then continues
  reading until the advertised handshake body length is available. Its record
  layer accepts NTLS/TLCP version `0x0101`.

The TLCP path bypasses BoringSSL, so it must perform the same two obligations
itself: request a larger listener buffer while the header or record is
incomplete, and aggregate handshake payload bytes across consecutive TLCP
handshake records before parsing ClientHello fields.

## Unit Test

Command:

```bash
bazel test //test/extensions/filters/listener/tls_inspector:tls_inspector_test \
  --@envoy//bazel:http3=False \
  --jobs=32 \
  --copt=-Wno-error=overloaded-virtual \
  --host_copt=-Wno-error=overloaded-virtual \
  --copt=-Wno-error=dangling-reference \
  --host_copt=-Wno-error=dangling-reference \
  --copt=-Wno-error=redundant-move \
  --host_copt=-Wno-error=redundant-move \
  --test_output=errors \
  --color=no \
  --curses=no
```

Result:

```text
Executed 1 out of 1 test: 1 test passes.
```

Covered TLCP cases:

```text
TlcpSniRegistered
TlcpAlpnRegistered
TlcpFragmentedClientHelloAcrossRecords
TlcpShortInitialReadBufferRequestsMoreData
TlcpMultipleReads
```

Boundary coverage:

- A TLCP ClientHello split across two TLCP handshake records returns
  `StopIteration` after the first record, records no `tls_not_found`, then
  extracts SNI after the second record is available.
- A TLCP prefix read with `initial_read_buffer_size = 4` returns
  `StopIteration`, doubles `maxReadBytes()` to `8`, and records no
  `bytes_processed` histogram until a parse result is available.
- Envoy bootstrap validation requires configured `initial_read_buffer_size` to
  be at least 256. The 4-byte read-buffer case is covered as a direct
  listener-filter unit boundary, while the E2E config uses the minimum valid
  bootstrap value.
- Existing SNI and ALPN TLCP tests still parse the unfragmented TLCP
  ClientHello layout.

## Certificates

The TLCP server used an SM2 double-certificate chain generated with GmSSL.

The generation flow creates:

- a root CA
- a TLCP intermediate CA
- a TLCP server signing certificate
- a TLCP server encryption certificate
- a combined TLCP server certificate chain
- a combined TLCP server key file

Commands:

```bash
cd <workdir>

PASS='<password>'

gmssl sm2keygen \
  -pass "${PASS}" \
  -out sm2_root_ca_key.pem

gmssl certgen \
  -C CN \
  -ST Beijing \
  -L Haidian \
  -O Higress \
  -OU TLCP \
  -CN "Higress SM2 Test Root CA" \
  -days 3650 \
  -key sm2_root_ca_key.pem \
  -pass "${PASS}" \
  -out sm2_root_ca_cert.pem \
  -key_usage keyCertSign \
  -key_usage cRLSign \
  -ca

gmssl sm2keygen \
  -pass "${PASS}" \
  -out sm2_tlcp_ca_key.pem

gmssl reqgen \
  -C CN \
  -ST Beijing \
  -L Haidian \
  -O Higress \
  -OU TLCP \
  -CN "Higress SM2 TLCP CA" \
  -key sm2_tlcp_ca_key.pem \
  -pass "${PASS}" \
  -out sm2_tlcp_ca_req.pem

gmssl reqsign \
  -in sm2_tlcp_ca_req.pem \
  -days 1825 \
  -key_usage keyCertSign \
  -key_usage cRLSign \
  -path_len_constraint 0 \
  -cacert sm2_root_ca_cert.pem \
  -key sm2_root_ca_key.pem \
  -pass "${PASS}" \
  -out sm2_tlcp_ca_cert.pem \
  -ca

gmssl sm2keygen \
  -pass "${PASS}" \
  -out sm2_tlcp_server_sign_key.pem

gmssl reqgen \
  -C CN \
  -ST Beijing \
  -L Haidian \
  -O Higress \
  -OU TLCP \
  -CN "foo.example.com" \
  -key sm2_tlcp_server_sign_key.pem \
  -pass "${PASS}" \
  -out sm2_tlcp_server_sign_req.pem

gmssl reqsign \
  -in sm2_tlcp_server_sign_req.pem \
  -days 365 \
  -key_usage digitalSignature \
  -ext_key_usage serverAuth \
  -subject_dns_name foo.example.com \
  -subject_dns_name localhost \
  -cacert sm2_tlcp_ca_cert.pem \
  -key sm2_tlcp_ca_key.pem \
  -pass "${PASS}" \
  -out sm2_tlcp_server_sign_cert.pem

gmssl sm2keygen \
  -pass "${PASS}" \
  -out sm2_tlcp_server_enc_key.pem

gmssl reqgen \
  -C CN \
  -ST Beijing \
  -L Haidian \
  -O Higress \
  -OU TLCP \
  -CN "foo.example.com" \
  -key sm2_tlcp_server_enc_key.pem \
  -pass "${PASS}" \
  -out sm2_tlcp_server_enc_req.pem

gmssl reqsign \
  -in sm2_tlcp_server_enc_req.pem \
  -days 365 \
  -key_usage keyEncipherment \
  -ext_key_usage serverAuth \
  -subject_dns_name foo.example.com \
  -subject_dns_name localhost \
  -cacert sm2_tlcp_ca_cert.pem \
  -key sm2_tlcp_ca_key.pem \
  -pass "${PASS}" \
  -out sm2_tlcp_server_enc_cert.pem

cat sm2_tlcp_server_sign_cert.pem > sm2_tlcp_server_certs.pem
cat sm2_tlcp_server_enc_cert.pem >> sm2_tlcp_server_certs.pem
cat sm2_tlcp_ca_cert.pem >> sm2_tlcp_server_certs.pem

cat sm2_tlcp_server_sign_key.pem > sm2_tlcp_server_keys.pem
cat sm2_tlcp_server_enc_key.pem >> sm2_tlcp_server_keys.pem
```

Important files:

```text
<workdir>/sm2_root_ca_cert.pem
<workdir>/sm2_tlcp_server_certs.pem
<workdir>/sm2_tlcp_server_keys.pem
```

The server certificate contained:

```text
CN: foo.example.com
SAN: foo.example.com
SAN: localhost
```

Test request:

```bash
printf 'GET / HTTP/1.1\r\nHost: foo.example.com\r\n\r\n' > <workdir>/message.txt
```

## Backend

The backend was a real GmSSL TLCP server with `-www`, so it returned `HTTP 200`
and echoed the received application data.

Command:

```bash
cd <workdir>

gmssl tlcp_server -port 15443 \
  -cert sm2_tlcp_server_certs.pem \
  -key sm2_tlcp_server_keys.pem \
  -pass "${PASS}" \
  -cipher_suite TLS_ECC_SM4_CBC_SM3 \
  -www \
  -verbose
```

Listening socket:

```text
0.0.0.0:15443 users:(("gmssl",pid=<pid>,fd=<fd>))
```

## Envoy Configuration

File:

```text
<workdir>/envoy-tlcp-passthrough.yaml
```

Complete config:

```yaml
static_resources:
  listeners:
  - name: tlcp_passthrough_listener
    address:
      socket_address:
        address: 127.0.0.1
        port_value: 10043
    listener_filters:
    - name: envoy.filters.listener.tls_inspector
      typed_config:
        "@type": type.googleapis.com/envoy.extensions.filters.listener.tls_inspector.v3.TlsInspector
        initial_read_buffer_size: 256
    filter_chains:
    - filter_chain_match:
        server_names: ["foo.example.com"]
      filters:
      - name: envoy.filters.network.tcp_proxy
        typed_config:
          "@type": type.googleapis.com/envoy.extensions.filters.network.tcp_proxy.v3.TcpProxy
          stat_prefix: tlcp_foo
          cluster: tlcp_backend
    - filters:
      - name: envoy.filters.network.tcp_proxy
        typed_config:
          "@type": type.googleapis.com/envoy.extensions.filters.network.tcp_proxy.v3.TcpProxy
          stat_prefix: tlcp_default
          cluster: blackhole_backend

  clusters:
  - name: tlcp_backend
    connect_timeout: 1s
    type: STATIC
    load_assignment:
      cluster_name: tlcp_backend
      endpoints:
      - lb_endpoints:
        - endpoint:
            address:
              socket_address:
                address: 127.0.0.1
                port_value: 15443

  - name: blackhole_backend
    connect_timeout: 1s
    type: STATIC
    load_assignment:
      cluster_name: blackhole_backend
      endpoints:
      - lb_endpoints:
        - endpoint:
            address:
              socket_address:
                address: 127.0.0.1
                port_value: 15444

admin:
  address:
    socket_address:
      address: 127.0.0.1
      port_value: 9901
```

Routing expectations:

- SNI `foo.example.com` matches the first filter chain and routes to
  `tlcp_backend` at `127.0.0.1:15443`.
- Other SNI values match the default filter chain and route to
  `blackhole_backend` at `127.0.0.1:15444`.
- Port `15444` has no listener, so the default-chain path fails quickly.

Config validation:

```bash
cd <workdir>

./envoy-static --mode validate \
  -c envoy-tlcp-passthrough.yaml \
  --log-level warn
```

Result:

```text
configuration 'envoy-tlcp-passthrough.yaml' OK
```

Envoy command:

```bash
cd <workdir>

<workdir>/envoy-static \
  -c <workdir>/envoy-tlcp-passthrough.yaml \
  --log-level info
```

Listening sockets:

```text
127.0.0.1:10043 users:(("envoy-static",pid=<pid>,...))
127.0.0.1:9901  users:(("envoy-static",pid=<pid>,...))
```

## Successful SNI Test

Client command:

```bash
cd <workdir>

timeout 12 gmssl tlcp_client \
  -host 127.0.0.1 \
  -port 10043 \
  -server_name foo.example.com \
  -cacert sm2_root_ca_cert.pem \
  -cipher_suite TLS_ECC_SM4_CBC_SM3 \
  -in message.txt \
  -verbose
```

Exit code:

```text
FOO_RC=0
```

Client output:

```text
Connection established
Protocol: TLCP
CipherSuite: TLS_ECC_SM4_CBC_SM3
Certificate.subject
    commonName: foo.example.com
```

HTTP response:

```text
HTTP/1.0 200 OK
Content-Type: text/plain
Content-Length: 41
Connection: close
```

Echoed request body:

```text
GET / HTTP/1.1
Host: foo.example.com
```

Backend log showed the same application data:

```text
socket connected

GET / HTTP/1.1
Host: foo.example.com
```

## Default-Chain SNI Test

Client command:

```bash
cd <workdir>

timeout 8 gmssl tlcp_client \
  -host 127.0.0.1 \
  -port 10043 \
  -server_name bar.example.com \
  -cacert sm2_root_ca_cert.pem \
  -cipher_suite TLS_ECC_SM4_CBC_SM3 \
  -in message.txt \
  -verbose
```

Exit code:

```text
BAD_RC=255
```

Client output:

```text
send ClientHello
Extensions
    server_name (0)
        host_name: bar.example.com

recv error: 104 (Connection reset by peer)
tlcp_client: error
```

This confirms that `bar.example.com` selected the default filter chain.

## Fragmented ClientHello E2E Test

The fragmented test uses a TCP shim in front of Envoy. The shim reads the first
TLCP record from the GmSSL client, splits the ClientHello handshake payload into
two TLCP handshake records, forwards both records to Envoy, then relays all
remaining bytes in both directions.

File:

```text
<workdir>/fragment_tlcp_clienthello.py
```

Script:

```python
#!/usr/bin/env python3
import select
import socket
import struct

LISTEN = ("127.0.0.1", 10443)
TARGET = ("127.0.0.1", 10043)
SPLIT_AT = 14


def recv_exact(sock, size):
    chunks = []
    remaining = size
    while remaining:
        chunk = sock.recv(remaining)
        if not chunk:
            raise EOFError("unexpected EOF")
        chunks.append(chunk)
        remaining -= len(chunk)
    return b"".join(chunks)


def relay(left, right):
    sockets = [left, right]
    while sockets:
        readable, _, _ = select.select(sockets, [], [])
        for src in readable:
            dst = right if src is left else left
            data = src.recv(16384)
            if not data:
                return
            dst.sendall(data)


with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as listener:
    listener.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    listener.bind(LISTEN)
    listener.listen(1)
    client, _ = listener.accept()
    with client:
        upstream = socket.create_connection(TARGET)
        with upstream:
            header = recv_exact(client, 5)
            content_type, version, length = struct.unpack("!BHH", header)
            payload = recv_exact(client, length)
            if content_type == 0x16 and version == 0x0101 and length > SPLIT_AT:
                upstream.sendall(struct.pack("!BHH", content_type, version, SPLIT_AT))
                upstream.sendall(payload[:SPLIT_AT])
                upstream.sendall(struct.pack("!BHH", content_type, version, length - SPLIT_AT))
                upstream.sendall(payload[SPLIT_AT:])
            else:
                upstream.sendall(header + payload)
            relay(client, upstream)
```

Shim command:

```bash
cd <workdir>
python3 fragment_tlcp_clienthello.py
```

Client command:

```bash
cd <workdir>

timeout 12 gmssl tlcp_client \
  -host 127.0.0.1 \
  -port 10443 \
  -server_name foo.example.com \
  -cacert sm2_root_ca_cert.pem \
  -cipher_suite TLS_ECC_SM4_CBC_SM3 \
  -in message.txt \
  -verbose
```

Observed result:

```text
FRAG_RC=255
```

Envoy stats after the run showed `sni_found: 3`, `tls_found: 3`, and
`tcp.tlcp_foo.downstream_cx_total: 2`, so Envoy parsed the fragmented TLCP
ClientHello and selected the SNI-matched passthrough filter chain.

The GmSSL backend then rejected the fragmented ClientHello:

```text
Record
    ContentType: Handshake (22)
    Version: TLCP (0101)
    Length: 14
    Handshake
        Type: ClientHello (1)
        Length: 67
Alert:
    Level: fatal (2)
    Reason: unexpected_message (10)
```

This validates Envoy's filter-chain selection for a TLCP ClientHello fragmented
at the record layer. It also documents a GmSSL backend limitation: the tested
GmSSL server parser expects the full ClientHello handshake message in one
record. Tongsuo's NTLS state machine reads the 4-byte handshake header and then
continues reading the advertised body length across records.

## Envoy Stats

Command:

```bash
curl -s 'http://127.0.0.1:9901/stats?filter=tls_inspector'
```

Result:

```text
tls_inspector.alpn_found: 0
tls_inspector.alpn_not_found: 3
tls_inspector.client_hello_too_large: 0
tls_inspector.sni_found: 3
tls_inspector.sni_not_found: 0
tls_inspector.tls_found: 3
tls_inspector.tls_not_found: 0
```

Command:

```bash
curl -s 'http://127.0.0.1:9901/stats?filter=tlcp_'
```

Key stats:

```text
tcp.tlcp_foo.downstream_cx_total: 2
tcp.tlcp_default.downstream_cx_total: 1
cluster.tlcp_backend.upstream_cx_total: 2
cluster.tlcp_backend.default.total_match_count: 1
```

## Result

The patched `tls_inspector` parsed TLCP ClientHello records, extracted SNI, set
the transport protocol to `tls`, and allowed Envoy filter-chain matching to route
TLCP passthrough traffic by SNI. The successful `foo.example.com` test completed a
real TLCP handshake through Envoy and exchanged application data with the GmSSL
double-certificate backend. The fragmented ClientHello test additionally
validated Envoy's SNI route selection for record-layer TLCP ClientHello
fragmentation, with the final handshake stopped by the GmSSL backend parser.
