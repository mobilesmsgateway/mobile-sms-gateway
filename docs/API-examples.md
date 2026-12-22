# Android SMS Gateway API integration examples

[Complete API reference](API.md) | [OpenAPI 3.1](openapi.json) | [Hindi reference](API.hi.md)

Send one outgoing SMS from a server-side application using the Mobile SMS Gateway REST API. All examples use the official API base URL and a recipient you control.

## Environment and setup

Configure these values in your server environment. Use a fresh request ID for each logical test and reuse the same ID only when retrying that request.

- `SMS_API_BASE` = `https://mobilesmsgateway.com/api/v1` (without a trailing slash).
- `SMS_API_KEY` and `SMS_API_SECRET` from the customer API Integration page.
- `SMS_TEST_RECIPIENT` = your authorized test mobile number in international format.
- `SMS_REQUEST_ID` = a unique request identifier.

Use the `sms:send` scope for sending and `sms:read` for status lookups. Keep credentials server-side. These examples represent the documented API contract.

## Send SMS using PHP

```php
<?php
$body = ['recipient' => getenv('SMS_TEST_RECIPIENT'), 'message' => 'Test from PHP',
    'idempotency_key' => getenv('SMS_REQUEST_ID')];
$ch = curl_init(rtrim(getenv('SMS_API_BASE'), '/').'/integration/sms/send');
curl_setopt_array($ch, [
    CURLOPT_POST => true, CURLOPT_RETURNTRANSFER => true, CURLOPT_TIMEOUT => 15,
    CURLOPT_HTTPHEADER => ['Accept: application/json', 'Content-Type: application/json',
        'X-API-Key: '.getenv('SMS_API_KEY'), 'X-API-Secret: '.getenv('SMS_API_SECRET')],
    CURLOPT_POSTFIELDS => json_encode($body, JSON_THROW_ON_ERROR),
]);
$result = curl_exec($ch);
if ($result === false) throw new RuntimeException(curl_error($ch));
echo curl_getinfo($ch, CURLINFO_RESPONSE_CODE), PHP_EOL, $result, PHP_EOL;
```

## Send SMS using Laravel

Map the environment values into `config/services.php` under `sms_gateway` as `base_url`, `key` and `secret`. Set `$recipient` and `$requestId` before running the example.

```php
use Illuminate\Support\Facades\Http;

// Run from a server-side command or job. Configure these settings in config/services.php.
$sms = config('services.sms_gateway');
$response = Http::timeout(15)->acceptJson()->withHeaders([
    'X-API-Key' => $sms['key'],
    'X-API-Secret' => $sms['secret'],
])->post(rtrim($sms['base_url'], '/').'/integration/sms/send', [
    'recipient' => $recipient,
    'message' => 'Test from Laravel',
    'idempotency_key' => $requestId,
]);
$messageId = $response->throw()->json('sms.id');
```

## Send SMS using Node.js

```javascript
const env = process.env;
const res = await fetch(env.SMS_API_BASE + '/integration/sms/send', {
  method: 'POST',
  headers: {
    Accept: 'application/json', 'Content-Type': 'application/json',
    'X-API-Key': env.SMS_API_KEY, 'X-API-Secret': env.SMS_API_SECRET,
  },
  body: JSON.stringify({
    recipient: env.SMS_TEST_RECIPIENT, message: 'Test from Node.js',
    idempotency_key: env.SMS_REQUEST_ID,
  }),
  signal: AbortSignal.timeout(15000),
});
const result = await res.json();
if (!res.ok) throw new Error(`HTTP ${res.status}: ${result.message}`);
console.log(result.sms.id);
```

## Send SMS using Python

```python
import json, os, urllib.request

env = os.environ
request = urllib.request.Request(
    env["SMS_API_BASE"] + "/integration/sms/send",
    data=json.dumps({
        "recipient": env["SMS_TEST_RECIPIENT"], "message": "Test from Python",
        "idempotency_key": env["SMS_REQUEST_ID"],
    }).encode(),
    headers={"Accept": "application/json", "Content-Type": "application/json",
             "X-API-Key": env["SMS_API_KEY"], "X-API-Secret": env["SMS_API_SECRET"]},
    method="POST",
)
with urllib.request.urlopen(request, timeout=15) as response:
    print(json.load(response)["sms"]["id"])
```

## Send SMS using Java

Save the JSON request body from the API reference in a local file with your authorized number and a unique idempotency key. Pass that filename as the first argument. Java 11 or later is required.

```java
import java.net.URI;
import java.net.http.*;
import java.time.Duration;

class SendSms {
    public static void main(String[] args) throws Exception {
        // args[0] is the path to your JSON payload file.
        var request = HttpRequest.newBuilder(
            URI.create(System.getenv("SMS_API_BASE") + "/integration/sms/send"))
            .timeout(Duration.ofSeconds(15))
            .header("Accept", "application/json")
            .header("Content-Type", "application/json")
            .header("X-API-Key", System.getenv("SMS_API_KEY"))
            .header("X-API-Secret", System.getenv("SMS_API_SECRET"))
            .POST(HttpRequest.BodyPublishers.ofFile(java.nio.file.Path.of(args[0])))
            .build();
        var response = HttpClient.newHttpClient().send(request, HttpResponse.BodyHandlers.ofString());
        System.out.println(response.statusCode() + " " + response.body());
    }
}
```

## Send SMS using C#

```csharp
using System.Net.Http.Json;

using var client = new HttpClient { Timeout = TimeSpan.FromSeconds(15) };
client.DefaultRequestHeaders.Add("Accept", "application/json");
client.DefaultRequestHeaders.Add("X-API-Key", Environment.GetEnvironmentVariable("SMS_API_KEY"));
client.DefaultRequestHeaders.Add("X-API-Secret", Environment.GetEnvironmentVariable("SMS_API_SECRET"));
var url = Environment.GetEnvironmentVariable("SMS_API_BASE") + "/integration/sms/send";
using var response = await client.PostAsJsonAsync(url, new {
    recipient = Environment.GetEnvironmentVariable("SMS_TEST_RECIPIENT"),
    message = "Test from C#",
    idempotency_key = Environment.GetEnvironmentVariable("SMS_REQUEST_ID")
});
Console.WriteLine($"{(int)response.StatusCode} {await response.Content.ReadAsStringAsync()}");
```

## Verify delivery and handle errors

Use the returned SMS ID to call the GET list endpoint and match the exact numeric ID. A successful send response means the message record was created; inspect the final status and receiving handset. See the [full API reference](API.md#find-sms-status-and-list-messages) for the request and response.
