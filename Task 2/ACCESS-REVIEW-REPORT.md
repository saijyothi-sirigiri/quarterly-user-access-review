# Q3 2026-27 User Access Review — Ghatpath Coach Lines (fictional)

**Prepared by:** Sai Jyothi Sirigiri · **Date:** 30 November 2026 · **Review date:** 30 November 2026

## 1. Summary

Reviewed 261 account records across directory, Booking Console, Finance and VPN against the HR roster, contractor register and access policy. Raised **64 findings**: **3 Critical, 38 High, 12 Medium and 11 Low**. The most urgent action is to escalate the post-exit activity for Aarti Deshpande and Ashwini Ghorpade, disable their accounts and preserve logs.

## 2. Findings by type and system

| finding_type | directory | booking_console | finance | vpn | booking_console+finance | Total |
|---|---:|---:|---:|---:|---:|---:|
| POST_EXIT_ACTIVITY | 1 | 1 | 0 | 1 | 0 | 3 |
| LEAVER_ENABLED | 2 | 3 | 1 | 3 | 0 | 9 |
| CONTRACTOR_EXPIRED | 1 | 1 | 0 | 1 | 0 | 3 |
| EXCESS_ROLE | 0 | 4 | 3 | 1 | 0 | 8 |
| DORMANT | 6 | 2 | 1 | 2 | 0 | 11 |
| UNMATCHED_ACCOUNT | 1 | 17 | 1 | 1 | 0 | 20 |
| UNREGISTERED_SERVICE | 1 | 1 | 1 | 0 | 0 | 3 |
| ORPHANED_OWNER | 1 | 0 | 0 | 0 | 0 | 1 |
| SOD_CONFLICT | 0 | 2 | 2 | 0 | 2 | 6 |
| **Total** | 13 | 31 | 9 | 9 | 2 | 64 |

## 3. Top three risks

1. **Post-exit access and activity (3 Critical findings).** Aarti Deshpande’s directory and VPN activity continued after her last working day; Ashwini Ghorpade’s Booking Console login occurred after her last working day. For a coach operator, this could expose staff and business information and allow activity in ticketing systems after employment ends. Escalate immediately, disable all associated accounts and preserve logs. Exact times and VPN session evidence are in `ESCALATION.md`.
2. **Unmatched enabled person accounts (20 High findings).** Enabled accounts could not be matched to exactly one HR person under the prescribed matching rules. This prevents the company from establishing who is accountable for access to ticketing, finance and remote-access systems. Identify and record a verified owner; disable within one working day unless an owner is found and recorded.
3. **Segregation-of-duties conflicts (6 High findings).** The exports show users with combinations that could permit payment creation and approval, supplier maintenance and approval, or refund initiation and approval. These combinations create fraud and error risks in ticket refunds and supplier payments. Remove one of the conflicting roles or record a signed exception with a compensating control.

## 4. Problems in the role matrix itself

The role matrix itself permits two combinations prohibited by the SoD standard:
- **SOD-2:** `Finance Manager` is allowed both `vendor_master` and `payment_approver` in Finance.
- **SOD-4:** `Refunds Officer` is allowed `refund_approver` in Booking Console and `payment_creator` in Finance.

These are design conflicts, not merely an admin assigning an unauthorised role. Amend the matrix so that no one job title grants both sides of either conflict. Require separate roles/people or a documented exception with a compensating control. The other SoD findings (SOD-1 and SOD-3) arise from actual enabled role assignments in the exports; the matrix does not grant both sides of those combinations to one job title.

## 5. Problems in the data

- **Mixed HR date formats:** `hr/hr_roster.csv` contains values such as `01-03-2015` and `2021-05-08`. Parsed each according to its format before comparing dates.
- **Duplicate employee ID/history row:** `hr/hr_roster.csv` has two rows for `GCL-0060`. Used the row with the latest `join_date` (`2026-02-02`, Active), as required by section 3; treated the older `2021-07-01` row as history.
- **Inconsistent names:** HR values include `CHAVAN, Aditya` and ` Bhagyashree  Pujari`. Normalised case, extra spaces and `LASTNAME, Firstname` only for the exact-name matching step; did not use partial names.
- **Different Booking Console email domain:** `booking_console_users.csv` includes `@ghatpathcoaches.example` addresses, while directory accounts use `@ghatpath.example`. Applied the policy’s explicit legacy-mailbox equivalence.
- **Different timestamp conventions:** directory, Finance and VPN timestamps are UTC, while Booking Console login timestamps are IST. Converted UTC timestamps to IST before applying exit-date and 90-day rules.
- **Different role delimiters:** Booking Console roles are separated by semicolons, while Finance roles use vertical bars. Parsed each system using its own delimiter.
- **Status semantics:** Booking Console includes `Locked`; treated it as enabled because the policy explicitly says a locked account retains its roles and counts as enabled.

## 6. Method

Used only the files in the supplied task kit. Selected the current HR row by latest `join_date` for duplicate employee IDs; identified leavers and contractors whose `access_end` was before 30 November 2026; then matched every account in the four exports in the policy’s prescribed order. The identity map contains **261 accounts**: **227 person accounts matched** (employee_id 99, directory_email 74, vpn_username 29, user_code 13, name 11, contractor_email 1), **2 non-person accounts**, and **32 unmatched accounts**.

Applied AR-1 to AR-8 and SOD-1 to SOD-4, including precedence (no AR-4/AR-5 or SoD duplicate for an account/person already subject to AR-1/AR-3). Converted UTC timestamps to IST. The outputs are `identity_map.csv`, `findings.csv`, `ESCALATION.md` and this report. `review.py` is included as the working analysis script; `tools/check_findings.py` validates the required findings CSV structure and account references.

## 7. Limits

This is a point-in-time review of the supplied exports, not a live system audit. It cannot prove who operated an account, establish intent, verify that a role was actually used, inspect events outside the supplied logs, or confirm whether access was disabled after the export. The VPN session export covers the stated 90-day period only. For a future review, request complete and synchronised identity mappings, immutable authentication and admin audit logs, account-owner attestations, manager approvals, and current role assignments from each system.
