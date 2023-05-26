# Installation
To install the app, you can either:

- Check this project's [release](https://github.com/DiegoMartinezVillar/APM-DEAR/releases).
- Check the latest [APK](https://github.com/DiegoMartinezVillar/APM-DEAR/blob/assignment_release/app/build/outputs/apk/debug/app-debug.apk).
- Download the latest version on [Google Play](https://play.google.com/store/apps/details?id=ensemble.dear) after accepting the internal test program [invitation](https://play.google.com/apps/internaltest/4701297119906427713).

# Testing features
All functionalities were mainly tested with a Pixel 5 (API level 33) and also checked with an API level 27.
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
A courier will automatically be able to see the packages with state "in delivery" for the current day.

The signature is saved in the database in a Hexadecimal String (ByteArray) like in the screenshot below, which shows the Room Database via the _App Inspection_ option.

## Signature
When confirming a delivery, the receiver's signature is stored in the database, but it is not actually used in the app for any purpose.

This is an example of the state of the database after confirming the package number 123456789's delivery:
![Signature saved in Room database](https://github.com/DiegoMartinezVillar/APM-DEAR/assets/55807153/16d7e904-b31f-45f3-99ca-0c25ed7073e6)

It is stored as a ByteArray, so it can be transformed back into the original signature taking the corresponding string, converting it to Base64 and converting its output to an image. For example, [this website](https://cryptii.com/pipes/base64-to-hex) allows an input of hexadecimal string (which represents the image bytes) in the right column, transforming it to Base64 in the left column. That Base64 text can in turn be converted through [this other website](https://codebeautify.org/base64-to-image-converter) to the original image, as shown in the image below.

<p align="center">
  <img src="https://github.com/DiegoMartinezVillar/APM-DEAR/assets/55807153/ad9c7584-bde1-4756-8219-f82eb2a3c183" width="500" />
</p>

Another possible page for the conversion is [this codepen](https://codepen.io/abdhass/full/jdRNdj), that transforms a hexadecimal string directly to the corresponding image, producing the same output as the other websites.


<p align="center">
  <img src="https://github.com/DiegoMartinezVillar/APM-DEAR/assets/55807153/5968597e-9ab8-4661-a394-027e1c832425" width="500" />
</p>


## Google Maps
Using the app from the generated APK or from the Play Store enables you to use Google Maps it without further actions. However, if the code is downloaded, you might need to manually put the Maps API key into your local.properties file. This API key will only be sent to the professor's email, so it is not used maliciously.

The Maps API key is using free credit from my personal account. The Maps Directions API costs 5.00 USD per 1000 queries, so it should be hard to use all the credit, but try not to overexert the API usage.

Using the current location button in a courier's map will also update the route to the package's destination. This is useful, since the location or the route could not be available in a certain moment.

# Internationalization
The application has been internationalised. In particular, English and Spanish languages are supported. This means that, depending on the language setting of the device, the application will be displayed correspondingly. If the device's language is not Spanish or English, the app will be displayed in English by default. With our current work, many other languages could be supported in the future, as Android Studio offers a very convenient way to add translations.

# Disclaimer
There are certain aspects of the app that are implemented in a specific way on purpose:

## Common
- The available API levels range from Android 8.1 (API level 27) to Android Tiramisu (API level 33), since it was originally intended to use ARCore functionalities, and such functionalities need at least API level 27 to work with an android emulator.
- Despite both client and courier using the Google log in functionality, you cannot access the courier's side without a normal account and you cannot access the client's side with a courier's account.
- When using dark mode, some companies' logos, (i.e., Amazon) may not be seen properly because the logo has black and the background is also black, so it blends into it.

## Client
- In tracking details map, the courier's location is hardcoded, since obtaining real time location from another device was deemed as not currently possible. Normally, the courier's location would be updated periodically instead of a static marker.
- In tracking details, the courier's name and phone are hardcoded. This could be changed in a future, adding said information to the Room database, but it was not deemed as a priority.
- When adding tracking, the additional instructions field has no actual use, but it was kept because the screen would look too "empty" with only tracking code and alias for the package.

## Courier
- To use the courier functionality, you have to use the following account: ensemble.dear.app@gmail.com, whose password will be sent to the professor's email.
- When a package confirmation is done, the package is no longer on the pending shipments activity, since its state has changed to delivered. However, to be able to test the app correctly, when the app is stopped and run again all packages will reset to their original state, so a previously confirmed package would be in delivery again.
- All packages were created with the "LocalDate.now()" method from "Europe/Madrid"'s timezone, so they could be checked from the courier's pending shipment activity independently of the day they are accessed. Normally, the date would be different depending on the delivery estimation date.
- In delivery details, the receiver's name and phone number are hardcoded. This could be changed in a future, adding said information to the Room database, but it was not deemed as a priority.
- The map route to the package's destination could be updated with a coroutine every "n" seconds, but this was not implemented to avoid spending all the free credit for the Directions API.
- Scanning packages does not do anything else but display the info the QR code contains. For unknown reasons, there are unusual moments when scanning a QR from up close may be unsuccessful, so it is recommended to try again with a farther point of view in case such thing happens.