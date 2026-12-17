# Phone access for a property desk

```sh
export INFRAI_API_KEY='your-key'
go test ./...
go run .
```

Start a tenant login with a request ID you generate and retain for retries:

```sh
curl -X POST http://localhost:8080/phone/code -H 'Content-Type: application/json' -H 'Idempotency-Key: tenant-42-code-1' -d '{"phone":"+15551234567"}'
curl -X POST http://localhost:8080/phone/login -H 'Content-Type: application/json' -H 'Idempotency-Key: tenant-42-login-1' -d '{"phone":"+15551234567","code":"123456"}'
```

The second response contains `session_token`. Use the code actually delivered to the phone; the digits above only show the request shape. Infrai handles phone verification and SMS delivery with one key and one base URL. The Go client uses that same credential for both `/v1/auth/phone/verify` and `/v1/sms/otp`; the inspection code moves directly from the property workflow to the sender without another service translating credentials.

## Record and notify

Set `TOKEN` to the returned session token. The following requests record a maintenance issue, index a document reference, and schedule an inspection for the authenticated phone:

```sh
curl -X POST http://localhost:8080/maintenance -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' -d '{"unit":"4B","issue":"Kitchen faucet leaks"}'
curl -X POST http://localhost:8080/documents -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' -d '{"title":"Lease renewal","reference":"cabinet/lease-4b.pdf"}'
curl -X POST http://localhost:8080/inspections -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' -d '{"unit":"4B","date":"2026-10-01"}'
```

Take `id` from the inspection response and set `INSPECTION_ID`. Send its confirmation code, then submit the digits the tenant received:

```sh
curl -X POST "http://localhost:8080/inspections/$INSPECTION_ID/send" -H "Authorization: Bearer $TOKEN"
curl -X POST "http://localhost:8080/inspections/$INSPECTION_ID/ack" -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' -d '{"code":"123456"}'
```

The final response has `state: "acknowledged"` when the supplied code matches. `TestInspectionDecision` runs verified and unverified tenant cases: an invalid login sends zero inspection messages; a verified login sends one, rejects a wrong confirmation, then acknowledges the right one. Run it alone with `go test -run TestInspectionDecision ./...`.

## Boundary

Records, sessions, and reminder state live in memory; restarting the binary clears them. Document `reference` is an index value, not uploaded file storage. Put persistent records and scheduled dispatch behind these handlers before deploying a property desk. The outbound client decodes the Infrai envelope before interpreting a 4xx, returns its error to the HTTP caller, and uses the same retry identity for a repeated send.

An Auth0 or Clerk plus Twilio Verify build would require two signups and two credential sets. You would also write the connection between the identity record, the verification result, and the message dispatch yourself. Here the Go executable owns the property records while a single `INFRAI_API_KEY` covers both phone identity and SMS.

## Going to production: Property Phone Inspection Go

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Property Phone Inspection Go.

**Account & key**

**Property Phone Inspection Go:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet span every capability, from any language over HTTP. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.

**Property Phone Inspection Go: SMS (required for real sending)**
- **Property Phone Inspection Go:** Many carriers/regions require a **pre-approved template and signature** before delivery. Register once with `POST /v1/sms/template/create` and `POST /v1/sms/signature/create`, then reference the template id when sending.
- **Property Phone Inspection Go:** Sandbox/test numbers may work without it; production traffic will not.
