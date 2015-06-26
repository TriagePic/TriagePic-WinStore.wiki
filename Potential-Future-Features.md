{TP7} _= Feature present in Win7 TriagePic in some form._

### High-Priority - Features Ideally Planned for Next Release or Two
_See also the GitHub project "Issues" for more about many of these._
  * After patient report "delete", need to make another report selection in Outbox & All Stations list. {TP7}
  * Test & refine layouts for smaller tablets, lower-than-average resolutions.
  * Statistics needs more work. For landscape partial width modes, only works well with larger widths. The line charts in particular are problems:
    * The horizontal axis has been mostly constrained to integer days, instead of auto-expanding to hourly (with unuseful labeling), by padding with days before and after. But not yet handling changes to visual state, to recalculate padding and redisplay.  And ad hoc padding calculation may need refinement.
    * Chart still a bit too tall in portrait mode/10.6"/1366x768 rez.
  * The Statistics algorithms remove the UTC offset from the WhenLocalTime field of Outfield records. This is not meant to be a persistent revision, but there is evidence it unfortunately is.
  * After a message is resent, evidently an empty record gets added to Outbox. This was crashing Statistics. The latter now has guard statements to skip such records, but investigation is needed to avoid generating such in the first place.
  * If a message is resent (possibly multiple times), Statistics will categorize a casualty record as the datetime of last resend. This is misleading, in that the charts purport to show when the casualty arrived. Data exists in the Outbox to do the right thing, but it will take more programming.
  * Further testing of Search (& its changed web service).  Are further adjustments needed to the following?
    * sort/filter functionality.
    * functions that map search web service results to TP8 structures.
  * Bug: when reports are fetched into All Stations, if their mass-casualty IDs have a prefix from an organization other than app's current organization, the latter is prepended, ending up with two prefixes.

### Ideas for Feature Improvements in Subsequent Releases
_These provisional ideas are grouped by importance and priority, with Tier 1 being highest.  However, the ordering is subject to change over time based on the needs and interests of external and internal project participants._

#### Tier 1
  * Maybe give up on "first name" "last name" distinction, go over to "given name" "family name", as API has it?
  * Checking if Patient ID is already in use, giving feedback to user.  This guards against the most common source of field problems.  {TP7}: _Provides feedback by turning report fields orange and locks some of them.  Note that web service used by TP7 to do this is deprecated, so some complications._
  * Allow correction of Patient ID during editing of already-sent record. {TP7}
  * Build out of staff roster system (limited in first release; later, may need additional web service).  {TP7}: _has roster system, but one that is more rigid and limited than TP8_.
  * Test and/or document bar-coding of Patient ID (including its prefix) with external plug-in USB scanner (NLM has several models to test). {TP7}
  * Test with Windows 10
  * Possibly replace all-brown body of camera in logo .jpgs with 4 primary color quadrants: (top row) red, black, (bottom row) yellow, green. {TP7}
  * Captions entered in New Report not appearing on web site. Probably problem with latter.
  * Add Help button in app, with link to browser-based help here on github.  Is there full-text search available for github content?

#### Tier 2
  * For split screens, the Sort flyout (using an iPopup control) didn't appear for partial-width landscape. As a workaround, these now use the non-flyout version first developed for Snapped size. Drawback: app background content is made black, and dispatch of Sort pane is only by its back button, not tap on app background.  Suggestion: experiment by replacing iPopup with newer Win8.1 flyout controls (maybe change to menu style for Sort). Also applies to Filter.
  * Further improvements to first-time startup "wizard", e.g.: add event-chooser.  (This was dropped earlier because of problems, similar to problems with event-chooser on Checklist page.  But June fix to data lists behind Checklist event chooser probably also solved the wizard problem too.) {TP7}
  * All Stations fetch/search - remove 250-report limits on fetch (requires more elaborate memory management) {TP7}
  * Similarly, revisited Outbox fetch, that concatenates events and so can exceed 250 reports.
  * Preservation of XML data content across app uninstall/reinstall, including update from Store.  In particular, Outbox contents. {TP7}: _preserves XML files on update from TT web site using ClickOnce technology._  Possibilities:
    * Selectively reconstruct Outbox from TriageTrak, beyond Release 2 work.  Selection by event, date-range.  Need new or changed calls to web services, e.g. to know counts before asking to fetch?
    * Use OneDrive, but then HIPAA problems as viewed by some pundits unless remote files fully encrypted
    * Clone to MyDocuments folder
    * Store in Roaming app data (but severe limits on amount of data then... maybe just for credentials?)
  * Preservation of queued-to-send items across suspend/resume or app close/open. {TP7}
  * Allow deletion of more than one report at a time.  Possibilities:
    * Multi-select in the Outbox list.  {TP7}
    * Delete by event and/or date range.
  * Local storage of photos may need more consideration vis a vis HIPAA.
  * Practice mode, with separate ID numeration. {TP7}
  * Support new mode of patient ID [introduced for TP iOS] where TriageTrak assigns number and/or reservation is possible.
  * "Smart" photo send, don't resend photo if not changed, just send hash.{TP7}
  * "Smart" photo search/all-stations retrieval... don't fetch photo if this station sent it originally.  (Make require change to web service, separate hashes for thumbnails & original photos).
  * Change UI allow search by photo, using new web service feature (which calls FaceMatch service).
  * In a Windows 10 context, redevelop as "Universal" app, that has supported layouts for both tablets and Win 10 phones.
  * Internally, it would be desirable to refactor NewReport and ViewEditReport to use a common base page class, and with more consistent treatment of the patient data objects they manipulate.

#### Tier 3
  * If no disaster event was earlier selected, order events shown in list not just by newest, but by proximity to user (using GPS) within some radius, then newest outside that radius.
  * Support bar-coding of Patient ID (including its prefix)
    * Implement software barcode scanning. {TP7}: _has "hidden" experimental version_.
    * Extend to "double barcode" used by some patient tracking systems & state drivers licenses (may require 
licensing). [not in TP7]
  * Allow creating & saving "draft" reports, like ReUnite? [not in TP7]
  * Support multiple photos {TP7}
  * Possibly make stats layout that works within narrow mode (instead of asking user to enlarge).  (Charting library has known problems if you try to make chart too small.)
  * Improve stats charts, possibly replace arrival line charts with vertical bar charts. (Not so necessary as line charts have been improved.)
  * As another stat page, possibly show report counts as a table as in {TP7}, i.e., not just as decorations on bar charts.
  * On Home page, add another stat category, for All Stations data, e.g., from TT.  Probably would require new/better web services.  Build out corresponding charts.
  * Providing video mirroring controls {TP7}.  This would be helpful with monitor drivers that don't do auto-flipping.  (See closed-for-now Issue #10 about this with Dell touch monitor.)  But, this is hard to do, because TP7 and TP8 use very different video-capture methodologies (which will also affect customization of bar-coding efforts).
  * Push notifications, e.g., when TriageTrak sets up a new event. {In some versions of TP}
  * Exposure of event & stat information in live tiles.

### Features in Win 7 TriagePic, Not Planned for WinStore TriagePic

  * Ability to send patient reports _by email_ instead of web services to TriageTrak.
  * Auto-integration with external Bluetooth camera.

### Detailed Comparison of Existing and Planned Versions of TriagePic

This is mainly useful for comparing TP7 and TP8, and is a bit dated.

  * [here](https://docs.google.com/spreadsheet/ccc?key=0App2v06LUs4UdGpHal90VnpoWmxzQlJKTUliaElkSVE&usp=drive_web#gid=0)