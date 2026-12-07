# 02 · Hash Functions & Ciphers

> **Module:** `04-cryptography/02-hash-functions-and-ciphers.md`
> **Series:** Cryptography → Hash Functions & Ciphers

---

## Hash Functions

### What Is a Hash Function?

A **cryptographic hash function** is a one-way mathematical algorithm that takes an input of any size and produces a **fixed-size output digest**. It is computationally infeasible to reverse.

```
Input → [Hash Function] → Fixed-Size Digest
```

### Properties of Cryptographic Hash Functions

| Property | Description |
|----------|-------------|
| **Deterministic** | Same input always produces the same hash |
| **One-Way (Preimage Resistance)** | Cannot reverse a hash to find the original input |
| **Avalanche Effect** | Tiny input change causes a drastically different hash |
| **Collision Resistance** | Computationally infeasible to find two inputs with the same hash |
| **Fixed Output Size** | Always outputs the same length regardless of input size |

### SHA-256 Demonstration

```python
import hashlib

msg1 = "Hello World"
msg2 = "Hello World!"  # one character added

h1 = hashlib.sha256(msg1.encode()).hexdigest()
h2 = hashlib.sha256(msg2.encode()).hexdigest()

print(h1)  # 2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824
print(h2)  # 185f8db32921bd46457d3048e5a26e404b5d5be98d2ad36e8d1a9a0a3e4e9b3f
#                                ^ Completely different despite 1-char difference
```

### Hash Algorithm Comparison

| Algorithm | Output Size | Status | Notes |
|-----------|------------|--------|-------|
| **MD5** | 128-bit (32 hex) | ❌ Broken | Collision vulnerabilities; avoid for security |
| **SHA-1** | 160-bit (40 hex) | ❌ Deprecated | Google's SHAttered attack (2017) |
| **SHA-256** | 256-bit (64 hex) | ✅ Secure | Part of SHA-2 family; widely used |
| **SHA-512** | 512-bit (128 hex) | ✅ Secure | Stronger, slower than SHA-256 |
| **SHA-3/Keccak** | Variable | ✅ Secure | Different internal structure from SHA-2 |
| **bcrypt** | 184-bit | ✅ Password Hashing | Designed for slow, salted password storage |
| **Argon2** | Variable | ✅ Password Hashing | NIST recommended; winner of PHC |

---

## Password Hashing

Passwords should **never** be stored in plaintext or with fast hashes (MD5, SHA-256). Use slow, salted hashing algorithms:

```python
import bcrypt

# Hash a password
password = b"myS3cureP@ssword"
salt = bcrypt.gensalt(rounds=12)  # Work factor (higher = slower = more secure)
hashed = bcrypt.hashpw(password, salt)
print(hashed)  # $2b$12$randomsalt...hashedvalue

# Verify
is_valid = bcrypt.checkpw(b"myS3cureP@ssword", hashed)
print(is_valid)  # True
```

---

## Symmetric Encryption

### What Is It?

Uses a **single secret key** shared between sender and receiver for both encryption and decryption.

```
Encrypt: Plaintext + Key → Ciphertext
Decrypt: Ciphertext + Key → Plaintext
```

### AES (Advanced Encryption Standard)

AES is the gold standard for symmetric encryption, established by NIST (FIPS 197).

| AES Variant | Key Length | Security Level |
|-------------|-----------|----------------|
| AES-128 | 128 bits | Strong (128-bit security) |
| AES-192 | 192 bits | Stronger |
| AES-256 | 256 bits | Strongest (recommended for highly sensitive data) |

### AES Modes of Operation

| Mode | Name | Description | Security Note |
|------|------|-------------|---------------|
| **ECB** | Electronic Codebook | Each block encrypted independently | ❌ Avoid — identical blocks = identical ciphertext |
| **CBC** | Cipher Block Chaining | XOR each block with previous ciphertext | ✅ Needs random IV per message |
| **CTR** | Counter Mode | Converts block cipher to stream cipher | ✅ Parallelisable |
| **GCM** | Galois/Counter Mode | CTR + authentication tag | ✅ Preferred — provides integrity |

```python
from Crypto.Cipher import AES
from Crypto.Random import get_random_bytes

key = get_random_bytes(32)         # 256-bit key
cipher = AES.new(key, AES.MODE_GCM)
ciphertext, tag = cipher.encrypt_and_digest(b"Secret message")

# Decryption
cipher2 = AES.new(key, AES.MODE_GCM, nonce=cipher.nonce)
plaintext = cipher2.decrypt_and_verify(ciphertext, tag)
```

---

## Asymmetric Encryption

### What Is It?

Uses a **mathematically linked key pair**:
- **Public Key** — shared freely; used to encrypt data or verify signatures
- **Private Key** — kept secret; used to decrypt data or create signatures

```
Encrypt: Plaintext + Recipient's Public Key → Ciphertext
Decrypt: Ciphertext + Recipient's Private Key → Plaintext
```

### RSA (Rivest-Shamir-Adleman)

RSA security is based on the mathematical difficulty of **factoring large prime numbers**.

| RSA Key Size | Security | Notes |
|-------------|---------|-------|
| 1024-bit | ❌ Broken | Vulnerable to modern factoring |
| 2048-bit | ✅ Adequate | Minimum acceptable |
| 4096-bit | ✅ Strong | Recommended for long-term security |

```python
from cryptography.hazmat.primitives.asymmetric import rsa, padding
from cryptography.hazmat.primitives import hashes

# Generate key pair
private_key = rsa.generate_private_key(public_exponent=65537, key_size=2048)
public_key = private_key.public_key()

# Encrypt with public key
ciphertext = public_key.encrypt(
    b"Secret message",
    padding.OAEP(mgf=padding.MGF1(hashes.SHA256()), algorithm=hashes.SHA256(), label=None)
)

# Decrypt with private key
plaintext = private_key.decrypt(ciphertext, 
    padding.OAEP(mgf=padding.MGF1(hashes.SHA256()), algorithm=hashes.SHA256(), label=None)
)
```

### ECC (Elliptic Curve Cryptography)

ECC achieves equivalent security to RSA with **much smaller key sizes**, making it faster and more efficient.

| ECC Key | RSA Equivalent | Security Level |
|---------|---------------|----------------|
| 256-bit (P-256) | 3072-bit RSA | 128-bit security |
| 384-bit (P-384) | 7680-bit RSA | 192-bit security |
| 521-bit (P-521) | 15360-bit RSA | 256-bit security |

---

## Diffie-Hellman Key Exchange

**DH** allows two parties to establish a shared secret over an **insecure channel** without ever transmitting the secret itself.

```
Alice                           Bob
  │                              │
  │  Both agree on public params │
  │  (p = large prime, g = base) │
  │                              │
  │  Alice: a = private          │  Bob: b = private
  │  A = g^a mod p (PUBLIC)      │  B = g^b mod p (PUBLIC)
  │                              │
  │──────── A ─────────────────►│
  │◄──────── B ─────────────────│
  │                              │
  │  Alice: S = B^a mod p        │  Bob: S = A^b mod p
  │         = g^(ab) mod p       │       = g^(ab) mod p
  │              └── SAME SHARED SECRET ──┘
```

**Perfect Forward Secrecy (PFS):** Using ephemeral DH (DHE/ECDHE), a new key pair is generated for each session. Even if the server's private key is later compromised, past sessions cannot be decrypted.

---

## 🔗 External References

1. [NIST FIPS 197 – AES Standard](https://csrc.nist.gov/publications/detail/fips/197/final)
2. [PortSwigger – Cryptographic Attacks](https://portswigger.net/web-security/jwt/algorithm-confusion)
3. [Practical Cryptography for Developers (Free Book)](https://cryptobook.nakov.com/)

---

*← [01 · Principles of Cryptography](./01-principles-of-cryptography.md) | Next: [03 · PKI & Certificates →](./03-pki-and-certificates.md)*
