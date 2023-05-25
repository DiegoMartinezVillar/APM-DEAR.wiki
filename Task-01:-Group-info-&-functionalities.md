<details open>
    <summary>Initial state</summary>

# Initial state
## Group info
* __Name__: Ensemble
* __Members__: [Eliseo Bao (CEO)](mailto:eliseo.bao@udc.es), [Diego Martínez (CTO)](mailto:diego.martinez.villar@udc.es), [María López (CDO, COO)](mailto:maria.lgarcia@udc.es)
## App info
* __App idea__: The basic idea of the application is to create a real-time tracking service that incorporates augmented reality. It is expected to be used by both delivery personnel and individuals who are expecting a package. A delivery person could use it to scan all the packages that she needs to deliver, so the application would allow her to view augmented reality data about the packages, as well as the optimal route for delivery. Another person who is waiting for the package could see the real-time location of her package on the map.

* __Functionalities__:

    _Courier_

    * Scan code (could be a QR) to view package details via AR
    * Establish efficient route for package delivery and give directions with the help of AR\
![example_3](https://user-images.githubusercontent.com/55492981/220965862-9e49092c-4dbe-4c8f-8aa6-5006397f1c4f.gif)
    * Sort packages easily by scanning QR code\
![example_5](https://user-images.githubusercontent.com/55492981/220965865-185249ad-caac-45b6-9fb7-4b3443d0b7f2.png)


    _Client_

    * View real-time location of one or multiple packages\
![example_1](https://user-images.githubusercontent.com/55492981/220965853-507348ff-ff91-448e-b8da-0bb95b20c38a.gif)

    * Set and receive alarms and notifications in multiple channels (native mobile notification, text message, email, social media...) of a package
    * Customize time range of package arrival, pick-up point and notes/instructions for the courier (chat)

* __Critical & non-critical tasks__:

    _Critical_
    * Map visualization and integration with ARCore -> Diego
    * Plan delivery route -> Eliseo
    * View of package details and route using AR -> Diego
    * Display of package location -> Eliseo

    _Non-critical_
    * Notifications: creation and customization -> María
    * Integration with social media -> María
    * Client customization of package delivery: leave at door, call before arrival... -> María
    * Design cohesive appearance, including color palette, icons, charts, images... -> All
    * Optimize UX -> All
    * Chat with courier -> TBD
</details>

---

<details open>
    <summary>Final state</summary>

# Final state
## Group info
* __Name__: Ensemble
* __Members__: [Eliseo Bao (CEO, CXO)](mailto:eliseo.bao@udc.es), [Diego Martínez (CTO)](mailto:diego.martinez.villar@udc.es), [María López (CDO, COO)](mailto:maria.lgarcia@udc.es)
## App info
* __App idea__: The basic idea of the application is to create a real-time tracking service that incorporates augmented reality. It is expected to be used by both delivery personnel and individuals who are expecting a package. A delivery person could use it to scan all the packages that she needs to deliver, so the application would allow her to view augmented reality data about the packages, as well as the optimal route for delivery. Another person who is waiting for the package could see the real-time location of her package on the map.

* __Functionalities__:

    _Courier_
    * Scan QR code to view package details
    * Check package delivery information
    * Check route for package delivery
    * Confirm a package delivery

    _Client_
    * Add delivery packages to track their details and route
    * Remove packages from current tracking
    * View real-time location of one or multiple packages\
![example_1](https://user-images.githubusercontent.com/55492981/220965853-507348ff-ff91-448e-b8da-0bb95b20c38a.gif)

    _Common_
    * Log in with Google authentication
    * Check past trackings/deliveries on user profile
    * Enable moving to phone call app to contact the client/courier
    * Log out

* __Critical & non-critical tasks__:

    _Critical_
    * Map visualization -> Diego
    * Plan delivery route -> Diego
    * Display of package location -> Diego
    * Database with package information -> María

    _Non-critical_
    * Design cohesive appearance, icons, charts, images... -> All
    * Design and apply color palette -> Eliseo
    * Optimize UX -> Eliseo, Diego
</details>