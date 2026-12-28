# Task 2: Quarterly User Access Review

**Prepared by:** Sai Jyothi Sirigiri  
**Review date:** 30 November 2026

## Contents

- `findings.csv` — 64 findings in the exact format required by ACCESS-POLICY.md.
- `identity_map.csv` — all 261 accounts from the four system exports, each listed once.
- `ESCALATION.md` — urgent post-exit activity memo with IST timestamps and VPN evidence.
- `ACCESS-REVIEW-REPORT.md` — review summary, findings counts, risks, role-matrix issues, data quality notes, method and limits.
- `Access-Review-Working.xlsx` — working workbook with findings, identity map, current HR records, summary and source-data tabs.
- `hr/`, `exports/`, `policy/`, `templates/`, `tools/` — original task-kit inputs and validation script.

## How to repeat / validate

1. Keep the folder structure unchanged.
2. Run the validator from this repository root:

   `python tools/check_findings.py findings.csv`

3. The workbook has separate tabs for the findings, identity map and source exports so the review can be traced back to the inputs.
4. The report count table is calculated from `findings.csv`; if findings are changed, update the table in `ACCESS-REVIEW-REPORT.md` to match.

## Validation output

The supplied validator was run against `findings.csv`. Full output:

```text
PASS  file is UTF-8
PASS  header is exactly: finding_id,finding_type,rule_ref,system,account,person_id,evidence,severity,action
PASS  file has finding rows (64)
PASS  every row has 9 columns
PASS  every finding_id looks like F-001
PASS  finding_id values are unique
PASS  finding_type is one of the 9 codes
PASS  rule_ref matches the finding_type
PASS  severity matches the finding_type
PASS  system is one of the allowed names
PASS  SOD-4 rows use system booking_console+finance
PASS  every account exists in the export of that system (exact spelling)
PASS  every person_id exists in hr_roster.csv or contractors.csv
PASS  person_id is filled in where the policy needs it
PASS  no duplicate findings for the same rule and account
PASS  every row has evidence
PASS  every row has an action

Your counts by finding_type (for your report, not a score):
  LEAVER_ENABLED         9
  POST_EXIT_ACTIVITY     3
  CONTRACTOR_EXPIRED     3
  EXCESS_ROLE            8
  DORMANT                11
  UNMATCHED_ACCOUNT      20
  UNREGISTERED_SERVICE   3
  ORPHANED_OWNER         1
  SOD_CONFLICT           6

17 PASS, 0 FAIL
```

## Key totals

- Findings: **64** (3 Critical, 38 High, 12 Medium, 11 Low).
- Identity map: **261** accounts — 227 person matches, 2 non-person accounts, 32 unmatched.
- Post-exit activity: **3 Critical findings** across directory, Booking Console and VPN.

All conclusions are based only on the fictional task-kit exports and policy. No external systems or people were contacted.
