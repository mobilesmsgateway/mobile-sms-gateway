# Android SMS Gateway API | Send SMS, Check Status and Wallet Balance

[README](../README.md) · [हिंदी](API.hi.md) · [OpenAPI 3.1](openapi.json) · [Live API docs](https://mobilesmsgateway.com/api-docs)

Send business SMS through an authorized Android device and its SIM. This guide covers all four public developer API operations.

`https://mobilesmsgateway.com/api/v1`

## SMS REST API endpoints at a glance

Mobile SMS Gateway is an Android/SIM-based outgoing SMS gateway. Applications send HTTPS JSON requests to create SMS records. An eligible connected phone handles dispatch, and the API exposes the resulting message status.

| Method | Endpoint | Required scope |
| --- | --- | --- |
| POST | `/integration/sms/send` | `sms:send` |
| GET | `/integration/sms` | `sms:read` |
| GET | `/integration/wallet/balance` | `wallet:read` |
| GET | `/health` | Public |

For developers, use the [language-specific examples](API-examples.md) for PHP, Laravel, Node.js, Python, Java and C#. The [OpenAPI specification](openapi.json) describes authentication, request fields, status codes and response schemas in machine-readable form.

## How to obtain an API key and send your first SMS

1. [Register and verify your account](https://mobilesmsgateway.com/docs/account-registration).
2. [Connect an Android phone](https://mobilesmsgateway.com/docs/connect-device), grant SMS and Phone permissions and start the gateway.
3. In the customer panel open [API Integration](https://mobilesmsgateway.com/customer/api) and create scoped credentials. An active plan must permit API sending.
4. Set the API key, secret and test recipient in server-side environment variables. Send one SMS to a number you control.
5. Save the returned message ID and use the message-list endpoint to check status.

![Mobile SMS Gateway API Integration screen with credential controls and request examples](../assets/customer-api-integration.webp)

Example customer-panel capture using demo data.

## Authentication

Create credentials in the customer dashboard under API Integration. Store the key and secret in server-side environment variables named SMS_API_KEY and SMS_API_SECRET. Each integration request requires both headers and the scope shown below. The health endpoint is public.

## Send an SMS

`POST https://mobilesmsgateway.com/api/v1/integration/sms/send`

Required scope · `sms:send`

201 creates a message record. Reuse the same idempotency_key when retrying the same send. The API returns the existing message with 200. Check its status separately.

### Request fields

- `recipient` · Recipient phone number. Use international format with the country code. Required. Max length 30.
- `message` · SMS text. Length and encoding affect the number of billable segments. Required. Max length 1600.
- `type` · Message category. Defaults to transactional.  transactional, promotional, service. Default transactional.
- `device_id` · Your device ID. Omit this to let the gateway choose an eligible device. 
- `idempotency_key` · Unique key for this logical send. Reuse the same value when retrying it.  Max length 120.

### cURL request

```bash
curl -X POST 'https://mobilesmsgateway.com/api/v1/integration/sms/send' \
  -H "Accept: application/json" \
  -H "X-API-Key: $SMS_API_KEY" \
  -H "X-API-Secret: $SMS_API_SECRET" \
  -H "Content-Type: application/json" \
  --data '{"recipient":"+12025550123","message":"Your order is ready for pickup.","type":"transactional","idempotency_key":"pickup-order-1042"}'
```

### JSON request body

```json
{
  "recipient": "+12025550123",
  "message": "Your order is ready for pickup.",
  "type": "transactional",
  "idempotency_key": "pickup-order-1042"
}
```

### JSON responses

**HTTP 200**

```json
{
  "sms": {
    "id": 123,
    "recipient": "+12025550123",
    "message": "Your order is ready for pickup.",
    "status": "delivered",
    "type": "transactional",
    "segments": 1,
    "device_id": 42
  }
}
```

**HTTP 201**

```json
{
  "sms": {
    "id": 123,
    "recipient": "+12025550123",
    "message": "Your order is ready for pickup.",
    "status": "queued",
    "type": "transactional",
    "segments": 1,
    "device_id": 42
  }
}
```


## Find SMS status and list messages

`GET https://mobilesmsgateway.com/api/v1/integration/sms`

Required scope · `sms:read`

Read messages.data. To look up a single SMS, search for its ID and match the exact numeric ID in the results.

### Request fields

- `search` · Search by message ID, recipient or message text.  Max length 120.
- `status` · Filter by state, such as queued, delivered or failed. pending groups several states, including sent.  Max length 24.
- `page` · Page number.  Default 1.
- `per_page` · Results per page, from 1 to 100.  Default 20.
- `device_id` · Filter by the Android device ID. 
- `campaign` · Filter by campaign ID. 
- `from` · Inclusive start date in YYYY-MM-DD format. 
- `to` · Inclusive end date in YYYY-MM-DD format. 
- `sender_number` · Filter by the SIM phone number.  Max length 30.
- `report` · Use 1 in the query string to include report fields such as sender_number. 

### cURL request

```bash
curl -X GET 'https://mobilesmsgateway.com/api/v1/integration/sms?search=123&per_page=20&page=1' \
  -H "Accept: application/json" \
  -H "X-API-Key: $SMS_API_KEY" \
  -H "X-API-Secret: $SMS_API_SECRET"
```

### JSON responses

**HTTP 200**

```json
{
  "messages": {
    "current_page": 1,
    "data": [
      {
        "id": 123,
        "recipient": "+12025550123",
        "message": "Your order is ready for pickup.",
        "status": "delivered",
        "type": "transactional",
        "segments": 1,
        "device_id": 42
      }
    ],
    "per_page": 20,
    "last_page": 1,
    "total": 1,
    "next_page_url": null
  }
}
```


## Get wallet balance

`GET https://mobilesmsgateway.com/api/v1/integration/wallet/balance`

Required scope · `wallet:read`

The balance uses integer minor units. For INR, 12550 means ₹125.50.

### cURL request

```bash
curl -X GET 'https://mobilesmsgateway.com/api/v1/integration/wallet/balance' \
  -H "Accept: application/json" \
  -H "X-API-Key: $SMS_API_KEY" \
  -H "X-API-Secret: $SMS_API_SECRET"
```

### JSON responses

**HTTP 200**

```json
{
  "wallet": {
    "currency": "INR",
    "available_minor": 12550,
    "reserved_minor": 0,
    "available_formatted": "125.50",
    "status": "active"
  }
}
```


## Check API health

`GET https://mobilesmsgateway.com/api/v1/health`

Required scope · `Public`

The health response checks API availability. Use the SMS listing or dashboard to check message status.

### cURL request

```bash
curl -X GET 'https://mobilesmsgateway.com/api/v1/health' \
  -H "Accept: application/json"
```

### JSON responses

**HTTP 200**

```json
{
  "status": "ok",
  "service": "Mobile SMS Gateway API",
  "version": "v1"
}
```

## Common errors

- **401** · Check both credentials and their expiration.
- **403** · Check the API scope, permission, account status and IP allowlist.
- **422** · Review the response message and validation fields.
- **429** · Slow down and respect Retry-After when present.

## Frequently asked API questions

### Can I use my own Android phone as an SMS API gateway?

Yes. The web service queues outgoing messages and an eligible paired Android device sends them using its SIM. Carrier fees and restrictions still apply.

### Does the REST API send bulk SMS or scheduled messages?

The public send endpoint creates one SMS per request. Use the dashboard for bulk campaigns, scheduling and device/SIM management. Applications can submit multiple authorized single-recipient requests within account and route limits.

### How can I check whether an API SMS was delivered?

Read the `sms.id` returned by the send endpoint. Query `GET /integration/sms?search=123` with the read scope and match the exact ID. Queued, processing and sent are intermediate outcomes. Delivered means a receipt was recorded where available.

### How do I avoid duplicate SMS after an API timeout?

Generate a unique idempotency key per logical message. Reuse the original key for retries of that same message and inspect the returned SMS ID. Correct authentication, validation and scope errors before resubmitting. Back off on HTTP 429. The integration route has a 180-request-per-minute throttle, and credential/account limits may be lower.

### Does the free trial include SMS API access?

The registration trial covers up to one Android device and 25 service SMS segments over three days. API sending is excluded during the trial. Check the current account eligibility, wallet balance and plan permissions in the dashboard.

### Where is the official API definition?

The maintained [public API documentation](https://mobilesmsgateway.com/api-docs), [developer setup guide](https://mobilesmsgateway.com/docs/api) and [OpenAPI JSON](https://mobilesmsgateway.com/api-docs/openapi.json) are the official references. This repository publishes the corresponding examples and specification.
