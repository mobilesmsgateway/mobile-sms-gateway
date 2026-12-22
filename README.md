<div align="center">

<img src="assets/banner.png" width="860" alt="Mobile SMS Gateway for Android, SIM routing and REST API">

# Mobile SMS Gateway for Android

Send business SMS through your Android phone and SIM using a web dashboard or REST API.

[Official website](https://mobilesmsgateway.com/) · [Download APK](https://github.com/mobilesmsgateway/mobile-sms-gateway/releases/download/v1.0.3/mobile-sms-gateway-1.0.3.apk) · [API documentation](https://mobilesmsgateway.com/api-docs) · [हिंदी में पढ़ें](README.hi.md)

[![Direct APK download v1.0.3](https://img.shields.io/badge/Download%20APK-v1.0.3-E60012?style=for-the-badge&logo=android&logoColor=white)](https://github.com/mobilesmsgateway/mobile-sms-gateway/releases/download/v1.0.3/mobile-sms-gateway-1.0.3.apk)

</div>

## Android SMS gateway for businesses and developers

Connect an authorized Android phone to Mobile SMS Gateway. Queue transactional messages or opt-in campaigns from the web dashboard, then have the phone send them through its SIM. Developers can integrate the SMS API with an order system, CRM or other business application.

| Feature | How it works |
| --- | --- |
| Business and bulk SMS | Manage recipient lists, message templates, campaigns and scheduling in the web dashboard. |
| REST SMS API | Queue one message per API send request, query message history and check wallet balance. |
| Dual-SIM routing | Choose an available SIM on supported phones. Device limits and SMS allowances vary by plan. |
| Device pairing | Scan a fresh QR code from **My Devices** or sign in with your gateway account. |
| Gateway controls | Start, stop and adjust sending delay on the phone. Android may stop background work when you force-stop the app. |
| SMS reports | Review outgoing message activity and status. A queued or sent status does not confirm recipient delivery. |

## Download Mobile SMS Gateway

| Download | Link |
| --- | --- |
| Signed Android APK, v1.0.3 | [Direct APK download](https://github.com/mobilesmsgateway/mobile-sms-gateway/releases/download/v1.0.3/mobile-sms-gateway-1.0.3.apk) |
| Google Play | [Mobile SMS Gateway listing](https://play.google.com/store/apps/details?id=com.mobilesmsgateway.app) |
| Android product page | [mobilesmsgateway.com/android](https://mobilesmsgateway.com/android) |

Package ID `com.mobilesmsgateway.app` · Android 8.0+ · [APK SHA-256](downloads/SHA256SUMS.txt)

The direct APK is available in this repository. Use the Google Play link once the listing is available to your account or region.

<a href="https://play.google.com/store/apps/details?id=com.mobilesmsgateway.app"><img src="assets/google-play.png" width="170" alt="Open the Mobile SMS Gateway Google Play listing"></a>

## Get started with Android and SIM

1. [Create a Mobile SMS Gateway account](https://mobilesmsgateway.com/register) and verify your email.
2. Install the Android app on a phone with an enabled SIM that can send SMS.
3. Open **My Devices → Add New Device** in the web dashboard and scan the pairing QR code in the app.
4. Allow the requested outgoing SMS and phone permissions. Choose a SIM if applicable and press **Start**.
5. Send one test message to a number you control and check its status in the dashboard.

<p align="center">
  <img src="assets/android-dashboard.png" width="240" alt="Android SMS gateway dashboard with SIM slots and sending controls">
  <img src="assets/android-settings.png" width="240" alt="Android gateway settings for SIM routing and outgoing SMS delay">
</p>

## Setup guides and developer tutorials

Follow the illustrated guides for the web dashboard and Android app.

| Guide | What you will learn |
| --- | --- |
| [Account registration and recovery](https://mobilesmsgateway.com/docs/account-registration) | Verify your email, sign in and reset your password. |
| [Android APK installation](https://mobilesmsgateway.com/docs/android-app-installation) | Install the official package and open the app. |
| [Android SMS permissions](https://mobilesmsgateway.com/docs/android-sms-permissions) | Check SMS and Phone access and diagnose restricted settings. |
| [Connect an Android device](https://mobilesmsgateway.com/docs/connect-device) | Pair a device and check its connection. |
| [Send SMS and check reports](docs/QUICKSTART.md) | Send a single message from the web panel and inspect its result. |
| [API integration](https://mobilesmsgateway.com/docs/api) | Create credentials and use cURL, PHP, Laravel, Node.js, Python, Java or C#. |
| [Device plans and wallet billing](https://mobilesmsgateway.com/docs/device-plan-billing) | Check trial limits, select a plan and understand expiry. |
| [Add wallet balance](https://mobilesmsgateway.com/docs/add-wallet-balance) | Top up the wallet through an enabled payment provider. |

## Version history

See the [changelog](CHANGELOG.md) and [GitHub Releases](https://github.com/mobilesmsgateway/mobile-sms-gateway/releases/tag/v1.0.3) for the signed Android package and its SHA-256 checksum.

## REST API request and response examples

API base URL is `https://mobilesmsgateway.com/api/v1`. Create credentials under **API Integration** in the customer dashboard. Authenticated integration calls use `X-API-Key` and `X-API-Secret`.

- [API reference with cURL requests and JSON responses](docs/API.md)
- [API integration examples in PHP, Laravel, Node.js, Python, Java and C#](docs/API-examples.md)
- [Hindi SMS API documentation](docs/API.hi.md)
- [Themed HTML API guide](docs/index.html)
- [OpenAPI 3.1 specification](docs/openapi.json)
- [Machine-readable documentation directory](llms.txt)
- [Live API documentation](https://mobilesmsgateway.com/api-docs)

Use the API with PHP, Laravel, Node.js, Python or any server-side HTTP client. Keep secrets in server-side environment variables. The health endpoint can be called without credentials.

## Frequently asked questions

**Can I send using my own SIM?** Yes, on an authorized Android phone with an active SMS-capable SIM. Carrier charges and restrictions apply.

**Can I receive SMS in the Android app?** Version 1.0.3 handles outgoing SMS. Incoming texts are handled by the phone’s messaging app.

**Can I retry a failed API request?** Reuse the same `idempotency_key` when retrying the same logical send. Check the returned message ID and status.

## Support and policies

[Support](https://mobilesmsgateway.com/contact) · [Pricing](https://mobilesmsgateway.com/pricing) · [Privacy Policy](https://mobilesmsgateway.com/privacy-policy) · [Terms](https://mobilesmsgateway.com/terms-and-conditions)

Send only to authorized recipients and follow carrier rules and applicable messaging requirements.
