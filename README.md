# Phishing Email Analysis (Simulated)

A practice exercise using a fictional email.

## Email
- From: IT Support <helpdesk@examp1e-support.example>
- Reply-To: collect@mailbox.example
- Subject: Password expires today
- Link: hxxp://login.examp1e-support[.]example/reset
- SPF: fail | DKIM: none | DMARC: fail

## Indicators
- Lookalike domain ("1" in place of "l")
- Mismatched Reply-To address
- Urgent language and a password reset link
- Failed email authentication

## Verdict
Phishing (credential harvesting), MITRE ATT&CK T1566.002.
Severity: Medium, High if credentials were entered.

## Response
- Quarantine the email and search other mailboxes for it
- Block the sender and domain
- Check whether anyone clicked; reset passwords and revoke sessions if needed
