### High-Priority - Features Currently Needing Work but Ideally Planned for First or Second Release
_See also the GitHub project "Issues" for more about many of these._
  * Update to v33 web service with new token model.  [Done in Dec 2014]
  * Allow patient "delete" [December UPDATE: UI revised to work with v33 web services.  Done except, after delete, need to make another report selection in Outbox & All Stations list.]
  * Testing of landscape, portrait, snapped mode (partial support) at various resolutions.  [UPDATE: snapped mode deprecated, need to recode for narrow window.  Most of this sort of work done in "TP8-Win8.1" fork.]
  * Testing of Search (& new SearchWithAuth web service)
    * maybe further adjust of sort/filter functionality.
    * further spot adjustments of functions that map SearchWithAuth results to TP8 structures.
    * [UPDATE: Problems seen in November getting complete list, not fetching reports without photos.  Fixed in December at server.]
  * Does the suspend/resume functionality need more build-out, or was May's improvement and follow-ons good enough?  [Assume done unless evidence to contrary.]
  * WinStore compliance testing (preliminary run done earlier)
  * Update to v34 web service, with parameters in JSON form.  [Before March 2015.  TP7 mostly done.]

### Features Desirable for Subsequent Releases
_All are found in Win7 TriagePic unless noted otherwise._

#### Short-Term - Most Important
  * Checking if Patient ID is already in use, giving feedback to user (Win 7 TriagePic turns report fields orange and locks some of them.)  This guards against the most common source of field problems.
  * Allow correction of Patient ID during editing of already-sent record.
  * Continue any layout revisions for 8.1, with better support for 50% landscape views, narrow views wider than "snapped".
  * Build out of staff roster system (limited in first release; later, may need additional web service).  [UPDATE: small UI improvement made.][TP7 roster system is more rigid and limited than TP8]
  * Test and/or document bar-coding of Patient ID (including its prefix) with external plug-in USB scanner (NLM has several models to test).

#### Mid-Term
  * Further improvements to first-time startup "wizard" or dialog, e.g.: add event-chooser.  (This was dropped earlier because of problems, similar to problems with event-chooser on Checklist page.  But June fix to data lists behind Checklist event chooser probably also solved the wizard problem too.)
  * All Stations fetch/SearchWithAuth - remove 250 report limits on fetch (requires more elaborate memory management)
  * Preservation of queued-to-send items across suspend/resume or app close/open.
  * Local storage of photos may need more consideration vis a vis HIPAA.
  * Practice mode, with separate ID numeration.
  * More flexible staff rostering [beyond existing TriagePic Win7].
  * Support new mode of patient ID [introduced for TP iOS] where TriageTrak assigns number and/or reservation is possible.
  * Possibly make stats layout that works within snapped mode (instead of unsnapping).  (Charting library has known problems if you try to make chart too small.)
  * "Smart" photo send, don't resend photo if not changed, just send hash.
  * "Smart" photo search/all-stations retrieval... don't fetch photo if this station sent it originally.  (Make require change to web service, separate hashes for thumbnails & original photos).
  * Change UI allow search by photo, using new web service feature (which calls FaceMatch service).

#### Long-Term
  * Support bar-coding of Patient ID (including its prefix)
    * Implement software barcode scanning (Win 7 TriagePic has "hidden" experimental version).
    * Extend to "double barcode" used by some patient tracking systems & state drivers licenses (may require 
licensing). [not in TP7]
  * Allow creating & saving "draft" reports, like ReUnite? [not in TP7]
  * Preservation of XML data content across app uninstall/reinstall.  (Could use SkyDrive, but then HIPAA problems unless remote files fully encrypted?  Or clone to MyDocuments folder?)
  * Support multiple photo

### Features in Win 7 TriagePic, Not Planned for Any Release of WinStore TriagePic

  * Ability to send patient reports _by email_ instead of web services to TriageTrak.
  * Auto-integration with external Bluetooth camera.

### Detailed Comparison of Existing and Planned Versions of TriagePic

  * [here](https://docs.google.com/spreadsheet/ccc?key=0App2v06LUs4UdGpHal90VnpoWmxzQlJKTUliaElkSVE&usp=drive_web#gid=0)