Prior to December, 2013, TriagePic Win Store was developed only by Glenn Pearson
# October, 2013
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

# September, 2013 and earlier - TO DO
