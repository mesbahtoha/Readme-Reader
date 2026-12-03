# DeliGo Backend — Full Testing & Audit Report

**Audit date:** 2026-12-03  
**Branch:** `dev`  
**Commit:** `ad402d19e0dcc093a26d0d181ede9e8fc6ee7154`  
**API:** `http://localhost:5000`  
**Mode:** Testing and audit only. No application code, source, or documentation was modified.

---

## 1. Executive Summary

The backend is **functionally running** against the new Supabase PostgreSQL database. Migrations, seed data, Redis, RustFS, the API server, and the main authentication paths are working.

However, it is **not fully production-ready** and the test suite itself has significant drift and gaps.

### Current status

| Area | Status |
|---|---|
| API server | Running on port `5000` |
| PostgreSQL | Connected, PostgreSQL `17.12` |
| Migrations | 20/20 applied; schema up to date |
| Seed data | Applied |
| Redis | Connected |
| RustFS | Running; bucket available |
| Prisma Client | Generated |
| TypeScript | Passing |
| SMTP | Verified; real email accepted and received |
| Firebase/FCM | Not working — service-account JSON missing |
| Resend notification email | Not configured |
| Live social providers | Negative paths tested; successful live login not fully testable |
| BulkGate real SMS | Not live-tested |
| Test suite health | Several suites are outdated or broken |

### Overall conclusion

Core auth and database-backed APIs can be tested now, but **do not treat this environment as production-ready** until the high-severity items in Section 6 are resolved.

---

## 2. Environment & Runtime

| Check | Result |
|---|---|
| Node.js | `v24.18.0` |
| pnpm | `11.15.1` |
| Prisma | `7.10.1` |
| Database | Supabase PostgreSQL `17.12` |
| Public tables | 33 |
| Applied migrations | 20 |
| Seeded users | 6 |
| Redis | `PONG` |
| RustFS | Bucket present; PUT/HEAD/DELETE roundtrip passed |
| API health | HTTP `200` |
| API root | HTTP `200` |
| Embedded BullMQ worker | Running |
| SMTP | `verify()` passed; test email accepted |
| Firebase Admin | Failed at startup because the service-account file is absent |

### Database migration/backup note

The database was empty before migration: **0 public tables, 0 records, no `_prisma_migrations` table**.

A pre-migration `pg_dump` could not complete because `pg_dump` hung against the Supabase pooler. Since the database was empty, there was no application data to lose. Migrations were then applied successfully.

A post-setup logical backup should still be created before further destructive testing.

---

## 3. Test Results

### 3.1 Automated suites that passed

| Suite | Result |
|---|---|
| `test:rustfs` | **19 passed** |
| `test:google` | **5 passed** |
| `test:eligibility-config` | **10 passed** |
| `test:auth-security` | **140 passed, 0 failed** |
| `test:auth-hardening` | **78 passed, 0 failed** |
| `test:auth-review-fixes` | **36 passed, 0 failed** |
| `test:auth-shared` | **43 passed, 0 failed** |
| `test:driver-eligibility` | **55 passed** |
| `test:vehicle-eligibility` | **11 passed** |
| `test:error-handler` | **10 passed, 0 failed** |
| `test:aliases` | **13 passed** |
| `test:ride` | **Passed** — end-to-end ride billing flow |

**Total assertions passed in completed suites: 420.**

The local-only suites were run against a separate temporary PostgreSQL database because `scripts/helpers/local-only-env.ts` intentionally refuses non-local databases. The live Supabase API was tested separately.

### 3.2 Suites that failed or are broken

| Suite | Result | Cause |
|---|---|---|
| `test:admin` | **Failed** | Test calls customer password login at `test-admin-auth.ts:195-204`; customer auth is OTP-only, so the response has no `data.tokens`. |
| `test:driver` | **Could not compile** | Test still uses old `signupSessionId`/`verifySignupOtp` shapes; current API uses `authSessionId` and new types. Also passes `CUSTOMER` to a role type that excludes it. |
| `test:e2e` | **Failed** | Calls removed route `POST /auth/signup/initiate`, which now returns `404`. The failure also triggers a Windows libuv assertion and abnormal exit code. |
| `test:social` | **Partial failure** | Apple new/existing/takeover tests passed, then failed: a `PENDING_VERIFICATION` customer was allowed through social login and activated. Test expects it to be blocked. |

`pnpm test:all` is misleading: it includes only six suites and stops at the first failure (`test:admin`), so it does not run driver, Google, social, or e2e.

---

## 4. Live API Smoke Test

Executed against the running server and seeded Supabase data.

### Passed

| Flow | Result |
|---|---|
| Customer request OTP | `200`, channel `EMAIL` |
| Customer verify OTP with dev code | `200`, role `CUSTOMER` |
| Driver password login | `200`, role `DRIVER` |
| Operator password login | `200`, role `TVDE_OPERATOR` |
| Super Admin login | `200`, role `SUPER_ADMIN` |
| Customer `/profile/me` | `200` |
| Driver `/profile/me` | `200` |
| Operator `/profile/me` | `200` |
| Admin `/profile/me` | `200` |
| Driver dashboard | `200` |
| Driver eligibility | `200` |
| Driver KYC status | `200` |
| Driver vehicle | `200` |
| Operator onboarding status | `200` |
| Admin analytics dashboard | `200` |
| Admin users list | `200` |
| Admin pricing list | `200` |
| Admin finance ledger | `200` |
| Customer rides list | `200` |
| Customer notifications | `200` |
| Customer emergency contacts | `200` |
| Customer recurring rides | `200` |
| Public KYC requirements | `200` |
| API root | `200` |
| Refresh token | `200`, new access token issued |
| Invalid Google token | `401` |
| Invalid Facebook token | `401` |
| Invalid Apple token | `401` |
| `driver.pending@deligo.test` login | `200` — intended onboarding access |
| `fleet.pending@deligo.test` login | `200` — intended onboarding access |
| Customer trying admin login | `403` |

### Pending / not fully verified

- Successful live Google login: Google was tested with a mocked verifier; only invalid-token rejection was live.
- Successful live Apple login: tested with locally signed fake Apple tokens; no real Apple token.
- Successful live Facebook login: Facebook app credentials are valid, but no real user access token was supplied.
- Real BulkGate SMS: no real recipient was provided; dev test numbers intentionally suppress SMS.
- Real FCM push: blocked by missing Firebase service account and no device token.
- Full write flows for support tickets, SOS, promotions, admin KYC review, analytics export, vehicle review, and some ride-admin actions were not manually exercised. Several are covered by the automated suites above.

---

## 5. Authentication & Provider Findings

### Customer OTP

Working:

- OTP request and verification.
- Development code path for `@deligo.test` and `+35191000000X`.
- Real email OTP request returned `200` and was accepted by SMTP.
- Refresh-token rotation works.

### Driver / Operator / Admin

Working:

- Password login.
- Role separation.
- Customer rejected from admin portal.
- Pending Driver and Operator accounts can sign in by design to finish onboarding.

### Google

- Client ID/secret are recognized by Google: token endpoint returned `invalid_grant` for a malformed code, not `invalid_client`.
- Invalid ID token is rejected with `401`.
- Successful login path is covered by mocked tests.

### Facebook

- App ID/secret are valid: Facebook returned an app access token.
- Invalid user token is rejected with `401`.
- Successful user login is not verified without a real Facebook user token.

### Apple

- Invalid token is rejected with `401`.
- The repository tests use fake signed Apple tokens and pass.
- Current `APPLE_CLIENT_ID` and `APPLE_BUNDLE_ID` are demo identifiers (`com.deligo.web.demo`, `com.deligo.app.demo`).
- `APPLE_DEMO_MODE` is present in `.env` but is not used anywhere in the source.
- Real Apple Sign-In remains unverified.

### SMTP

- SMTP `verify()` passed.
- A real test email was accepted by Gmail with `250 OK`.
- The user confirmed receipt of the test email.
- The provided personal Gmail password was **not accepted** by Gmail SMTP: `535 5.7.8 Username and Password not accepted`. Gmail requires an App Password, not the normal account password.
- The existing application SMTP account is working.

### Firebase / FCM

Not working.

Cause:

- `FIREBASE_SERVICE_ACCOUNT_PATH=./firebase-service-account.json`
- The file does not exist.
- `src/utils/firebase.ts` then calls `admin.initializeApp()` without explicit credentials.
- Local Windows has no Google Application Default Credentials, so FCM calls fail.
- The app still starts; in-app and WebSocket notifications continue to work.

### Notification email vs auth email

Two separate email paths exist:

- **Auth emails / OTP / admin invitations**: use SMTP. Working.
- **Notification emails** (ride receipts and notification `EMAIL` channel): use Resend in `src/modules/notification/notification.service.ts`.
- `RESEND_API_KEY` is not configured, so those notification emails are skipped with a warning.
- SMTP is not used as a fallback for notification emails.

---

## 6. Issues & Severity

### High

1. **Firebase service account missing**
   - Push notifications cannot work.
   - Fix: download a real Firebase Admin service-account JSON for the correct project and save it at the configured path.

2. **Provided Gmail credentials are invalid for SMTP**
   - Gmail rejects the normal account password.
   - Fix: create a Google App Password and use that, or keep the existing working SMTP account.

3. **Test suite is significantly outdated**
   - `test:admin`, `test:driver`, `test:e2e`, and `test:social` do not match the current API.
   - This makes CI/test results unreliable.
   - Fix: update tests to the current `authSessionId`, OTP-only customer login, and current route names.

4. **Pending customer social-login policy conflict**
   - `src/utils/accountStatus.ts` says a `PENDING_VERIFICATION` customer may not sign in.
   - `handleSocialAuth` explicitly changes a pending customer to `ACTIVE` on a verified social email.
   - `test:social` expects the customer to be blocked and fails.
   - Fix: decide the intended policy. If social proof of email should activate the account, update the test and document it. If not, remove the activation and enforce the status check.

5. **Database connection is not TLS-encrypted**
   - The current Supabase connection strings contain no `sslmode`.
   - The client connection reported `encrypted=false`.
   - Fix: use Supabase CA certificate + `sslmode=verify-full` (preferred), or at minimum an encrypted local-only mode. Do not use plaintext DB traffic in production.

### Medium

6. **Notification emails do not work**
   - `RESEND_API_KEY` is empty.
   - Ride receipts / notification emails are skipped.
   - Fix: configure Resend or deliberately route notification email through the working SMTP service.

7. **Sender address mismatch**
   - `SMTP_USER=rifatging@gmail.com`
   - `EMAIL_FROM_ADDRESS=rifatgintg@gmail.com` (extra `t`)
   - Mail was accepted, but this can hurt deliverability/SPF/DMARC and looks like a typo.
   - Fix: use the authenticated sender or a verified alias.

8. **Health check gives false confidence**
   - `src/server.ts` logs “Database connection established” after a lazy adapter `$connect()` that does not necessarily query the database.
   - `/health` checks only the process and always returns `200`; it does not check DB, Redis, or RustFS.
   - Fix: add real dependency probes and return non-200 when required services are unavailable.

9. **Apple demo configuration**
   - Demo identifiers and unused `APPLE_DEMO_MODE` are configured.
   - Real Apple Sign-In is not validated.
   - Fix: register real Apple Service ID / bundle ID and test a real Apple identity token.

10. **Post-setup logical backup**
    - The database was empty before migration, so no data was at risk.
    - A post-setup backup is still recommended before further write-heavy testing.
    - `pg_dump` hung against the Supabase pooler; use the direct/session connection or Supabase dashboard backup.

11. **Tests can run against the shared Supabase database**
    - `test-admin`, `test-google`, `test-social`, and `test-e2e` do not import the local-only guard.
    - They create users and sessions in whatever `DATABASE_URL` points to.
    - Fix: make all write-capable tests local-only or require an explicit test-database flag.

### Low

12. **`test:all` does not run all tests**
    - It omits auth-security, auth-hardening, review-fixes, shared, eligibility, error-handler, aliases, and ride billing.
    - Fix: define a complete test matrix and separate suites by required environment.

13. **Windows libuv assertion on test failure**
    - `test:e2e` failed and then crashed with `Assertion failed: !(handle->flags & UV_HANDLE_CLOSING)`.
    - This is a test-runner cleanup issue, not an API response issue.

---

## 7. Current API Readiness

**Ready for testing now:**

- Auth: customer OTP, driver/operator/admin password login, refresh, sessions.
- Profile.
- Driver dashboard/eligibility/KYC/vehicle reads.
- Operator onboarding status.
- Admin users/pricing/analytics/finance reads.
- Customer rides/notifications/contacts/recurring reads.
- Redis and RustFS integrations.
- SMTP auth email and real email delivery.

**Not ready:**

- FCM push notifications.
- Resend-backed notification email.
- Real Google/Facebook/Apple successful sign-in verification.
- Real BulkGate SMS verification.
- Production-grade DB TLS.
- Reliable full test suite (test drift).

---

## 8. Recommended Next Steps

1. Add a real Firebase service-account JSON and test one FCM device token.
2. Configure Resend or route notification email through SMTP.
3. Fix the `EMAIL_FROM_ADDRESS` typo.
4. Create a Gmail App Password for the personal account, or continue using the existing SMTP account.
5. Decide and document the pending-customer social-login policy.
6. Update the four outdated test suites.
7. Add TLS verification and CA configuration for the database.
8. Add real dependency checks to `/health`.
9. Take a post-setup database backup.
10. Re-run the full suite after fixes.

---

## 9. Evidence & Logs

Local test logs are stored under:

```text
C:\Users\Mesbahul Alam Toha\AppData\Local\Temp\opencode\
```

API logs:

```text
C:\Users\Mesbahul Alam Toha\AppData\Local\Temp\opencode\deligo-api-live.out.log
C:\Users\Mesbahul Alam Toha\AppData\Local\Temp\opencode\deligo-api-live.err.log
```

No source files, application code, or documentation files were modified. No GitHub commit, push, merge, or remote change was made.
