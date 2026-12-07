# 03 · PKI & Digital Certificates

> **Module:** `04-cryptography/03-pki-and-certificates.md`
> **Series:** Cryptography → PKI & Certificates

---

## What Is PKI?

**Public Key Infrastructure (PKI)** is the system of policies, processes, hardware, software, and roles used to **create, manage, distribute, use, store, and revoke** digital certificates and public-private key pairs.

PKI underpins HTTPS, email signing, VPN authentication, code signing, and more.

---

## Certificate Authorities (CAs)

A **Certificate Authority (CA)** is a trusted third-party organization that:
1. **Validates** the identity of certificate requestors
2. **Issues** digitally signed X.509 certificates binding a public key to an identity
3. **Revokes** certificates when they are compromised or expired

### CA Hierarchy (Chain of Trust)

```
Root CA (Self-Signed — Offline, Highly Protected)
  └── Intermediate CA 1 (Online, issues end-entity certs)
        └── Intermediate CA 2 (Optional additional layer)
              └── End-Entity Certificate (leaf cert for domain.com)
```

- **Root CA:** Highest trust anchor; root certificates are pre-installed in browsers/OS trust stores
- **Intermediate CA:** Insulates the root from online exposure; if compromised, root can revoke it
- **End-Entity Certificate:** The certificate installed on servers/clients

### Major Public CAs

| CA | Notable Clients |
|----|----------------|
| DigiCert | Major enterprises, US Government |
| Let's Encrypt | Free, automated — millions of websites |
| Sectigo (formerly Comodo) | Widely used for DV certs |
| GlobalSign | Financial institutions |
| IdenTrust | Let's Encrypt's root cross-signature |

---

## X.509 Digital Certificates

**X.509** is the ITU-T standard defining the format of public key certificates used in TLS/SSL, email (S/MIME), and code signing.

### Key Certificate Fields

| Field | Description |
|-------|-------------|
| **Version** | X.509 version (typically v3) |
| **Serial Number** | Unique identifier issued by the CA |
| **Signature Algorithm** | Algorithm used to sign the cert (e.g., sha256WithRSAEncryption) |
| **Issuer** | Distinguished Name (DN) of the CA that issued it |
| **Validity Period** | `Not Before` and `Not After` dates |
| **Subject** | Distinguished Name of the certificate owner |
| **Subject Public Key Info** | The public key and its algorithm |
| **Extensions** | SANs, key usage, extended key usage, CRL/OCSP URLs |
| **CA's Digital Signature** | Proves the CA endorsed this certificate |

### Reading a Certificate (OpenSSL)

```bash
# View a certificate's details
openssl x509 -in certificate.crt -text -noout

# Check a remote server's certificate
openssl s_client -connect example.com:443

# Verify a certificate chain
openssl verify -CAfile chain.pem certificate.crt

# Check expiry date
openssl x509 -in cert.crt -noout -dates
```

---

## Certificate Types

| Type | Validation Level | Verification | Use Case |
|------|----------------|-------------|---------|
| **DV** (Domain Validated) | Domain ownership only | Automated | Small sites, blogs |
| **OV** (Organization Validated) | Domain + organization identity | Manual review | Business websites |
| **EV** (Extended Validation) | Full legal entity verification | Extensive vetting | Banks, e-commerce |
| **Wildcard** | DV/OV for `*.domain.com` | Domain | Cover all subdomains |
| **SAN / UCC** | Multiple domains in one cert | Domain/OV | Microsoft Exchange, multi-domain |

---

## TLS Handshake (TLS 1.3)

```
Client                              Server
  │                                    │
  │─── ClientHello (supported algos) ─►│
  │                                    │
  │◄── ServerHello ────────────────────│
  │◄── Certificate (X.509) ───────────│
  │◄── CertificateVerify (signature) ──│
  │◄── Finished ───────────────────────│
  │                                    │
  │─── Finished ───────────────────────►│
  │                                    │
  │════════ Encrypted Application Data ════════│
```

**TLS 1.3 Improvements over 1.2:**
- Removed weak cipher suites (RC4, 3DES, MD5, SHA-1)
- Mandatory Perfect Forward Secrecy (ECDHE only)
- 1-RTT handshake (faster) + 0-RTT resumption option
- Encrypted more of the handshake metadata

---

## Certificate Revocation

When a certificate is compromised or no longer valid before expiry, it must be revoked.

| Method | Description |
|--------|-------------|
| **CRL** (Certificate Revocation List) | CA publishes a downloadable list of revoked serial numbers |
| **OCSP** (Online Certificate Status Protocol) | Real-time per-certificate status query |
| **OCSP Stapling** | Server pre-fetches OCSP response and includes it in handshake (reduces latency) |

---

## Self-Signed Certificates

Generated without a CA — the certificate signs itself. Used for:
- Internal development/testing
- Internal services on private networks
- Lab environments

```bash
# Generate a self-signed cert (OpenSSL)
openssl req -x509 -newkey rsa:4096 \
  -keyout private.key \
  -out certificate.crt \
  -days 365 \
  -nodes \
  -subj "/CN=localhost/O=MyOrg/C=PH"
```

⚠️ Browsers will display **"Not Secure"** or certificate warnings for self-signed certs.

---

## Common Certificate Attacks

| Attack | Description |
|--------|-------------|
| **SSL Stripping** | Downgrade HTTPS to HTTP via MitM (mitigated by HSTS) |
| **Certificate Spoofing** | Present a fake cert for a domain |
| **Rogue CA** | Attacker obtains cert from a compromised/rogue CA |
| **Expired Certificate** | Certificate past its `Not After` date — browsers warn users |
| **Private Key Theft** | Attacker steals the server's private key — can decrypt past traffic if no PFS |
| **Certificate Transparency Bypass** | Issuing certs without logging to CT logs |

### Certificate Transparency (CT)

All publicly trusted CA-issued certificates must be logged in **publicly auditable CT logs**. This allows anyone to monitor for unauthorized certificates issued for their domain.

```bash
# Search CT logs for all certs issued for a domain
# (via crt.sh)
curl "https://crt.sh/?q=%.example.com&output=json"
```

---

## 🔗 External References

1. [RFC 5280 – X.509 PKI Certificate Profile](https://www.rfc-editor.org/rfc/rfc5280)
2. [Let's Encrypt – How It Works](https://letsencrypt.org/how-it-works/)
3. [Certificate Transparency – Google](https://certificate.transparency.dev/)

---

*← [02 · Hash Functions & Ciphers](./02-hash-functions-and-ciphers.md) | Next Module: [Cloud & Virtualization →](../05-cloud-and-virtualization/01-hypervisors.md)*
