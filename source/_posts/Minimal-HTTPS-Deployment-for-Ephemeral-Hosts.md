---
title: Minimal HTTPS Deployment for Ephemeral Hosts
date: 2026-12-27
updated: 2026-12-29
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

## Shared Assumptions

- The server's hostname and / or IP address can change at any time.
- The operator can manually `Ctrl-C` and restart the server at any time.
- The server binary accepts a PEM certificate path and private key path directly.
- No separate CA hierarchy, ACMEv2 daemon, or live certificate reload is needed.

## Option 1: Self-Signed Certificate with Explicit Trust

### Assumptions

- The operator directly issues PEM certificates and keys, and clients rely on explicit certificate trust (`--cacert`) rather than ambient OS/browser trust.
- When the hostname or IP changes, the operator redistributes the new certificate to clients and abandons the old one.

### Workflow

Issue and inspect a self-signed PEM pair with the current IP or hostname in `SubjectAltName`.

```sh
# Issue ECDSA P-256 self-signed cert + private key
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 -nodes \
  -keyout private.key -out server.crt -days 365 -subj "/CN=<host-or-ip>" \
  -addext "subjectAltName=IP:<ip>"   # or DNS:<hostname>
```

```sh
# Inspect subject, SANs, and expiry
openssl x509 -in server.crt -noout -subject -ext subjectAltName -dates
```

```sh
# Verify cert and key match (outputs should be identical)
openssl x509 -in server.crt -noout -pubkey | openssl md5
openssl pkey -in private.key -pubout | openssl md5
```

Start the server on its chosen TCP port.

Distribute `server.crt` to clients and test with explicit trust.

```sh
openssl s_client -connect <host-or-ip>:<port> -CAfile server.crt -brief </dev/null
curl --cacert server.crt https://<host-or-ip>:<port>/health
```

Rotate on hostname / IP change. Generate a new `(server.crt, private.key)`, restart the server, redistribute `server.crt` to clients, and abandon the old certificate.

## Option 2: Monthly Public CA Certificate for a Public IP

### Assumptions

- The host has a **publicly routable IPv4 address** that may change when a new server is rented.
- Clients rely on ambient OS / `curl` / browser trust rather than out-of-band certificate redistribution.
- TCP port `80` can be opened in the firewall and temporarily bound during validation.
- A paid CA subscription (e.g., ZeroSSL Basic, which limits concurrent active certificates rather than charging per IP change and frees slots as certificates expire).
- Server rental, CA subscription, manual server stop (`Ctrl-C`), backup/auditing, and certificate issuance/renewal are aligned on a **shared monthly cycle**.

### Workflow

In the CA's web dashboard, create a certificate order for `<ip>` and choose HTTP file validation.

Serve the provided auth file over plain HTTP on port `80` so it is reachable at `http://<ip>/.well-known/pki-validation/<auth-file>`.

Trigger validation in the CA dashboard and download the issued bundle (`certificate.crt`, `ca_bundle.crt`, and `private.key`).

Stop the temporary port-`80` HTTP server.

Concatenate `certificate.crt` followed by `ca_bundle.crt` into `server.crt`.

```sh
awk 1 certificate.crt ca_bundle.crt > server.crt
```

Verify the SAN, expiry.

```sh
openssl x509 -in server.crt -noout -subject -ext subjectAltName -dates
```

Verify key match.

```sh
openssl x509 -in server.crt -noout -pubkey | openssl md5
openssl pkey -in private.key -pubout | openssl md5
```

Start the server on its chosen TCP port with `server.crt` and `private.key`.

Verify.

```sh
openssl s_client -connect <ip>:<port> -brief </dev/null
curl -fsS https://<ip>:<port>/health
```

On IP rotation or retirement, optionally revoke the superseded certificate in the CA dashboard.
