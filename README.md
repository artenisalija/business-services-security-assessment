# Business Services Provider: Security Assessment

**Type:** Manual web application assessment under an authorized program
**Date:** December 2026
**Researcher:** [Artenis Alija](https://github.com/artenisalija)

> The company is not named. This write-up covers **methodology only**. It contains no reports, technical details or account information.

---

## Overview

The business helps companies with registration and administrative paperwork. This was a short, manual assessment carried out under the program's published rules, focused on how customer data is kept separate.

---

## Ground Rules

- Researcher-owned accounts and fictional data only
- No automated scanners, brute force or denial of service
- No real filings or payments
- Scope and exclusions checked before sending any request

---

## Methodology

1. **Passive reconnaissance.** Build a list of assets from public sources and filter it against the program's scope.
2. **Application mapping.** Learn how the applications work through normal use and by reading client-side code.
3. **Role-based testing.** Compare what an owner, an invited user and an unrelated user can each do.
4. **Control first.** Confirm that an action works for the rightful owner before testing it from another account.
5. **Compare content, not just status codes.** Check whose data actually came back.
6. **Verify and clean up.** Re-check the owner's data after each test and remove temporary test data.
7. **Private record keeping.** Log every test, and send anything reportable only through the platform.

---

## Impression

The platform came across as carefully built, with consistent access control in the areas tested. The program's rules are clear and make responsible testing easier.

A short assessment cannot prove that a platform has no vulnerabilities.

*Only test systems you own or have explicit permission to test.*
