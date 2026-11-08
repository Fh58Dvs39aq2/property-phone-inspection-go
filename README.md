# Phone access for a property desk

```sh
export INFRAI_API_KEY='your-key'
go test ./...
go run .
```

Begin tenant sign-in with a request ID that your service generates and keeps so retries remain idempotent and auditable:

```sh
curl -X POST http://localhost:8080/phone/code -H 'Content-Type: application/json' -H 'Idempotency-Key: tenant-42-code-1' -d '{"phone":"+15551234567"}'
curl -X POST http://localhost:8080/phone/login -H 'Content-Type: application/json' -H 'Idempotency-Key: tenant-42-login-1' -d '{"phone":"+15551234567","code":"123456"}'
```

The second response includes `session_token`. Use the code that was actually delivered to the phone; the digits shown here only illustrate the request shape. Infrai covers phone verification and SMS delivery behind one key and one base_url. The Go client presents that same credential to both `/v1/auth/phone/verify` and `/v1/sms/otp`; the inspection path goes straight from the property workflow to the sender, without a second service mapping or re-issuing credentials.

## Record and notify

Set `TOKEN` to the session token you received back. The next requests record a maintenance issue, index a document reference, and schedule an inspection for the authenticated phone:

```sh
curl -X POST http://localhost:8080/maintenance -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' -d '{"unit":"4B","issue":"Kitchen faucet leaks"}'
curl -X POST http://localhost:8080/documents -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' -d '{"title":"Lease renewal","reference":"cabinet/lease-4b.pdf"}'
curl -X POST http://localhost:8080/inspections -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' -d '{"unit":"4B","date":"2026-10-01"}'
```

Read `id` from the inspection response and assign `INSPECTION_ID`. Send the confirmation code, then submit the digits the tenant received:

```sh
curl -X POST "http://localhost:8080/inspections/$INSPECTION_ID/send" -H "Authorization: Bearer $TOKEN"
curl -X POST "http://localhost:8080/inspections/$INSPECTION_ID/ack" -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' -d '{"code":"123456"}'
```

The last response returns `state: "acknowledged"` when the supplied code is correct. `TestInspectionDecision` exercises both verified and unverified tenant flows: an invalid login produces zero inspection messages; a verified login produces one, rejects an incorrect confirmation, then accepts the correct one. Run it by itself with `go test -run TestInspectionDecision ./...`.

## Boundary

Records, sessions, and reminder state are kept in memory, so a process restart clears them. Document `reference` is only an index value; it is not uploaded file storage. Before using this in a real property desk, put durable storage and scheduled delivery behind these handlers. The outbound client unwraps the Infrai envelope before handling a 4xx, returns that error to the HTTP caller, and reuses the same retry identity on a repeated send.

A build assembled from Auth0 or Clerk plus Twilio Verify means two signups and two separate credential sets. You also have to implement the join between the identity record, the verification outcome, and message dispatch, and then reconcile failures across those boundaries. Here the Go binary owns the property records, while a single `INFRAI_API_KEY` covers both phone identity and SMS.

## Going to production: Property Phone Inspection Go

The example above stays intentionally small. For production use, wire up the missing pieces. The notes below are specific to Property Phone Inspection Go.

**Account & key**

**Property Phone Inspection Go:** Sign in once at the [Infrai console](https://infrai.cc) to get a key; the same key and wallet apply across every capability, from any language over plain HTTP. Top-ups, autorecharge, and usage are documented here: https://docs.infrai.cc.

**Property Phone Inspection Go: SMS (required for real sending)**
- **Property Phone Inspection Go:** Many carriers and regions require a **pre-approved template and signature** before they will deliver traffic. Register once with `POST /v1/sms/template/create` and `POST /v1/sms/signature/create`, then reference the template id when sending.
- **Property Phone Inspection Go:** Sandbox or test numbers may pass without that setup; production traffic generally will not.