# How to send SMS using an Android phone and check delivery reports

Mobile SMS Gateway queues outgoing SMS through the web dashboard or REST API. An authorized phone with an active SIM sends the message over its mobile network.

## Connect your phone

1. [Register an account](https://mobilesmsgateway.com/register) and verify your email.
2. [Install the official Android APK](https://mobilesmsgateway.com/docs/android-app-installation).
3. Open My Devices and create a pairing QR. Scan it in the Android gateway. See the [connection walkthrough](https://mobilesmsgateway.com/docs/connect-device).
4. Check the required SMS and Phone permissions, select a SIM and tap Start. Confirm Online in My Devices.

## Send a message from the web dashboard

Open [Send SMS](https://mobilesmsgateway.com/customer/send-sms) in your account. Choose Single SMS and enter a test number you control in international format. Enter the message, choose the connected phone and the available SIM route, and check the segment and cost estimate. Select Service for an eligible registration trial; otherwise choose a route supported by your plan. Click Send SMS Now.

![Mobile SMS Gateway web dashboard showing the single SMS composer, SIM routing and send controls](../assets/customer-send-sms.webp)

Example dashboard capture with demonstration data.

## Check SMS status

Open [Reports → SMS Report](https://mobilesmsgateway.com/customer/reports/sms). Select the date range, device and status, then click Search. Find the message in the detailed report and select the eye icon to inspect its status, segments and cost.

![SMS reports showing example pending, delivered and failed messages](../assets/customer-sms-report.webp)

Example report capture with demonstration data. Pending includes messages waiting for final delivery results. Delivered means a receipt was recorded when available. Confirm your first test on the receiving phone before repeating a send.

## Send SMS through the REST API

Generate your scoped API credentials in [API Integration](https://mobilesmsgateway.com/customer/api). Keep the key and secret on your server. The send endpoint accepts one recipient per request. Use the returned message ID with the SMS list endpoint for status checks.

- [Request and response examples](API.md)
- [API authentication and error handling](https://mobilesmsgateway.com/docs/api)
- [OpenAPI specification](openapi.json)

## Plan and wallet usage

Check your current allowance before sending. The eligible signup trial allows one linked device and 25 service SMS segments over three days. Review the current plan and rate in the dashboard. If a paid plan ends without renewal, eligible new outgoing messages use wallet billing at the current per-segment rate.

[Device plans and billing](https://mobilesmsgateway.com/docs/device-plan-billing) · [Wallet top-up](https://mobilesmsgateway.com/docs/add-wallet-balance) · [Troubleshooting](https://mobilesmsgateway.com/docs/troubleshooting)
