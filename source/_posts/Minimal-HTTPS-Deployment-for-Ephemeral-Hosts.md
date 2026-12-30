---
title: Minimal HTTPS Deployment for Ephemeral Hosts
date: 2026-12-27
updated: 2026-12-27
categories:
  - "Systems"
tags:
  - "reference"
  - "systems"
  - "web"
  - "linux"
sticky: 4
excerpt: Two zero-middleware HTTPS deployment workflows for internet-facing services on changing hosts or public IPs—explicit-trust self-signed certificates vs. monthly Public CA certificates.
---

When exposing an internet-facing service (whether a REST API, web backend, or internal tool), authentication tokens or API keys alone do not encrypt traffic or prevent abuse—you also need HTTPS (TLS) and basic resource limits. Many deployments reach for reverse proxies, ACME daemons, or container orchestrators by default, even when a single TLS-capable server binary on an ephemeral host or changing IP address is enough.

This post outlines two minimal, zero-middleware HTTPS workflows—one using self-signed certificates with explicit client trust, and one using monthly Public CA certificates aligned with a monthly server rental and maintenance cycle.

## Theory

- **HTTPS = HTTP over TLS.** TLS encrypts traffic, prevents tampering, and proves server identity via an **X.509 certificate** (public key + `SubjectAltName` [SAN] + validity window + issuer signature) paired with a secret **private key**, serialized in **PEM** format (`-----BEGIN CERTIFICATE-----` / `-----BEGIN PRIVATE KEY-----`).
- **Certificate verification:** Clients accept a certificate only if its SAN matches the URL's hostname or IP address and it chains to a trusted anchor:
  - *Public CAs* (e.g., ZeroSSL, Let's Encrypt) are pre-trusted by operating systems and `curl` for public domains and supported public IPs (never private IPs).
  - *Explicit trust* (`curl --cacert server.crt ...`, like `ssh -i`) trusts one specific certificate for any IP or hostname without a public CA. Never use `curl -k` (which skips identity verification).
- **Public-CA IP validation (CA/B Forum BR §3.2.2.5):** Email and forward DNS are disallowed for raw IPs. Control must be proven on port `80` or `443` via **HTTP/HTTPS file upload** (`/.well-known/pki-validation/<file>.txt`, §3.2.2.5.1) or **ACME `http-01`/`tls-alpn-01`** (RFC 8738 with multi-perspective corroboration), or via a reverse-DNS TXT record (§3.2.2.5.8, usually unavailable on rented hosts).
- **Certificate chains:** Public CAs sign leaf certificates (`certificate.crt`) with an intermediate CA (`ca_bundle.crt`). Most TLS server libraries expect the concatenated chain (`certificate.crt` followed by `ca_bundle.crt`, i.e., `fullchain.pem`) in the certificate path so clients can verify the full chain.
- **Lifetime schedule (CA/B Forum Ballot SC-081v3):** Max single-certificate validity and domain/IP validation (DCV) data reuse for publicly trusted CAs step down in phases: **200 days** (from March 15, 2026) → **100 days** (March 15, 2027) → **47 days** / 46 effective days with **10-day** DCV reuse (March 15, 2029). Annual CA plans issue certificates in segments up to the active cap, and free Let's Encrypt IP certificates require the **160-hour / ~6.6-day** `shortlived` profile. Self-signed certificates are exempt—you pick any `-days` (`90`, `365`, `3650`, etc.), though clients still enforce `NotAfter`.
- **Privileged ports:** Ports `< 1024` (`80`, `443`) require `root` or `CAP_NET_BIND_SERVICE` on Linux.
- **Transport vs. application security:** TLS secures the wire; the application must still enforce authentication, authorization, input validation, request size/timeout bounds, and concurrency/rate limits (`429`/`503`).

## Shared Assumptions

- The server's hostname and/or IP address can change at any time.
- The operator can manually `Ctrl-C` and restart the server at any time.
- No separate CA hierarchy, ACMEv2 daemon, or live certificate reload is needed.

## Option 1: Self-Signed Certificate with Explicit Trust

### Assumptions

- The operator directly issues PEM certificates and keys, and clients rely on explicit certificate trust (`--cacert`) rather than ambient OS/browser trust.
- When the hostname or IP changes, the operator redistributes the new certificate to clients and abandons the old one.

### Workflow

1. **Enable TLS and resource limits in the server:**
   - Configure the server binary to accept a PEM certificate path and private key path directly (terminating TLS in-process without a reverse proxy).
   - Bound maximum request payload sizes, read/write timeouts, authentication, input validation, and `429`/`503` concurrency/rate limits in the application.
2. **Issue and inspect a self-signed PEM pair** with the current IP or hostname in `SubjectAltName`:
   ```sh
   # Issue ECDSA P-256 self-signed cert + private key
   openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 -nodes \
     -keyout server.key -out server.crt -days 365 -subj "/CN=<host-or-ip>" \
     -addext "subjectAltName=IP:<ip>"   # or DNS:<hostname>

   # Inspect subject, SANs, and expiry
   openssl x509 -in server.crt -noout -subject -ext subjectAltName -dates

   # Verify cert and key match (outputs should be identical)
   openssl x509 -in server.crt -noout -pubkey | openssl md5
   openssl pkey -in server.key -pubout | openssl md5
   ```
3. **Run and verify:**
   - Start the server on its chosen TCP port (open that port in the firewall and expose no plain HTTP API port; use an unprivileged port unless running as `root` or with `CAP_NET_BIND_SERVICE`).
   - Distribute `server.crt` to clients and test with explicit trust (no `-k`):
     ```sh
     openssl s_client -connect <ip-or-host>:<port> -CAfile server.crt -brief </dev/null
     curl --cacert server.crt https://<ip-or-host>:<port>/health
     ```
4. **Rotate on IP/hostname change (or expiry):** Generate a new `(server.crt, server.key)` for the new IP/hostname, replace the files on the server, `Ctrl-C` and restart the server, redistribute `server.crt` to clients, and abandon the old certificate.

### Operational Style

- **Zero-middleware / single-binary:** One self-contained server binary on a single chosen port; no reverse proxy, ACME daemon, or orchestrator.
- **Explicit-trust (like `ssh -i`):** No ambient system trust stores; clients pass `--cacert server.crt` explicitly and the server reads the PEM paths it is given.
- **Ephemeral-identity, interactive:** IPs, hostnames, and certificates are disposable (re-issue, redistribute, abandon old ones), while the process is managed interactively (`tmux` / `Ctrl-C`) with minimal ceremony. Because `-days` is arbitrary, certificate lifetime can be sized directly to your server rental or auditing cycle (e.g. `365` days or longer) rather than forcing a monthly renewal cadence.

## Option 2: Monthly Public CA Certificate for a Public IP

### Assumptions

- The host has a **publicly routable IPv4 address** (not private or NAT-only) that may change when a new server is rented.
- Clients rely on ambient OS/`curl`/browser trust rather than out-of-band certificate redistribution.
- TCP port `80` can be opened in the firewall and temporarily bound during validation, alongside the HTTPS service port.
- A paid CA subscription (e.g., ZeroSSL Basic, which limits concurrent active certificates rather than charging per IP change and frees slots as certificates expire) and its **REST API key** are provisioned and held locally by the operator.
- Server rental, CA subscription, manual server stop (`Ctrl-C`), backup/auditing, and certificate issuance/renewal are aligned on a **shared monthly cycle**.

### Workflow

1. **Enable TLS and resource limits in the server:**
   - Configure the server binary with TLS, timeouts, payload limits, authentication, and `429`/`503` limits as in Option 1, pointing the certificate path at the full certificate chain (`fullchain.pem`).
2. **Stop and audit on the monthly cycle (or provision the new monthly host):**
   - Stop the running server (`Ctrl-C`) to perform backups and audits, or bring up the replacement monthly host, and note the current public IPv4 address.
3. **Generate a private key and IP-SAN CSR:**
   - Write an OpenSSL configuration setting both `CN` and `subjectAltName` to the current public IP, generate `(server.key, server.csr)`, and confirm `IP Address:<ip>` appears in the CSR extensions:
     ```sh
     cat > csr.conf <<'EOF'
     [req]
     default_bits       = 2048
     prompt             = no
     default_md         = sha256
     distinguished_name = dn
     req_extensions     = ext

     [dn]
     CN = <ip>

     [ext]
     subjectAltName = @alt

     [alt]
     IP.1 = <ip>
     EOF

     openssl req -newkey rsa:2048 -nodes -keyout server.key -out server.csr -config csr.conf
     openssl req -in server.csr -noout -subject -ext subjectAltName
     ```
4. **Create the certificate order and serve the HTTP validation file on port `80`:**
   - Submit the CSR to `POST https://api.zerossl.com/certificates` targeting `47` days *(note: as of late 2026, ZeroSSL's REST API accepts `90` and `200` for `certificate_validity_days` and rejects other values with error `2807` `invalid_certificate_validity`, so pass `90` until `47` is supported under the March 2029 cap)*:
     ```sh
     curl -fsS -X POST "https://api.zerossl.com/certificates" \
       -H "Authorization: ApiKey <api-key>" \
       --data-urlencode "certificate_domains=<ip>" \
       --data-urlencode "certificate_validity_days=47" \
       --data-urlencode "certificate_csr@server.csr"
     ```
   - Read `id`, `file_validation_url_http` (path under `/.well-known/pki-validation/`), and `file_validation_content` from the JSON response.
   - Serve the validation file over plain HTTP on port `80` while the application server is stopped:
     ```sh
     mkdir -p /tmp/dcv/.well-known/pki-validation
     printf '%s\n' "<line-1>" "<line-2>" > /tmp/dcv/.well-known/pki-validation/<filename>.txt
     python3 -m http.server 80 --directory /tmp/dcv
     ```
     *(If aborting before issuance, cancel the draft via `POST https://api.zerossl.com/certificates/<id>/cancel` to free its credit.)*
5. **Trigger validation, assemble `fullchain.pem`, and clear port `80`:**
   - Start HTTP file validation:
     ```sh
     curl -fsS -X POST "https://api.zerossl.com/certificates/<id>/challenges" \
       -H "Authorization: ApiKey <api-key>" \
       -d "validation_method=HTTP_CSR_HASH"
     ```
   - Poll `GET https://api.zerossl.com/certificates/<id>` until `status` is `"issued"`, then download `/download/json` and concatenate `certificate.crt` followed by `ca_bundle.crt` into `fullchain.pem` (or fetch `/download/pem`):
     ```sh
     curl -fsS "https://api.zerossl.com/certificates/<id>" \
       -H "Authorization: ApiKey <api-key>"

     curl -fsS "https://api.zerossl.com/certificates/<id>/download/json" \
       -H "Authorization: ApiKey <api-key>" \
       | jq -r '."certificate.crt" + "\n" + ."ca_bundle.crt"' > fullchain.pem
     ```
   - Confirm `fullchain.pem` and `server.key` match (`openssl x509 -in fullchain.pem -noout -pubkey | openssl md5` equals `openssl pkey -in server.key -pubout | openssl md5`), stop the temporary port-`80` HTTP server, and delete `/tmp/dcv`.
6. **Start the server and verify:**
   - Start the server binary with `fullchain.pem` and `server.key` and verify:
     ```sh
     openssl s_client -connect <ip>:<port> -brief </dev/null
     curl -fsS https://<ip>:<port>/health
     ```
   - On IP rotation or retirement, optionally revoke the superseded certificate via `POST https://api.zerossl.com/certificates/<old-id>/revoke` with `reason=cessationOfOperation` or `Superseded` (note: revoking an issued ZeroSSL certificate does not refund a credit).

### Operational Style

- **Zero-middleware / single-binary:** One self-contained server binary serves all traffic; validation uses a transient port-`80` file server only during the maintenance window, keeping CA/ACME logic out of the application binary.
- **Ambient public trust:** Clients connect against standard system trust stores and need only the current IP and port, not redistributed certificate files.
- **Unified monthly cadence:** Server rental, paid CA subscription, manual stop/audit/backup, and fresh certificate issuance share one monthly maintenance cycle—preserving a ~2-week overlap margin even under 47-day certificates, with no background renewal daemon.

Further reading: [OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html) and [RFC 8738 (ACME IP Identifier Validation Extension)](https://www.rfc-editor.org/rfc/rfc8738).
