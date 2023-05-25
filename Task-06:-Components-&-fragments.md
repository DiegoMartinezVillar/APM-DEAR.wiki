<details>
    <summary>Initial state</summary>

# Initial state

## Division into components (and relationships)

* **AddTracking:**
  
  Activity with an input field to fetch an existing package delivery, which can be customized with an alias, and a button that adds said delivery to the client current trackings.

  After adding the package, the user is returned to the `CurrentTrackings` activity.

* **ARDelivery:**

  Activity that displays the AR route to the selected package, helping the courier reach the destination.

* **ARScanner:**

  Activity that shows the user's back camera and allows the user to scan multiple package codes and show its info via AR. The app will automatically sort the packages to optimize the delivery route for the courier. There's a `camera` button that, if clicked, freezes the camera to easily read the info of a package easily.

* **Chat:**

  The activity view is common to the courier and the client. It has an input field to write messages and a button to send them. It is accessed from both `CourierTrackingDetails` and `ClientTrackingDetails`, allowing the user to return to this activity.

* **ClientLogIn:**
  
  Activity for client Log In. It has two input fields, one for the email and one for the password. By clicking on the `Log In` button, if the credentials are correct, the user is taken to the `CurrentTrackings` activity. In case the account does not exist or there is a problem with the credentials, an appropriate error message will be given.

  Alternatively, three other flows are considered:

    (1) By clicking the `Log In With Google` button, a view for logging in with this type of account is opened

    (2) By clicking the `Are you an authorized courier?` button, the user moves to the `CourierLogIn` activity

    (3) By clicking the `Sign Up` button, the user moves to the `ClientSignUp` activity.

* **ClientSignUp:**
  
  The activity has two input fields, one for the e-mail address and one for the password. By clicking on the `Sign Up` button, a user account is created and user is directed to `ClientCurrentTrackings` (which will be empty at the time of registration).

* **ClientTrackingDetails:**
  
  Activity with the details of a package with its basic information, the delivery status, scheduled arrival date, a button to view the package's location on a map and a section with the courier's contact details, which enables you to call him or chat with him.

  Upon clicking on the `Locate` button, the user is redirected to the `ClientTrackingDetailsMap` activity.

  If the chat button is clicked, the user is redirected to the `Chat` activity.
* **ClientTrackingDetailsMap:**

  Activity with the basic details of a package and a section with the courier's contact details, similar to `ClientTrackingDetails`, with a map with the package's live location.

  If the chat button is clicked, the user is redirected to the `Chat` activity.
* **CourierLogIn:**

  The activity has two input fields, one for the e-mail and one for the password. By clicking on the `Log In` button, the courier is directed to `PendingShipments`.

* **CourierTrackingDetails:**

  Activity with the details of a delivery with its basic information such as the address, the receiver's name, phone number... It also includes a button to view the delivery route on a map and a section with the receiver's contact details, which enables you to call him or chat with him.

  Upon clicking the `Confirm` button, the user is redirected to the `DeliveryConfirmation` activity.

  If the chat button is clicked, the user is redirected to the `Chat` activity.
* **CourierTrackingDetailsMap:**

  Activity with the basic details of a package and a section with the receiver's contact details, similar to `CourierTrackingDetails`, with a map with the delivery route.

  Upon clicking the `Confirm` button, the user is redirected to the `DeliveryConfirmation` activity.

  If the chat button is clicked, the user is redirected to the `Chat` activity.
* **CurrentTrackings:**

  Activity with a list of the user's monitored trackings, each of them with its details and an `x` (delete) button. Additionally, there's a `+` (add) button.

  If the `+` button is clicked, the user is redirected to the `AddTracking` activity.

  If the `x` button of one tracking is clicked, a modal dialog window is shown, giving the user the option to confirm the deletion of the tracking or cancel it.

  If the activity's tracking code is clicked, the user is redirected to the `ClientTrackingDetails` corresponding activity.

* **DeliveryConfirmation:**

  Activity in which the delivery confirmation is done using the receiver's signature.

  Upon clicking the `Clear` button, any content inside the signature's container will be removed.

  Upon clicking the `Confirm` button, the user is redirected to the `PendingShipments` activity.

* **PendingShipments:**

  Activity with a list of the courier's next deliveries, grouped by route, with a `Scan` button.

  If the activity's tracking code is clicked, the user is redirected to the `CourierTrackingDetails` corresponding activity.

  If the `Scan` button is clicked, the user is redirected to the `ARScanner` activity.

* **Profile:**

  The `Profile` activity is accessible from the side menu. It displays information about the user in the form of name, email and past trackings history. From each of the history entries, the `ClientTrackingDetails` activity can be accessed.

## Division into fragments

### Client

* **Log In:** no fragment required.
* **Sign Up:** no fragment required.
* **Current Trackings:** the entire screen is a single fragment containing several items which are fragments as well.
* **Tracking Details:** the central part of the screen is a fragment that changes its state as the real shipment does.
* **Tracking Details Map:** the central part of the screen is a fragment with a map that changes its state showing the real time location of the shipment.
* **Add Tracking:** no fragment required.

### Courier
* **Log In:** no fragment required.
* **Pending Shipments:** the entire screen is a single fragment containing several items which are fragments as well.
* **Tracking Details:** the central part of the screen is a fragment that changes its state as the real shipment does.
* **Tracking Details Map:** the central part of the screen is a fragment with a map that changes its state showing the real time location of the shipment.
* **AR Delivery:** the entire screen is a single fragment with a map.
* **AR Scanner:** no fragment required.
* **Delivery Confirmation:** the central part of the screen, where the client has to sign, is a fragment.

### Common
* **Profile:** the screen has a fragment with the customer's shipment history.
* **Chat:** no fragment required.
* **Side Menu:** no fragment required.

</details>

***

<details open>
    <summary>Final state</summary>

# Final state

## Division into components (and relationships)

* **AddTracking:**
  
  Activity with an input field to fetch an existing package delivery, which can be customized with an alias, and a button that adds said delivery to the client current trackings.

  After adding the package, the user is returned to the `CurrentTrackings` activity.

* **ARScanner:**

  Activity that shows the user's back camera and allows the user to scan multiple package QR codes and show its info.There's a `camera` button that, if clicked, shows the QRs information on screen.

* **ClientLogIn:**
  
  Activity for client and courier log in via Google OAuth. In case there is a problem with the credentials, an appropriate error message will be given.

  By clicking the `Log In With Google` or the `Are you an authorized courier?` button, a view for logging in with this type of account is opened.
  Both client and courier use Google's OAuth, but a normal client cannot log in as a courier and neither can a courier log in as a client.

  Considering the authorization was correct, two flows are considered:

  (1) Logging in as a client, the user is redirected to the `CurrentTrackings` activity.

  (2) Logging in as a courier, the user is redirected to the `PendingShipments` activity.

* **CurrentTrackings:**

  Activity with a list of the user's monitored trackings, each of them with its details and an `x` (delete) button. Additionally, there's a `+` (add) button.

  If the `+` button is clicked, the user is redirected to the `AddTracking` activity.

  If the `x` button of one tracking is clicked, a modal dialog window is shown, giving the user the option to confirm the deletion of the tracking or cancel it.

  If the activity's card is clicked, the user is redirected to the `ClientTrackingDetails` corresponding activity.

* **ClientTrackingDetails:**
  
  Activity with the details of a package with its basic information, the delivery status, scheduled arrival date, a button to view the package's location on a map and a section with the courier's contact details, which enables you to call him upon clicking on its phone number.

  If the package state is in delivery, upon clicking on the `Locate` button, the user is redirected to the `ClientTrackingDetailsMap` activity.

* **ClientTrackingDetailsMap:**

  Activity with the basic details of a package and a section with the courier's contact details, similar to `ClientTrackingDetails`, with a map with the package's live location.

* **PendingShipments:**

  Activity with a list of the courier's next deliveries, grouped by route, with a `Scan` button.

  If the activity's tracking code is clicked, the user is redirected to the `CourierTrackingDetails` corresponding activity.

  If the `Scan` button is clicked, the user is redirected to the `ARScanner` activity.

* **CourierTrackingDetails:**

  Activity with the details of a delivery with its basic information such as the address, the receiver's name, phone number... It also includes a button to view the delivery route on a map and a section with the receiver's contact details, which enables you to call him upon clicking on its phone number.

  Upon clicking the `Confirm` button, the user is redirected to the `DeliveryConfirmation` activity.

* **CourierTrackingDetailsMap:**

  Activity with the basic details of a package and a section with the receiver's contact details, similar to `CourierTrackingDetails`, with a map with the delivery route.

  If the map's `current location` button is pressed, the route to the package is refreshed taking into account the new position of the courier.

  Upon clicking the `Confirm` button, the user is redirected to the `DeliveryConfirmation` activity.

* **DeliveryConfirmation:**

  Activity in which the delivery confirmation is done using the receiver's signature.

  Upon clicking the `Clear` button, any content inside the signature's container will be removed.

  Upon clicking the `Confirm` button, the user is redirected to the `PendingShipments` activity.

* **Profile:**

  The `Profile` activity is accessible from the side menu. It displays information about the user in the form of name, email and past trackings history. From each of the history entries, the `ClientTrackingDetails` activity can be accessed.

## Division into fragments

### Client
* **Current Trackings:** the entire screen uses a fragment container to insert the trackings in.
* **Tracking Details:** no fragment required.
* **Tracking Details Map:** the central part of the screen is a fragment to use the map.
* **Add Tracking:** no fragment required.

### Courier
* **Pending Shipments:** the entire screen uses a fragment container to insert the deliveries in.
* **Tracking Details:** no fragment required.
* **Tracking Details Map:** the central part of the screen is a fragment to use the map.
* **AR Scanner:** no fragment required.
* **Delivery Confirmation:** no fragment required.

### Common
* **Log In:** no fragment required.
* **Profile:** the screen has a fragment with the customer/courier's tracking/shipment history.
* **Side Menu:** no fragment required.
</details>