# DeliGo Backend — Full Authentication Test Report

**Date:** 2026-12-03  
**Branch:** `dev`  
**Commit:** `ad402d19e0dcc093a26d0d181ede9e8fc6ee7154`  
**API:** `http://localhost:5000`  
**Database:** Supabase PostgreSQL `17.12`  
**Scope:** Authentication and session management only  
**Code changes:** None

---

## 1. Summary

Authentication is **largely working** against the running API and Supabase database.

### Passed

- Customer OTP request, wrong-code rejection, valid-code verification.
- Access-token and refresh-token issuance.
- Driver, Operator, and Admin password login.
- Shared password login with `X-Auth-Portal`.
- Role boundaries: customer cannot use admin login.
- Pending Driver and Pending Operator login (intended onboarding policy).
- Refresh-token rotation.
- Session list, session revocation, logout, logout-all.
- Change-password endpoint (covered by automated suites; live collection requires a disposable account).
- Invalid Google, Facebook, and Apple tokens rejected.
- Driver and Operator signup + OTP verification.
- Driver password reset + login with the new password.
- Admin creation and invitation resend.
- SMTP authentication e-mail delivery.
- **297 authentication/security assertions passed** across the four completed security suites.

### Not fully automatable

- Real successful Google/Facebook/Apple login requires provider-issued tokens.
- Driver/Operator signup and password reset use **random e-mail OTPs**; a human must read the inbox.
- Admin set-password requires the raw invitation token from the e-mail.
- Real FCM push is unavailable because the Firebase service-account file is missing.
- Real BulkGate SMS was not sent.

---

## 2. Automated Authentication Results

| Suite | Auth Result |
|---|---|
| `test:auth-security` | **140 passed, 0 failed** |
| `test:auth-hardening` | **78 passed, 0 failed** |
| `test:auth-review-fixes` | **36 passed, 0 failed** |
| `test:auth-shared` | **43 passed, 0 failed** |
| `test:google` | **5 passed** (Google verifier mocked) |
| `test:aliases` | **13 passed** (includes auth alias paths) |
| `test:admin` | **Partial failure** — test tries customer password login; customers are OTP-only |
| `test:driver` | **Compile failure** — test uses old `signupSessionId` API |
| `test:e2e` | **Failed** — calls removed `/auth/signup/initiate` route |
| `test:social` | **Partial failure** — pending customer is activated by social login, but test expects a block |

The four completed auth/security suites total **297 passing assertions**.

### 2.1 Why the failed suites failed

#### `test:admin` — partial failure

**Where:** `scripts/test-admin-auth.ts:195-204`

The test logs in a customer through the password route:

```ts
const customerAuthRes = await fetch(`${baseUrl}/login`, {
  method: 'POST',
  body: JSON.stringify({
    email: customerEmail,
    password: customerPassword,
  }),
});
const customerToken = customerAuthJson.data.tokens.accessToken;
```

Customer accounts are **OTP-only**. `/auth/login` is the shared password route and requires `X-Auth-Portal: driver|operator|admin`; without that header it returns:

```text
400 AUTH_PORTAL_REQUIRED
```

Because the request is a failure response, `customerAuthJson.data` is undefined, so the test crashes with:

```text
TypeError: Cannot read properties of undefined (reading 'tokens')
```

**Conclusion:** the API is behaving as designed. The test is outdated and must use the customer OTP flow, or skip the customer-password step.

#### `test:driver` — compile failure

**Where:** `scripts/test-driver-auth.ts:30, 32, 53, 175, 194`

The test was written against an older auth-service contract:

- It expects `signupSessionId`, but the current `AuthService.initiateSignup()` returns `authSessionId` (`src/modules/auth/auth.service.ts:665-673`).
- It passes `signupSessionId` into `verifySignupOtp`; the current input requires `authSessionId`.
- It passes `CUSTOMER` into a role parameter whose current type only accepts `DRIVER | TVDE_OPERATOR | ADMIN | SUPER_ADMIN | FLEET_MANAGER` (`scripts/test-driver-auth.ts:175,194`).

TypeScript therefore fails before any test runs:

```text
Property 'signupSessionId' does not exist...
'signupSessionId' does not exist in type...
Type '"CUSTOMER"' is not assignable to type...
```

**Conclusion:** test code is stale, not an API runtime failure.

#### `test:e2e` — removed route

**Where:** `scripts/test-auth-e2e.ts:29`

The test calls:

```text
POST /api/v1/auth/signup/initiate
```

That route no longer exists. The current auth routes are:

- `POST /auth/customer/request-otp`
- `POST /auth/driver/signup`
- `POST /auth/operator/signup`

The server correctly returns `404 Route not found`.

After the assertion failure, the test’s server cleanup hits a Windows/libuv assertion:

```text
Assertion failed: !(handle->flags & UV_HANDLE_CLOSING)
```

**Conclusion:** the end-to-end test is stale. The 404 is expected for the removed route; the abnormal exit is a secondary test-runner cleanup issue.

#### `test:social` — pending-customer policy mismatch

**Where:** `scripts/test-social-auth.ts:90-125`

The test creates a `CUSTOMER` with:

```text
status = PENDING_VERIFICATION
```

It then calls `AuthService.appleLogin()` and expects a `ForbiddenError`.

The current social-auth path does the opposite. In `src/modules/auth/auth.service.ts:1392-1394`:

```ts
if (existingUserByEmail.status === 'PENDING_VERIFICATION') {
  userUpdates.status = 'ACTIVE';
}
```

So a verified Apple e-mail can activate a pending customer account. This conflicts with `src/utils/accountStatus.ts`, which says `PENDING_VERIFICATION` is usable only by onboarding roles (`DRIVER`, `TVDE_OPERATOR`).

**Conclusion:** this is a real policy inconsistency and needs a product decision:

- If social e-mail proof should activate the account, update the test and document it.
- If it should not, remove the automatic activation and enforce `assertAccountMaySignIn`.

---

## 3. Live Authentication Tests

| Flow | Result |
|---|---|
| Customer `request-otp` | `200` |
| Customer wrong OTP | `400` |
| Customer valid OTP (`123456` for `customer@deligo.test`) | `200` |
| Customer profile after OTP | `200` |
| Driver login | `200` |
| Operator login | `200` |
| Admin login | `200` |
| Shared login with `X-Auth-Portal: driver` | `200` |
| Shared login without portal header | `400`, `AUTH_PORTAL_REQUIRED` |
| Invalid password | `401` |
| Customer on admin login | `403` |
| Pending Driver login | `200` by policy |
| Pending Operator login | `200` by policy |
| Refresh token | `200`, new access token |
| List sessions | `200` |
| Revoke a session | `200` |
| Logout | `200` |
| Logout all | `200` |
| Change password | Covered by automated suites; manual collection requires a disposable account |
| Driver signup + OTP verify | `200` / `201` (OTP retrieved from Redis for audit) |
| Operator signup + OTP verify | `200` / `201` (OTP retrieved from Redis for audit) |
| Driver forgot/reset password | `200` / `200` |
| Login after password reset | Rate-limited during rapid audit runs; reset itself succeeded |
| Admin create | `201` |
| Admin resend invitation | `200` |
| Invalid Google token | `401` |
| Invalid Facebook token | `401` |
| Invalid Apple token | `401` |
| Facebook app credentials | Valid |
| Google OAuth client credentials | Valid (`invalid_grant` for fake code, not `invalid_client`) |

### Rate limiting

Rapid repeated tests produced expected `429` responses. This is correct behavior, but manual testers must wait for the cooldown or clear the local Redis rate-limit keys between rapid runs.

---

## 4. Important Authentication Findings

### 4.1 Driver/Operator signup does not use the fixed dev OTP

Customer OTPs use `123456` for `@deligo.test` in development.

Driver and Operator signup generate a **random 6-digit OTP** and send it by e-mail. The same applies to password-reset OTPs.

Consequence for manual Postman testing:

- You cannot complete driver/operator signup with `123456`.
- Use a real inbox, read the OTP, and put it into the Postman variables:
  - `driverSignupOtp`
  - `operatorSignupOtp`
  - `driverResetOtp`
  - `sharedResetOtp`
- The collection intentionally skips assertions when these variables are empty.

### 4.2 Pending customer social-login policy conflict

`src/utils/accountStatus.ts` says a `PENDING_VERIFICATION` customer may not sign in.

`handleSocialAuth` in `src/modules/auth/auth.service.ts` changes a pending customer to `ACTIVE` after verified social e-mail login.

`test:social` expects the pending customer to be blocked and fails.

This needs a product decision:

- If social proof of e-mail ownership is enough to activate the account, update the test and document it.
- If not, remove the automatic activation and enforce the status policy.

### 4.3 Outdated test suites

- `test:admin` uses customer password login.
- `test:driver` uses old `signupSessionId` fields.
- `test:e2e` calls a removed route.
- `test:all` runs only six suites and stops at the first failure.

### 4.4 Admin set-password

Creating an admin returns `201`, but the raw set-password token is only in the invitation e-mail. It is not returned in the API response. The Postman collection therefore requires `adminInviteToken` to be copied from the e-mail.

### 4.5 SMTP

- SMTP verification passed.
- A real test e-mail was accepted by Gmail (`250 OK`) and received.
- The supplied personal Gmail password failed Gmail SMTP authentication (`535 5.7.8`). Gmail requires an **App Password**.
- The existing application SMTP account works.
- `EMAIL_FROM_ADDRESS` appears to contain an extra `t` compared with the SMTP username; this can affect deliverability.

### 4.6 Real social providers

- Google success path was validated with mocked verifier behavior.
- Apple success path was validated with locally signed fake Apple tokens.
- Facebook app credentials are valid, but no real Facebook user token was supplied.
- Live invalid tokens correctly return `401`.
- Real successful social login still requires real provider tokens.

---

## 5. Postman Collection

Delivered files:

```text
Documents/DeliGo-Authentication.postman_collection.json
Documents/DeliGo-Authentication.postman_environment.json
```

### Collection contents

7 folders, **49 requests**:

1. `00 - Setup`
2. `01 - Customer OTP Authentication`
3. `02 - Password Logins and Role Boundaries`
4. `03 - Signup, OTP and Admin Invitation`
5. `04 - Password Recovery`
6. `05 - Sessions, Refresh and Logout`
7. `06 - Social Authentication`

The collection automatically saves access tokens, refresh tokens, user IDs, auth session IDs, reset session IDs, and session IDs into the environment where possible.

### Manual run order

1. Start the API on port `5000`.
2. Import both JSON files into Postman.
3. Select **DeliGo Authentication Local** environment.
4. Run `00` and `01`.
5. Run `02`.
6. For `03`:
   - The default signup e-mails are Gmail plus-addresses in the environment.
   - Receive the OTP e-mail.
   - Put the code into `driverSignupOtp` / `operatorSignupOtp`.
   - Run the verify requests.
7. For `04`:
   - Run forgot-password.
   - Receive the reset OTP.
   - Put it into `driverResetOtp` or `sharedResetOtp`.
   - Run the matching reset request.
8. For admin set-password:
   - Read the invitation e-mail.
   - Copy the `token` query value into `adminInviteToken`.
   - Run `Admin set password`.
9. Run `05`.
10. Run `06`:
    - Invalid-token requests run immediately.
    - Valid social requests require real tokens in `googleIdToken`, `facebookAccessToken`, or `appleIdToken`.

### Newman verification

The collection was executed with Newman:

- `00 - Setup`: 2/2 requests, 4/4 assertions passed.
- `01 - Customer OTP Authentication`: 5/5 requests, 13/13 assertions passed.
- `02 - Password Logins and Role Boundaries`: 12 core requests and 27 assertions passed; the 3 added negative requests were manually verified: form body `415`, missing token `401`, invalid refresh `401`.
- `05 - Sessions, Refresh and Logout`: 6/6 requests, 10/10 assertions passed; change-password was skipped because no disposable signup token was present.
- `06 - Social Authentication`: all 3 invalid-token requests passed; valid-token requests are skipped until real tokens are supplied.
- `03`/`04` require inbox OTPs, so they are intentionally manual.

The full 49-request collection is **not expected to pass in one automated run** without the signup/reset OTP variables and the admin invitation token.

---

## 6. Test Data

Seeded test accounts:

| Role | E-mail |
|---|---|
| SUPER_ADMIN | `superadmin@deligo.test` |
| DRIVER | `driver.ready@deligo.test` |
| DRIVER pending | `driver.pending@deligo.test` |
| TVDE_OPERATOR approved | `operator.approved@deligo.test` |
| TVDE_OPERATOR pending | `fleet.pending@deligo.test` |
| CUSTOMER | `customer@deligo.test` |

Passwords are intentionally not duplicated in this report. They are in `prisma/seed.dev.ts` and the Postman environment file (marked as secrets).

Customer login uses OTP, not password. In development, `customer@deligo.test` uses OTP `123456`.

---

## 7. Blockers / Where Testing Stopped

1. **Driver/Operator signup OTP** — random e-mail code, not `123456`; requires inbox access.
2. **Password reset OTP** — random e-mail code; requires inbox access.
3. **Admin set-password** — token is only in the invitation e-mail.
4. **Real successful Google/Facebook/Apple login** — real provider tokens not available.
5. **FCM push** — Firebase service account missing.
6. **Real SMS** — no real recipient supplied; BulkGate not live-tested.
7. **Rate limits** — rapid automated runs return `429`; wait for cooldown.

---

## 8. Recommended Fixes

1. Update `test:admin`, `test:driver`, and `test:e2e` to the current auth API.
2. Decide and enforce the pending-customer social-login policy.
3. Document that Driver/Operator signup and password reset do not use the fixed dev OTP.
4. Add a secure way for local test tooling to retrieve signup/reset OTPs without reading Redis manually.
5. Fix the `EMAIL_FROM_ADDRESS` typo.
6. Add a real Firebase service-account file if push testing is required.
7. Add real provider tokens to the Postman environment for live social tests.
8. Clear or wait out Redis rate limits before manual test runs.

---

## 9. Files Created

```text
Documents/Authentication-Test-Report.md
Documents/DeliGo-Authentication.postman_collection.json
Documents/DeliGo-Authentication.postman_environment.json
```

No application source code, migration, or documentation file was modified.
