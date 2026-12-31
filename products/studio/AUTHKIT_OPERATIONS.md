# Allfit Studio AuthKit Operations

**Applies to:** `HU-STUDIO-001 — Sign in`, `HU-STUDIO-002 — Sign out`, `HU-STUDIO-003 — Password recovery`, `HU-STUDIO-085 — Consult team invitation`, `HU-STUDIO-086 — Decide team invitation`
**Authentication surface:** Studio's own screens through the API (ADR-055); WorkOS AuthKit Hosted UI only for step-up
**Application:** Allfit Studio

Studio signs people in and up on its own screens (ADR-055). The API calls
WorkOS with the Studio Application for sign-up, email verification,
email-and-password sign-in and password recovery; WorkOS proves who signs in and
sends the verification code and the recovery link. Google opens directly, and
only step-up still uses the hosted UI. Studio owns the opaque application
session, personal activation, membership routing, and all authorization.

## Application configuration

Configure Studio as its own WorkOS Application in every environment. Do not
reuse the Space or Backoffice application credentials.

| Setting               | Required value                              |
| --------------------- | ------------------------------------------- |
| Authentication method | Email and password enabled                  |
| Social sign-in        | Google OAuth enabled                        |
| Fallback locale       | Spanish                                     |
| Redirect URI          | `{API_PUBLIC_URL}/studio/v1/auth/callback`  |
| Sign-out redirect     | The trusted `STUDIO_WEB_URL`                |
| Client ID and API key | Studio-specific credentials                 |
| Session policy        | Studio-specific values below                |

Studio uses the following browser-session policy in every WorkOS environment:

| Session control        | Value      |
| ---------------------- | ---------- |
| Inactivity timeout     | 30 minutes |
| Maximum session length | 12 hours   |
| Access token duration  | 5 minutes  |

The inactivity timeout is enforced twice. WorkOS ends the hosted session when
refresh activity stops, while Studio unmounts protected content after 30
minutes without deliberate keyboard, pointer, or touch interaction. A neutral
guard is the only content mounted while the local session is being checked.
Background requests do not extend the browser guard.

The API receives these values through `WORKOS_CLIENT_ID_STUDIO`,
`WORKOS_API_KEY_STUDIO`, `WORKOS_ISSUER`, `API_PUBLIC_URL`, and
`STUDIO_WEB_URL`. The shared webhook additionally requires
`WORKOS_WEBHOOK_SECRET`. The browser receives only `NEXT_PUBLIC_API_URL`; no
WorkOS credential may be exposed through a public environment variable.

Studio and Space share the WorkOS user directory but not application sessions.
The API validates the token `client_id` against the requested surface and uses
only `sub` and `sid`. WorkOS organization, role, and permission claims never
authorize an Allfit operation.

For a Studio team-invitation decision, the authentication adapter additionally
maps the provider email only when WorkOS reports `emailVerified=true`. The API
normalizes it to lowercase, encrypts it inside the opaque local session, and
uses it only to compare against the invitation destination inside the decision
transaction. `GET /studio/v1/session` never exposes this email. An absent or
unverified provider email cannot decide an invitation.

The callback prioritizes a token already captured by `/invitations` before the
normal membership router. The token remains tab-scoped through sign-in, account
switching, and personal activation. Logging out to switch accounts must not
clear it; completing a decision or observing a terminal invitation must clear
it. The token is never forwarded to WorkOS.

## Sign-in screen

A browser without a Studio session enters through `/{lang}/sign-in`. Studio
draws every screen of the way in; the routes below are the only ones it calls.
Each is anonymous, answers `Cache-Control: no-store`, and refuses any `Origin`
other than Studio's exact one with `403` before the provider is called.

- **Sign in.** `POST /studio/v1/auth/sessions` takes email and password and
  answers `204` with the opaque `allfit_studio_session` cookie. A wrong
  password, an unknown address and an address not yet verified all answer the
  same `401`.
- **Create an account.** `POST /studio/v1/auth/registrations` creates the
  credential for the person typing her own address and password, and WorkOS
  emails a six-digit code. It answers `202` whether or not the address already
  had an account; an unverified address gets its code again. Only a weak
  password is reported precisely: at least 8 characters with a lower-case
  letter, an upper-case letter and a digit, as in Space.
- **Enter the code.** `POST /studio/v1/auth/registrations/verification` marks
  the address verified, signs in and answers `204` with the cookie. A wrong
  code, password or address answers one `401`. Attempts are limited.
- **Recover the password.** `POST /studio/v1/auth/password-resets` answers
  `202` whether or not the address exists; see below.
- **Google.** **Continuar con Google** opens
  `GET /studio/v1/auth/start?method=google`, which sends WorkOS
  `provider=GoogleOAuth` and skips the hosted screen. The button carries
  Google's official G from `@allfitone/react/third-party` and follows Google's
  branding guidelines.
- **Step-up.** `GET /studio/v1/auth/start?reauthenticate=true` keeps the hosted
  screen, because only there does WorkOS honour `max_age=0`.

Signing in, creating an account and recovering the password exist in Spanish and
English, under `/es` and `/en`, and each one carries a switch that opens the same
screen in the other language. The switch is absent while the person types the
emailed code and once a recovery link was requested: those steps live in memory,
and loading the other page would lose them. The workspace speaks only Spanish.

No route creates a person, an access account, an organization or a membership.
Studio never creates a credential for an invitee or for anyone other than the
person submitting the form.

## Safe logout recovery

Studio records a locally ended session with an optional closed reason of
`manual`, `inactivity`, or `unknown`. Records created before the reason was
introduced remain valid. This browser record is a safety boundary, not proof
that the server cookie was revoked.

When an unconfirmed ended record exists, Studio checks `GET /studio/v1/session`
without mounting protected children. A `401` confirms the close and exposes the
normal access landing. On a `200`, Studio finishes the close by itself: it posts
`reason=recovery` to `POST /studio/v1/auth/logout`, once per ended session, and
the person lands on the sign-in screen, which names the reason when it is known.
A visitor on a public page returns to that page.

A `503`, a network failure, or a close the API did not complete leaves the
record in place and opens the sign-in screen with a notice and a retry. No
protected child is mounted. **Continuar con Google** finishes the pending close
before it leaves for the provider; a password sign-in replaces the cookie.

The 30-minute inactivity close verifies the session first and then posts
`reason=inactivity`. It never waits for an animation frame, which a browser
withholds from a background tab, and it waits for the network when there is none.

The browser does not clear the ended record before the API deletes the cookie and
begins hosted logout. Signing in again is always explicit. Logout remains
idempotent when the cookie is absent or the local session was already revoked.
Manual logout, inactivity, account switching, recovery, cross-tab
synchronization, reload, and browser Back must preserve a tab-scoped pending
invitation token.

## Password recovery and webhook

Studio asks for recovery on its own screen through
`POST /studio/v1/auth/password-resets`, as Backoffice does. WorkOS sends the
recovery email and renders the page where the new password is set. The API
discards the reset URL and token, and the `202` is the same whether or not the
address is registered.

Create one environment-level WorkOS endpoint at
`{API_PUBLIC_URL}/webhooks/workos`, copy its signing secret to
`WORKOS_WEBHOOK_SECRET`, and subscribe only to `password_reset.succeeded`. The
endpoint is operational Identity infrastructure shared by Studio, Space and
Backoffice; it is not part of a client API contract.

The API verifies `WorkOS-Signature` over the untouched request body with a
five-minute tolerance. A verified password-reset event writes one idempotent
receipt and revokes every active local opaque session for the exact
`provider + issuer + subject` whose `created_at` is not later than the event.
A login created after the password change remains valid. Receipt and revocations
commit in the same PostgreSQL transaction; a database failure returns `503` so
WorkOS retries.

Never log the request body, signature, subject, email, provider reset ID or
event ID. The receipt stores no raw payload, email or subject.

## Sandbox release gate

Run this checklist against the WorkOS sandbox before promoting either AuthKit
configuration or Studio authentication changes:

1. On `/es/sign-up`, register a new address with a password, enter the
   six-digit code, and confirm Studio opens personal activation without asking
   for the password again.
2. Complete adult eligibility, identity, and both versioned legal acceptances;
   confirm no professional operation is available before completion.
3. Sign in with an existing address and password.
4. Sign in with an unknown address, with a known address and a wrong password,
   and with an address not yet verified. Register an address that already has an
   account. Request recovery for an unknown address. Each response must be
   indistinguishable from its counterpart; treat any difference as a release
   blocker.
5. Confirm a Space session does not authenticate `/studio/v1/session`.
6. Confirm logout revokes the local Studio session, clears its cookie, reaches
   hosted logout, and returns to the configured Studio URL.
7. Confirm Space remains authenticated after ending a Studio session.
8. Leave Studio without deliberate interaction for 30 minutes, once in front and
   once behind another tab. Confirm every Studio tab ends on the sign-in screen
   with the reason and the next request requires authentication. Repeat at the
   12-hour absolute limit.
9. After logout, reload and use browser Back. No previous workspace, account,
   membership, or onboarding content may become visible.
10. Simulate unavailable local session persistence. Confirm the opaque cookie is
    still deleted and Studio returns with the recoverable partial-close notice.
11. Create a local `ended` record with the `inactivity` reason while its cookie
    is still valid and open a workspace address. Confirm Studio posts
    `reason=recovery` without asking, the protected workspace is absent from the
    DOM, and the sign-in screen says **Tu sesión terminó por inactividad.**
12. Repeat with an already absent server session. A `401` must open the normal
    access landing without a blank or recovery screen.
13. Make session verification return `503` and then fail at the network layer.
    The sign-in screen must say the previous session could not be closed, no
    protected child may be mounted, and retry must work when the API becomes
    available.
14. Repeat manual logout, inactivity, recovery, and account switching with a
    pending team invitation. Confirm its tab-scoped token survives every flow
    and is never copied to local storage, a URL, or a log.
15. With zero active memberships, choose **Wait for an invitation** and confirm
   that no organization, membership, or professional profile is created.
16. Add one active membership externally and use **Check again**; Studio must
    enter that workspace. Repeat with multiple memberships and confirm the
    organization selector appears.
17. Open two independent Studio sessions, request password recovery from
    Studio's recovery screen, and complete the change on the WorkOS page. The next request from both prior sessions
    must return `401`.
18. Sign in again after the password change and confirm that this newer session
    remains valid. Replay the same webhook delivery and confirm no additional
    revocation or receipt is created.
19. Open a Studio team invitation in a fresh tab and confirm the fragment is
    removed before rendering. Complete AuthKit sign-in and verify the callback
    returns to the invitation rather than the normal workspace router.
20. Try the invitation with an unverified email and with a different verified
    account. Neither may decide it or reveal the destination. Sign out, use the
    invited verified account, and confirm the tab-scoped token survives.
21. Repeat with an account that has no active person. Complete personal
    activation, confirm activation did not accept the invitation, then accept
    it explicitly and verify the token is cleared.
22. On `/es/sign-in`, choose **Continuar con Google** and confirm Google opens
    directly and the callback returns to Studio. Post each of the four routes
    from another origin and confirm `403` with no provider call.

Do not record test addresses, names, tokens, session identifiers, or provider
responses in screenshots, logs, or release evidence.

## Operational counters

The API emits structured, log-derived counters with closed dimensions:

| Counter                          | Dimensions                         |
| -------------------------------- | ---------------------------------- |
| `studio.auth.callback`           | `outcome`; closed failure `reason` |
| `studio.auth.logout`             | `trigger` (`manual`, `inactivity`, or `recovery`); closed `outcome` |
| `studio.registration.incomplete` | None                               |
| `studio.membership.destination`  | `zero`, `one`, or `multiple`       |
| `identity.password_reset.webhook` | `processed`, `replayed`, `account-absent`, `ignored`, `invalid`, or `failed` |

These events contain no account, person, organization, contact, token, or
provider detail. Alerting and aggregation belong to the runtime log platform;
application code must not add identifying dimensions.

Alert on every `studio.auth.logout` event with `outcome=partial`. The browser is
already safe because its opaque cookie and rendered content are cleared, but a
partial result means the local revocation or hosted redirect could not be fully
confirmed and requires operational review. There is no automatic retry worker
in this delivery. Route `trigger=recovery,outcome=partial` to an explicit alert
and review the frequency of `trigger=recovery` after deployment.

Alert on sustained `identity.password_reset.webhook` outcomes of `invalid` and
on every `failed` delivery. A `failed` response intentionally remains retryable;
there is no Allfit worker for webhook redelivery.

## Rollout and rollback

Deploy in this order: apply the forward-only database migration; create the
WorkOS endpoint and obtain its signing secret; configure
`WORKOS_WEBHOOK_SECRET`; deploy the API; enable only
`password_reset.succeeded`; then execute the sandbox release gate. To roll back,
disable the WorkOS endpoint first. The receipt migration remains in place and is
not reversed.

Safe logout recovery itself requires no migration, dependency, feature flag, or
environment variable. Deploy its API contract and handler before Studio so the
browser can send `reason=recovery` as soon as the recovery screen is available.

## Deferred boundaries

- Waiting for an invitation does not accept or claim an invitation token.
- `identity.onboarding_attempts.invitation_token_hash` remains reserved for the
  complete invitation slice.
- Consultable legal pages remain explicit product debt. Studio continues to
  require and store both versioned acceptances without making them implicit.
