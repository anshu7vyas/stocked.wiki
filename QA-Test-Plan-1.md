##Function under test: Add an item to track

####Test Objectives:

Test that home fragment core features are functioning properly

####Hardware and Software setup:

User has Stocked! Application installed on their device.

####Test Cases:

- Home Tab

| Test Cases | Expected Result | PASS/FAIL|
|------------|-----------------|----------|
|1. Click on Floating Action Button in the Home Tab.|Opens the Add new item activity.|      |
|2. Select Item category - ```Green vegetables```, input Item Name - ```Spinach```and expiry date - ```12/31/2015```, and click on check button at bottom right.|The item gets added to the home tab.|       |
|3. Hold the item (onLongPress)|Opens an AlertDialogbox with options to choose expired or consumed or delete the item.|       |
|4. Choose “consumed”|The item gets removed/Flag gets updated in Timeline Tab.|      |


