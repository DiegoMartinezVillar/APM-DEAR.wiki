# Initial state

## Geolocation
Geolocation functionality was previously implemented and commented in the previous task (Task 8).

Quoting said task: `Currently, only the map in CourierTrackingDetailsMap has been implemented, since the corresponding client map (ClientTrackingDetailsMap) will be fairly similar to the courier one, so it was preferred focusing on developing only one class and then merge the changes into the missing map when the delivery logic is properly implemented.`

Delivery logic is still pending, so changes in this regard have not been implemented yet.

## Storage

TODO @mariaisblue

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

***
# Final state

## Geolocation
Geolocation functionality was previously implemented and commented in the previous task (Task 8).

Quoting said task: `Currently, only the map in CourierTrackingDetailsMap has been implemented, since the corresponding client map (ClientTrackingDetailsMap) will be fairly similar to the courier one, so it was preferred focusing on developing only one class and then merge the changes into the missing map when the delivery logic is properly implemented.`

Delivery logic is still pending, so changes in this regard have not been implemented yet.

## Storage

TODO @mariaisblue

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