# Pave Protocol Specification

**Version:** 0.1 — Draft  
**Status:** Open for comment

> An open standard for self-custodial Bitcoin wallets to request fiat-denominated Lightning invoices from local payment rail services, without any identity exchange or regulatory obligations on the wallet side.

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Terminology](#2-terminology)
3. [Protocol Overview](#3-protocol-overview)
4. [Base URL and Versioning](#4-base-url-and-versioning)
5. [Endpoints](#5-endpoints)
   - 5.1 [Discovery](#51-discovery)
   - 5.2 [Quote](#52-quote)
   - 5.3 [Payment Status](#53-payment-status)
   - 5.4 [Webhook Callback](#54-webhook-callback-optional)
6. [Destination Types](#6-destination-types)
7. [Error Handling](#7-error-handling)
8. [Hold Invoices](#8-hold-invoices-recommended)
9. [Security Considerations](#9-security-considerations)
10. [Conformance](#10-conformance)
11. [Extensibility](#11-extensibility)
12. [Full Example Flow](#12-full-example-flow)
13. [Status and Contributing](#13-status-and-contributing)
- [Appendix A — Quick Reference](#appendix-a--quick-reference)
- [Appendix B — Destination Type Summary](#appendix-b--destination-type-summary)

---

## 1. Introduction

Pave is a lightweight open protocol that allows a Bitcoin wallet to pay a fiat-denominated destination — a mobile money number, a bank account, a bill reference — by requesting a Lightning invoice from a third-party service that operates the local payment rails.

The wallet never touches fiat. It never holds a balance in local currency, never has a relationship with mobile money operators or banks, and never transmits money on anyone's behalf. It simply pays a Lightning invoice, exactly as it would for any other Lightning payment. The service provider handles everything beyond the invoice: FX conversion, fiat disbursement, and compliance with local regulations.

Pave defines the HTTP interface between the wallet (client) and the service (server). It is intentionally minimal: four endpoints, simple JSON, no authentication required on the wallet side, no identity fields.

### 1.1 Design Goals

- No server required on the wallet side — the wallet is a pure HTTP client
- No identity or KYC fields in any request or response
- Works with any Lightning-compatible wallet, including Ark-based wallets
- Services are self-describing — a wallet learns what a service supports by fetching one endpoint
- Any service, anywhere in the world, can implement the spec
- Composable — multiple services can be configured in one wallet

### 1.2 What Pave Is Not

- Pave is not a remittance protocol between two wallets
- Pave is not a compliance framework — compliance is the service's responsibility
- Pave is not a currency exchange — the wallet always pays in sats
- Pave is not affiliated with any specific wallet, service, or geography

---

## 2. Terminology

| Term | Definition |
|------|-----------|
| **Wallet** | A self-custodial Bitcoin application acting as the Pave client. Holds bitcoin, pays Lightning invoices. |
| **Service** | A Pave server. Operates local payment rails, holds fiat float, and disburses to fiat destinations in exchange for Lightning payments. |
| **Destination** | The fiat endpoint a user wants to pay: a mobile money number, bank account, bill reference, etc. |
| **Quote** | A Lightning invoice issued by a service for a specific fiat amount and destination, with a locked exchange rate. |
| **Rail** | A local payment mechanism. Examples: M-Pesa, bank transfer, Wave, Orange Money, UPI. |
| **VTXO** | Virtual Transaction Output — the unit of account in the Ark protocol. Functionally equivalent to a Lightning balance for the purposes of this spec. |

---

## 3. Protocol Overview

A Pave interaction consists of four steps:

1. **Discovery** — The wallet fetches the service's info document to learn what destinations, currencies, and rails it supports.
2. **Quote** — The wallet submits a fiat amount, currency, destination type, and destination. The service validates the destination and returns a Lightning invoice with a locked rate.
3. **Payment** — The wallet pays the Lightning invoice. This step is handled entirely by the wallet's Lightning or Ark implementation and is outside the scope of this spec.
4. **Status** — The wallet polls the service for fiat delivery confirmation, or receives a webhook callback if configured.

> **IMPORTANT:** The wallet's regulatory position: at no point does the wallet hold, convert, or transmit fiat. It pays a Lightning invoice denominated in satoshis. The service is solely responsible for fiat disbursement and any associated compliance obligations.

---

## 4. Base URL and Versioning

A service exposes Pave at any HTTPS base URL of its choosing. The well-known discovery path is:

```
GET /.well-known/pave.json
```

All other endpoints are rooted at a versioned path under the service's base URL:

```
https://example.com/pave/v1/
```

The base URL is returned in the discovery response (see Section 5), so the well-known path is the only URL a wallet needs to know in advance.

> **NOTE:** HTTPS is required for all endpoints. Plain HTTP must be rejected by compliant wallets.

---

## 5. Endpoints

### 5.1 Discovery

```
GET /.well-known/pave.json
```

Returns a description of the service: what it supports, where its API lives, and operational limits. The wallet fetches this once on setup and may cache it according to the `Cache-Control` header.

#### 5.1.1 Response Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | required | Human-readable service name, e.g. `"Tando"` |
| `version` | string | required | Pave protocol version supported, e.g. `"0.1"` |
| `api_base` | string | required | Base URL for versioned API endpoints, e.g. `"https://tando.me/pave/v1"` |
| `description` | string | optional | Short description of the service shown to the user |
| `website` | string | optional | Service homepage URL |
| `supported_currencies` | array | required | ISO 4217 currency codes this service can disburse, e.g. `["KES", "NGN"]` |
| `supported_destination_types` | array | required | Destination type identifiers supported (see Section 6) |
| `min_fiat` | object | optional | Minimum transaction per currency, e.g. `{"KES": 10}` |
| `max_fiat` | object | optional | Maximum transaction per currency, e.g. `{"KES": 150000}` |
| `fee_model` | string | optional | `"zero"`, `"percentage"`, or `"fixed"`. Informational only. |
| `hold_invoices` | boolean | optional | `true` if service supports hold invoices (Section 8) |
| `webhook_supported` | boolean | optional | `true` if service can push payment status updates |

#### 5.1.2 Example Response

```json
{
  "name": "Tando",
  "version": "0.1",
  "api_base": "https://tando.me/pave/v1",
  "description": "Spend bitcoin anywhere M-Pesa is accepted in Kenya",
  "website": "https://tando.me",
  "supported_currencies": ["KES"],
  "supported_destination_types": ["mpesa_phone", "mpesa_till", "mpesa_paybill"],
  "min_fiat": { "KES": 10 },
  "max_fiat": { "KES": 150000 },
  "fee_model": "zero",
  "hold_invoices": true,
  "webhook_supported": false
}
```

---

### 5.2 Quote

```
POST /pave/v1/quote
```

Requests a Lightning invoice for a specific fiat payment. The service validates the destination before issuing the invoice. If validation fails, an error is returned before any invoice is created, ensuring the wallet pays nothing for an invalid destination.

#### 5.2.1 Request Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `fiat_amount` | number | required | Amount in the specified fiat currency, as a decimal. E.g. `1200.00` |
| `currency` | string | required | ISO 4217 currency code. Must be in the service's `supported_currencies`. |
| `destination_type` | string | required | Destination type identifier (see Section 6). Must be in `supported_destination_types`. |
| `destination` | string | required | The destination value. Format depends on `destination_type` (see Section 6). |
| `webhook_url` | string | optional | URL the service should POST a status update to on fiat delivery. Only used if service supports webhooks. |

#### 5.2.2 Success Response Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `payment_id` | string | required | Unique identifier for this payment, used to query status. |
| `invoice` | string | required | BOLT11 Lightning invoice string. |
| `sats_amount` | integer | required | Invoice amount in satoshis. |
| `rate` | number | required | Exchange rate applied: fiat units per BTC. Informational. |
| `rate_display` | string | required | Human-readable rate, e.g. `"1 BTC = 12,450,000 KES"`. |
| `fee_display` | string | required | Human-readable fee, e.g. `"0 KES"` or `"free"`. |
| `expires_at` | string | required | ISO 8601 timestamp. Invoice and rate are valid until this time. |
| `destination_display` | string | optional | Sanitised, human-readable destination for confirmation UI, e.g. `"0712 *** 678"`. |

#### 5.2.3 Example Request

```http
POST /pave/v1/quote
Content-Type: application/json

{
  "fiat_amount": 1200,
  "currency": "KES",
  "destination_type": "mpesa_phone",
  "destination": "254712345678"
}
```

#### 5.2.4 Example Response

```json
{
  "payment_id": "pmt_01HXYZ123",
  "invoice": "lnbc14200n1p...",
  "sats_amount": 14200,
  "rate": 12450000,
  "rate_display": "1 BTC = 12,450,000 KES",
  "fee_display": "free",
  "expires_at": "2025-11-01T14:32:00Z",
  "destination_display": "0712 *** 678"
}
```

> **NOTE:** The wallet must display `expires_at` to the user and not pay an expired invoice. If the quote expires before payment, the wallet should fetch a new quote.

---

### 5.3 Payment Status

```
GET /pave/v1/payment/{payment_id}
```

Returns the current status of a payment. The wallet should poll this endpoint after paying the Lightning invoice to confirm fiat delivery. Wallets should not poll more frequently than once every 2 seconds.

#### 5.3.1 Response Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `payment_id` | string | required | Echo of the payment identifier. |
| `lightning_status` | string | required | `"pending"`, `"settled"`, or `"expired"`. Whether the Lightning invoice has been paid. |
| `fiat_status` | string | required | `"pending"`, `"delivered"`, or `"failed"`. Whether fiat has been disbursed. |
| `updated_at` | string | required | ISO 8601 timestamp of the last status change. |
| `failure_reason` | string | optional | Human-readable explanation if `fiat_status` is `"failed"`. E.g. `"Invalid M-Pesa number"`. |

#### 5.3.2 Status State Machine

| `lightning_status` | `fiat_status` | Meaning |
|--------------------|---------------|---------|
| `pending` | `pending` | Invoice not yet paid. Wallet is still within expiry window. |
| `settled` | `pending` | Invoice paid. Fiat disbursement in progress. |
| `settled` | `delivered` | Fiat successfully delivered to destination. |
| `settled` | `failed` | Invoice paid but fiat delivery failed. See `failure_reason`. |
| `expired` | `pending` | Invoice expired unpaid. Payment did not proceed. |

> **IMPORTANT:** If `fiat_status` is `"failed"` and the Lightning invoice was already paid, the service is responsible for refunding the sats to the payer. Refund behaviour is outside the scope of this version of the spec but services SHOULD document their refund policy in their discovery response or website.

---

### 5.4 Webhook Callback (Optional)

If the wallet supplied a `webhook_url` in the quote request and the service supports webhooks, the service SHOULD POST the payment status to that URL when `fiat_status` changes to `"delivered"` or `"failed"`.

The webhook body is the same schema as the payment status response (Section 5.3.1). The wallet should verify the `payment_id` matches a known payment before acting on a webhook.

> **NOTE:** Webhooks are convenience notifications only. Wallets must not rely solely on webhooks and should always be able to fall back to polling.

---

## 6. Destination Types

The `destination_type` field identifies the payment rail and destination format. This spec defines a set of standard types. Services may define additional types using a reverse-domain prefix, e.g. `com.example.custom_rail`.

### 6.1 Standard Destination Types

| Type | `destination` Format | Description |
|------|----------------------|-------------|
| `mpesa_phone` | E.164 phone number | M-Pesa send money to a phone number |
| `mpesa_till` | Till number string | M-Pesa Lipa na M-Pesa Buy Goods till number |
| `mpesa_paybill` | `"paybill/account"` string | M-Pesa Paybill with account reference |
| `bank_transfer` | JSON object (see 6.2) | Bank account transfer in any country |
| `wave_phone` | E.164 phone number | Wave mobile money (Senegal, Francophone Africa) |
| `orange_money_phone` | E.164 phone number | Orange Money mobile wallet |
| `airtel_money_phone` | E.164 phone number | Airtel Money mobile wallet |
| `upi_id` | UPI VPA string | Unified Payments Interface (India) |
| `promptpay_id` | Thai national ID or phone | PromptPay (Thailand) |
| `pix_key` | PIX key string | PIX instant payment (Brazil) |
| `phone_topup` | E.164 phone number | Mobile airtime top-up |
| `bill_reference` | JSON object (see 6.3) | Utility or bill payment by reference |

### 6.2 `bank_transfer` Destination Object

When `destination_type` is `bank_transfer`, the `destination` field is a JSON-encoded string with the following structure:

```json
{
  "account_number": "0123456789",
  "bank_code": "044",
  "account_name": "Jane Doe",
  "country": "NG"
}
```

`bank_code` carries the sort code, BIC, routing number, or equivalent identifier — the format varies by country. `account_name` is optional but recommended for verification. `country` is an ISO 3166-1 alpha-2 code.

### 6.3 `bill_reference` Destination Object

```json
{
  "biller_code": "KPLC",
  "reference": "12345678901"
}
```

### 6.4 Destination Validation

Services MUST validate the destination before issuing an invoice. A wallet must never be charged for an undeliverable payment. Specifically:

- Phone number formats should be validated against E.164 and the target country
- Bank account numbers should be validated for format (not necessarily balance)
- Biller codes should be checked against the service's known biller list
- If validation fails, return a `422` error before issuing any invoice (see Section 7)

---

## 7. Error Handling

All errors return a standard JSON body alongside an appropriate HTTP status code:

```json
{
  "error": "invalid_destination",
  "message": "The M-Pesa number 254799999999 is not registered."
}
```

### 7.1 Standard Error Codes

| HTTP Status | Error Code | Meaning |
|-------------|------------|---------|
| `400` | `bad_request` | Malformed request body or missing required fields |
| `404` | `payment_not_found` | The `payment_id` does not exist |
| `422` | `invalid_destination` | Destination failed validation — invoice not issued, no sats at risk |
| `422` | `unsupported_currency` | Requested currency not in `supported_currencies` |
| `422` | `unsupported_destination_type` | Requested `destination_type` not in `supported_destination_types` |
| `422` | `amount_too_low` | `fiat_amount` is below the service minimum |
| `422` | `amount_too_high` | `fiat_amount` is above the service maximum |
| `429` | `rate_limited` | Too many requests — wallet should back off |
| `503` | `service_unavailable` | Service temporarily unable to disburse. Wallet should try again later. |

---

## 8. Hold Invoices (Recommended)

A hold invoice (also called a HODL invoice) allows the service to delay final settlement of the Lightning payment until fiat delivery is confirmed. This reduces the trust the wallet must place in the service.

When `hold_invoices` is `true` in the discovery response, the flow is:

1. Wallet fetches a quote and receives a hold invoice (a BOLT11 invoice with a known payment hash but withheld preimage).
2. Wallet pays the invoice. The HTLC is established but funds are not yet released.
3. Service disburses fiat to the destination.
4. On confirmed fiat delivery, service releases the preimage, completing the Lightning payment.
5. If fiat delivery fails within the HTLC timeout window, the hold expires and sats are automatically returned to the wallet.

> **NOTE:** Hold invoices do not eliminate trust entirely — they assume the service does not collude with the fiat recipient to claim delivery without disbursing. However, they do ensure that a service outage or technical failure results in automatic refund. Services implementing hold invoices SHOULD set the HTLC expiry to at least 60 seconds to allow for fiat rail latency.

The wallet cannot distinguish a hold invoice from a standard invoice at the BOLT11 level. The service indicates support via `hold_invoices` in discovery. Wallets that support hold invoice flows should prefer services that offer them.

---

## 9. Security Considerations

### 9.1 HTTPS

All Pave endpoints must be served over HTTPS. Wallets must reject any service URL using plain HTTP. This protects the destination value (e.g. a phone number) in transit.

### 9.2 Service Verification

A user manually configures a service URL, or the wallet ships a curated list of known services. In either case, the wallet must display the service name and website from the discovery response before the user completes any payment, so they can verify they are using an intended service.

Future versions of this spec may define a signed registry of known Pave services using DNS-based verification, analogous to the Lightning Address well-known mechanism.

### 9.3 Destination Privacy

Destination values (phone numbers, account numbers) are sent to the service in quote requests. Wallets should not log these values persistently and should not include them in telemetry or crash reports.

### 9.4 No Wallet Authentication

Pave does not define any authentication mechanism for the wallet. Services may implement their own rate limiting (HTTP 429) and abuse controls, but may not require wallets to identify themselves. Requiring identification would impose regulatory obligations on the wallet.

---

## 10. Conformance

### 10.1 Conforming Service

A conforming Pave service MUST:

- Expose a discovery document at `/.well-known/pave.json`
- Implement `POST /pave/v1/quote` and `GET /pave/v1/payment/{id}`
- Validate destinations before issuing invoices
- Return standard error codes as defined in Section 7
- Serve all endpoints over HTTPS
- Lock the exchange rate for the duration of the invoice validity window

A conforming Pave service SHOULD:

- Support hold invoices
- Respond to status polls within 2 seconds
- Document its refund policy for failed fiat deliveries

### 10.2 Conforming Wallet

A conforming Pave wallet MUST:

- Fetch the discovery document before making any payment to a new service
- Display the service name and expiry time to the user before payment
- Not pay an expired invoice
- Poll payment status after paying an invoice
- Reject service URLs using plain HTTP

A conforming Pave wallet SHOULD:

- Prefer services that support hold invoices
- Display both sats and fiat amounts on the confirmation screen
- Surface `failure_reason` to the user if `fiat_status` is `"failed"`

---

## 11. Extensibility

Pave is designed to be extended without breaking existing implementations.

- New destination types may be added to this spec in future versions
- Services may define custom destination types using reverse-domain prefixes (e.g. `com.example.voucher`)
- Additional fields may be added to any response object; wallets must ignore unknown fields
- New endpoints may be added under `/pave/v2/` without affecting v1 implementations

> **NOTE:** Wallets should always check `supported_destination_types` in the discovery response before sending a quote request. Never assume a service supports a particular type.

---

## 12. Full Example Flow

The following illustrates a complete payment of 1,200 KES to an M-Pesa number from a Pave-enabled Ark wallet.

### Step 1 — User adds a service

```http
GET https://tando.me/.well-known/pave.json

Response:
{
  "name": "Tando",
  "version": "0.1",
  "api_base": "https://tando.me/pave/v1",
  "supported_currencies": ["KES"],
  "supported_destination_types": ["mpesa_phone", "mpesa_till"],
  "hold_invoices": true
}
```

### Step 2 — User initiates payment

```http
POST https://tando.me/pave/v1/quote
{
  "fiat_amount": 1200,
  "currency": "KES",
  "destination_type": "mpesa_phone",
  "destination": "254712345678"
}

Response:
{
  "payment_id": "pmt_01HXYZ123",
  "invoice": "lnbc14200n1p...",
  "sats_amount": 14200,
  "rate_display": "1 BTC = 12,450,000 KES",
  "fee_display": "free",
  "expires_at": "2025-11-01T14:32:00Z",
  "destination_display": "0712 *** 678"
}
```

### Step 3 — Wallet displays confirmation screen

```
Pay 1,200 KES
To:  0712 *** 678
Via: Tando
     14,200 sats · rate 1 BTC = 12,450,000 KES · free
     Expires in 28 seconds

[Confirm]
```

### Step 4 — Wallet pays the hold invoice

Wallet pays `lnbc14200n1p...` from its Ark balance. HTLC established, sats not yet released.

### Step 5 — Wallet polls for status

```http
GET https://tando.me/pave/v1/payment/pmt_01HXYZ123

// t+1s
{ "lightning_status": "settled", "fiat_status": "pending", ... }

// t+4s
{ "lightning_status": "settled", "fiat_status": "delivered", ... }
```

### Step 6 — Tando releases preimage, payment complete

On `fiat_status = "delivered"`, Tando releases the Lightning preimage. The wallet receives cryptographic proof of payment. UI shows: ✓ Delivered.

---

## 13. Status and Contributing

Pave v0.1 is an initial draft open for comment. The spec is published under the MIT License. Anyone may implement it without permission or royalty.

To propose changes or new destination types, open an issue or pull request at the spec repository. Discussion of the spec is welcome in the Bitcoin developer community.

> **DRAFT:** This is a v0.1 draft. Field names, endpoint paths, and error codes may change before v1.0. Implementers should track the spec repository for updates.

---

## Appendix A — Quick Reference

```
// Discovery
GET  /.well-known/pave.json

// Quote (request Lightning invoice for fiat payment)
POST /pave/v1/quote
     { fiat_amount, currency, destination_type, destination, webhook_url? }
  -> { payment_id, invoice, sats_amount, rate, rate_display,
       fee_display, expires_at, destination_display? }

// Payment status
GET  /pave/v1/payment/{payment_id}
  -> { payment_id, lightning_status, fiat_status, updated_at, failure_reason? }

// Webhook (optional, POST'd by service to wallet-supplied URL)
     Same body as payment status response
```

---

## Appendix B — Destination Type Summary

```
mpesa_phone          E.164 phone (e.g. 254712345678)
mpesa_till           Till number string
mpesa_paybill        "paybill/account" string
bank_transfer        JSON: { account_number, bank_code, account_name?, country }
wave_phone           E.164 phone
orange_money_phone   E.164 phone
airtel_money_phone   E.164 phone
upi_id               UPI VPA (e.g. alice@oksbi)
promptpay_id         Thai national ID or E.164 phone
pix_key              PIX key (CPF, phone, email, or random key)
phone_topup          E.164 phone
bill_reference       JSON: { biller_code, reference }
```

---

*Pave Protocol Specification v0.1 — MIT License*
