**Caution.**  If TriagePic is uninstalled, all local app data is deleted.  If TriagePic is subsequently reinstalled, the first run wizard will appear again.  Be aware that:
  * Updating the app from the Store will do an uninstall+reinstall, and thus delete local app data;
  * Of particular note, local app data at this time includes the Outbox list of patient reports sent from your device.  So this list will be empty after update or reinstall.

**Workaround for now:**  If you need to retain local app data (which is a set of XML files), you must manually copy it BEFORE the update (or uninstall), and then copy it back (sometimes to a slightly different location) AFTER the update (or reinstall).  The data is in:

C:\Users\ [myLogin]\AppData\Local\Packages\ [GUID for TP8]\LocalState

where the GUID is a long set of mostly-random letters that typically contains the string "TriagePic". After an update, the random letters may differ from before.  If you don't see "AppData" when browsing in File Explorer, find and checkmark the File Explorer top-ribbon setting View/Hidden Items.  Sorting items by "Date modified" can help quickly find the correct folder.

You can selectively restore only certain XML files if you wish.  A list of the XML files and their purposes is found in "[Data Structures Persisted as XML Files](Overview of Code Structure#data-structures-persisted-as-xml-files)"
