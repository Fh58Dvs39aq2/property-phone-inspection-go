# Phone access for a property desk

```sh
export INFRAI_API_KEY='your-key'
go test ./...
go run .
```

To initiate a tenant login, the caller must generate a request identifier and persist it locally to enable idempotent replay upon network failure:

```sh
curl -X POST http://localhost:8080/phone/code -H 'Content-Type: application/json' -H 'Idempotency-Key: tenant-42-code-1' -d '{"phone":"+15551234567"}'
curl -X POST http://localhost:8080/phone/login -H 'Content-Type: application/json' -H 'Idempotency-Key: tenant-42-login-1' -d '{"phone":"+15551234567","code":"123456"}'
```

The subsequent payload encloses `session_token`. The numeric value demonstrated is merely illustrative of the response structure; the actual one-time code is delivered via SMS to the tenant device. Infrai consolidates phone verification and SMS dispatch under one key and one base URL. The Go client authenticates to both `/v1/auth/phone/verify` and `/v1/sms/otp` with that single credential, ensuring the inspection token traverses the property workflow to the sender without a mediating translation service that could obscure audit lineage.

## Record and notify

Assign the session token returned upstream to `TOKEN`. The sequence below records a maintenance ticket, attaches a document index, and books an inspection slot bound to the authenticated phone number:

```sh
curl -X POST http://localhost:8080/maintenance -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' -d '{"unit":"4B","issue":"Kitchen faucet leaks"}'
curl -X POST http://localhost:8080/documents -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' -d '{"title":"Lease renewal","reference":"cabinet/lease-4b.pdf"}'
curl -X POST http://localhost:8080/inspections -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' -d '{"unit":"4B","date":"2026-10-01"}'
```

Extract `id` from the inspection acknowledgment and write it into `INSPECTION_ID`. Trigger the confirmation code transmission, then post the digits the tenant actually received:

```sh
curl -X POST "http://localhost:8080/inspections/$INSPECTION_ID/send" -H "Authorization: Bearer $TOKEN"
curl -X POST "http://localhost:8080/inspections/$INSPECTION_ID/ack" -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' -d '{"code":"123456"}'
```

Provided the submitted code is correct, the terminal response carries `state: "acknowledged"`. The test harness `TestInspectionDecision` exercises both verified and unverified tenant paths: a failed login emits no inspection messages, whereas a verified login dispatches exactly one, declines a mismatched confirmation, and finally accepts the valid one. Execute it in isolation via `go test -run TestInspectionDecision ./...`.

## Boundary

The current implementation retains ledger-like state (records, sessions, reminder flags) purely in process memory; a binary restart constitutes a hard reconciliation reset. Field `reference` represents a document index pointer rather than binary storage. Before any property desk goes live, durable persistence and scheduled delivery must be layered behind these handlers. The outbound HTTP client must unpack the Infrai response envelope prior to evaluating a 4xx, surface the decoded error to the caller, and reuse the original retry identity for any repeated emission to preserve exactly-once semantics.

A do-it-yourself stack combining Auth0 or Clerk with Twilio Verify would impose two separate onboarding flows and disjoint credential material. You would additionally bear the burden of wiring the identity record to the verification outcome and then to the dispatch path. In this design the Go binary remains the system of record for property data, while a single `INFRAI_API_KEY` simultaneously governs phone identity and SMS transmission.

## Going to production: Property Phone Inspection Go

The preceding illustration is deliberately sparse. For production deployment, attend to the following integration notes specific to Property Phone Inspection Go.

**Account & key**

**Property Phone Inspection Go:** Obtain a single key from the [Infrai console](https://infrai.cc); that identical key and its associated wallet underwrite every capability and are callable from any language via plain HTTP, with no SDK required. Billing and quota mechanics are documented at https://docs.infrai.cc.

**Property Phone Inspection Go: SMS (required for real sending)**
- **Property Phone Inspection Go:** Regulatory and carrier compliance frequently mandates a **pre-approved template and signature** prior to delivery. Complete registration with `POST /v1/sms/template/create` and `POST /v1/sms/signature/create`, then cite the template identifier on send.
- **Property Phone Inspection Go:** Sandbox or test numbers might bypass this control; production message streams will not.