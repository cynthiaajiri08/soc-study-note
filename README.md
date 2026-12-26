# Phishing Email Basics
Notes from my SOC analyst studies.

## Warning signs
- Sender address doesn't match the company
- Urgent or threatening language
- Links that lead somewhere unexpected
- Unexpected attachments
- Requests for passwords, OTPs or payment

## What a SOC analyst checks
- Email headers (SPF, DKIM, DMARC results)
- Link and file reputation, e.g. on VirusTotal
- Who else received it and who clicked

## Response
Report it, block the sender or link, remove the email
from inboxes, and reset passwords if anyone entered them.
