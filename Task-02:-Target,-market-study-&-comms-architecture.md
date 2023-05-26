<details>
    <summary>Initial state</summary>

# Initial state
## Target
The target client for this application will be composed of __individuals from ages mainly ranging from 16 to 50 years__, with __no clear distinction of gender or race__. However, it is expected that the __socio-economic status will be around middle and upper income__, since lower rents are not common purchasers in this application domain.

## Market study
There are now a multitude of mobile applications for tracking package shipments. However, we focus on 5 of the most prominent ones. They are the following:

### 17Track

Available for [Android](https://play.google.com/store/apps/details?id=yqtrack.app&cjevent=e765d2ebb39711ed825300a00a18b8f9) and [iOS](https://apps.apple.com/us/app/all-in-one-package-tracking/id1004956012).

17Track simplifies deliveries and logistics by displaying location information and delivery status for over 700 shipping carriers in a customizable interface. To use the app, you will need to create an account and it also offers push notifications for updated parcel statuses.

The app comes in both free and premium versions. The free version allows you to monitor up to 40 packages simultaneously, while the Standard plan offers a 100 tracking quota limit for $2.99 per month and the Premium plan offers a 200 tracking quota limit for $4.99 per month.

![image](https://user-images.githubusercontent.com/55492981/220968011-9e24002a-2484-44ae-affa-43e06b032662.png)

### AfterShip Package Tracker

Available for [Android](https://play.google.com/store/apps/details?id=com.aftership.AfterShip&cjevent=5ed8ffd1b39811ed82eb00ac0a18ba74) and [iOS](https://apps.apple.com/cy/app/aftership-package-tracker/id507014023).

With AfterShip, you can receive real-time alerts about your delivery by simply entering a tracking number and carrier details.

The app makes it easy to track shipments with over 700 couriers, set up notifications as packages pass through various checkpoints, and view progress on maps. You can also import tracking numbers directly from your linked email account. AfterShip is free for personal use.

![image](https://user-images.githubusercontent.com/55492981/220968153-895ad7cb-40f6-45f4-8f84-1f392697ca5d.png)

### Pkge.net

Available for [Android](https://play.google.com/store/apps/details?id=net.pkge.pkge&cjevent=8e989d75b39811ed802d18630a18ba72) and [iOS](https://apps.apple.com/in/app/parcel-tracking-pkge-net/id1397865865?mt=8&ign-mpt=uo%3D4).

Pkge.net is a useful app that offers accurate and unified information on domestic and international shipments across 700+ carriers, including FedEx, USPS, and DHL.

You can track the delivery status of your packages in real-time from within the app, and it also supports automatic search and import of tracking numbers from popular e-commerce platforms like Amazon and eBay.

The free version of the app displays ads and allows you to track up to 15 parcels simultaneously. You can get location updates with manual track-code inputs and estimated delivery dates. For access to premium features like push notifications and unlimited tracking, you can choose to pay for an annual subscription or make a one-time purchase.

![image](https://user-images.githubusercontent.com/55492981/220968251-8f5d5126-9d59-4c02-8882-aaab7c959c9d.png)

### TrackChecker

Available for [Android](https://play.google.com/store/apps/details?id=com.metalsoft.trackchecker_mobile&cjevent=ba4031f0b39811ed836149b80a18b8f7) and [iOS](https://apps.apple.com/us/app/trackchecker-package-tracker/id576182327).

TrackChecker provides a unified interface for tracking packages in real-time from over 600 postal services worldwide. To use the app, you need to configure it for supported carriers based on your location. The app offers various sorting modes for shipment tracking by events, description, alert dates, and more.

You can easily add track codes manually and set up color-coded tracking labels to receive alerts for a specified duration. Other features include auto-detection of carriers (where possible), barcode scanner support, and an "on-the-way" days counter.

TrackChecker is free for personal use, with optional in-app purchases available for donation purposes.

![image](https://user-images.githubusercontent.com/55492981/220968373-d47664d4-e0b8-4212-84cd-187834f2d958.png)

### Parcels

Available for [Android](https://play.google.com/store/apps/details?id=com.brightstripe.parcels&cjevent=cb335c7bb39811ed802d18630a18ba72) and [iOS](https://apps.apple.com/us/app/packages-track-your-parcels/id1229071393).

Parcels provides a clean and convenient user interface for tracking your orders from multiple postal and courier services. You can add track-codes manually or via barcodes and the app also supports auto-detection of carriers and automatic ID of tracking numbers from your clipboard.

In addition to manual tracking, the app offers the ability to import orders from popular shopping websites like Amazon and eBay. The tracking interface can be customized with sorting filters available in the settings.

The app comes in a free version that displays ads and has a cap on tracking quotas. For an ad-free experience with automatic push notifications and unlimited package tracking, you can upgrade to the premium version through monthly or annual subscriptions.

![image](https://user-images.githubusercontent.com/55492981/220970109-960bd764-a3d3-401e-8be1-575e1ec73d26.png)

### Main conclusion

All these applications are similar in their basic functionalities. deAR provides these utilities as well, but also seeks to be useful for both the delivery person and the person waiting for the package, something that differentiates it from the others. Also a differentiating factor is the use of AR technologies to assist the delivery, as well as real-time tracking for ALL deliveries.

## Communications architecture
An initial approach could be as follows:

![comms_architecture](https://user-images.githubusercontent.com/71774266/220919392-6a52722b-df33-4b4f-8d31-4fdba40156e1.png)

The system is designed to communicate with two types of users, couriers and package recipients. This involves sending status updates, delivery confirmations, and other relevant information to couriers and recipients via the system's user interface and the messaging platform.

In addition to interfacing with various APIs for social media and data sources, the system also integrates with three Google services:

* **Google Maps**: The integration with Google Maps is used to provide location-based services, such as real-time tracking of couriers and packages, optimizing delivery routes, and providing directions to package recipients.

* **ARCore**: The integration with ARCore, which is a platform for building augmented reality (AR) experiences, is used to enhance the user experience of the system. For example, the system uses ARCore to overlay delivery information onto a live camera feed, allowing delivery drivers to easily find the correct recipient.

* **Gmail**: The integration with Gmail is used to manage email communications between the system and clients, such as sending order confirmations, delivery notifications, and support messages.

</details>

---

<details open>
    <summary>Final state</summary>

# Final state

## Target
The target client for this application will be composed of __individuals from ages mainly ranging from 16 to 50 years__, with __no clear distinction of gender or race__. However, it is expected that the __socio-economic status will be around middle and upper income__, since lower rents are not common purchasers in this application domain.

## Market study
There are now a multitude of mobile applications for tracking package shipments. However, we focus on 5 of the most prominent ones. They are the following:

### 17Track

Available for [Android](https://play.google.com/store/apps/details?id=yqtrack.app&cjevent=e765d2ebb39711ed825300a00a18b8f9) and [iOS](https://apps.apple.com/us/app/all-in-one-package-tracking/id1004956012).

17Track simplifies deliveries and logistics by displaying location information and delivery status for over 700 shipping carriers in a customizable interface. To use the app, you will need to create an account and it also offers push notifications for updated parcel statuses.

The app comes in both free and premium versions. The free version allows you to monitor up to 40 packages simultaneously, while the Standard plan offers a 100 tracking quota limit for $2.99 per month and the Premium plan offers a 200 tracking quota limit for $4.99 per month.

![image](https://user-images.githubusercontent.com/55492981/220968011-9e24002a-2484-44ae-affa-43e06b032662.png)

### AfterShip Package Tracker

Available for [Android](https://play.google.com/store/apps/details?id=com.aftership.AfterShip&cjevent=5ed8ffd1b39811ed82eb00ac0a18ba74) and [iOS](https://apps.apple.com/cy/app/aftership-package-tracker/id507014023).

With AfterShip, you can receive real-time alerts about your delivery by simply entering a tracking number and carrier details.

The app makes it easy to track shipments with over 700 couriers, set up notifications as packages pass through various checkpoints, and view progress on maps. You can also import tracking numbers directly from your linked email account. AfterShip is free for personal use.

![image](https://user-images.githubusercontent.com/55492981/220968153-895ad7cb-40f6-45f4-8f84-1f392697ca5d.png)

### Pkge.net

Available for [Android](https://play.google.com/store/apps/details?id=net.pkge.pkge&cjevent=8e989d75b39811ed802d18630a18ba72) and [iOS](https://apps.apple.com/in/app/parcel-tracking-pkge-net/id1397865865?mt=8&ign-mpt=uo%3D4).

Pkge.net is a useful app that offers accurate and unified information on domestic and international shipments across 700+ carriers, including FedEx, USPS, and DHL.

You can track the delivery status of your packages in real-time from within the app, and it also supports automatic search and import of tracking numbers from popular e-commerce platforms like Amazon and eBay.

The free version of the app displays ads and allows you to track up to 15 parcels simultaneously. You can get location updates with manual track-code inputs and estimated delivery dates. For access to premium features like push notifications and unlimited tracking, you can choose to pay for an annual subscription or make a one-time purchase.

![image](https://user-images.githubusercontent.com/55492981/220968251-8f5d5126-9d59-4c02-8882-aaab7c959c9d.png)

### TrackChecker

Available for [Android](https://play.google.com/store/apps/details?id=com.metalsoft.trackchecker_mobile&cjevent=ba4031f0b39811ed836149b80a18b8f7) and [iOS](https://apps.apple.com/us/app/trackchecker-package-tracker/id576182327).

TrackChecker provides a unified interface for tracking packages in real-time from over 600 postal services worldwide. To use the app, you need to configure it for supported carriers based on your location. The app offers various sorting modes for shipment tracking by events, description, alert dates, and more.

You can easily add track codes manually and set up color-coded tracking labels to receive alerts for a specified duration. Other features include auto-detection of carriers (where possible), barcode scanner support, and an "on-the-way" days counter.

TrackChecker is free for personal use, with optional in-app purchases available for donation purposes.

![image](https://user-images.githubusercontent.com/55492981/220968373-d47664d4-e0b8-4212-84cd-187834f2d958.png)

### Parcels

Available for [Android](https://play.google.com/store/apps/details?id=com.brightstripe.parcels&cjevent=cb335c7bb39811ed802d18630a18ba72) and [iOS](https://apps.apple.com/us/app/packages-track-your-parcels/id1229071393).

Parcels provides a clean and convenient user interface for tracking your orders from multiple postal and courier services. You can add track-codes manually or via barcodes and the app also supports auto-detection of carriers and automatic ID of tracking numbers from your clipboard.

In addition to manual tracking, the app offers the ability to import orders from popular shopping websites like Amazon and eBay. The tracking interface can be customized with sorting filters available in the settings.

The app comes in a free version that displays ads and has a cap on tracking quotas. For an ad-free experience with automatic push notifications and unlimited package tracking, you can upgrade to the premium version through monthly or annual subscriptions.

![image](https://user-images.githubusercontent.com/55492981/220970109-960bd764-a3d3-401e-8be1-575e1ec73d26.png)

### Main conclusion

All these applications are similar in their basic functionalities. deAR provides these utilities as well, but also seeks to be useful for both the delivery person and the person waiting for the package, something that differentiates it from the others.

## Communications architecture
The final approach was the following:

![coms_arquitect](https://github.com/DiegoMartinezVillar/APM-DEAR/assets/55492981/1d7389c7-4c7d-4a93-b488-14ae3f8e1e31)


The system is designed to communicate with two types of users, couriers and package recipients.

In addition to interfacing with various APIs for data sources, the system also integrates with the following Google services:

* **Google Maps**: The integration with Google Maps is used to provide location-based services, such as real-time tracking of couriers and packages, optimizing delivery routes, and providing directions to package recipients.

* **Google OAuth**: This service is used to enable logging in with an existent Google account so the user does not have to register to use the app.

</details>