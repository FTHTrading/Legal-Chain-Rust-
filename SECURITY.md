# Security Policy

## Reporting a Vulnerability

Please report security vulnerabilities privately to `engineering@unykorn.org` or through GitHub private vulnerability reporting for `FTHTrading`. Do not open a public issue or disclose exploit details before remediation.

Include in your report:
- Affected crate, pallet, or service (`node/`, `runtime/`, `pallets/`, `services/`).
- Steps to reproduce or a failing test case.
- Potential impact on chain integrity, access control, or off-chain services.

Do not include real keys, credentials, or privileged legal records in any report.

## Response Process

1. Reports are acknowledged within 48 hours.
2. Findings are reproduced and validated against the runtime and service test suites.
3. Fixes are reviewed and verified in CI prior to merge.
