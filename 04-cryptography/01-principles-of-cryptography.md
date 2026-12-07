# 01 · Principles of Cryptography

> **Module:** `04-cryptography/01-principles-of-cryptography.md`
> **Series:** Cryptography → Core Principles

---

## What Is Cryptography?

**Cryptography** is the science and practice of securing communication and data through mathematical techniques, ensuring that only intended parties can read or verify the information.

Modern cryptography underpins virtually every secure digital interaction — from HTTPS and banking to email signing and blockchain.

---

## The Four Core Principles

### 1. Confidentiality (Encryption)

**Goal:** Convert readable **plaintext** into unreadable **ciphertext** so that only authorized parties with the correct key can decrypt and read it.

```
Plaintext  + Key → [Encryption Algorithm] → Ciphertext
Ciphertext + Key → [Decryption Algorithm] → Plaintext
```

**Examples:** AES-256, ChaCha20, RSA

---

### 2. Authentication

**Goal:** Verify the **identity** of a user, system, or data source before granting access or trust.

- **Password hashing** — verifying credentials without storing plaintext
- **Digital certificates** — confirming server identity during TLS handshake
- **HMAC** — proving a message came from a party with the shared secret

---

### 3. Integrity

**Goal:** Ensure that data has **not been altered or tampered** with during storage or transmission.

```
Message → [Hash Function] → Digest
         "Hello World"   → 2cf24dba5fb0a30e...  (SHA-256)
         "Hello World!"  → 185f8db32921bd46...  (completely different!)
```

A single bit change produces a completely different hash — making tampering detectable.

---

### 4. Non-Repudiation

**Goal:** Prevent a party from **denying** that they sent a message or performed an action.

- Achieved through **digital signatures** — only the holder of the private key could have signed it
- Used in: email signing (S/MIME, PGP), code signing, legal contracts, audit logs

---

## Kerckhoffs's Principle

> *"A cryptographic system should be secure even if everything about the system, except the key, is public knowledge."*

This means:
- **Security comes from the key**, not from algorithm secrecy
- Publicly reviewed algorithms (AES, RSA) are more trustworthy than "security through obscurity"
- Never invent your own cryptography

---

## Transport vs. End-to-End Encryption

### Transport Encryption (Point-to-Point / TLS)

```
Client ←──── TLS ────→ Server ←──── Plaintext ────→ Database
             ↑
      Service Provider
      CAN read this
```

- Data encrypted **between client and server**
- The server decrypts and can process (and potentially read) the data
- Example: **HTTPS** — your browser and the web server share the TLS session key

### End-to-End Encryption (E2EE)

```
Alice ←── Encrypted ──→ Server ←── Still Encrypted ──→ Bob
                          ↑
                   Server CANNOT read — 
                   only Alice & Bob have keys
```

- Data encrypted **from sender to recipient**
- Intermediaries (including the service provider) **cannot decrypt**
- Examples: **Signal**, WhatsApp (E2EE mode), PGP email

---

## Symmetric vs. Asymmetric — Quick Comparison

| Feature | Symmetric | Asymmetric |
|---------|-----------|-----------|
| **Keys** | 1 shared key | 2 keys (public + private pair) |
| **Speed** | Very fast | Much slower |
| **Use Case** | Bulk data encryption | Key exchange, digital signatures |
| **Key Problem** | Securely sharing the key | None (public key can be distributed freely) |
| **Algorithms** | AES, ChaCha20, DES | RSA, ECC, DSA |

> In practice, both are used together: **asymmetric** to securely exchange a **symmetric** session key (e.g., TLS handshake).

---

## The Encryption Taxonomy

```
Cryptography
├── Symmetric (Secret Key)
│   ├── Block Ciphers (AES, 3DES, Blowfish)
│   └── Stream Ciphers (ChaCha20, RC4)
├── Asymmetric (Public Key)
│   ├── Encryption (RSA, ECC)
│   └── Signatures (DSA, ECDSA, EdDSA)
├── Hash Functions (One-Way)
│   ├── SHA-2 family (SHA-256, SHA-512)
│   ├── SHA-3 / Keccak
│   └── Password Hashing (bcrypt, scrypt, Argon2)
└── Key Exchange
    ├── Diffie-Hellman (DH)
    └── Elliptic Curve DH (ECDH)
```

---

## Common Cryptographic Attacks

| Attack | Description |
|--------|-------------|
| **Brute Force** | Trying all possible keys until the correct one is found |
| **Birthday Attack** | Exploiting hash collision probability (two inputs → same hash) |
| **Rainbow Table** | Precomputed table of hash→plaintext mappings |
| **Man-in-the-Middle (MitM)** | Intercepting and potentially modifying communications |
| **Padding Oracle** | Exploiting error messages to decrypt ciphertext block-by-block |
| **Replay Attack** | Retransmitting captured valid credentials/tokens |
| **Downgrade Attack** | Forcing use of weaker encryption versions |

---

## 🔗 External References

1. [NIST Cryptographic Standards](https://csrc.nist.gov/publications/fips)
2. [Cryptography I – Stanford / Coursera (Dan Boneh)](https://www.coursera.org/learn/crypto)
3. [RFC 5246 – TLS 1.2](https://www.rfc-editor.org/rfc/rfc5246) | [RFC 8446 – TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)

---

*Next: [02 · Hash Functions & Ciphers →](./02-hash-functions-and-ciphers.md)*
