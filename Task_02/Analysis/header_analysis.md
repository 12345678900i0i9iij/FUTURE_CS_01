# Email Header Analysis

## Objective
Understand how email headers help identify suspicious or spoofed emails.

## Important Header Fields

1. **From:** Shows the sender's displayed email address.
2. **Reply-To:** Shows where replies are directed.
3. **Return-Path:** Indicates the email's return address.
4. **Received:** Shows the mail servers involved in delivery.
5. **SPF:** Checks whether the sending server is authorized.
6. **DKIM:** Helps verify the email's digital signature.
7. **DMARC:** Provides a policy for handling SPF/DKIM failures.

## Security Checks
- Check whether the sender domain looks genuine.
- Compare From and Reply-To addresses.
- Review SPF, DKIM and DMARC results.
- Treat unexpected authentication failures as warning signs.
- Do not trust an email based only on its displayed sender name.

## Conclusion
Email header analysis helps identify possible spoofing and suspicious email activity.

Note: This is an educational overview. No real email headers were tested.
