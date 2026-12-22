# Android SMS Gateway API | SMS भेजें, स्टेटस और वॉलेट बैलेंस देखें

[README](../README.hi.md) · [English](API.md) · [OpenAPI 3.1](openapi.json) · [Live API docs](https://mobilesmsgateway.com/api-docs)

अधिकृत Android फ़ोन और उसकी SIM से बिज़नेस SMS भेजें। इस गाइड में चारों सार्वजनिक डेवलपर API ऑपरेशन शामिल हैं।

`https://mobilesmsgateway.com/api/v1`

## API endpoints और integration examples

| Method | Endpoint | Scope |
| --- | --- | --- |
| POST | `/integration/sms/send` | `sms:send` |
| GET | `/integration/sms` | `sms:read` |
| GET | `/integration/wallet/balance` | `wallet:read` |
| GET | `/health` | Public |

[PHP, Laravel, Node.js, Python, Java और C# के उदाहरण](API-examples.md) देखें। पहले Android फ़ोन को खाते से जोड़ें और gateway चालू करें। API key और secret ग्राहक पैनल से बनाएं। टेस्ट के लिए केवल अपना अधिकृत नंबर इस्तेमाल करें।

एक API अनुरोध में एक SMS भेजा जाता है। Bulk campaign और scheduling के लिए वेब पैनल इस्तेमाल करें। API से मिले SMS ID को रिपोर्ट में खोजें। HTTP 201 का मतलब SMS record बन गया है। अंतिम delivery status अलग से देखें।

## API प्रमाणीकरण

ग्राहक डैशबोर्ड के API Integration में credentials बनाएं। सर्वर की environment variables SMS_API_KEY और SMS_API_SECRET में इन्हें रखें। हर integration अनुरोध में दोनों headers और दिए गए scope की जरूरत है। Health endpoint सार्वजनिक है।

## एक SMS भेजें

`POST https://mobilesmsgateway.com/api/v1/integration/sms/send`

ज़रूरी scope · `sms:send`

201 का मतलब है कि मैसेज रिकॉर्ड बन गया। उसी SMS को दोबारा भेजने की कोशिश में वही idempotency_key दें। API पुराने रिकॉर्ड को 200 के साथ लौटाती है। मैसेज की स्थिति अलग से जांचें।

### अनुरोध के फ़ील्ड

- `recipient` · देश कोड के साथ प्राप्तकर्ता का नंबर। ज़रूरी। अधिकतम लंबाई 30.
- `message` · SMS का टेक्स्ट। लंबाई और encoding से segments तय होते हैं। ज़रूरी। अधिकतम लंबाई 1600.
- `type` · मैसेज की श्रेणी।  transactional, promotional, service. डिफ़ॉल्ट transactional.
- `device_id` · आपके Android डिवाइस की ID। 
- `idempotency_key` · एक ही SMS की retry के लिए वही key इस्तेमाल करें।  अधिकतम लंबाई 120.

### cURL अनुरोध

```bash
curl -X POST 'https://mobilesmsgateway.com/api/v1/integration/sms/send' \
  -H "Accept: application/json" \
  -H "X-API-Key: $SMS_API_KEY" \
  -H "X-API-Secret: $SMS_API_SECRET" \
  -H "Content-Type: application/json" \
  --data '{"recipient":"+12025550123","message":"Your order is ready for pickup.","type":"transactional","idempotency_key":"pickup-order-1042"}'
```

### JSON अनुरोध बॉडी

```json
{
  "recipient": "+12025550123",
  "message": "Your order is ready for pickup.",
  "type": "transactional",
  "idempotency_key": "pickup-order-1042"
}
```

### JSON जवाब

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


## SMS सूची और स्टेटस देखें

`GET https://mobilesmsgateway.com/api/v1/integration/sms`

ज़रूरी scope · `sms:read`

परिणाम messages.data में हैं। एक SMS खोजने के लिए उसकी ID search में दें और नतीजों में पूरी numeric ID मिलाएं।

### अनुरोध के फ़ील्ड

- `search` · मैसेज ID, नंबर या टेक्स्ट से खोजें।  अधिकतम लंबाई 120.
- `status` · मैसेज की स्थिति।  अधिकतम लंबाई 24.
- `page` · पेज नंबर।  डिफ़ॉल्ट 1.
- `per_page` · एक पेज के नतीजे।  डिफ़ॉल्ट 20.
- `device_id` · आपके Android डिवाइस की ID। 
- `campaign` · कैंपेन ID। 
- `from` · आरंभ तिथि YYYY-MM-DD। 
- `to` · अंतिम तिथि YYYY-MM-DD। 
- `sender_number` · भेजने वाली SIM का नंबर।  अधिकतम लंबाई 30.
- `report` · अतिरिक्त रिपोर्ट फ़ील्ड के लिए 1 दें। 

### cURL अनुरोध

```bash
curl -X GET 'https://mobilesmsgateway.com/api/v1/integration/sms?search=123&per_page=20&page=1' \
  -H "Accept: application/json" \
  -H "X-API-Key: $SMS_API_KEY" \
  -H "X-API-Secret: $SMS_API_SECRET"
```

### JSON जवाब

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


## वॉलेट बैलेंस देखें

`GET https://mobilesmsgateway.com/api/v1/integration/wallet/balance`

ज़रूरी scope · `wallet:read`

बैलेंस छोटी मुद्रा इकाई में पूर्णांक है। INR में 12550 का मतलब ₹125.50 है।

### cURL अनुरोध

```bash
curl -X GET 'https://mobilesmsgateway.com/api/v1/integration/wallet/balance' \
  -H "Accept: application/json" \
  -H "X-API-Key: $SMS_API_KEY" \
  -H "X-API-Secret: $SMS_API_SECRET"
```

### JSON जवाब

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


## API की उपलब्धता जांचें

`GET https://mobilesmsgateway.com/api/v1/health`

ज़रूरी scope · `सार्वजनिक`

यह अनुरोध केवल API की उपलब्धता जांचता है। मैसेज स्टेटस के लिए SMS सूची या डैशबोर्ड देखें।

### cURL अनुरोध

```bash
curl -X GET 'https://mobilesmsgateway.com/api/v1/health' \
  -H "Accept: application/json"
```

### JSON जवाब

**HTTP 200**

```json
{
  "status": "ok",
  "service": "Mobile SMS Gateway API",
  "version": "v1"
}
```

## सामान्य त्रुटियां

- **401** · दोनों credentials और उनकी वैधता जांचें।
- **403** · API scope, अनुमति, खाता और IP allowlist जांचें।
- **422** · जवाब का संदेश और validation फ़ील्ड देखें।
- **429** · अनुरोधों की गति कम करें और Retry-After का पालन करें।
