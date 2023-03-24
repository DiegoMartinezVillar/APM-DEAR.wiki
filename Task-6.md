# Division into components (and relationships)

_for each activity: description of its status general tasks to be performed in each case_

* **AddTracking:**:
* **ARDelivery:**:
* **ARScanner:**:
* **Chat:**:
* **Client Log In:**:
* **Client Sign Up:**:
* **Client Tracking Details:**:
* **Client Tracking Details Map:**:
* **Courier Log In:**:
* **Courier Tracking Details:**:
* **Courier Tracking Details Map:**:
* **Current Trackings:**:
* **Delivery Confirmation:**:
* **Pending Shipments:**:
* **Profile:**:

# Division into fragments

## Client

* **Log In:** no fragment required.
* **Sign Up:** no fragment required.
* **Current Trackings:** the entire screen is a single fragment containing several items.
* **Tracking Details:** the central part of the screen is a fragment that changes its state as the real shipment does.
* **Tracking Details Map:** the central part of the screen is a fragment that changes its state showing the real time location of the shipment.
* **Add Tracking:** no fragment required.

## Courier
* **Log In:** no fragment required.
* **Pending Shipments:** the entire screen is a single fragment containing several items.
* **Tracking Details:** the central part of the screen is a fragment that changes its state as the real shipment does.
* **Tracking Details Map:** the central part of the screen is a fragment that changes its state showing the real time location of the shipment.
* **AR Delivery:** no fragment required.
* **AR Scanner:** no fragment required.
* **Delivery Confirmation:** central part of the screen (where the client has to sign) is a fragment.

## Common
* **Profile:** the screen has a fragment with the customer's shipment history.
* **Chat:** no fragment required.
* **Side Menu:** no fragment required.