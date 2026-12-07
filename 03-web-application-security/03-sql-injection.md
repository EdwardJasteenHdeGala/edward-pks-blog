# 03 · SQL Injection (CWE-89)

> **Module:** `03-web-application-security/03-sql-injection.md`
> **Series:** Web Application Security → SQL Injection
> **CWE:** [CWE-89 – Improper Neutralization of Special Elements used in an SQL Command](https://cwe.mitre.org/data/definitions/89.html)

---

## Definition

**SQL Injection (SQLi)** occurs when an application constructs an SQL query using untrusted user input without adequately neutralizing special SQL characters. An attacker can inject malicious SQL code that alters the intended query logic, granting unauthorized access to data or execution capabilities.

> *"The attacker sends SQL statements through input fields or URLs to exploit poorly secured applications."* — OWASP

---

## Structured Query Language (SQL) Primer

SQL is the standard language for managing relational databases (MySQL, PostgreSQL, MSSQL, SQLite, Oracle).

```sql
-- Core CRUD operations
SELECT username, password FROM users WHERE id = 1;
INSERT INTO users (username, password) VALUES ('admin', 'hash');
UPDATE users SET role = 'admin' WHERE username = 'alice';
DELETE FROM users WHERE id = 99;

-- Comments in SQL
-- This is a single-line comment
/* This is a multi-line comment */
```

---

## The Core Vulnerability

The vulnerability arises from **string concatenation** of user input directly into SQL queries:

### Vulnerable PHP Code

```php
<?php
// VULNERABLE — never do this!
$username = $_GET['username'];
$password = $_GET['password'];

$query = "SELECT * FROM users 
          WHERE username = '" . $username . "'
          AND password = '" . $password . "'";

$result = mysqli_query($conn, $query);
if (mysqli_num_rows($result) > 0) {
    echo "Login successful!";
}
?>
```

### Normal Query (Intended Behaviour)

```sql
SELECT * FROM users WHERE username = 'alice' AND password = 'mypassword';
```

---

## Attack Scenarios

### 1. Login Bypass — Always-True Payload

**Attacker Input:**
- Username: `' OR '1'='1`
- Password: `anything`

**Resulting Query:**

```sql
SELECT * FROM users 
WHERE username = '' OR '1'='1' 
AND password = 'anything';
```

Since `'1'='1'` is always TRUE, the WHERE clause evaluates to TRUE for ALL rows, returning the first user (usually admin).

---

### 2. Comment-Based Bypass

**Attacker Input:**
- Username: `admin'--`

**Resulting Query:**

```sql
SELECT * FROM users 
WHERE username = 'admin'--' AND password = 'anything';
--                         ^-- Everything after -- is a comment!
```

The password check is commented out. Login succeeds as 'admin'.

---

### 3. UNION-Based Data Extraction

**Attacker Input in a search field:**
```sql
' UNION SELECT username, password FROM users--
```

**Resulting Query:**

```sql
SELECT product_name, description FROM products WHERE id = ''
UNION SELECT username, password FROM users--';
```

All usernames and passwords are returned alongside the product results.

---

### 4. Blind SQL Injection

When no data is returned visibly, attackers infer information through **True/False responses** or **time delays**.

```sql
-- Boolean-based blind
' AND 1=1--    → Page loads normally (condition is TRUE)
' AND 1=2--    → Page changes/errors (condition is FALSE)

-- Time-based blind (MySQL)
' AND SLEEP(5)--   → Page takes 5 seconds to load = injectable!
```

---

### 5. Error-Based Extraction (MSSQL)

```sql
' AND 1=CONVERT(int, (SELECT TOP 1 table_name FROM information_schema.tables))--
```

Forces a type conversion error that leaks the table name in the error message.

---

## Impact

| Impact Category | Description |
|----------------|-------------|
| **Data Breach** | Exfiltrate entire database contents (users, PII, credentials) |
| **Authentication Bypass** | Login as any user without knowing their password |
| **Data Tampering** | INSERT, UPDATE, DELETE records |
| **Denial of Service** | Drop tables or corrupt the database |
| **Remote Code Execution** | Via `xp_cmdshell` (MSSQL) or `INTO OUTFILE` (MySQL) |
| **Privilege Escalation** | Access restricted data or elevate application privileges |

---

## SQLMap — Automated Detection & Exploitation

```bash
# Basic scan against a GET parameter
sqlmap -u "http://target.com/login?id=1" --dbs

# POST request with data
sqlmap -u "http://target.com/login" --data="username=test&password=test" --dbs

# Enumerate tables in a specific database
sqlmap -u "http://target.com/?id=1" -D targetdb --tables

# Dump a specific table
sqlmap -u "http://target.com/?id=1" -D targetdb -T users --dump

# Use a saved request file (from Burp)
sqlmap -r request.txt --level=5 --risk=3
```

> ⚠️ **Legal Notice:** Only use SQLMap on systems you own or have explicit written permission to test.

---

## Mitigation Strategies

### ✅ 1. Prepared Statements / Parameterized Queries *(Most Effective)*

```php
// SECURE — Prepared Statement (PHP + PDO)
$stmt = $pdo->prepare("SELECT * FROM users WHERE username = ? AND password = ?");
$stmt->execute([$username, $password]);
$result = $stmt->fetchAll();
```

```python
# SECURE — Parameterized Query (Python + sqlite3)
cursor.execute(
    "SELECT * FROM users WHERE username = ? AND password = ?",
    (username, password)
)
```

```java
// SECURE — PreparedStatement (Java)
PreparedStatement stmt = conn.prepareStatement(
    "SELECT * FROM users WHERE username = ? AND password = ?"
);
stmt.setString(1, username);
stmt.setString(2, password);
```

### ✅ 2. Stored Procedures (with parameterization)

```sql
-- SECURE stored procedure (SQL Server)
CREATE PROCEDURE LoginUser
    @username NVARCHAR(50),
    @password NVARCHAR(50)
AS
    SELECT * FROM users 
    WHERE username = @username AND password = @password;
```

### ✅ 3. Input Validation (Whitelist)

```python
import re

def validate_username(username):
    # Only allow alphanumeric + underscore
    if not re.match(r'^[a-zA-Z0-9_]{3,20}$', username):
        raise ValueError("Invalid username format")
    return username
```

### ✅ 4. Least Privilege Database Accounts

```sql
-- Create a limited database user
CREATE USER 'app_user'@'localhost' IDENTIFIED BY 'strongpassword';
GRANT SELECT, INSERT, UPDATE ON myapp.* TO 'app_user'@'localhost';
-- Do NOT grant DROP, DELETE, or FILE privileges
```

### ✅ 5. Web Application Firewall (WAF)

Deploy a WAF (ModSecurity, AWS WAF, Cloudflare WAF) as a defence-in-depth layer — but never as the sole protection.

---

## Detection Indicators

| Indicator | What It Suggests |
|-----------|-----------------|
| `'` or `''` in input fields causing errors | Potentially injectable parameter |
| Queries returning unexpected extra rows | Possible UNION injection |
| Unusual application delays (5+ seconds) | Possible time-based blind SQLi |
| Database error messages in responses | SQLi + error-based information disclosure |
| Repeated queries in DB logs from single source | Automated SQLMap-style attack |

---

## 🔗 External References

1. [CWE-89 – SQL Injection (MITRE)](https://cwe.mitre.org/data/definitions/89.html)
2. [PortSwigger SQLi Learning Path](https://portswigger.net/web-security/sql-injection)
3. [OWASP SQLi Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)

---

*← [02 · OWASP Top 10](./02-owasp-top-10.md) | Next: [04 · Command Injection →](./04-command-injection.md)*

## Related Notes & Lab Applications
* [OWASP Top 10](02-owasp-top-10.md)
* [Burp Suite Intro](../06-tools-and-labs/01-burp-suite-intro.md)
* [DVWA Setup](../06-tools-and-labs/02-dvwa-setup.md)
* [Start Here](../START%20HERE.md)
