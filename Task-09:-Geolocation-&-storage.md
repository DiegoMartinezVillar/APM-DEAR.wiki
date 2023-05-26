<details>
    <summary>Initial state</summary>

# Initial state

## Geolocation
Geolocation functionality was previously implemented and commented in the previous task (Task 8).

Quoting said task: `Currently, only the map in CourierTrackingDetailsMap has been implemented, since the corresponding client map (ClientTrackingDetailsMap) will be fairly similar to the courier one, so it was preferred focusing on developing only one class and then merge the changes into the missing map when the delivery logic is properly implemented.`

Delivery logic is still pending, so changes in this regard have not been implemented yet.

## Storage

A basic implementation of Room has been done which creates a minimally functional database. In particular, authorised distributors can be added and basic package handling can be carried out. More progress on this aspect will be made later.

## Additional
After analyzing the priority and feasibility of the features to be implemented, we have selected those that are of the highest priority with acceptable feasibility. 

### QR Scan functionality implemented (Issue [#40](https://github.com/DiegoMartinezVillar/APM-DEAR/issues/40)).


The scanner can be tested with the following QR codes:

<img src="https://user-images.githubusercontent.com/71774266/236280999-eac04c87-8b7e-4f7e-99bc-05b1035842d2.png" width="200" height="200">
<img src="https://user-images.githubusercontent.com/71774266/236281143-21ba3b83-33e5-47a2-9186-eee94e2c2c0f.png" width="200" height="200">

In this case, a popup window is shown for each of the QRs on screen. Both popups might overlap, so one is shown on top of the other and the top one is removed when tapped outside of itself.


### CRUD Tracking (Issue [#43](https://github.com/DiegoMartinezVillar/APM-DEAR/issues/43)) (Branch [feature/database_structure](https://github.com/DiegoMartinezVillar/APM-DEAR/tree/feature/database_structure)).

We implemented a Room Database for the back-end storage of the app, creating tables for the packages, company and client. Some CRUD functionality was implemented, like the list view of some preloaded packages.


### Courier auth implemented (Issue [#39](https://github.com/DiegoMartinezVillar/APM-DEAR/issues/39)) (Branch [feature/courier_auth](https://github.com/DiegoMartinezVillar/APM-DEAR/tree/feature/courier_auth)).

The emails that can log in as Couriers have been restricted. To do this, we used the Room storage implementation and created a table that stores authorized emails for courier log in. In this way, a courier account will only be able to log in as a courier, not as a client.

## New APK

The APK has also been updated to include these new features. It is available [here](https://github.com/DiegoMartinezVillar/APM-DEAR/blob/54c26a95138f1964b0d62c266d4f73d5ec669ea4/app/build/outputs/apk/debug/app-debug.apk).

</details>

***

<details open>
    <summary>Final state</summary>

# Final state

## Geolocation
Geolocation functionality was implemented as implied in the previous task (Task 8).

In ClientTrackingDetailsMap, the selected package is displayed and a route from the courier to the destination is drawn.

In CourierTrackingDetailsMap, all delivery packages are displayed and a route from the current location to the delivery destination is drawn.


### Storage (Issue [#43](https://github.com/DiegoMartinezVillar/APM-DEAR/issues/43))

We implemented a Room Database for the back-end storage of the app, creating tables for the packages, deliveries and courier, with the corresponding DAO and Repository files. The app is preloaded with some packages, available in the file [AppDatabase.kt](https://github.com/DiegoMartinezVillar/APM-DEAR/blob/master/app/src/main/java/ensemble/dear/database/AppDatabase.kt). The following functionalities are implemented:

#### Client

* Add new Tracking for an existing Package, including its number and an alias selected by the client.
* Display current trackings for the client in scrollable list.
* Delete tracking for the client, updating their list of current trackings.
* Display data of selected tracking in the client's list of current trackings, in all screens where it's necessary (detail page, detail with map page).
* Display past trackings for the client in scrollable list, including only the ones that were tracked in the app before.

#### Courier

* Display today's pending shipments for the courier in scrollable list. 
* Display data of selected shipment in the courier's list of pending shipments, in all screens where it's necessary (detail page, detail with map page, delivery confirmation page).
* Display past deliveries done by the courier in scrollable list.
* Save confirmation signature in database, changing the state of the package to "DELIVERED".


The signature is saved in the database in a Hexadecimal String (ByteArray) like in the screenshot below, which shows the Room Database via the _App Inspection_ option.

![Signature saved in Room database](https://github.com/DiegoMartinezVillar/APM-DEAR/assets/55807153/16d7e904-b31f-45f3-99ca-0c25ed7073e6)

The signature is stored but not used in the app. However, it can be transformed back into the original signature taking the string, converting it to Base64 and converting its output to an image. For example, [this website](https://cryptii.com/pipes/base64-to-hex) allows an input of hexadecimal string (which represents the image bytes) in the right column, transforming it to Base64 in the left column. That Base64 text can in turn be converted through [this other website](https://codebeautify.org/base64-to-image-converter) to the original image, as shown in the image below.

<p align="center">
  <img src="https://github.com/DiegoMartinezVillar/APM-DEAR/assets/55807153/ad9c7584-bde1-4756-8219-f82eb2a3c183" width="500" />
</p>

Another possible page for the conversion is [this codepen](https://codepen.io/abdhass/full/jdRNdj), that transforms a hexadecimal string directly to the corresponding image, producing the same output as the other websites..


<p align="center">
  <img src="https://github.com/DiegoMartinezVillar/APM-DEAR/assets/55807153/5968597e-9ab8-4661-a394-027e1c832425" width="500" />
</p>



</details>