# Multimedia elements

The presence of multimedia elements in the application is limited to the use of the camera for scanning QR codes identifying the packages to be delivered:

<p align="center">
  <img src="https://github.com/DiegoMartinezVillar/APM-DEAR/assets/55492981/04a2b808-e0d9-43db-bb0e-9758888a39b0" width="100" />
</p>

# Sensorics

- **Gyroscope and rotation**: The use of the gyroscope and the rotation sensors would be desirable to know the physical orientation of the device for the delivery of packages with AR. However, as explained before, it has not been possible to implement this functionality, so it is a desirable but unimplemented use.

- **Magnetometer (position)**: The physical location of the device must be known in order to plot delivery routes.

Also, according to the following slide, the __camera__ and __microphone__ could be considered sensors. We use the camera to scan QR codes for packages. The use of the microphone is given by the possibility of establishing a phone call between the courier and the client. However, it should be noted that this functionality is partially implemented, as the phone numbers are _hardcoded_ and not stored in the database.


<p align="center">
  <img src="https://github.com/DiegoMartinezVillar/APM-DEAR/assets/55492981/586b6d6f-6c25-4e96-80fd-fbbc84bfca36" width="600" />
</p>

# Business Model (Lean Canvas)

<p align="center">
  <img src="https://github.com/DiegoMartinezVillar/APM-DEAR/assets/55492981/eb4155e5-76f0-4924-8b2b-8aad44ca9876" width="1000" />
</p>

# APK and Google Play 

The APK has also been updated to include these new features. It is available [here](https://github.com/DiegoMartinezVillar/APM-DEAR/blob/ffce818f72deb1ec5b27e54cca3190a973b8c3fb/app/build/outputs/apk/debug/app-debug.apk).

Additionally, the application is available on [Google Play](https://play.google.com/store/apps/details?id=ensemble.dear) for download after accepting the [invitation](https://play.google.com/apps/internaltest/4701297119906427713).