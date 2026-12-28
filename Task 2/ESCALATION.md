# Security Escalation — Post-Exit Account Activity

**To:** Security Lead, Ghatpath Coach Lines  
**From:** Sai Jyothi Sirigiri  
**Review date:** 30 November 2026  
**Priority:** Critical — immediate action required

## Summary

The review identified post-exit activity for two former employees across three systems. Treat these as possible security incidents. The evidence below is from the supplied exports only; no motive is inferred.

## 1. Aarti Deshpande — GCL-0181

**Last working day:** 14 November 2026. Access was permitted through 23:59:59 IST on that date.

- **Directory account `aarti.deshpande`:** `last_logon_utc` converts to **21 November 2026, 22:11:07 IST**, after the permitted period. The directory account was enabled in the 30 November export.
- **VPN account `aarti.deshpande`:** Two VPN sessions started after the permitted period:
  - Session `VS100227`: **15 November 2026, 00:35:33 IST**; client IP `192.0.2.201`; 2,118,004 bytes in and 389,551,210 bytes out (391,669,214 bytes total).
  - Session `VS100247`: **21 November 2026, 22:10:12 IST**; client IP `192.0.2.201`; 1,004,877 bytes in and 612,904,335 bytes out (613,909,212 bytes total).
- Both the directory and VPN accounts were enabled in the 30 November export.

## 2. Ashwini Ghorpade — GCL-0138

**Last working day:** 31 October 2026. Access was permitted through 23:59:59 IST on that date.

- **Booking Console account `ashwini.ghorpade@ghatpath.example`:** `last_login_ist` is **2 November 2026, 10:12 IST**, after the permitted period. The account status was `Active` in the 30 November export.
- The associated directory account was disabled at export time; this does not remove the Booking Console post-exit activity finding.

## Immediate actions

1. Escalate these events to the security lead today as possible incidents.
2. Disable all accounts belonging to both people, including the Aarti Deshpande directory and VPN accounts and the Ashwini Ghorpade Booking Console account. Check for any other accounts associated with these identities before closure.
3. Preserve the relevant directory, Booking Console and VPN authentication logs, session metadata, client IPs and available audit records. Do not overwrite or discard them.
4. Do not contact either former employee. Follow the security lead’s incident-handling process.

**Evidence boundary:** This memo reports the supplied synthetic exports and policy. It does not establish who operated the accounts or why the activity occurred.
