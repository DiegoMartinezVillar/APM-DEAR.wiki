# Installation
To install the app, you can either:

- Check this project's [release](https://github.com/DiegoMartinezVillar/APM-DEAR/releases).
- Check the latest [APK](https://github.com/DiegoMartinezVillar/APM-DEAR/blob/assignment_release/app/build/outputs/apk/debug/app-debug.apk).
- Download the latest version on [Google Play](https://play.google.com/store/apps/details?id=ensemble.dear) after accepting the internal test program [invitation](https://play.google.com/apps/internaltest/4701297119906427713).

# Testing features
To test some of the features, you may need the following information:

## Packages

The app has available the following packages:

|  Tracking code | State | Shipper |
|----------------|-------|---------|
| 111111111 | On the way  | SEUR |
| 222222222 | On the way  | Aliexpress |
| 333333333 | Pre-admission | SEUR |
| 444444444 | In delivery | Aliexpress |
| 555555555 | In delivery  | Amazon |
| 666666666 | In delivery | Aliexpress |
| 777777777 | Delivered  | Amazon |
| 888888888 | In delivery | Amazon |
| 999999999 | In delivery  | SEUR |
| 121212121 | In delivery | SEUR |
| 123456789 | In delivery  | Aliexpress |

These packages can be checked from the client side adding them as trackings using the tracking code.
A courier will automatically be able to see the pending deliveries for the current day.

## Google Maps
Using the app from the generated APK or from the Play Store enables you to use Google Maps it without further actions. However, if the code is downloaded, you might need to manually put the Maps API key into your local.properties file. This API key will only be sent to the professor's email, so it is not used maliciously.

# Disclaimer
The Maps API key is using free credit from my personal account. The Maps Directions API costs 5.00 USD per 1000 queries, so it should be hard to use all the credit, but try not to overexert the API usage.