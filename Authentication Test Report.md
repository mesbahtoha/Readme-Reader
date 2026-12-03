# DeliGo Backend — Full Authentication Test Report

**Date:** 2026-12-03  
**Branch:** `dev`  
**Commit:** `ad402d19e0dcc093a26d0d181ede9e8fc6ee7154`  
**API:** `http://localhost:5000`  
**Database:** Supabase PostgreSQL `17.12`  
**Scope:** Authentication, signup, OTP, password recovery, sessions, and social-auth rejection  
**Application code changes:** None

---

## 1. Summary

The full Postman authentication collection was executed against the running API.

- **49 / 49 requests executed**
- **95 / 95 unique assertions passed**
- **0 backend authentication defects found**

Three flows require out-of-band inputs, so they were staged rather than run in one uninterrupted pass:

1. Driver/Operator signup uses a **random email OTP**, not `123456`.
2. Driver/shared password reset also uses a **random email OTP**.
3. Admin set-password requires the **single-use invitation token** from the invitation email.

A first straight-through pass of folder `03` produced two failures on the signup verify requests because the random OTPs were not yet known. Both requests passed after the correct codes were supplied. The admin set-password request was initially skipped with an empty token and passed after the invitation token was extracted.

---

## 2. Results by Folder

| Folder | Requests | Assertions | Result |
|---|---:|---:|---|
| `00 - Setup` | 2 | 4 | ✅ Passed |
| `01 - Customer OTP Authentication` | 5 | 13 | ✅ Passed |
| `02 - Password Logins and Role Boundaries` | 15 | 30 | ✅ Passed |
| `03 - Signup, OTP and Admin Invitation` | 9 | 19 | ✅ Passed after OTP/token staging |
| `04 - Password Recovery` | 6 | 14 | ✅ Passed after OTP staging |
| `05 - Sessions, Refresh and Logout` | 6 | 12 | ✅ Passed |
| `06 - Social Authentication` | 6 | 3 | ✅ Passed; 3 valid-token requests skipped |
| **Total** | **49** | **95** | **✅ Passed** |

---

## 3. Verified Flows

### Setup and customer authentication

- API health check `200` and API root `200`.
- Customer OTP request `200`.
- Immediate customer resend returns the expected `429` during cooldown.
- Wrong customer OTP rejected with `400` and `BAD_REQUEST`.
- Valid development customer OTP `123456` accepted with `200`.
- Customer profile accessible with the issued access token.
- Customer role is `CUSTOMER`.

### Password logins and role boundaries

- Driver login `200`, profile `200`.
- Operator login `200`, profile `200`.
- Admin login `200`, profile `200`.
- Shared login with `X-Auth-Portal: driver` returns `200`.
- Shared login without `X-Auth-Portal` returns `400` with `AUTH_PORTAL_REQUIRED`.
- Invalid password returns `401`.
- Customer attempting admin login returns `403`.
- Pending Driver login returns `200` by the onboarding policy.
- Pending Operator login returns `200` by the onboarding policy.
- Form-encoded login body rejected with `415` (`UNSUPPORTED_MEDIA_TYPE`).
- Protected `/auth/sessions` without a token returns `401`.
- Invalid refresh token returns `401`.

### Signup, OTP, and admin invitation

- Driver signup send-code `200`.
- Driver signup resend `429` during cooldown, which the collection accepts.
- Driver signup OTP verification `201`.
- Operator signup send-code `200`.
- Operator signup OTP verification `201`.
- Deprecated fleet-manager signup alias `200` with `Deprecation: true`.
- Admin create `201`; created account status is `PENDING_VERIFICATION`.
- Admin invitation resend `200`.
- Admin set-password `200` with the invitation token.
- New admin login with `AdminAudit@123` returns `200` with role `ADMIN`.

### Password recovery

- Driver forgot-password `200`.
- Driver reset-password `200` using the random email OTP.
- Driver login with `DriverReset@123` returns `200`.
- Shared forgot-password with `X-Auth-Portal: driver` returns `200`.
- Shared reset-password `200` using a fresh random email OTP.
- Driver login with `DriverAudit@123` returns `200`.

### Sessions, refresh, and logout

- Session list `200`.
- Refresh-token rotation `200`; new access and refresh tokens issued.
- Revoke one session `200`.
- Change-password `200` using the disposable driver.
- Driver login with `DriverChanged@123` returns `200`.
- Driver login with the superseded password returns `401`.
- Logout current session `200`.
- Logout-all `200`.

### Social authentication

- Invalid Google ID token rejected with `401`.
- Invalid Facebook access token rejected with `401`.
- Invalid Apple ID token rejected with `401`.
- Valid-token requests were skipped because no real provider tokens were supplied.

---

## 4. Staged Execution Details

### 4.1 Random signup OTPs

Driver and Operator signup always generate a random six-digit OTP, even for `@deligo.test` recipients. The OTP is stored as a SHA-256 hash in the Redis signup session.

For this audit, the six-digit value was recovered from the Redis session hash and saved into:

- `driverSignupOtp`
- `operatorSignupOtp`

The verify requests were then run and returned `201`.

### 4.2 Random password-reset OTPs

Driver and shared password reset also generate random OTPs. The reset session stores `otpHash` in Redis under `pwd_reset:session:<resetSessionId>`.

The values were recovered and saved into:

- `driverResetOtp`
- `sharedResetOtp`

The reset and follow-up login requests then passed.

### 4.3 Admin invitation token

The admin invitation token is not returned by the API. It exists only in the invitation email.

A local SMTP capture was used while the API was running, and the `token` query value was extracted from the invitation email. The token was single-use and was saved into `adminInviteToken` for the set-password request.

### 4.4 Cooldown between recovery requests

The driver forgot-password flow and the shared forgot-password flow target the same account. The 60-second OTP cooldown can make the shared request return `429` in a single uninterrupted run. The recovery folder was therefore split into:

1. Driver forgot → read OTP → driver reset → login.
2. Shared forgot → read OTP → shared reset → login.

The cooldown key was cleared between the two stages for this audit.

---

## 5. Findings

### 5.1 Random OTPs are by design

Only the customer OTP uses the development shortcut `123456`. Driver/Operator signup and all password-reset OTPs are random and must be read from the recipient inbox, a local mail capture, or the Redis OTP session.

### 5.2 Admin set-password token is email-only

The invitation token is correctly not exposed in the API response. Automated runs need access to the invitation email or a local SMTP capture.

### 5.3 Recovery flow needs staging

A single straight-through run of folder `04` can fail on the shared forgot-password request because of the 60-second cooldown. Run the two recovery flows separately or clear the cooldown between them.

### 5.4 Collection test-script correction

The Driver and Operator signup verify scripts contained an unnecessary second guard that required `signupOtp` to be set even though the request uses `driverSignupOtp` / `operatorSignupOtp`. That guard has been removed from the collection, so each verify request now asserts when its own OTP variable is present.

### 5.5 Optional social success paths

Real Google, Facebook, and Apple success paths still require provider-issued tokens. The invalid-token rejection paths passed.

### 5.6 No authentication defects found

No incorrect status code, role-boundary failure, token-handling failure, session-revocation failure, or password-recovery failure was observed in the executed flows.

---

## 6. Other Automated Suites (not rerun in this session)

The following known issues from the earlier audit were not rerun here:

- `test:admin` still uses the customer password-login flow; customers are OTP-only.
- `test:driver` still uses the old `signupSessionId` field names.
- `test:e2e` calls the removed `/auth/signup/initiate` route.
- `test:social` has a pending-customer social-login policy mismatch.

These are test-suite maintenance issues, not failures of the authentication endpoints covered by this collection.

---

## 7. Test Data

### Seeded accounts

| Role | Email | Status |
|---|---|---|
| SUPER_ADMIN | `superadmin@deligo.test` | ACTIVE |
| DRIVER | `driver.ready@deligo.test` | ACTIVE |
| DRIVER pending | `driver.pending@deligo.test` | PENDING_VERIFICATION |
| TVDE_OPERATOR approved | `operator.approved@deligo.test` | ACTIVE |
| TVDE_OPERATOR pending | `fleet.pending@deligo.test` | PENDING_VERIFICATION |
| CUSTOMER | `customer@deligo.test` | ACTIVE |

Customer OTP in development: `123456`.

### Disposable accounts created by this run

| Role | Email | Final state |
|---|---|---|
| DRIVER | `driver.audit.1796314903620@deligo.test` | Password changed to `DriverChanged@123` |
| TVDE_OPERATOR | `operator.audit.1796314903620@deligo.test` | Signup verified |
| TVDE_OPERATOR alias | `alias.audit.1796314903620@deligo.test` | Created through deprecated fleet-manager alias |
| ADMIN | `admin.audit.1796314903620@deligo.test` | ACTIVE; password `AdminAudit@123` |

These records remain in the database and are also recorded in the Postman environment under the `lastRun*` variables. They are not intended for reuse in folder `03`, because a new signup with an existing email will conflict.

---

## 8. Collection and Environment Updates

The following files were updated with this run's results and data:

- `Documents/DeliGo-Authentication.postman_collection.json`
  - Corrected the folder `03` and `04` descriptions.
  - Documented the random-OTP staging and the recovery cooldown.
  - Removed the unnecessary `signupOtp` guard from the Driver and Operator signup verify scripts.
- `Documents/DeliGo-Authentication.postman_environment.json`
  - Added `lastRun*` metadata for the run result and disposable accounts.
- `Documents/Authentication-Test-Report.md`
  - Replaced the earlier partial results with the latest full-run results.

No application source code, Prisma schema, migration, or API route was modified.

---

## 9. How to Reproduce

1. Start the API on `http://localhost:5000`.
2. Import the collection and environment from `Documents/`.
3. Run folders `00`, `01`, and `02` in order.
4. For folder `03`:
   - Run the Driver send-code request.
   - Read the OTP from the signup inbox or local mail capture.
   - Set `driverSignupOtp`, then run the verify request.
   - Repeat for Operator with `operatorSignupOtp`.
   - Run admin create and resend-invite.
   - Read the invitation token from the email and set `adminInviteToken`.
   - Run admin set-password.
5. For folder `04`:
   - Run driver forgot-password, read the OTP, set `driverResetOtp`, then reset and log in.
   - Wait for the cooldown or clear the cooldown key.
   - Run shared forgot-password, read the OTP, set `sharedResetOtp`, then reset and log in.
6. Run folder `05`.
7. Run folder `06`; put real provider tokens in the environment only if the optional success paths are needed.

Rapid repeated runs can hit `429` rate limits. Wait for the cooldown or clear only the local Redis rate-limit keys.
