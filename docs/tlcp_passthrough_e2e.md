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
    --jobs=16 \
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

## Unit Test

Command:

```bash
bazel test //test/extensions/filters/listener/tls_inspector:tls_inspector_test \
  --@envoy//bazel:http3=False \
  --jobs=16 \
  --copt=-Wno-error=overloaded-virtual \
  --host_copt=-Wno-error=overloaded-virtual \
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
TlcpMultipleReads
```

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

## Envoy Stats

Command:

```bash
curl -s 'http://127.0.0.1:9901/stats?filter=tls_inspector'
```

Result:

```text
tls_inspector.alpn_found: 0
tls_inspector.alpn_not_found: 2
tls_inspector.client_hello_too_large: 0
tls_inspector.sni_found: 2
tls_inspector.sni_not_found: 0
tls_inspector.tls_found: 2
tls_inspector.tls_not_found: 0
```

Command:

```bash
curl -s 'http://127.0.0.1:9901/stats?filter=tlcp_'
```

Key stats:

```text
tcp.tlcp_foo.downstream_cx_total: 1
tcp.tlcp_default.downstream_cx_total: 1
cluster.tlcp_backend.upstream_cx_total: 1
cluster.tlcp_backend.default.total_match_count: 1
```

## Result

The patched `tls_inspector` parsed TLCP ClientHello records, extracted SNI, set
the transport protocol to `tls`, and allowed Envoy filter-chain matching to route
TLCP passthrough traffic by SNI. The successful `foo.example.com` test completed a
real TLCP handshake through Envoy and exchanged application data with the GmSSL
double-certificate backend.
