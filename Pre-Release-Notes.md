Prior to December, 2013, TriagePic Win Store was developed only by Glenn Pearson, a contract software developer working at NLM, and the Notes below should be read in that context.  Glenn will be retiring January 10th, 2013, and will keep an interest in this project.  The lead developer will become Girish Lingappa, another contract software developer at NLM.

## November, 2013
Coming soon

## October, 2013
* Edit-and-resend was further tested and debugged.  After the send, the page fields are disabled (which is visually prominent) and a hint shown to navigate to another page.
* Missing web connectivity during startup no longer hangs the app when telling user that cached files are being used instead.
* When editing a fixed-width-format patient ID, calculator-style entry is better enforced.
* In the Outbox or All Stations view, tapping the big-photo location for a selected report goes to the View/Edit Report screen.  This is quick alternative to using the App Bars.
* Returning from the web cam capture is now treated as “go back” navigation, to leave the page-navigation stack in expected shape when user navigates further.  The choices after a capture and crop were renamed: {cancel, save image, capture new image}  became {cancel, save image, retake} with go-back or go-forward icons.
* Progress was made on being able to delete a patient report:
  * To delete an already-selected report, the user swipes up the lower app bar and hits the “Discard” (trash can) icon (instead of an ambiguous Clear icon).
  * In response, a popup menu appears above the icon with choices “From outbox only” and “From TriageTrak too”. The first choice deletes the local record in the Outbox (to do: move it to archive instead).  The second choice occurs by direct action rather than queuing.  Consequently, ping results are first checked to see if web connectivity is good. If so, it next sees if the Patient ID is known to TriageTrak (for the given event); if not, deletion is cancelled and the user told.  Otherwise, the user can give an optional explanation.  The remote deletion (expiration, really) is followed by that in the Outbox.
  * The forgoing required build-out of the client-side functions “Get UUID From Patient ID” and “Expire Person” that wrap the corresponding web services.
  * The Discard control is available from the View/Edit Report page and Outbox and All Stations views.  (Discard from All Stations or search results needs more work.)
* Filtering of search results is improved.  It now heeds the new triage zone system, where hospitals may differ in the number of zones (up to 9 currently supported) and their names and colors.  Specifically:
  * For a given hospital, the color-coded zone checkboxes on the flyout Filters page now match zone buttons on the Report pages.
  * The user selections on the Filters page (both of zones and other item checkboxes), together constitute a “filter profile”.  There is now a separate filter profile for every hospital, to avoid problems due to different zone specifications across hospitals.  When first generated, a hospital’s filter profile has all selected, e.g., no filtering.
  * Filter profiles are now persisted to an XML file.  (Unlike some other items, the filter selections are a local user option, neither fetched nor stored from TriageTrak.)
  * Filtering by event name or group type (e.g., real vs. test, public vs. private) is much improved, though still with some limits.  It took an upgrade of web service code to get the access list for each event: {public, hospital users, admins, researchers}.
* For Portrait mode, the subtitle of the search results page was shortened. This “sort descriptor” was condensed (e.g., from “by date & time descending” to “by arrival ▼”) to avoid overlap with other controls and make consistent with sort page nomenclature.
* Existing items that will not be fully implemented in the first release are hidden from user and marked as TO DO in code, specifically:
  * “Practice mode” checkbox on New Report and View/Edit Report pages.
  * On the Sort page, the “Show As” section:  controlling what item is the title and what is the subtitle  for each search result card.
  * On the Filters page, the “Filter Profile” section (to allow multiple user-named profiles) and the “When Reported” section (selecting a date/time range).
* Experimental no-cost GitHub repositories (here) were created, configured, and manipulated, in preparation for possible use by various versions of TriagePic.
* To support testing of TriagePic Win 8, a public-facing instance of TriageTrak was requested.  Testing with this site has just begun, and some bugs noted.
* For Windows Store submissions, a Win 8 developers email account was requested.

## September, 2013
* “TriageTrak” is now the working name of the hospital-specific version of PL.
* Specifications for changes to PLUS web services were designed and scheduled, in consultation with G. Miernicki and others.  Goals were to:
  * Provide flexibility in the number and types of triage zones, per hospital policy;
  * Retrieve search records from PL sufficiently complete to display in TriagePic;
  * Replace search input parameters that hard-code hospital names;
  * When reporting, get server time stamp back, to better manage updates.
* New functions for encrypting and decrypting PL username and password were implemented, using Win Store compatible classes.  These are paired with the Win 8 login and persisted to the UsersAndVersion.xml file.  They are exposed to the user (along with Win 8 login and device name) in the new Settings page “My Credentials”.  Syntax checking and validation against a web service occurs.
* As with Win 7, the read-only PLUS web service endpoint address is shown to the user (in Settings/Other Settings Here), along with an indication if it has been customized and a note that the admin may customize it in OtherSettings.XML.  There is also a toggle to artificially block web services for testing purposes.
* Recall that the Win 7 version has a send queue for reports, and is always “pinging” the server to analyze wireless latency to decide whether to attempt a send.  The ping results are shown to the user by a “traffic light” icon.  Correspondingly, for Win 8:
  * The send queue was given a fresh implementation (using Win8’s async/await on the UI thread, instead of the .Net 4 technique of parallel lambda functions on a worker thread).
  * Low-level “ping functions” were implemented.
  * The traffic light is represented abstractly here by 3 stacked rectangles in New Report and View/Edit Report pages.  Nearby is a count of the queued reports (a feature new to Win 8).  Tool tips for these are invoked by press-and-hold in Win 8.
* The client now calls PLUS web services v31 instead of v29.  Changes are minor, but v31 does include stub functionality for a variable number of zones.
* Specifically, the fetch of hospital policy from TriageTrak includes a JSON array with zone information.  This is saved as-is in HospitalPolicy.xml, but persisted in more useful form as ZoneChoices.xml.  Each zone button now gets its label, background color, and meaning (seen in a tooltip) from this data.  (Full build-out and test of this will await scheduled TriageTrak work to move beyond just a fixed-response stub.)
* Confirmation dialogs were added for gender and age group checkboxes if uncommon choices was selected, e.g., user forgot to select.
* Proper handling and display of status codes in the send queue and sent lists was done.
* The full records now show the sent time in both local and UTC timezones.
* The Visual Studio project and its internal namespace were renamed from TP8_1 to TP8, to avoid confusion with Win 8.1.
* “Statistics” now only shows implemented charts, not sample charts.
* Work is underway on the edit-and-resend functionality using the new queue.
* Fleshing out a feature-comparison matrix of TriagePic versions (at least Win 7 versus Win 8) continues.

## August, 2013 and earlier - TO DO
