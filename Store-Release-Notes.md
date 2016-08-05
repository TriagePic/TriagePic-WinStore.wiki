_This page is an archive of information that appears under Details/Notes in the Store listing for each TriagePic update.  For more details, see the [[Developer Release Notes]] in the month of the Store release, and immediately preceding months. Copy marked as "Planned" is subject to change._

##Release 9, August 2016
This adds required Age Ratings to the Store. The software itself is unchanged - still version 3.8.

##Release 8, December 2015
Software Version 3.8. This update is required. The policy regarding Mass Casualty IDs is changed... an ID must now be unique across TriageTrak's disaster events, not just within events. Consequently, New Report's detection of and feedback about an ID conflict is enhanced. Also: Edit Report now works better if you temporarily navigate away from it. This release completes the current arc of development.

##Release 7, November 2015
Software Version 3.7. Photo captions are now burnt into images, guaranteeing system-wide caption preservation. Changing the reporting organization (or facility) is more fully implemented.  Revising and resending a report is more robust. Documentation on the wiki now covers Windows 10.

##Release 6, September 2015
Software Version 3.6. This upgrade is required, because of changes to the web service URL. Earlier versions will no longer launch. Otherwise, the main improvement is better retention and display of patient arrival date and time, not just the date and time of most-recent report update. This is most evident in the Outbox, where if you update a report from your device, you will subsequently see, in the Outbox details for that report, both "Arrival" and "Updated" timestamps. And in Statistics, the datetimes in every chart now represent the arrival times.

##Release 5, August 2015
Software Version 3.5. This upgrade is required. The app now prefers the wording "Mass Casualty ID" over "Patient ID". For a New Report, a check is now made if a Mass Casualty ID has already been reported; if so, a message appears (e.g., "Used - TriageTrak"), all entry fields turn orange, and Send is disabled. In New Report and Edit Report pages, buggy layouts in narrow landscape modes are fixed.  A fresh fetch of "All Stations" reports is done whenever you visit that page (connectivity allowing).  During such a fetch, you'll see "(...)" in the count field, and a progress subtitle, e.g., "Get reports for this event [step 1 of 5]". Some "All Stations" bugs were fixed too. The User Guide can be reached faster through a Help button in the lower app bar of the Home page.

##Release 4, July 2015
Software Version 3.4. This upgrade is required. Encompassing a major restructuring, from legacy 8.0 to 8.1 code, there are now page layouts for partial-width landscape modes, targeting tablets and other screens of average to large sizes and resolutions. A number of bugs were also squashed. 

##Release 3, March 2015
Software Version 3.3. This upgrade is required, fixing potentially fatal bugs:
  * In Edit Report and Checklist pages when resized.
  * In New Report page, if TriageTrak server is down.
  * When loading reports from TriageTrak (e.g., for re-populating Outbox after upgrade) that include any patients with last name but no first name entered.

##Release 2, February 2015
Software Version 3.2. This upgrade is required. It uses the latest version of TriageTrak's API (PLUS v34), which offers improved search-query flexibilities. Support for PLUS v33 used by Release 1 will end very soon.  Release 2 (aka version 3.2) also:
  * treats your Outbox better across Release updates.
  * fixes a bug associated with edit.
  * uses Win 8.1 text and button styles instead of Win 8.0.  The round buttons will be a little smaller.

##Release 1, January 2015
_For TriagePic version 3.0.  Microsoft's custom is not to populate these notes for the first release._