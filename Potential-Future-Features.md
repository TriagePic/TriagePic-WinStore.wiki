## High-Priority - Features Currently Needing Work but Ideally Planned for First Release

  * Further improvements to first-time startup "wizard" or dialog (likely limited in first release).  [UPDATE: April & May improvements good enough for now.  Revisit problematic event combo-box (dropped for now) in future.]
  * Fix problem with Checklist event combo.  If you make a selection, the previous choice gets entirely dropped from list.  (I tried different binding techniques, different code-behind techniques, couldn't fix.  Dunno why.)
  * Allow patient "delete" (buttons already available, call to web service needs work.)
  * Build out of suspend/resume functionality.  [UPDATE: Improvement in May... good enough?]
  * Build out of staff roster system (limited in first release; later, may need additional web service).  [UPDATE: small UI improvement made.]
  * Testing of landscape, portrait, snapped mode (partial support) at various resolutions.  [UPDATE: snapped mode deprecated, need to recode for narrow window.]
  * Testing of Search (& new SearchWithAuth web service)
    * maybe further adjust of sort/filter functionality.
    * further spot adjustments of functions that map SearchWithAuth results to TP8 structures.
    * [UPDATE: Problems seen getting complete list.]
    * After release 1 - remove 250 report limits on fetch (requires more memory management)
  * WinStore compliance testing (preliminary run done earlier)

## Features in Win 7 TriagePic, Not Planned for 1st Release of WinStore TriagePic

### Short-Term - Most Important
  * Checking if Patient ID is already in use, giving feedback to user (Win 7 TriagePic turns report fields orange and locks some of them.)  This guards against the most common source of field problems.
  * Allow correction of Patient ID during editing of already-sent record.

### Mid-Term
  * Preservation of queued-to-send items across suspend/resume or app close/open.
  * Local storage of photos may need more consideration vis a vis HIPAA.
  * Practice mode, with separate ID numeration.
  * More flexible staff rostering [beyond existing TriagePic Win7].
  * Possibly make stats layout that works within snapped mode (instead of unsnapping).  (Charting library has known problems if you try to make chart too small.)
  * Perhaps Win 8.1 version with better support for 50% landscape views, narrow views wider than "snapped".
  * "Smart" photo send, don't resend photo if not changed, just send hash.
  * "Smart" photo search/all-stations retrieval... don't fetch photo if this station sent it originally.  (Make require change to web service, separate hashes for thumbnails & original photos).

### Long-Term
  * Support bar-coding of Patient ID (including its prefix)
    * Test if USB plug-in external barcode scanning works (NLM has several models to test).
    * Implement software barcode scanning (Win 7 TriagePic has "hidden" experimental version).
    * Extend to "double barcode" used by some patient tracking systems & state drivers licenses (may require 
licensing).
  * Allow creating & saving "draft" reports, like ReUnite?
  * Preservation of XML data content across app uninstall/reinstall.  (Could use SkyDrive, but then HIPAA problems unless remote files fully encrypted?  Or clone to MyDocuments folder?)
  * Support multiple photo

## Features in Win 7 TriagePic, Not Planned for Any Release of WinStore TriagePic

  * Ability to send patient reports _by email_ instead of web services to TriageTrak.
  * Auto-integration with external Bluetooth camera.

## Detailed Comparison of Existing and Planned Versions of TriagePic

  * [here](https://docs.google.com/spreadsheet/ccc?key=0App2v06LUs4UdGpHal90VnpoWmxzQlJKTUliaElkSVE&usp=drive_web#gid=0)