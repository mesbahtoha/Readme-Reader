# Frontend Documentation - Code Review Report

| Item | Detail |
|---|---|
| Project | DeliGo TVDE ride-sharing backend |
| Documents reviewed | `docs/frontend/` - 10 files: README, SHARED-AUTHENTICATION, SHARED-RESOURCES, API-ERROR-HANDLING, CUSTOMER, DRIVER, TVDE-OPERATOR, FLEET-MANAGER, ADMIN, SUPER-ADMIN |
| Checked against | Route files of all 18 backend modules, Zod validation schemas, controllers, services, auth / rate-limit / error / upload / deprecation middleware, config (CORS, env), Prisma enums, Postman collection |
| Review date | 4 December 2026 |
| Changes made | None to existing docs or source. This report is the only file created |

---

## 1. Executive summary

The frontend docs are well structured and most of their rules are accurate. The authentication model, portal header rules, refresh-cookie behaviour, rate limits, response envelopes, pagination styles, CORS rules, enum values, Driver eligibility reason codes, and the route inventory all match the code. All internal links and anchors resolve.

The docs still contain **77 findings**: **21 High**, **31 Medium** and **25 Low**. The High findings are the ones that will cause integration bugs. The main ones are:

1. Recurring rides are documented as "dates generated for you". The server requires `startDate` and `endDate`.
2. Vehicle registration says the licence plate is generated. It is a required input.
3. The KYC submit example omits `documentUrl` and shows one document instead of five.
4. Share-my-ride is documented as notifying emergency contacts. It does not.
5. Several error statuses and codes are wrong or missing: expired verification session is 404 (not 400), fare mismatch is `ESTIMATED_FARE_MISMATCH`, malformed JSON is 400 `INVALID_JSON` (not 500).
6. `GET /users` without a `role` filter returns every role, including administrators. Two docs say otherwise.
7. Promo-code creation is documented as generating the code and dates. They are required inputs.
8. Several business rules are not documented: vehicle edits reset approval, KYC resubmission demotes approved drivers, accepting a ride takes the driver offline, completing a ride without measurements bills 1 km / 10 min, the fare estimate is cached for 5 minutes, and admin review decisions revoke sessions.
9. Social sign-in with a verified e-mail can link to an existing customer account, which is security-relevant and undocumented.
10. The Vehicle Class example for Sedan is wrong (Sedan is COMFORT, not ECONOMY).

Many "requires verification" placeholders can now be filled in from the code (Appendix B lists them).

### Findings by document

| Document | High | Medium | Low | Total |
|---|---:|---:|---:|---:|
| README.md | 0 | 1 | 2 | 3 |
| SHARED-AUTHENTICATION.md | 2 | 4 | 2 | 8 |
| SHARED-RESOURCES.md | 1 | 4 | 4 | 9 |
| API-ERROR-HANDLING.md | 2 | 1 | 2 | 5 |
| CUSTOMER.md | 4 | 4 | 1 | 9 |
| DRIVER.md | 7 | 5 | 2 | 14 |
| TVDE-OPERATOR.md | 1 | 2 | 2 | 5 |
| FLEET-MANAGER.md | 0 | 1 | 2 | 3 |
| ADMIN.md | 3 | 9 | 7 | 19 |
| SUPER-ADMIN.md | 1 | 0 | 0 | 1 |
| Cross-cutting | 0 | 0 | 1 | 1 |
| **Total** | **21** | **31** | **25** | **77** |

### Priority fixes (do these first)

1. CUSTOMER CU-2: correct the recurring-ride dates text (the body must include them).
2. DRIVER DR-3: remove "licence plate is generated" (it is a required, unique input).
3. DRIVER DR-2 and DR-1: replace the KYC submit example with all five documents, each with `documentUrl`. State that only the driving-licence expiry is stored.
4. SHARED-RESOURCES SR-1: correct the share-ride description and response.
5. API-ERROR-HANDLING AE-1 and AE-2, SHARED-AUTHENTICATION SA-1, CUSTOMER CU-3: correct the status codes and add the missing error codes (Appendix C).
6. ADMIN AD-1 and SUPER-ADMIN SU-1: correct the `GET /users` description.
7. ADMIN AD-3: correct the promo-code creation text.
8. DRIVER DR-8 to DR-11: document the ride, vehicle and KYC side effects.
9. ADMIN AD-6: document what a KYC decision changes (account status, driver availability, sessions).
10. CUSTOMER CU-1 and CU-7: correct the vehicle class mapping and document the estimate cache.

---

## 2. Method and scope

1. Read all 10 documents in full.
2. Read every route file (auth, user, profile, driver, operator, legacy fleet alias, KYC, vehicle, ride, promotion, review, support, safety, notification, analytics, finance, pricing, upload) and compared each route's method, path, roles and middleware with the docs' Permission and Authentication fields.
3. Read validation schemas for every endpoint documented, and compared field names, required/optional status, limits and enums.
4. Read controllers and services for response shapes, status codes and error codes, including the auth, OTP, KYC, eligibility, ride, operator, vehicle, support, safety, promotion and notification services.
5. Read the cross-cutting middleware: auth and account-status checks, rate limiters, error handler, JSON-body guard, upload middleware, deprecation headers, and response helpers.
6. Read config (CORS, env flags) and the Prisma enums.
7. Checked the Postman collection: folder names 00 to 08 exist; the descriptions and scripts that reference fields and variables were compared with the code.
8. Ran a link and anchor checker over `docs/frontend` (a temporary script in the approved temp folder, outside the repository). Result: every relative link and every heading anchor resolves.

### Not verified in depth (outside this review's scope)

- Socket.IO event names and payloads (only `admin_security_desk` and `sos_alert` were seen in code).
- BullMQ scheduled-dispatch worker behaviour beyond what the docs state.
- Full Prisma column lists for Notification, TVDE operator, membership (`manager.prisma`) and some ride models. Only the fields the docs cite were checked.
- Content of `docs/Auth.md` and `docs/customer-auth.md` (only their language and links were checked).
- Email and SMS provider behaviour in production.

---

## 3. Findings by document

Severity: **H** = High (integration bug or wrong security/business rule), **M** = Medium (wrong detail or important missing behaviour), **L** = Low (wording or minor gap).

Type: **Incorrect** (contradicts code), **Outdated** (placeholder or old wording now verifiable), **Missing** (behaviour or endpoint not documented), **Modify** (needs wording change).

### 3.1 README.md

**Verified correct:** panel and role table; base URL and `GET /health` outside `/api/v1`; success and error envelope; pagination styles per endpoint (`meta` vs `data.pagination` vs none); CORS origins and allowed headers (`CORS_ORIGIN`, development fallback to localhost:3000 and 5173); rate-limit summary; the "Known gaps" statements (no Fleet Manager or Operator management APIs exist; the endpoints listed are absent from the route files).

| ID | Type | Location | Finding | Recommended change | Sev |
|---|---|---|---|---|---|
| RM-1 | Incorrect | L71 | Malformed JSON bodies do not return 500. The body-parser error handler returns `400 INVALID_JSON`. | Replace with: "Malformed JSON bodies return `400 INVALID_JSON`." | M |
| RM-2 | Modify | L70 | "Deprecated aliases still work" is not uniform. Only some aliases send `Deprecation` and `Link` headers (see SA-3). | Say that some legacy aliases send a `Deprecation` header and that the table in SHARED-AUTHENTICATION lists them all. | L |
| RM-3 | Modify | L36 | "IDs: UUID strings" is not universal. Notification ids and SOS alert ids are validated only as non-empty strings. | Add: "Notification and SOS alert ids are opaque strings; treat all ids as opaque." | L |

### 3.2 SHARED-AUTHENTICATION.md

**Verified correct:** role-to-portal table; `X-Auth-Portal` rules (required on password routes, narrows roles, `customer` gives `AUTH_PORTAL_NO_PASSWORD`, unknown gives 400); access token 15 min and `expiresIn: 900`; refresh cookie name, path `/api/v1/auth`, HttpOnly, SameSite and Secure rules; 1-day and 30-day lifetimes; rotation and reuse detection; mobile refresh token rules (`X-Client-Platform`, `includeRefreshToken`, body `refreshToken`); session list and revoke rules; logout always 200 with cookie fallback; password policy; forgot/reset flow (5 minutes, 5 tries, all sessions end); account-status table (matches `accountStatus.ts` and the auth middleware); Fleet Manager membership rule; OTP limits (60 s cooldown, 5 per hour, 3 resends, 5 attempts); 415 for non-JSON bodies; admin invite flow.

| ID | Type | Location | Finding | Recommended change | Sev |
|---|---|---|---|---|---|
| SA-1 | Incorrect | L240, L315, L629, L733 | An expired or unknown verification session returns **404 NOT_FOUND** ("Verification session ... not found"), not 400. A wrong code, a contact mismatch, or a code past its 5-minute expiry is 400. | Change the rows: `404 NOT_FOUND` for an unknown or expired session ("start again"); keep `400` for wrong code, contact mismatch and "Verification code has expired". | H |
| SA-2 | Incorrect | L387 and section 2 | Social sign-in with a **verified** provider e-mail that matches an existing CUSTOMER account signs the user into that account and links the provider. If that account's e-mail was never verified, the server first claims it: it removes the account's other sign-in methods and phone and ends its sessions (`claimUnverifiedEmail`). An **unverified** e-mail owned by someone else gives 409. A non-customer owner gives 403. | Add a "Account linking" subsection with the three cases. Warn that a verified-e-mail sign-in can remove another sign-in method. | H |
| SA-3 | Incorrect | L130 to L136; README L70; FLEET-MANAGER L23 | The table calls these routes "deprecated": `/auth/driver/login`, `/auth/operator/login`, `/auth/admin/login`, every `*/forget-password` and `*/reset-password`, and `customer|driver|operator/verify-otp`. The code sends **no** `Deprecation` header for those. Only `/auth/fleet-manager/signup`, `/resend-otp`, `/verify-otp`, `/login` (for Operators) and `/fleet/onboarding/*` send one. | Split the table into "supported alias (no header)" and "deprecated (sends `Deprecation`)". Alternatively, the backend team can add the headers. | M |
| SA-4 | Incorrect | L1247 | An account with no password (Customer or social) gets `400 NO_PASSWORD`, not `BAD_REQUEST`. | Change the code cell to `NO_PASSWORD`. | L |
| SA-5 | Missing | Section 2 and L130 to L136 | Three routes exist and are undocumented: `POST /auth/customer/verify-otp`, `POST /auth/driver/verify-otp`, `POST /auth/operator/verify-otp`. They run the same code as `/auth/verify-otp`. | Add them to the legacy table as supported aliases of `/auth/verify-otp`. | M |
| SA-6 | Missing | Section 2, L25 to L33 | Code lifetimes are not stated. The code is valid 300 s. The verification session lives 900 s. After 300 s, verify returns 400 "Verification code has expired"; a resend replaces the code (max 3, 60 s cooldown). Five wrong tries end the session (429 with `attemptsRemaining: 0`). | Add a short "Code lifetimes" box to the sign-in flow. | M |
| SA-7 | Missing | L190, L316 | A 429 from the code-sending cooldown or the hourly quota comes from the OTP service, so it has **no `Retry-After` header**. The request-code cooldown message has no seconds (the resend cooldown message does). | State this. Tell clients to use a fixed 60-second countdown for code requests and read seconds from the resend message. | M |
| SA-8 | Modify | L154 | The fixed test code `123456` also applies to phone `+35191000000X`. It applies only when the server runs with `NODE_ENV=development`. | Add the phone rule and the development-only condition. | L |

### 3.3 SHARED-RESOURCES.md

**Verified correct:** role matrix (lines 5 to 16); health check and API root shapes (match `app.ts`); profile `preferredLanguage` returned as lower case; FCM token moves between accounts; ride list filters and admin `userId` filter; ride cancel and participant rules; review rules (COMPLETED only, one per participant, 1 to 5 rating); emergency contacts (max 3, no delete); tickets (SAFETY is always CRITICAL, admins see all tickets, resolved tickets are read-only for owners, no single-ticket GET); notification pagination with `unreadCount`; upload rules (JPEG, PNG, WEBP, PDF; 10 MB; 10 files; 30 per minute; none kept if one file fails).

| ID | Type | Location | Finding | Recommended change | Sev |
|---|---|---|---|---|---|
| SR-1 | Incorrect | L349; L351 to L362 | "Share my live ride ... notifies the saved emergency contacts" is false. The service creates a random tracking token in Redis (valid 24 h) and returns a URL. No SMS is sent. | Replace the description and the response example (Appendix A5). | H |
| SR-2 | Incorrect | L20 | "A ride that exists but belongs to someone else answers 404" applies to GET list and GET one. Cancel, share, SOS and review return **403** "You are not a participant in this ride". | Limit the sentence to the GET endpoints and state the 403 for the others. | M |
| SR-3 | Incorrect | L21 | "Every business endpoint checks ... the right folder" is not true. Enforced folders: KYC documents (`kyc-documents`), vehicle photos (`vehicle-photos`), vehicle documents (`vehicle-documents`), avatars (`avatars`). Operator endpoints (`photoUrl`, document URLs, `signatureUrl`) accept any URL from our storage. | List the enforced folders and say which endpoints do not enforce one. | M |
| SR-4 | Outdated | L358, L362 | The share response is known: `data = { trackingToken, trackingUrl }`. | Fill in the shape and remove the placeholder note. | M |
| SR-5 | Outdated | L416 to L422 | `smsSentTo` is a **number** (count of contacts texted). `rideStatusUpdated` is a **boolean**. The alert object includes an `initiator` object. | Fill in the types and remove the note. | L |
| SR-6 | Outdated | L470 to L480 | Review response also includes `author` and `target` (`id`, `firstName`, `lastName`). | Add these fields. | L |
| SR-7 | Outdated | L855 to L859 | Mark-all-read returns `data = { updatedCount }`. | Fill in and remove the note. | L |
| SR-8 | Outdated | L223 | Ride field sets by role are verifiable (Appendix B). | Replace the note with a per-role list. | L |
| SR-9 | Missing | Ride section (L181 to L335) | Allowed ride status transitions are not documented anywhere. | Add the table in Appendix D. | M |

### 3.4 API-ERROR-HANDLING.md

**Verified correct:** error envelope and field meanings; `errorSources` rules (empty path repeats the message); 422 path mapping; 401 refresh-once guidance; 403 do-not-refresh guidance; 404 route message; upload error table; rate-limit table; the recommended client pattern (matches the auth behaviour, including skipping refresh on `/auth/` paths).

| ID | Type | Location | Finding | Recommended change | Sev |
|---|---|---|---|---|---|
| AE-1 | Outdated | L49 | Malformed JSON returns **400 INVALID_JSON**, not 500. Body-parser errors also give `413 PAYLOAD_TOO_LARGE` and `415` for unsupported charset or encoding. | Replace the row (see RM-1). | H |
| AE-2 | Missing | Section 2 table (L32 to L51) | Codes the backend emits and the docs do not list: `ESTIMATED_FARE_MISMATCH` (400), `NO_PASSWORD` (400), `OTP_FLOW_MISMATCH` (400), `OTP_EMAIL_DELIVERY_FAILED` (502), `PROFILE_UPDATE_FAILED` (400), `INVALID_JSON` (400), `PAYLOAD_TOO_LARGE` (413), `PRICING_RULE_NOT_FOUND` (500). | Add the rows from Appendix C. | H |
| AE-3 | Incorrect | L48; SHARED-AUTHENTICATION L118 | "Show a countdown from the `Retry-After` header or the message." `Retry-After` is set only by the rate-limit middleware. Service-level 429s (OTP cooldown, hourly quota) have no header. | Say which 429s carry the header and which do not (see SA-7). | M |
| AE-4 | Modify | L39 | `INVALID_TOKEN`, `TOKEN_EXPIRED` and `TOKEN_NOT_ACTIVE` are in the handler, but the access-token middleware converts JWT errors to `401 UNAUTHORIZED` ("Invalid or expired token"). Clients normally see `UNAUTHORIZED`. | Mark the three JWT codes as "rare". | L |
| AE-5 | Modify | L50 | `EMAIL_DELIVERY_FAILED` (admin invite) is returned only in production. In other environments the failure is logged and the request succeeds. | Add the production-only note. | L |

### 3.5 CUSTOMER.md

**Verified correct:** sign-in steps and statuses (200 existing, 201 new); social sign-in fields and 30-day default; `PATCH /profile/me` field rules (`phone` is refused with 422; `preferredLanguage` is case-insensitive; `countryCode` ISO alpha-2; `avatar` from `avatars`); two-step contact add (`EMAIL` or `PHONE`, 409 when already verified or taken); estimate request and response fields (all match except `vehicleClass`); request-ride fields; one active ride (409); recurring list and deactivate rules; promo validate response; review rules; permission boundaries.

| ID | Type | Location | Finding | Recommended change | Sev |
|---|---|---|---|---|---|
| CU-1 | Incorrect | L312 (estimate example) | Vehicle class is derived from the vehicle type: Hatchback, Micro and Motorcycle are ECONOMY; Sedan and PickupTruck are **COMFORT**; SUV is PREMIUM. The example shows Sedan as ECONOMY. | Correct the example and add the mapping table (Appendix A3). | H |
| CU-2 | Incorrect | L428 (and example L449 to L450) | "The dates are generated for you (start = now, end = in 30 days)" is false. `startDate` and `endDate` are required. `endDate` must be after `startDate` and in the future (400 otherwise). The example in the same section already shows them. | Replace the sentence (Appendix A2). | H |
| CU-3 | Incorrect | L408; workflow L666 | A fare mismatch returns **400 `ESTIMATED_FARE_MISMATCH`**, not `BAD_REQUEST`. The same code covers promo-code mismatch and zone-surcharge mismatch. | Change the code and add the note about the other two cases. | H |
| CU-4 | Incorrect | L37; L101 | `PATCH /profile/me` has no role guard. Customers and Drivers each get their own validation. Any other role gets `400 PROFILE_UPDATE_FAILED`, not 403. | Change the Permission cell and the 403 row. | M |
| CU-5 | Modify | L356; L375 | The validator requires `scheduledAt` to be **more than 31 minutes** ahead (not 30). | Say "more than 31 minutes ahead" (or align the code to 30 minutes). | L |
| CU-6 | Outdated | L261 | Nearby drivers search uses a **5 km** radius and returns online, eligible drivers. Each item is a driver profile with `user.firstName`, `user.lastName` and a flattened `vehicle`. | Fill in the note and state the radius. | M |
| CU-7 | Missing | L285; workflow L666 | The fare estimate is cached **per customer for 5 minutes**. Each new estimate replaces the whole cache, so an estimate for one vehicle type makes the others unavailable for a request. The fare must match within 0.01. | Add the rule. Tell clients to re-estimate for the chosen vehicle type and to request within 5 minutes. | H |
| CU-8 | Missing | L299 to L300; L373 | An invalid, expired, used, or below-minimum promo code in an estimate is **silently ignored** (no discount, no error). Requesting with the same code then fails with `ESTIMATED_FARE_MISMATCH`. | Document it. Recommend validating the code with `/promotions/validate` first. | M |
| CU-9 | Missing | L377 to L399 | A ride request with no eligible nearby driver is still created in status `REQUESTED` with `dispatchedDriverIds: []`. | Add: "Empty `dispatchedDriverIds` is not an error. Keep polling `GET /rides/:id`." | M |

### 3.6 DRIVER.md

**Verified correct:** sign-up and sign-in flow; `PENDING_VERIFICATION` may sign in and onboard but may not go online; dashboard shape; eligibility endpoint and **all 33 reason codes** (every code listed in the doc exists and the scopes match); trip history (defaults 10, max 100; `data.pagination` with `hasNextPage`/`hasPrevPage`); going online is refused unless eligible, going offline always allowed; `phone` is refused with 422; KYC requirement list (five types, licence needs expiry); KYC status and `documents/me` shapes; vehicle enums (`vehicleClass` ECONOMY, COMFORT, PREMIUM; `vehicleType` case-sensitive); year range 1990 to next year; photos max 5; live location; accept rules (online and eligible); status transitions and the one-step-at-a-time rule; permission and association notes.

| ID | Type | Location | Finding | Recommended change | Sev |
|---|---|---|---|---|---|
| DR-1 | Incorrect | L360 | "The driving licence needs an `expiryDate`." Submission does **not** enforce this. Only the driving-licence expiry is stored; `expiryDate` on the other four documents is accepted and discarded. A missing licence expiry blocks dispatch later (`DRIVER_DOCUMENT_EXPIRY_MISSING`). | Replace with: "The driving licence should carry `expiryDate`; without it the driver cannot be dispatched. Expiry dates for other documents are not stored." | H |
| DR-2 | Incorrect | L364 to L373 | The example submits **one** document and has no `documentUrl`. The API requires all five, each with `documentUrl`. | Replace with the full body (Appendix A1). | H |
| DR-3 | Incorrect | L466 | "The licence plate is generated (must be unique)." False. `licensePlate` is a required body field and must be unique (400 `BAD_REQUEST` if taken). The request example already includes it. | Replace the sentence. The same text is in the Postman description of folder 03, so update it too. | H |
| DR-4 | Incorrect | L696; example L703 | The photo example uses a `kyc-documents` URL. The endpoint requires `vehicle-photos` and returns 422 otherwise. | Replace the example URL with a `vehicle-photos` URL. | M |
| DR-5 | Outdated | L442 | Expiry dates are **not returned** by `GET /kyc/documents/me` at all. The field selection omits them. | Replace the note with: "Expiry dates are not returned." | M |
| DR-6 | Outdated | L70 | The dashboard `profile` is the full `DriverProfile` scalar set, plus `user`, `document` and `vehicle`. | Replace the note with the field list. | L |
| DR-7 | Outdated | L892 to L896 | Ride status update returns `data = { ride, fareBreakdown }`. `fareBreakdown` is `null` except for `COMPLETED`. | Fill in the shape and remove the note. | M |
| DR-8 | Missing | L824 | Accepting a ride sets the driver **offline** and records that they were online. When the ride ends, the driver goes back online only if they are still eligible. Otherwise they must go online again. | Add this to "Accept a ride" and to "Serving a ride". | H |
| DR-9 | Missing | L872 to L883 | Completing a ride with no measured distance or duration bills **1 km and 10 minutes** (defaults in `updateRideStatus`). | Add: "Send `actualDistanceKm` and `actualDurationMinutes` (or the `final...` fields). Without them the fare is computed on 1 km / 10 min." | H |
| DR-10 | Missing | L618; L696 | Any vehicle update or photo upload sets `approvalStatus` back to **PENDING_REVIEW** and clears `adminNote`. The vehicle is not dispatchable (`VEHICLE_NOT_APPROVED`) until an admin approves it again. | Add a warning to "Update my vehicle" and "Save vehicle photos". | H |
| DR-11 | Missing | L378 to L404 (submit) | Submitting KYC again, even after approval, sets documents to PENDING, the driver profile to UNDER_REVIEW and the account to PENDING_VERIFICATION. The driver becomes ineligible until re-approved. `409` only for suspended or deactivated accounts. | Add this warning to "KYC - submit all documents". | H |
| DR-12 | Missing | L529 to L532 | Vehicle creation also returns **400 BAD_REQUEST** "A vehicle is already registered for this driver profile. Use PATCH to update it." This is the most common case. | Add the row. | M |
| DR-13 | Modify | L953 to L954 | The onboarding wizard says to register the vehicle "after approval". The API does not gate vehicle registration or photos on KYC approval. Only dispatch eligibility requires approval. | Reword step 5 to say that registration is allowed at any time and that dispatch needs approval. | L |
| DR-14 | Modify | L975 | "In explicit development the Operator checks can be off." The real switch is `LOCAL_TEST_BYPASS_OPERATOR_RULES=true`, which the server refuses in production. Vehicle and licence expiry requirements depend on `REQUIRE_*` flags. Warnings (non-blocking gaps) are computed but **not returned** by the API. | Replace the paragraph with these facts. | M |

### 3.7 TVDE-OPERATOR.md

**Verified correct:** sign-up and sign-in; cookie shared with Fleet Managers; onboarding routes and their order; the seven statuses; `DRAFT` and `REJECTED` are the only editable states (403 otherwise); required business, location and bank fields; IBAN normalisation; signer rules (`representativeName` required for `AUTHORIZED_REPRESENTATIVE`); NIF and IMT licence uniqueness (409); legacy `/fleet/onboarding/*` mapping and `Deprecation` header; there are no Operator business APIs (drivers, vehicles, earnings).

| ID | Type | Location | Finding | Recommended change | Sev |
|---|---|---|---|---|---|
| TO-1 | Outdated | L130; L186; L233; L288; L339 | The `data` placeholders are resolved. Business, location, bank and submit return the **full TvdeOperator row**. Documents returns the row with its current `documents[]`. | Fill in the shape and remove the notes. | M |
| TO-2 | Missing | L316; L322 to L330 | Submission requirements are not listed. Submit needs: `tradingName`, `imtLicenceNumber`, `nif`; `latitude`, `longitude`, `street`, `postalCode`, `country`; `accountHolderName`, `iban`; `photoUrl`; and six documents (IMT licence certificate, representative ID front, representative ID back, proof of registered address, company registration certificate, IBAN proof). Also `signatureUrl`, and `termsAccepted` and `privacyAccepted` set to `true`. | Add this checklist. The same list defines `completedSteps.documents`. | H |
| TO-3 | Missing | L389 to L393; L62 to L76 | Re-uploading a document creates a **new version** and marks the old one `SUPERSEDED`. Only the current version counts. Document statuses are SUBMITTED, UNDER_REVIEW, VERIFIED, REJECTED, RESUBMISSION_REQUIRED, EXPIRED, SUPERSEDED. | Add a short "Documents and versions" note. | M |
| TO-4 | Modify | L262; L278; L391 | "Upload with `fleet-documents`" is advice only. Any URL from our storage is accepted for operator documents. | Reword as advice and say the server does not check the folder. | L |
| TO-5 | Outdated | L81 | The onboarding-status `operator` object is the full row plus the current `documents[]`. | Replace the note with this statement. | L |

### 3.8 FLEET-MANAGER.md

**Verified correct:** there are no Fleet Manager business APIs; sign-in requires an ACTIVE membership; the same generic 403 is used for "no membership" and "wrong role"; refresh after the membership ends gives 401 "Your access has changed"; the two permission-boundary checks return 403; the shared-API table; the shared `rt_operator` cookie.

| ID | Type | Location | Finding | Recommended change | Sev |
|---|---|---|---|---|---|
| FM-1 | Incorrect | L16 | "Sign up: Not supported." A deprecated alias, `POST /auth/fleet-manager/signup`, still exists. It creates a **TVDE_OPERATOR** (Operator) account, not a Fleet Manager. | Add a sentence saying the alias exists and creates an Operator. | M |
| FM-2 | Modify | L23 | "Answers with a `Deprecation` header." The header is sent only when an **Operator** signs in through that route. | Add "only when an Operator signs in". | L |
| FM-3 | Modify | L123 | Membership is checked at sign-in and refresh. Existing access tokens keep working for up to 15 minutes, and the shared APIs do not re-check membership. | Clarify the timing: lockout takes effect at the next refresh, at most 15 minutes later. | L |

### 3.9 ADMIN.md

**Verified correct:** invite, resend-invite and set-password flows (24-hour token, single use, same answer for every address); `role` default ADMIN; SUPER_ADMIN invite restricted to SUPER_ADMIN; user status rules (no self change, admins changed only by SUPER_ADMIN, last SUPER_ADMIN guard, reactivation only for suspended or deactivated); the pending-review queue parameters; the "which id goes where" workflow (user id for `/kyc/:id/*-user`, document id for `/kyc/documents/:id/review`, driver profile id for `/kyc/profiles/:id/review`); vehicle review rules (`adminNote` required to reject or suspend); admin cancel rules (409 when completed or cancelled); SOS listing and resolving; support ticket update; promo activate/deactivate (only `isActive` can change); dashboard and ledger field names; pricing rule ranges.

| ID | Type | Location | Finding | Recommended change | Sev |
|---|---|---|---|---|---|
| AD-1 | Incorrect | L190; L193; L221 | `GET /users` role filter is optional. Without it, the list includes **every role** (Admins, Super Admins, Operators, Fleet Managers) and each user's `fcmToken`. The docs say "only Customers or Drivers". | Replace with the real behaviour. See C-1 for the code concern. | H |
| AD-2 | Incorrect | L278 | Reactivating an account that is only pending returns **400 BAD_REQUEST** ("Only a suspended or deactivated account can be reactivated here"), not 403. | Change the code and the message. | M |
| AD-3 | Incorrect | L929 | "Creates a promo code (code and dates are generated)." False. `code`, `discountType`, `discountValue`, `maxGlobalUses`, `validFrom` and `validUntil` are required. `minRideValue` defaults to 0 and `isActive` to true. | Replace the sentence and list the required fields. Update the Postman description. | H |
| AD-4 | Incorrect | L747 | The `status` filter for `GET /vehicles` is not validated in code. An invalid value returns **400 DATABASE_VALIDATION_ERROR**, not 422. | Either document the 400 or validate the enum in code (see C-10). | M |
| AD-5 | Outdated | L352 to L363; L394 to L405; L436 to L447; L488 to L497 | Approve, unblock, block and reject return `data = { message, userId, role, status }`. Messages: "Driver KYC approved successfully", "Operator KYC approved successfully", "Driver blocked successfully", "Driver unblocked successfully", "Driver KYC rejected successfully" (and the Operator variants). The example text "User approved" is not what the API returns. | Replace the placeholders with the real message strings and shape. | M |
| AD-6 | Missing | L591 to L643; L688 to L736 | A review decision changes more than the document. APPROVED: account ACTIVE, profile APPROVED. REJECTED: account PENDING_VERIFICATION, profile REJECTED. SUSPENDED or TEMPORARILY_BLOCKED: account SUSPENDED, profile SUSPENDED. Any result except APPROVED **revokes all the driver's sessions**. Every decision sets the driver **offline**. A suspension remembers the previous status so that unblock can restore it. | Add the table from Appendix A6. | H |
| AD-7 | Missing | L370 to L377; L499 to L507 | Approve, reject or review on a suspended or deactivated account returns **409 CONFLICT** ("Cannot approve this account: the account is suspended. It must be unblocked by an administrator first."). Not documented. | Add the 409 row to each affected endpoint. | M |
| AD-8 | Outdated | L326; L544; L677 | The pending-list items are now known: `/kyc/pending` items are user records with `driverProfile` (flattened vehicle) or `tvdeOperatorProfile` (operator fields and current documents). `/kyc/documents/pending` items are driver profiles with `user` and nested `document`. `/kyc/profiles/pending` items are driver profiles with `vehicle`. | Fill in the shapes and remove the notes. | M |
| AD-9 | Outdated | L720 to L724 | Driver KYC decision returns `data = { document, profile }`. `profile` includes the flattened `vehicle`. | Fill in the shape. | M |
| AD-10 | Outdated | L1261 to L1265 | Broadcast returns immediately with `{ success, targetRole, recipientCount, status: "PROCESSING" }`. Delivery runs in the background. `ALL` means CUSTOMER, DRIVER, TVDE_OPERATOR and FLEET_MANAGER (not admins). | Fill in the shape and describe the asynchronous delivery. | M |
| AD-11 | Outdated | L1393 to L1397 | Trends returns an **array** `[ { period, revenue, rides } ]`, sorted ascending. `period` is `yyyy-MM-dd` for DAILY, the start of the week (Sunday) for WEEKLY, and `yyyy-MM` for MONTHLY. | Fill in the shape (Appendix B). | M |
| AD-12 | Outdated | L1425 to L1427 | CSV columns are now known (Appendix B). The filename is `report-<type>.csv`. | Fill in the columns. | L |
| AD-13 | Outdated | L902 to L906 | Recurring evaluate returns `{ evaluated, scheduled, skipped, errors }`. | Fill in the shape. | L |
| AD-14 | Outdated | L863 to L867 | Cancel any ride returns the **ride object directly**, without the `{ ride }` wrapper used by other ride endpoints. | Fill in the shape and note the difference. | L |
| AD-15 | Outdated | L1116 to L1120 | Support ticket update returns the ticket with `user` and `admin` objects. | Fill in the shape. | L |
| AD-16 | Missing | L1344 to L1361; L1439 to L1467 | The dashboard `platformCommission` is a **fixed 20%** of revenue. The ledger uses each vehicle type's `adminFeePercentage` (default 20%). The two figures can differ. | Add a note on how each is calculated. | M |
| AD-17 | Outdated | L974 | Promo responses include `currentUses`, the usage counter. | Add the field. | L |
| AD-18 | Missing | L1614 to L1626 | When an admin replies to a ticket, the admin claims it (sets `adminId`) and an OPEN ticket moves to IN_PROGRESS. | Add to "Support and safety". | L |
| AD-19 | Modify | L523 | "Saves the first set's id as `kycDocumentId`." The Postman script saves `data[0].document.id`. The top-level `id` is the driver profile id. | Say explicitly: "`document.id`, not the top-level `id`." | L |

### 3.10 SUPER-ADMIN.md

**Verified correct:** SUPER_ADMIN invite rules (201 for a SUPER_ADMIN caller, 403 for an ADMIN); status change rules (403 for an ADMIN caller, 403 for own account, last-SUPER_ADMIN guard); the inherited-API table (every link resolves); the shared-API table; the role comes from the response, not the token; the portal header is the same as for Admins.

| ID | Type | Location | Finding | Recommended change | Sev |
|---|---|---|---|---|---|
| SU-1 | Incorrect | L202; L221 | "`GET /users` does not list administrators." False when no `role` is given: it lists administrators, Operators and Fleet Managers too. The `role` filter cannot select ADMIN or SUPER_ADMIN, so the only list is the unfiltered one. | Replace with: "Use `GET /users` without `role` and filter by `role` on the client (ADMIN, SUPER_ADMIN). Note that the list is paginated." | H |

### 3.11 Cross-cutting

| ID | Type | Location | Finding | Recommended change | Sev |
|---|---|---|---|---|---|
| X-1 | Missing | README; SHARED-AUTHENTICATION | No single place lists backend behaviours that differ from what a client might assume. | Add a short "Known backend behaviours" page that gathers section 4 and Appendix D. | L |

---

## 4. Code-side observations

These are not documentation errors. Each one changes what a frontend will see, and the backend team should decide whether to change the code or document it. Each is referenced from the docs findings above.

| ID | Observation | Where | Effect on frontend | Suggested action |
|---|---|---|---|---|
| C-1 | `GET /users` with no role returns every role and each user's `fcmToken`. | `user.service.ts` `listUsers` | Privacy: another user's push token is visible to an admin list. | Limit the default to CUSTOMER and DRIVER, or drop `fcmToken` from the select. |
| C-2 | Completing a ride with no measurements uses 1 km and 10 min. | `ride.service.ts` `updateRideStatus` | Billing can be wrong; drivers may not notice. | Require measurements for `COMPLETED`, or document the default (DR-9). |
| C-3 | The fare estimate cache is a single slot per customer (5 min), overwritten by every estimate. | `ride.service.ts` `estimateFare` and `requestRide` | An estimate for one vehicle type breaks requests for others (CU-7). | Key the cache by vehicle type, or document it. |
| C-4 | KYC resubmission demotes approved accounts; vehicle edits and photo uploads reset approval. | `kyc.service.ts` `submitAllDocuments`; `vehicle.service.ts` | Drivers lose dispatch eligibility after routine updates (DR-10, DR-11). | Keep approved status until a review decides; treat cosmetic changes differently. |
| C-5 | Share-my-ride does not notify emergency contacts. | `ride.service.ts` `shareRide` | Users may expect SMS to contacts. | Implement it if intended, or keep the docs fixed (SR-1). |
| C-6 | Recurring profiles require client-supplied dates. | `ride/ride.validation.ts`; `recurring.service.ts` | Clients must send dates (CU-2). | Decide whether defaults are wanted. The docs now assume the body. |
| C-7 | A verified provider e-mail can link to an existing customer account and remove its other sign-in methods (when that e-mail was unverified). | `auth.service.ts` `handleSocialAuth` and `claimUnverifiedEmail` | Account linking is surprising and security-relevant (SA-2). | Confirm this is intended. Add a note to the security review. |
| C-8 | Dashboard commission is a hard-coded 20%. | `analytics.service.ts` `getDashboardSummary` | Dashboard and ledger figures can disagree (AD-16). | Use the pricing rule's fee, as the ledger does. |
| C-9 | CSV export does not escape commas, quotes or line breaks in names and e-mails. | `analytics.service.ts` `generateCsvReport` | Malformed CSV for some drivers. | Quote and escape fields. |
| C-10 | The vehicle list `status` filter is not validated. | `vehicle.validation.ts`; `vehicle.service.ts` | Bad values return 400 `DATABASE_VALIDATION_ERROR` (AD-4). | Validate with the approval-status enum (422). |
| C-11 | Operator document URLs are not folder-checked. | `operator.validation.ts` | Inconsistent with SHARED-RESOURCES' rule (SR-3). | Enforce folders, or document the exception. |
| C-12 | The estimate's `vehicleClass` is derived from the vehicle type, not from the driver's vehicle record. | `pricing.service.ts` `computeFare` | A driver's registered class may not match the fare class shown (CU-1). | Document the rule. Revisit if fares should follow the actual vehicle. |
| C-13 | JWT library errors are converted to a generic `UNAUTHORIZED`. | `middlewares/auth.ts` | The JWT-specific codes are rarely seen (AE-4). | Document, or pass the codes through. |
| C-14 | `src/app.ts` imports `cookie-parser` under the identifier `cooikieParser`. | `app.ts` line 3 | Cosmetic only; no behaviour change. | Rename the identifier. |

---

## 5. Recommended changes checklist

Work through these in order. Items marked with the same ID as a finding above point to that finding.

**Phase 1 - integration-breaking (High)**

1. CU-2 and CU-1: fix the recurring-ride dates text and the vehicle class example and mapping.
2. CU-3 and AE-2: change fare-mismatch to `ESTIMATED_FARE_MISMATCH`; add the missing error codes (Appendix C).
3. SA-1: change expired or unknown verification sessions to 404 NOT_FOUND.
4. AE-1 and RM-1: malformed JSON is `400 INVALID_JSON`.
5. DR-1, DR-2, DR-3: fix the KYC licence-expiry text, the KYC submit example, and the licence-plate text. Update the matching Postman descriptions.
6. SR-1: correct the share-ride description and response.
7. AD-1 and SU-1: correct the `GET /users` description.
8. AD-3: correct the promo creation text.
9. CU-7: document the fare estimate cache and its rules.
10. DR-8, DR-9, DR-10, DR-11: document accept-ride side effects, completion defaults, vehicle approval resets and KYC resubmission demotion.
11. AD-6: document the review-decision side effects (Appendix A6).
12. SA-2: document social sign-in account linking (and see C-7).
13. TO-2: list the operator submission requirements.

**Phase 2 - wrong details and missing behaviour (Medium)**

14. SA-3, SA-5: split the "deprecated" table; add the three undocumented verify-otp aliases.
15. SA-6, SA-7, AE-3: code lifetimes, and which 429s carry Retry-After.
16. SR-2, SR-3: correct the 404/403 rule and the folder-enforcement statement.
17. SR-4, SR-9: fill share and add ride transitions.
18. CU-4, CU-6, CU-8, CU-9: profile route rule, nearby-driver radius, promo-in-estimate behaviour, no-driver case.
19. DR-4, DR-5, DR-7, DR-12, DR-14: photo URL example, expiry not returned, ride status response, vehicle "already registered" error, eligibility policy text.
20. TO-1, TO-3: fill operator response shapes; document versions.
21. FM-1: explain the fleet-manager signup alias.
22. AD-2, AD-4, AD-5, AD-7, AD-8, AD-9, AD-10, AD-11, AD-16: the ADMIN response shapes, messages, 409 rules, commission note and vehicle filter.

**Phase 3 - polish (Low)**

23. RM-2, RM-3, SA-4, SA-8, SR-5 to SR-8, AE-4, AE-5, CU-5, DR-6, DR-13, TO-4, TO-5, FM-2, FM-3, AD-12 to AD-15, AD-17 to AD-19, X-1: wording and minor field additions.

**Postman descriptions** repeat several of these statements (folder 03 licence-plate text, folder 06 promo-code text, "Saves the first set's id as kycDocumentId" wording). Update them together with the docs.

---

## Appendix A - Replacement snippets

### A1. KYC submit body (DRIVER DR-2)

```json
{
  "documents": [
    { "documentType": "DRIVING_LICENSE", "documentUrl": "<url from POST /upload, folder=kyc-documents>", "expiryDate": "2030-12-31T00:00:00Z" },
    { "documentType": "NATIONAL_ID",     "documentUrl": "<url from POST /upload, folder=kyc-documents>" },
    { "documentType": "DRIVER_SELFIE",   "documentUrl": "<url from POST /upload, folder=kyc-documents>" },
    { "documentType": "PROOF_OF_ADDRESS","documentUrl": "<url from POST /upload, folder=kyc-documents>" },
    { "documentType": "TAX_ID",          "documentUrl": "<url from POST /upload, folder=kyc-documents>" }
  ]
}
```

Notes to add: all five types are required, each once. `expiryDate` is stored only for `DRIVING_LICENSE`; it is accepted but ignored for the others. A missing licence expiry blocks dispatch.

### A2. Recurring profile dates (CUSTOMER CU-2)

Replace the sentence at line 428 with:

> Send `startDate` and `endDate` (ISO 8601 datetimes). `endDate` must be after `startDate` and in the future, otherwise the request fails with 400 `BAD_REQUEST`. The server does not generate dates.

### A3. Vehicle class mapping (CUSTOMER CU-1)

| Vehicle type | Vehicle class (used in fare estimates) |
|---|---|
| Hatchback | ECONOMY |
| Micro | ECONOMY |
| Motorcycle | ECONOMY |
| Sedan | COMFORT |
| PickupTruck | COMFORT |
| SUV | PREMIUM |

Fix the estimate example to show `"vehicleClass": "COMFORT"` for `Sedan`.

### A4. Promo code creation (ADMIN AD-3)

Replace the sentence at line 929 with:

> Creates a promo code. Required: `code` (stored upper-case), `discountType` (FLAT or PERCENTAGE), `discountValue`, `maxGlobalUses`, `validFrom`, `validUntil` (after `validFrom`). Optional: `maxDiscountCap` (PERCENTAGE only), `minRideValue` (default 0), `isActive` (default true). A duplicate code returns 409.

### A5. Share my live ride (SHARED-RESOURCES SR-1)

Replace the description with:

> Creates a tracking link for an active ride (`rideId`). The link is valid for 24 hours. It does **not** notify emergency contacts; use `POST /safety/sos` for that. No body.

Response:

```json
{
  "success": true,
  "statusCode": 201,
  "message": "Ride shared successfully",
  "data": {
    "trackingToken": "<uuid>",
    "trackingUrl": "https://deligo.com/track/<uuid>"
  }
}
```

### A6. What a KYC review decision changes (ADMIN AD-6)

| Decision | Account status | Driver profile KYC | Driver document | Sessions | Driver availability |
|---|---|---|---|---|---|
| APPROVED | ACTIVE | APPROVED | APPROVED | unchanged | set offline |
| REJECTED | PENDING_VERIFICATION | REJECTED | REJECTED (reason stored) | **all revoked** | set offline |
| SUSPENDED | SUSPENDED (previous status kept for unblock) | SUSPENDED | SUSPENDED | **all revoked** | set offline |
| TEMPORARILY_BLOCKED (document only) | SUSPENDED | SUSPENDED | TEMPORARILY_BLOCKED | **all revoked** | set offline |

The decision is also sent to the driver as a notification.

---

## Appendix B - Response shapes that are now verifiable

Replace the "requires verification" placeholders with these shapes.

| Endpoint | `data` shape |
|---|---|
| `POST /rides/:id/share` | `{ trackingToken, trackingUrl }` |
| `PATCH /rides/:id/status` | `{ ride, fareBreakdown }` (fareBreakdown null unless COMPLETED) |
| `PATCH /rides/:id/admin-cancel` | the ride object (no wrapper) |
| `GET /rides` and `GET /rides/:id` (role-dependent fields) | Customer: `driverProfile` (flattened `vehicle` with vehicleType, brand, model, color, licensePlate; `user` first and last names; averageRating). Driver: `customerProfile` (averageRating and user names). Admin: `customerProfile` and `driverProfile` with `user` id, names, email, phone. All: id, status, vehicleClass, vehicleType, pickup and dropoff address and coordinates, estimatedFare, finalFare, estimatedDistance and estimatedDuration, distanceKm, durationMinutes, scheduledAt, requestedAt, acceptedAt, arrivedAt, startedAt, completedAt, cancelledAt, cancellationReason, createdAt, updatedAt. `GET /rides/:id` adds `stops[]`. |
| `POST /safety/sos` | `{ alert, smsSentTo: number, rideStatusUpdated: boolean }` |
| `PATCH /notifications/read-all` | `{ updatedCount: number }` |
| `POST /reviews` | `{ review }` with `author` and `target` (`id`, `firstName`, `lastName`) |
| `GET /reviews/me` | `{ reviews, total }`; each review has `author` (id, names, role) and `ride` summary |
| `POST /notifications/broadcast` | `{ success, targetRole, recipientCount, status: "PROCESSING" }` |
| `GET /analytics/trends` | array of `{ period, revenue, rides }`, sorted ascending |
| `GET /analytics/export?reportType=REVENUE` or `RIDES` | CSV, columns: `Ride ID, Date, Status, Distance (km), Final Fare (USD)`; completed rides only |
| `GET /analytics/export?reportType=DRIVERS` | CSV, columns: `Driver ID, Name, Email, KYC Status, Total Rides, Avg Rating` |
| `GET /analytics/dashboard` | as documented (platformCommission is a fixed 20%) |
| `GET /finances/ledger` | as documented |
| `POST /rides/recurring/evaluate` | `{ evaluated, scheduled, skipped, errors }` |
| `PATCH /kyc/documents/:id/review` | the full driver document row |
| `PATCH /kyc/profiles/:driverProfileId/review` | `{ document, profile }` (profile has flattened `vehicle`) |
| `PATCH /kyc/:id/accept-user`, `reject-user`, `block-user`, `unblock-user` | `{ message, userId, role, status }` |
| `GET /kyc/pending` | `{ items }` with `meta`; items include `firstName`, `lastName`, `email`, `phone`, `role`, `status`, `createdAt`, `driverProfile` (flattened `vehicle`) or `tvdeOperatorProfile` |
| `GET /kyc/documents/pending` and `/all` | array of driver profiles: `id`, `licenseNumber`, `user` (id, names, email, status), `document` |
| `GET /kyc/profiles/pending` | `{ count, profiles }`; profiles include `vehicle` |
| `PATCH /support/admin/tickets/:id` | ticket with `user` and `admin` objects |
| `POST /promotions` and `GET /promotions` | promo rows include `currentUses` |
| `PATCH /operator/onboarding/business`, `location`, `bank`, `submit` | full TvdeOperator row |
| `PATCH /operator/onboarding/documents` | operator row with current `documents[]` |
| `PATCH /profile/me` (driver) | profile fields as documented (includes `isAvailable`, `currentLatitude`, `currentLongitude`) |
| `GET /drivers/me` | `{ profile }` with all DriverProfile scalar fields plus `user`, `document` and `vehicle` |
| `GET /kyc/documents/me` | driver document fields; expiry dates are **not** returned |

---

## Appendix C - Error codes to add or correct

| Code | HTTP | Where it happens | Action in docs |
|---|---|---|---|
| `INVALID_JSON` | 400 | any JSON request with an unparseable body | Add; replace the 500 note |
| `PAYLOAD_TOO_LARGE` | 413 | body over 10 MB | Add |
| `ESTIMATED_FARE_MISMATCH` | 400 | `POST /rides/request` when fare, promo or zone surcharge differs from the cached estimate | Add; replace BAD_REQUEST in CUSTOMER |
| `OTP_FLOW_MISMATCH` | 400 | verify-otp with a code issued for another flow | Add |
| `OTP_EMAIL_DELIVERY_FAILED` | 502 | sign-in or signup code could not be e-mailed | Add (retry later) |
| `NO_PASSWORD` | 400 | change-password for an account with no password | Replace BAD_REQUEST in SHARED-AUTHENTICATION |
| `PROFILE_UPDATE_FAILED` | 400 | `PATCH /profile/me` by a role other than CUSTOMER or DRIVER | Add |
| `PRICING_RULE_NOT_FOUND` | 500 | fare estimate for a vehicle type that has no pricing rule | Add |
| `NOT_FOUND` (verification session) | 404 | expired or unknown OTP session in verify and resend | Replace the 400 rows (SA-1) |
| `RATE_LIMIT_EXCEEDED` (OTP cooldown) | 429 | code request or resend cooldown and hourly quota | Note: no `Retry-After` header on these (SA-7) |
| `INVALID_TOKEN`, `TOKEN_EXPIRED`, `TOKEN_NOT_ACTIVE` | 401 | rare; the access-token middleware usually returns `UNAUTHORIZED` | Mark as rare (AE-4) |
| `CONFLICT` on approve, reject, review of a suspended account | 409 | KYC decisions on suspended or deactivated accounts | Add (AD-7) |
| `CONFLICT` on ride update | 409 | the ride changed concurrently | Add (after refreshing, retry) |

---

## Appendix D - Ride status transitions

| From | Allowed next statuses |
|---|---|
| SCHEDULED | REQUESTED, CANCELLED |
| REQUESTED | ACCEPTED, CANCELLED |
| ACCEPTED | DRIVER_ARRIVED, CANCELLED, EMERGENCY |
| DRIVER_ARRIVED | IN_PROGRESS, CANCELLED, EMERGENCY |
| IN_PROGRESS | COMPLETED, CANCELLED, EMERGENCY |
| EMERGENCY | COMPLETED, CANCELLED |
| COMPLETED | none (terminal) |
| CANCELLED | none (terminal) |

Drivers can move a ride to DRIVER_ARRIVED, IN_PROGRESS or COMPLETED. Customers and drivers can cancel. Any participant can raise an SOS, which moves the ride to EMERGENCY. Admins can cancel any unfinished ride.

---

## 6. Limits of this review

- Items under "Not verified in depth" in section 2 were not checked, so the docs' statements about them are neither confirmed nor refuted.
- The review compares documentation against the source tree as it stood on the review date. Behaviour can change with later commits; re-run the checks after backend changes.
- Severity reflects the likely effect on a frontend integration, not the importance of the feature.
