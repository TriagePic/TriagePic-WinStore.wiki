TriagePic-WinStore has been developed mainly by Glenn Pearson, a contract software developer working at NLM.  Glenn retired in January, 2014, but subsequently continued building this project part-time as an NLM volunteer. The Notes below should be read in that context. Glenn ran the "TriagePic" role here on github until Dec. 2015; someone else may assume that persona in the future.  Additional credits and definitions of acronyms are given at the bottom.

As of December, 2015, active further development by NLM of TriagePic and TriageTrak is paused indefinitely.

## December, 2015
_Completion of Work on Release 8 (version 3.8), pushed to Github on Dec. 14, submitted to and accepted by Store Dec. 16_
  * Wrap-upped work for final release for this arc of development.
  * The Service Reference to PLUS1 was updated, and resulting minor function renaming done.
  * A policy change has begun to extend the sense of uniqueness of PatientIDs across events, not just within events. This is reflected in a new isPatientIDReserved web service (a variant of requested isMassCasualtyIdReserved).  This provides detection of whether PatientIDs (with or without AUTO prefix) are used in ANY TriageTrak event. It also reports if an Patient Id is reserved but not yet used (possible with AUTO Ids). [Note - reserving with AUTO is not available within TP8 at the time.]
  * Using the above function (and related changes), New Report now displays a slightly different choice of messages when a Patient ID conflict is detected. As more fully explained in the User Guide, messages are now:
    * "Used - in Outbox" (This is the only message you might see if no connectivity to TriageTrak.)
    * "Used - This Event" (previously called "Used - TriageTrak")
    * "Used - Other Event"
    * "Reserved"

## November, 2015
_Work on Release 7 (version 3.7), pushed to GitHub and submitted and approved for Store November 5th:_
  * Further testing of resend was done, concurrent to changes in TriageTrak's web services regarding report verification.
  * A problem was detected if the hospital user (or tester) tried to edit and resend a report immediately after first reporting it.  This was (as reported in NLM JIRA PL-1196) because the prerequisite call to the GetUuidFromMassCasualtyId web service failed, probably because the report was not yet indexed at TT. As a quick workaround, TP8 added a cache of Id and Uuid of the last new report sent.
  * Resend now seems to work.

_Work towards Release 8 (version 3.8)_
  * Release 7 changes and October-setaside changes are merged. The result is committed and pushed to GitHub on November 12th. 

## October, 2015
_Additional work originally for Release 7 (& not yet pushed to GitHub), but in November rolled back and postponed to Release 8:_
  * GitHub Issue #23: If you navigated away from Edit Report, by invoking Search and then via Search Results/Edit came back to the same report, that report would not be found in the Outbox list, resulting in an error message. This was found to be due to side-effect clearing of the Outbox object (inadvertently pointed to by App.CurrentPatient). The fix allows the desired report to be retrieved again for editing, instead of an error message (though any early editing done before navigating-away is lost).
  * Additional work attempted to introduce a new edited report record, so that early editing could be retained. However, it was unclear if this contributed to resend problems, so rolled back.
  * Testing of September's & October's work found a problem with resend failing. (This was reported as NLM JIRA ticket 1189.)

## September, 2015
_Work on Release 7 (version 3.7), which is not yet pushed to GitHub:_
  * If you change your org using Settings/My Organization, there were a number of problems.  The most visible was that the mass casualty ID prefix in New Report’s textbox didn’t change to reflect it. It now does (and the ID number itself is coerced to the new format if possible). If the New Report page is open, the change happens immediately, even before closing the Settings pane (unlike most other Settings changes). There is now code to also update the visible set of available zones when New Report is open (although TT issues makes this currently hard to test fully).
  * Preliminary testing under Windows 10 done on a Samsung Series 7 Slate, in Desktop Mode.
  * Results were documented as first draft of User Guide Windows 10 supplement.
  * GitHub Issue #30. Search returned no results under both Win 10 and 8.1, if search query term contained capital letters (e.g., "Smith" instead of "smith"). Fixed. Workaround pending Release 7: use lower case query.
  * New custom "More Info..." sidebar added to this wiki.
  * The image caption textbox in New Report and Edit Report has been replaced by a textbox within the webcam process, that can burn a caption into the image. So the fact that TT doesn't retain/display the caption data no longer matters. The User Guide explains this further.

_Release 6 (version 3.6) pushed to GitHub and submitted to Store September 3rd. Approved September 4th_
  * Release 6 finalized, with work completed on the new arrival fields (WhenLocalTimeMsg1 and TimezoneMsg1), mapping their contents from a TT fetch when needed, adjusting the display of this information in Outbox list (including timezone inference), and using these new fields in Statistics. These aspects are described in more detail in August's notes.

## August, 2015
_Work on Release 6 (version 3.6), which is not yet pushed to GitHub:_
  * An August 26th change to the TT wsdl, introduced Microsoft-incompatible spaces into the portType name. This broke the web service for deployed TP8. And updating the Service Reference failed at compile time for under-development TP8. On Sept 2, the spaces were removed from production TT. Which should allow resumption of development.)
  * During a new install, if connectivity to TT was unavailable (specifically, unable to fetch a non-null list of organizations), the app would crash when trying to validate username & password. Now it show an error text and EXIT button in the New Install wizard.  (The null list of organizations was a manifestation of the TT web service change, seen before the TP8 Service Reference was updated.)
  * After a patient report is Discarded in Edit Report, when returning to view the Outbox or All Stations list, if that patient report had been the selection, a new selection is now automatically made: the top of the list. (A "smarter" choice is hard because of dynamic refresh & sorting.) {TP7, but may differ in selection}
  * Reports now include a first-message-sent datetime and timezone. So when a report is edited and then resent, these new fields retain the original info, in effect the patient arrival time.
  * When TP8 is re-installed (e.g., after a new Release), the process that reconstructs the Outbox data from TT now does the first-message-sent fields too. (Due to TT retained-data limitations, reconstruction will be reasonably good but somewhat imperfect. Timezones (of original and updates messages) are left blank during reconstruction. During display, these may be inferred. TO DO: document this process.)
  * A report's details viewed in the Outbox have traditionally included the datetime of the most-recent report version. This appeared as two lines: in reported-timezone and UTC formats.  Now, if the report was updated (determined by the arrival time and most-recent update differing by more than 60 seconds to allow for device-server time discrepancies), there will be 4 lines: two prefixed by "Arrival:" (for original local time and UTC), two by "Updated:".
  * If, for the forgoing local times, timezones can be inferred (based on offset from UTC being compatible with devices current UTC offset, and assumption that device location has not changed timezone), then the timezones shown are footnoted with "* Timezone when reported is inferred."
  * Outbox Statistics charts would previously categorize a report by the datetime of last resend for that casualty id. Now always uses the arrival time, using the new datetime field. (As for categorizations within pie or bar charts, they will still be based on the most-recent updated values known to the Outbox, not necessarily the original values.)

_Release 5 (aka version 3.5) was pushed to GitHub and submitted to Store on Aug 11. Accepted shortly thereafter._

## July, 2015
_Work on Release 5 (version 3.5), which is not pushed to GitHub until August:_
  * Bug (Issue #25): when reports are fetched into All Stations, if their mass-casualty IDs have a prefix from an organization other than app's current organization, the latter is prepended, ending up with two prefixes. Also a problem with "AUTO" prefixes. Fixed.
  * Dangling binding associated with LastSentMessage fixed (just compiler warning, no real effect).
  * UI and User Manual are being revised to prefer "Mass Casualty ID" over "Patient ID" (Issue #28; revising other documentation and internal variable names will await a future release.)
  * In narrow layouts, Mass Casualty ID field doesn't show enough digits (unless you scroll horizontally), and [-] button (to right of [+] button disappears due to clipping. Solved for these layouts by reducing text fontsize and width of Mass Casualty ID, and reducing button left margins.  (New button styles also introduced for this.)
  * Work started on Issue #21, "Checking if Patient ID is already in use, giving feedback to user", to guard against the most common source of field problems. So far:
    * Added new low-level function LPF_SOAP.IsPatientIdAlreadyInUseForCurrentEvent(string patientID)
    * Did first pass of colorizing text fields & checkboxes in New Report: orange if already in use (& in theory yellow if problem). This check occurs when page loads and whenever the Mass Casualty ID field changes.
    * Did first pass on checking Outbox and TriageTrak (both remote and, if remote not accessible, All Stations cache) for patient ID in use for this event.
    * Given that an ID without and with "AUTO" prefix is considered the same patient, 2 calls to above function are made, with both forms of ID.
    * Add "status" message about why conflict occurred. This is with shorter text than with TP7 and next to Mass Casualty ID, NOT at page bottom. Messages if conflict are: "Used - in Outbox", "Used - TriageTrak", and (if can't determine) "Used? Assume not".
    * The Send button cannot be enabled if ID conflict.
  * Most of the foregoing layout changes to NewReport were copied to ViewEditReport, but generally not the functions, because of the anticipated different functionality in ViewEditPage.
  * Changes were made to "All Stations" functionality. In particular, a fresh fetch from TT is done (if connectivity allows) for the current event:
     1. on app startup, as before;
     2. on changing the event on the Checklist page, as before;
     3. on visiting the All Stations page (this is new)
     4. on changing the state of the "My Org Only" checkbox, or changing the sort order, as before.
  * For case i, there was a bug where visiting All Stations immediately after app startup could cause duplicate report items to be displayed (because of multiple concurrent fetch attempts). Fixed (but lingering problem with list not displaying automatically).
  * For case ii, the transient message about data uploading now has 5 steps instead of 4 (and is better structured internally).
  * Case iii now implies that the user may have to wait a few seconds to see the data; but now its fresh, not stale as before.  (As before, by design this is limited to at most 250 of the most recent reports from all orgs for this event. A "My Org Only" selection may reduce that count further.)
  * When viewing the All Stations page (cases iii & iv), there is more consistent use of "(...)" in the count field to indicate that data is being loaded. The subtitle showing the sort order is temporarily replaced by a process message, e.g., "Get reports for this event [step 1 of 5]"; this is a variant of the message shown on the Checklist page during case ii.
  * There were also substantial internal changes, mainly in SplitPage.cs and TP_PatientRecordSource.cs.
  * Also, to support the evaluation of connectivity when considering an All Station fetch (versus using cached data), ping testing against TT now occurs (in SendQueue.cs) whenever the app is running, not just during viewing of New Report or Edit Report.
  * On the Home page, in the bottom app bar, there is now a Help button (?), which if pressed will bring up the default browser with the User Guide (e.g., here on the github wiki). To find a particular topic, the browser full-text search can be used, or the newly-provided table of contents.
  * Parallel but obsolete project TriagePic/TriagePic-WinStore is now entirely deleted from github.com.
  * Old copies of files not meant to be propagated to github.com (i.e., more recently listed in .gitignore) are deleted from latter.

## June, 2015
_Final work on Release 4 (version 3.4), pushed to GitHub on June 27th and on the Store later the same day:_
  * Every couple of seconds, TP8 pings TT, to update the TP8 green/yellow/red connectivity indicator. It sends device info when it does so, which gets added to the TT log file. Added more info so that its clearer to the TT admin which device/app/platform is doing the pinging.
  * Throughout the app, visual states are renamed and more numerous, to now support partial-width landscape modes. (See "Overview of Code Structure/UI Visual States" for details.)
  * When viewing Outbox, All Stations, or search results pages, and running a debug build, the current visual state will be shown in tiny font at the top screen edge.
  * For the New and Edit Report pages, when in portrait or narrow-landscape mode, the connectivity indicator, queue count, and sending messages had not been implemented. Fixed, with layout tweaks. Also fixed for narrow-landscape, which uses zone combo control: Send button not getting enabled.
  * Layout of controls for split screen pages (i.e., Outbox, All Stations) were adjusted for partial-width landscape visual states.  In particular, visible changes are:
    * for the back navigation button, the MS-provided small version is used when appropriate;
    * a new smaller Sort button (somewhat faked) is used when appropriate.
    * the sort button is now always in the list column, not in the details column;
    * page title and sort description are shortened to fit when appropriate;
  * ... and internal changes are:
    * Button and Textblock "Styles" specific for SplitPage were devised or redone.
    * the renamed logical visual states (used when the app is wide enough to show both casualty list and selected casualty record together) are shown in tiny font at top when in debug mode.
  * For split screens, the Sort flyout (using an iPopup control) didn't appear for partial-width landscape. As a workaround, these now use the non-flyout version first developed for Snapped size. Drawback: app background content is made black, and dispatch of Sort pane is only by its back button, not tap on app background.
  * Also, sort choices that were never made functional (by reporting station; by People Locator Status) are no longer visible in the sort picker.
  * The search results page was also adjusted for partial-width landscape mode. Visible changes are:
    * for the small version of the back navigation button is used when appropriate;
    * new smaller Sort and Filter buttons (somewhat faked) are used when appropriate;
    * "TriagePic" page title is resized, or dropped entirely, as need be;
    * the sort description is shortened when appropriate;
    * event, organization, sort, and filter descriptions are resized to fit when appropriate;
    * the person card layout was adjusted so that clipping of the lower text line no longer occurs.  (Before, zone "Gray" read as "Grav" because of descender clipping.)
  * ... and internal changes are:
    * Button and Textblock "Styles" specific for SearchResultPage were devised or redone.
  * A bug in narrow landscape mode, with the thumbnail list not responding to tapping a specific casualty, was fixed.
  * A bug on startup due to a stale token being used for web services was fixed. If the server rejects the token, a new one is now sought using saved credentials; if that request is rejected, the startup wizard will solicit new credentials. (Note that this fix affects only app startup, not conjectural token expiration during prolonged app sessions... which would be more difficult to handle.)
  * Problems seen in portrait mode (with 10.6" 1366 x 768 resolution) were improved (but may be addressed further in a future release):
    * In Report, clipping of Send button at page bottom was eased by shrinking vertical margins around the gender and age checkboxes.
    * In Statistics, clipping of chart headers was improved by shrinking left and right margins, moving "Arrivals through this Station" part of chart titles to page subheader, and changing font to normal instead of bold.
    * The margin shrinkage improved the appearance of line charts, which had been too narrow in portrait mode.
  * More generally in Statistics:
    * chart titles were made more precise
    * a minor bug was fixed in the pie and bar charts that always reported pediatric arrivals as 0.
    * the line chart algorithms assumed the Outbox data was sorted in datetime order, but this assumption is not always warranted, resulting in bad lines. A freshly sorted data copy is now used for drawing.
    * the x-axis of the line charts should show just days, but would auto-expand unhelpfully to hours if the data's day range was narrow. Setting minimum and maximum days, with day padding, was added avoid this. (This works best if the app size is set before entering the Statistics pages. Statistics does not yet catch app-resizing events. And narrow landscape modes remain unsupported for Statistics.)
    * By design, the algorithms removed the time-portion and UTC offset from the WhenLocalTime field of Outfield records. This is not meant to be a persistent revision, but it unfortunately was. This surgery is now contained to a new list object PatientDataSources.OutboxForStatistics, leaving Outbox unchanged.
    * After a message is resent, evidently an empty record gets added to Outbox. This was crashing Statistics.  Updating of OutboxForStatistics avoids copying such records (but future investigation is needed to avoid generating such in the first place.)
  * In summary, conversion to 8.1 is complete. Release 3.4 will offer reasonable layouts for average- and large- size tablets and screens, in portrait and variable-landscape modes.
  * The "TriagePic-Win8.1" project is marked as "OBSOLETE" and may eventually be removed.

## May, 2015
_Work towards Release 4 [as of May 20], not yet pushed to GitHub:_
  * Renamed "StandardStyles.xaml" (reflecting original MS name before massive surgery, and now misleading) to "SharedStyles.xaml". This has layout template styles that are shared among page classes.
  * Completed transfer and adaptation of needed features from the deprecated base LayoutAwarePage.cs to my base BasicLayoutPage.cs, particularly those features needed to support "logical view" split screen layouts.
  * Completed visual state & load/save updates (from scratch, not from failed attempt in TP-8.1 project) for remaining cases: SplitPage, SearchResultsPage, ItemDetailFlipViewPage.
  * Dropped LayoutAwarePage.cs, and replaced with BasicLayoutPage in remaining pages that had used it: SortNonFlyout, FilterNonFlyout, ChartsFlipPage.
  * Some improvements to layout for landscape partial-width screens on large display:
    * Checklist page, for narrow & snapped sizes: fixed back button margins & alignment; adjusted width of main box to avoid right-side clipping of event viewer (& roster box).
    * New Report & ViewEditReport: Built out "Half" state. Now has narrower gird margins, tighter line of PatientID & +/- buttons, and smaller image-box (same as Snapped state; still some minor clipping though at some widths). Fixed code for "Half" to set image-box source, and to change zone control width (as in "Filled" state). [Note that these visual state names will be further changed in June.]
  * Still to do: other pages; layout optimizations for partial-width screens on tablet-sized screens.
  * In summary, conversion to 8.1 is well in hand, incorporating NavigationHelper, and removing remaining deprecated screen-mode code.  Useful work done in the "TriagePic-Win8.1" fork is now integrated into "TriagePic-WinStore".  Some aspects that were problematic in TriagePic-Win8.1 are either dropped (e.g., use of a dll to determine screen half-point... we now just use pixel ranges) or will be revisited in June (e.g., split screen pages).

## March, 2015
_Work towards Release 4, not yet pushed to GitHub:_
  * Completed visual state update (merge with TP-8.1 project) for: HomeItemPage, NewReportPage, ViewEditReportPage, WebcamPage. (Does not include layout optimization for partial-width screens).
  * Change manifest to allow 320px size (= visual state "Snapped").

_Release 3, pushed to GitHub and submitted to Store March 24, accepted March 25:_
  * Includes items mentioned under March 13 push, except changes to HomeItemPage; latter is reverted to Release 2 content (and changes are postponed to Release 4).
  * Fixed bugs in View Edit Report, Checklist when resized (due to obsolete names for target controls during visual state change)
  * Fixed bug: if server down, locally cached values of zone choices weren't being propagated, causing problem for NewReportPage.

_Work towards Release 3, pushed to GitHub March 13:_
  * Bug causing crash when loading patient report from TriageTrak with last name but no first name fixed (and name mapping generally improved).
  * 4 files in "Common" folder of TP-8.1 project moved to TP-WinStore: BasicLayoutPage.cs, NavigationHelper.cs, ObservableDictionary.cs, RelayCommand.cs. Latter 3 are 8.1 standards. BasicLayoutPage class will be replacing LayoutAwarePage class as base for app pages.
  * BasicLayoutPage in TP-WinStore further revised to use simplified method of visual state determination, instead of more sophisticated TP-8.1 approach requiring C++ dll "Metro...".  Defined: FullScreenPortrait, FullScreenLandscape, Filled, Half, Narrow, Snapped
  * Work started on HomeItemPage to use BasicLayoutPage

## February, 2015
(First item of March 13 push described above was done in February)

_Release 2, pushed to GitHub on Feb 21, submitted to Store Feb 25, accepted Feb 27:_
  * PLUS v33 calls converted to v34 and tested.
  * Minor PLUS v34 server-side bugs detected & reported (to NLM Jira).
  * A more-complete reconstruction of Outbox is now done if cache file is missing... not just current event, but loop over all open events.  Tweaks to post-fetch report filtering too.  New section in "Retaining local data..." writeup about this filtering.
  * Timestamp of sent report is (newly) being changed at server; all-station fetches thus have changed timestamps. When the user tries to edit an item from the all-stations, the previous algorithm that finds the matching report in the outbox list by datetime alone now fails. A replacement algorithm that matches by salient part of mass casualty ID and date but not time is the ad hoc workaround.
  * If you navigate away from an Edit Report page and then come back, this can cause problems. If so, a message to the user now appears. BUG report (Issue #23 here) added for future work.
  * App bars are redone using newer "CommandBar" code prototyped in the TriagePic-8.1 project.
  * A bug invoking Statistics from the app bar was found and fixed.
  * The long-standing problem in NewReport and ViewEditReport, of entry fields not being retained if you go to take a webcam picture, has been addressed.
  * The Win8 "StandardStyles" text and button styles are now largely replaced with their Win8.1 framework equivalents.  (Some of this work was done earlier in TriagePic-8.1 project and copied over.  Some is fresh.)  Any StandardStyles data template that is only used by one page now lives in that page.
  * The version number is now seen in the "About+Support" flyout (first prototyped in TriagePic-8.1 project), not just the MS-provided "Permissions" flyout.
  * New version number is "3.2"... let's see if we can make second value equal to Store Release count.

_Released:_
As of January 30th, Release 1 is in the Windows Store!  This is version # 3.0.

## Before February, 2015
Please see the [[Pre Release Notes]].

## Additional Credits and Definitions of Acronyms
Besides Glenn Pearson, also assisting at times are other contract software developers at NLM: Girish Lingappa, Tehseen Sabir, website/web-services developer Greg Miernicki, and tech support Joseph Chow, Kameil Natour, and Bill Neeriemer.  Michael Gill is the federal project lead.  These and other NLM people possibly mentioned above are generally part of the Communications Engineering Branch (CEB), and specifically members of the Lost Person Finder (LPF) project, the FaceMatch offshoot project (led by Sameer Antani), or CEB technical support.  George Thoma is the CEB Branch Chief.