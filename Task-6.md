# Division into components (and relationships)

_for each activity: description of its status, general tasks to be performed in each case_

* **AddTracking:**
  
Activity with an input field to fetch an existing package delivery, which can be customized with an alias, and a button that adds said delivery to the client current trackings.

After adding the package, the user is returned to the `Current Trackings` activity.

* **ARDelivery:**
* **ARScanner:**
* **Chat:**
* **Client Log In:**
  
Activity for client Log In. It has two input fields, one for the email and one for the password. By clicking on the `Log In` button, if the credentials are correct, the user is taken to the `CurrentTrackings` activity. in case the account does not exist or there is a problem with the credentials, an appropriate error message will be given. alternatively, three other flows are considered:
* by pressing the log_IN_WITH_GOOGLE button, a view for logging in with this type of account is opened.
* by clicking on the ARE_YOU_AUTHORIZED button, the user moves to the ACTIVITY activity.
* by pressing the sign_UP button, the user moves to the SIGN_UP activity.

* **Client Sign Up:**
* **Client Tracking Details:**
  
  Activity with the details of a package with its basic information, the delivery status, scheduled arrival date, a button to view the package's location on a map and a section with the courier's contact details, which enables you to call him or chat with him.

  Upon clicking on the "Locate" button, the user is redirected to the `Client Tracking Details Map` activity.

  If the chat button is clicked, the user is redirected to the `Chat` activity.
* **Client Tracking Details Map:**

  Activity with the basic details of a package and a section with the courier's contact details, similar to `Client Tracking Details`, with a map with the package's live location.

  If the chat button is clicked, the user is redirected to the `Chat` activity.
* **Courier Log In:**
* **Courier Tracking Details:**
* **Courier Tracking Details Map:**
* **Current Trackings:**
* **Delivery Confirmation:**
* **Pending Shipments:**
* **Profile:**

# Division into fragments

## Client

* **Log In:** no fragment required.
* **Sign Up:** no fragment required.
* **Current Trackings:** the entire screen is a single fragment containing several items.
* **Tracking Details:** the central part of the screen is a fragment that changes its state as the real shipment does.
* **Tracking Details Map:** the central part of the screen is a fragment with a map that changes its state showing the real time location of the shipment.
* **Add Tracking:** no fragment required.

## Courier
* **Log In:** no fragment required.
* **Pending Shipments:** the entire screen is a single fragment containing several items.
* **Tracking Details:** the central part of the screen is a fragment that changes its state as the real shipment does.
* **Tracking Details Map:** the central part of the screen is a fragment with a map that changes its state showing the real time location of the shipment.
* **AR Delivery:** the entire screen is a single fragment with a map.
* **AR Scanner:** no fragment required.
* **Delivery Confirmation:** central part of the screen (where the client has to sign) is a fragment.

## Common
* **Profile:** the screen has a fragment with the customer's shipment history.
* **Chat:** no fragment required.
* **Side Menu:** no fragment required.