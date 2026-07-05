# DVWA Home Lab — Web Application Security Testing

## Environment
- Kali Linux (attacker machine)
- DVWA — Damn Vulnerable Web Application (target)
- Burp Suite Community Edition (interception and analysis)

## Vulnerabilities Tested

### 1. SQL Injection
- Payload: `1' OR '1'='1`
- Result: Bypassed WHERE clause, returned all 5 user records
- Verified logic by changing to `1' OR '1'='2` — returned only 1 user
- Tool: Burp Suite HTTP History + Repeater

### 2. Reflected XSS
- Payload: `<script>alert('XSS')</script>`
- Result: Script executed immediately in browser
- Captured as GET request in Burp HTTP History

### 3. Command Injection
- Payload: `127.0.0.1; whoami`
- Result: Ping executed + OS command returned `www-data`
- Demonstrates arbitrary OS command execution on server

### 4. Stored XSS
- Payload: `<script>alert('Stored XSS')</script>`
- Result: Script stored in database, executes on every page load
- More dangerous than reflected — no victim interaction needed
- Captured as POST request in Burp HTTP History

## Key Findings
- All four OWASP Top 10 vulnerabilities successfully exploited
- Burp Suite used to intercept, analyze, and verify all attacks
- Security Level: Low — demonstrating vulnerabilities in unprotected environment

## Tools Used
- Kali Linux
- DVWA (Damn Vulnerable Web Application)
- Burp Suite Community Edition
- Firefox with FoxyProxy
