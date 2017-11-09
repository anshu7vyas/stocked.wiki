## Function under test: Add an item to track

#### Test Objectives:

Test that home fragment core features are functioning properly

#### Hardware and Software setup:

User has Stocked! Application installed on their device.

#### Test Cases:

- Home Tab

| Test Cases | Expected Result | PASS/FAIL|
|------------|-----------------|----------|
|1. Click on Floating Action Button in the Home Tab.|Opens the Add new item activity.|      |
|2. Select Item category - ```Green vegetables```, input Item Name - ```Spinach```and expiry date - ```12/31/2015```, and click on check button at bottom right.|The item gets added to the home tab.|       |
|3. Add another item -> Category - ```Dishes```, item name - ```pasta```, expiry date - ```(tomorrow, i.e, 1 day)```, and click check button at bottom right.|The item gets added to the home tab, sets notification alert in the notification bar.|      |
|4. Check the Timeline Tab. | ```Spinach``` and ```pasta``` are both flagged as ```STOCKED```|       |
|4. Click on the Notification (```Item(s) about to expire```)|opens the app again with AlertDialogBox.|       |
|5. Choose "expired" on dialog box | The item gets removed from the home tab/flag gets updated in Timeline Tab from ```STOCKED``` to ```EXPIRED```|      |
|5. Hold the item - ```Spinach``` (onLongPress) in the home tab|Opens an AlertDialogbox with options to choose expired or consumed or delete the item.|       |
|6. Choose “consumed” on dialog box |The item gets removed/Flag gets updated in Timeline Tab from ```STOCKED``` to ```CONSUMED```|      |


