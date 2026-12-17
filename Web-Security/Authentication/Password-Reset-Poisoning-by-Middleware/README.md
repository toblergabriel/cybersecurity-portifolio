# PortSwigger — Password Reset Poisoning via Middleware

## 1. Lab Information

- **Platform:** PortSwigger Web Security Academy
- **Category:** Authentication
- **Difficulty:** Practitioner
- **Status:** Solved

## 2. Objective

The objective was to exploit the application's password reset functionality to gain access to the `carlos` user account by manipulating the request sent to the `/forgot-password` endpoint.

## 3. Identified Vulnerability

The application trusted the HTTP `X-Forwarded-Host` header when generating the absolute password reset URL sent by email.

Because this value could be controlled through the request, it was possible to make the generated link use a domain controlled by the attacker. When the victim accessed the link, the password reset token was sent to that external domain.

**Manipulated header:**

```http
X-Forwarded-Host: <exploit-server-domain>
```

The issue is not the existence of the header itself, but trusting an untrusted value when generating a security-sensitive URL.

## 4. Exploitation Methodology

1. Intercepted the password reset flow and sent the `POST /forgot-password` request to Burp Suite Repeater.
2. Tested the influence of the `X-Forwarded-Host` header using my own account.
3. Observed that the domain in the password reset link sent by email changed according to the value supplied in the header.
4. Set the Exploit Server domain in `X-Forwarded-Host` and sent a request to initiate a password reset for the `carlos` account.
5. Checked the Exploit Server Access Log and identified the victim's browser request containing the token in the URL.
6. Used the token with the legitimate application domain to reset `carlos`'s password.
7. Logged in to the account and confirmed that the lab had been solved.

## 5. Evidence

The screenshot below shows the lab's success state and an Access Log entry related to the password reset link being accessed. The token value has been redacted to avoid exposing a temporary credential.

![Solved lab and Access Log with redacted token](evidence/password-reset-poisoning-access-log.png)

**Result:** The `carlos` account password was successfully reset, and access to the account was obtained. The lab was marked as **Solved**.

## 6. Impact and Remediation

### Impact

An attacker may capture another user's password reset token. Since this token authorizes a password change, using it in the legitimate password reset flow can lead to **Account Takeover**.

### How the attack leads to Account Takeover

The application uses an untrusted value from the `X-Forwarded-Host` header to construct the password reset URL.

When the victim opens the manipulated link, the token is sent to a domain controlled by the attacker. The attacker can then use that token with the legitimate application to reset the victim's password and take over the account.

### Recommended Remediation

- Generate password reset links using a canonical domain configured on the server.
- Do not trust arbitrary client-supplied values in the `X-Forwarded-Host` header.
- Configure reverse proxies to remove or overwrite forwarded headers received from untrusted sources.
- Accept forwarded headers only when they are set by trusted proxies.
- Use random, short-lived, single-use reset tokens and invalidate them after use.

## 7. Key Takeaways

In this lab, I learned how manipulating the `X-Forwarded-Host` header can compromise an application's password reset process.

I also practiced using Burp Suite Repeater to modify HTTP requests and the Exploit Server to inspect incoming requests through its Access Log.

The most interesting part was understanding how a seemingly simple HTTP header can change the destination of a sensitive link and expose a password reset token, potentially leading to account compromise.

This exercise strengthened my understanding of authentication vulnerabilities, HTTP header manipulation, access log analysis, and Account Takeover.

---

**Disclaimer:** This lab was performed in the controlled environment provided by PortSwigger Web Security Academy. No valid tokens, cookies, or credentials are included in this repository.
