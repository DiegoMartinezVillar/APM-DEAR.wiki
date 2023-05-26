<details>
    <summary>Initial state</summary>

# Initial state

## Background tasks
It is needed to use a coroutine to get the data for map displaying. Currently, only the map in CourierTrackingDetailsMap has been implemented, since the corresponding client map (ClientTrackingDetailsMap) will be fairly similar to the courier one, so it was preferred focusing on developing only one class and then merge the changes into the missing map when the delivery logic is properly implemented.

## Additional
LogIn with Google has been implemented, as well as session management from the side menu. The [APK](https://github.com/DiegoMartinezVillar/APM-DEAR/blob/855619f06126db8de4aa801d762dfa349fad0f78/app/build/outputs/apk/debug/app-debug.apk) has also been updated to include this new feature.

</details>

***

<details open>
    <summary>Final state</summary>

# Final state

## Background tasks
It is needed to use a coroutine to get the data for map displaying. Both maps in ClientTrackingDetailsMap and CourierTrackingDetailsMap have been implemented.

Also, async tasks are used to perform insertion operations into the Room database.

## Additional
LogIn with Google has been implemented, as well as session management from the side menu. The [APK](https://github.com/DiegoMartinezVillar/APM-DEAR/blob/855619f06126db8de4aa801d762dfa349fad0f78/app/build/outputs/apk/debug/app-debug.apk) has also been updated to include this new feature.

</details>
