Weekly progress on the app will be documented here.

####entry 09/16/2015:
- Finished editing the design document and uploaded it.

####entry 09/24/2015:
- Implemented splash screen activity.
- Next up:
  - Start working on home activity.
  - Work on changing the theme of the app. (UI).

####entry 10/01/2015
- Implemented FAB for home screen.
- Gained more insights on how the android support library and material design work together to build a better UI for the app.
- Next up:
  - Complete Add Item activity.
  - Implement navigation drawer.

####entry 10/08/2015
- Implemented navigation drawer.
- Added elements in Add Item activity.
- Problems faced:
  - Getting a NullPointerExection in savedInstanceState. Working on resolving it.
  - Passing data between activities.
- Next up:
  - Work on login screen.
  - Work on data flow between activities.

####entry 10/15/2015
- Implemented SQLiteDatabase.
- Added TabLayout.
- Unimplemented Navigation Drawer.
- Created different fragment layouts for the tabs.
- Problems faced:
  - Getting data from the database into the desired fragments.
  - Creating multiple tables in the database and linking them with Content Provider.
  - Toolbar overlapping Statusbar.
  - Keeping code modular.
- Next up:
  - Resolve the database issues and display data on the fragments of the app.
  - Implement the shopping list tab completely.
  - Add icons to TabLayout.

####entry 10/22/2015
- Sort out data model.
- Resolved - Toolbar overlapping Status bar.
- Resolved - Getting data from the database into the desired fragments.
- Problem faced:
  - Implementing recycler view for home Activity.
  - Images database - file system or blob?
  - Retrieving data from database.
- Next up:
  - Shopping list tab - user can create and strike through items on the go.
  - Recycler view for home activity.

####entry 10/29/2015
- Changes in data model.
- Resolved - images database not implementing for now.
- Problem faced:
 - Seekbar for expiry date and notify data not working.
 - Retrieving data from database.
- Next up:
 - Shopping list tab
 - Displaying database entries.

####entry 11/5/2015:
- Database entries showing up in Log.i
- Read Google Barcode API documentation.
- Barcode vs. OCR (Pros and Cons)
- Problem faced:
 - Parcelable vs. Serializable.
 - Displaying data in fragment sent from activity.
 - Data Transition in ViewPager and TabLayout.
- Next up:
 - Displaying database entries in ListView.

####entry 11/12/2015:
- Implemented ListView for the home fragment.
- Database entries are displayed in the listView.
- corrected variable names according to naming conventions.
- Problems faced:
  - Passing java objects to fragments using ViewPager Adapter.
  - Understanding the flow of data from the sqlite database and UI.
- Next up:
  - Implement timeline fragment, using flags 'Stocked' 'Consumed' 'Expired'

####entry 11/19/2015:
- Implemented ListView for shoppingList fragment.
- Deletion of products from the Home and the Shopping Fragment on LongPress.
- Problems faced:
  - Using same database to display items in shopping fragment. Adding items which are not going to be in
    the Home Fragment.
  - Setting the ViewPager according to the fragment number.
  - Setting up flags for data to be shown in the HomeFragment and the Shopping List Fragment.
- Next up:
  - Implement timeline fragment, using flags 'Stocked' 'Consumed' 'Expired'
  - Implement Notification Service for product expiry alerts.
  - Change editText views to date picker.
  - Replace Activity with alert dialog boxes.

####entry 11/26/2015:
- Displayed Category of item in the ListView
- Sorted data in the ListView as decreasing order of the expiry dates.
- Implemented delete dialog box.
- Problems faced:
  - Developing functionality for the decrementing the expiry date everyday.
  - Storing expiry date in database as text or int.
- Next up:
  - A little better UI
  - Fix: onClick deletion bug
  - Create view for Timeline Fragment.

####entry 12/03/2015:
- Drastic Changes in the UI
- Replaced editTexts for expiry with DatePicker Dialog for better User Experience
- Fixed: onClick deletion bug.
- Used Joda.Time library for Android. ([joda-time-android](https://github.com/dlew/joda-time-android))
- Problem faced:
  - Java date API.
  - Developing functionality for the decrementing the expiry date everyday.
- Next up:
  - Notification Service

####entry 12/10/2015:
- Added timelineFragment view
- Fixed: expiry days 
- Added tags for stocked and expired items in TimelineFragment view
- Added notification receiver.
- Problem faced:
  - Adding listeners to Notification buttons.
- Next up:
  - Documentation

####entry 12/17/2015:
- Updated description of all methods and layout files
- Implemented Notification service.
- User can dynamically update the item state.
- Timeline view shows Consumed, Stocked and Expired item tags.
- AlertDialog for explicitly asking users about the items about to expire.
- Problems Faced:
  - Updating list view of HomeFragment after onDialogDismiss
  - transferring data from fragment to Activity.