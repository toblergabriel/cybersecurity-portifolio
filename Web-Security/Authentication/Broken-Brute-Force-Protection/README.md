# Broken Brute-Force Protection

## Overview

This repository documents my solution to the **Broken Brute-Force Protection** lab from PortSwigger Web Security Academy.

The exercise demonstrates how an authentication mechanism can be bypassed when its brute-force protection relies on an easily resettable failed-login counter.

## Vulnerability

The application implements brute-force protection by temporarily blocking an IP address after multiple failed login attempts.

However, the protection can be bypassed because a successful login using another account resets the failed-login counter.

This behavior allows an attacker to alternate login attempts between accounts and continue password guessing without triggering the expected protection.

## Methodology

1. Analyzed the login behavior using Burp Suite.
2. Identified the temporary IP-based blocking mechanism.
3. Observed that successful authentication with another account resets the failed-login counter.
4. Used the legitimate account to reset the counter between password attempts.
5. Identified the valid password for the target account.
6. Successfully authenticated as the target user.

## Proof of Concept

The automation script developed for this lab is available in:

- [brute_lab.py](brute_lab.py)
- [Password wordlist](senhas.txt)

The script automates the authentication workflow and demonstrates how the protection can be bypassed in the authorized lab environment.

## Automation Script

The Python script uses the `requests` library and performs the following actions:

- Establishes an HTTP session.
- Tests authentication using the legitimate account.
- Attempts passwords from the provided wordlist against the target account.
- Uses successful authentication with the legitimate account to reset the failed-login counter.
- Detects when the application blocks further attempts.

### Requirements

Install the required dependency:

```bash
python3 -m pip install requests
```

### Configuration

Set the lab URL using the `LAB_URL` environment variable before running the script.

Replace the example URL with the URL of your own active PortSwigger lab:

```bash
export LAB_URL="https://YOUR-LAB.web-security-academy.net"
```

### Execution

Run the script from this directory:

```bash
python3 brute_lab.py
```

## Results

| Item | Result |
|---|---|
| Target account | Carlos |
| Legitimate account | Wiener |
| Password wordlist | senhas.txt |
| Password attempts | 34 |
| Brute-force protection | Successfully bypassed |
| Lab status | Solved |

## Impact

A flawed brute-force protection mechanism can allow attackers to perform repeated password-guessing attempts despite the presence of an account or IP-based lockout system.

This increases the risk of unauthorized account access, especially when users have weak or reused passwords.

## Recommended Mitigations

- Implement rate limiting that cannot be reset through successful authentication on another account.
- Track failed authentication attempts consistently.
- Apply account-based and IP-based protections.
- Introduce progressive delays after repeated failures.
- Monitor suspicious authentication patterns.
- Implement multi-factor authentication.

## Key Learnings

- Understanding authentication security mechanisms.
- Identifying weaknesses in brute-force protection.
- Analyzing HTTP authentication behavior with Burp Suite.
- Automating web requests with Python and Requests.
- Understanding how flawed counter-reset logic can weaken security controls.

## Disclaimer

This project was performed exclusively in an authorized PortSwigger Web Security Academy educational environment.

The techniques documented here are intended for learning and authorized security testing only.
