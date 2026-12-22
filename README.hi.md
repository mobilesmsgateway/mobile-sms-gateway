<div align="center">

<img src="assets/banner.png" width="860" alt="Mobile SMS Gateway Android ऐप, SIM रूटिंग और REST API">

# Mobile SMS Gateway और Android SMS API

अपने Android फ़ोन और SIM से वेब डैशबोर्ड या REST API के ज़रिए बिज़नेस SMS भेजें।

[आधिकारिक वेबसाइट](https://mobilesmsgateway.com/) · [APK डाउनलोड](https://github.com/mobilesmsgateway/mobile-sms-gateway/releases/download/v1.0.3/mobile-sms-gateway-1.0.3.apk) · [API गाइड](docs/API.hi.md) · [English](README.md)

[![Direct Android APK download v1.0.3](https://img.shields.io/badge/Download%20APK-v1.0.3-E60012?style=for-the-badge&logo=android&logoColor=white)](https://github.com/mobilesmsgateway/mobile-sms-gateway/releases/download/v1.0.3/mobile-sms-gateway-1.0.3.apk)

</div>

## वेबसाइट और Android गाइड

- [Account Registration और Password Reset](https://mobilesmsgateway.com/docs/account-registration)
- [Android APK Installation](https://mobilesmsgateway.com/docs/android-app-installation)
- [SMS और Phone Permissions](https://mobilesmsgateway.com/docs/android-sms-permissions)
- [Device Pairing](https://mobilesmsgateway.com/docs/connect-device)
- [SMS भेजें और Reports देखें](https://mobilesmsgateway.com/docs/send-first-sms)
- [API Integration](https://mobilesmsgateway.com/docs/api)
- [Wallet और Device Plans](https://mobilesmsgateway.com/docs/device-plan-billing)
- [Android version history](CHANGELOG.md)

## Mobile SMS Gateway कैसे काम करता है?

अपने अधिकृत Android फ़ोन को खाते से जोड़ें। डैशबोर्ड से ऑर्डर अपडेट, अपॉइंटमेंट रिमाइंडर या सहमति वाले SMS कैंपेन बनाएं। फ़ोन अपनी SIM से कतार में मौजूद SMS भेजता है। REST API से इसे CRM, वेबसाइट या बिलिंग सिस्टम से जोड़ सकते हैं।

| सुविधा | उपयोग |
| --- | --- |
| बिज़नेस और बल्क SMS | डैशबोर्ड में संपर्क, मैसेज टेम्पलेट, कैंपेन और शेड्यूल संभालें। |
| REST SMS API | प्रति अनुरोध एक SMS कतार में डालें, मैसेज की स्थिति देखें और वॉलेट बैलेंस जांचें। |
| Dual SIM | समर्थित फ़ोन पर उपलब्ध SIM चुनें। डिवाइस और SMS की सीमा प्लान पर निर्भर करती है। |
| QR पेयरिंग | **My Devices** में QR कोड बनाएं और Android ऐप में स्कैन करें। |
| भेजने का नियंत्रण | ऐप से गेटवे शुरू या बंद करें और संदेशों के बीच का अंतर तय करें। |

## Android ऐप डाउनलोड करें

- [Signed APK v1.0.3 सीधे डाउनलोड करें](https://github.com/mobilesmsgateway/mobile-sms-gateway/releases/download/v1.0.3/mobile-sms-gateway-1.0.3.apk)
- [Google Play पर Mobile SMS Gateway](https://play.google.com/store/apps/details?id=com.mobilesmsgateway.app)
- [आधिकारिक Android पेज](https://mobilesmsgateway.com/android)

ऐप Android 8.0 या नए संस्करण पर चलता है। पैकेज ID `com.mobilesmsgateway.app` है। Google Play पर उपलब्धता प्रकाशन, खाते और क्षेत्र पर निर्भर करती है। [APK SHA-256](downloads/SHA256SUMS.txt)

<a href="https://play.google.com/store/apps/details?id=com.mobilesmsgateway.app"><img src="assets/google-play.png" width="170" alt="Google Play पर Mobile SMS Gateway खोलें"></a>

## पहला SMS भेजें

1. [खाता बनाएं](https://mobilesmsgateway.com/register) और ईमेल सत्यापित करें।
2. सक्रिय SIM वाले फ़ोन पर ऐप इंस्टॉल करें।
3. वेब डैशबोर्ड में **My Devices → Add New Device** खोलें और ऐप से QR स्कैन करें।
4. SMS भेजने और SIM पहचानने की अनुमति दें, फिर **Start** दबाएं।
5. अपने नियंत्रण वाले नंबर पर टेस्ट SMS भेजें और डैशबोर्ड में उसकी स्थिति देखें।

<p align="center">
  <img src="assets/android-dashboard.png" width="240" alt="Android SMS गेटवे डैशबोर्ड और SIM स्लॉट">
  <img src="assets/android-settings.png" width="240" alt="SIM रूटिंग और SMS भेजने की सेटिंग">
</p>

## SMS API का इस्तेमाल करें

API का बेस URL `https://mobilesmsgateway.com/api/v1` है। ग्राहक डैशबोर्ड में **API Integration** से credentials बनाएं। सुरक्षित API कॉल में `X-API-Key` और `X-API-Secret` भेजें। इन्हें अपने सर्वर पर सुरक्षित रखें।

- [हिंदी API गाइड और cURL व JSON उदाहरण](docs/API.hi.md)
- [PHP, Laravel, Node.js, Python, Java और C# के API उदाहरण](docs/API-examples.md)
- [AI-readable documentation directory](llms.txt)
- [हिंदी HTML API गाइड](docs/hi.html)
- [OpenAPI 3.1 फ़ाइल](docs/openapi.json)
- [वेबसाइट पर API दस्तावेज़](https://mobilesmsgateway.com/api-docs)

`queued` का मतलब है कि SMS भेजने के लिए कतार में है। अंतिम स्थिति के लिए मैसेज ID से रिपोर्ट देखें। उसी SMS को दोबारा ट्राई करते समय वही `idempotency_key` भेजें। Android ऐप v1.0.3 सिर्फ़ आउटगोइंग SMS संभालता है।

[सहायता](https://mobilesmsgateway.com/contact) · [मूल्य और प्लान](https://mobilesmsgateway.com/pricing) · [गोपनीयता नीति](https://mobilesmsgateway.com/privacy-policy)
