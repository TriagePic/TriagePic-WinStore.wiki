![widetriagepiclogo 310x150](https://cloud.githubusercontent.com/assets/5719321/5965062/0f45a420-a7c7-11e4-9f91-bf4f0c6c9dd5.png)

## Updated November 2015
* Applies to TriagePic-WinStore Version 3.7, which is Release 7 in the Windows Store.
* This User Guide is oriented towards Windows 8.1. See also the supplementary document "[[Using TriagePic with Windows 10]]".

## Table of Contents for this User Guide
_Tip: For other related documents, see the "Pages" box to the right. In particular within that alphabetic listing, the wiki "Home" page is a great place to start. This document is "User Guide..."_
* [Introduction](#introduction)
* [Before Running TriagePic for the First Time](#before-running-triagepic-for-the-first-time)
  * Getting Username and Password
* Using TriagePic-WinStore
  * [Startup and First-Run Wizard](#startup-and-first-run-wizard)
  * [Main Pages and Navigation](#main-pages-and-navigation)
  * [Settings](#settings)
  * [Checklist](#checklist)
  * [New Report](#new-report)
  * [Edit Report](#edit-report)
    * Viewing, Changing, Resending
    * Discarding a Previously-Sent Report
  * [Outbox](#outbox)
  * [All Stations](#all-stations)
  * [Search](#search)
  * [Statistics](#statistics)
  * [Credits](#credits)

## Introduction
This guide covers the main features of TriagePic for the Windows Store. You will need Windows 8.1 or later running on a (likely non-RT) tablet, laptop, or PC.  (Note also there are additional TriagePic versions for Windows 7, Android, and iOS; details will vary.)  Versions are called version "3.x", to align its versioning with the separate TriagePic for Windows 7.  (For TriagePic feature similarities and differences between these two platforms, see "[[Potential Future Features]]".) See also the supplementary document "[[Using TriagePic with Windows 10]]".

TriagePic, a hospital-based Windows Store app, helps quickly gather photos and minimal information about disaster victims arriving at a perimeter triage station, particularly to assist with family reunification. Photos can be gathered using the tablet's webcam (or from your Pictures library if provided by other sources). TriagePic offers auto-incrementing of mass casualty ID numbers, and can be used with a hospital's preprinted triage forms. As each patient is routed to a color-coded zone for treatment, information about that patient is sent to your hospital's specific instance of the TriageTrak web site, where it may be accessed by hospital reunification counselors and emergency managers.

Thus, there are two main components of the system:

1) An instance of the TriageTrak web site, where
* Accounts are managed for hospital staff (including volunteers and counselors) to use the system.
* A new disaster event is defined for TriageTrak.
* Hospital staff such as Emergency Operation Center personnel and family-reunification counselors can perform searches for patients that have arrived or have been reported to counselors by family members.
* Displays of reported people and of hospital-arrival statistics can be arranged.
* Staffers can report and edit arrivals.

2) TriagePic, a mobile app to report and edit mass casualty arrivals to the hospital (considered "found" people in the missing-person sense).  A disaster event must first be defined, and selected at TriagePic.  Victims that arrive at the hospital's perimeter triage station have their picture taken, a mass casualty ID assigned (which is not necessarily the same as a regular admitted-patient ID), and a routing quickly assigned to a colored zone (e.g., green, yellow, red, gray) based on severity. Because time is of the essence, little info is collected at this station, only:
* Picture (limited to one per patient in the first WinStore release)
* ID (e.g., which should match preprinted mass casualty forms if those are provided)
* Gender
* Pediatric versus adult patient

A patient name can also be collected but is not required.  Each patient's information is immediately sent to the TriageTrak web site by web service, typically over a WiFi connection.  If internet connectivity is missing or very slow, reports are queued for sending later.

TriagePic can also browse earlier sent reports (in the Outbox) or those sent from other devices (in All Stations).  Simple sorting and filtering controls are provided.  Alternatively, the Search charm supports text search by patient name or mass casualty ID, or using more advanced filtering.  Once a report of interest has been found, it can be viewed in more detail and if desired (and permitted), updated or deleted.

**Figure 1.  TriagePic for the Windows Store (informally "TP8").**
By Glenn Pearson, November, 2014.
![tp8 app flow dec 2014 g pearson](https://cloud.githubusercontent.com/assets/5719321/5429625/24154732-83c0-11e4-86dd-4c35437560bc.png)

## Before Running TriagePic for the First Time
### Getting Username and Password
See "[[How To Get TriageTrak Credentials]]".

## Using TriagePic-WinStore
![squarecameralogo 150x150](https://cloud.githubusercontent.com/assets/5719321/5603302/f922186a-934c-11e4-8b14-2d1a0c37529c.png)
### Startup and First-Run Wizard
During startup, a splash screen will show while web service calls are made.  If this is the first time the app is run after installation, a "Welcome to TriagePic" dialog will overlay, asking you for your TriageTrak credentials and (after credentials are accepted) organization.

**Figure 2a. Entering credentials.** During password entry, touching the eye symbol will reveal it, and syntax feedback is provided corresponding to TriageTrak's rules.

![startup wiz - step 1 cropped 486w 490h](https://cloud.githubusercontent.com/assets/5719321/6585809/02d1a27c-c74b-11e4-8ff5-b38c2b56b912.png)

**Figure 2b. Selecting your hospital (or organization or facility)**
![startup wiz - step 2 cropped 486w 490h](https://cloud.githubusercontent.com/assets/5719321/6586230/5b225144-c74e-11e4-9085-beec251efe09.png)

**Caution.**  If TriagePic is uninstalled, all local app data is deleted.  If TriagePic is subsequently reinstalled, the first run wizard will appear again.  Be aware that:
  * Updating the app from the Store will do an uninstall+reinstall, and thus delete local app data;
  * Of particular note, local app data at this time includes the Outbox list of patient reports sent from your device.  So this list will be momentarily empty after update or reinstall.  TriagePic will then automatically re-instantiate the Outbox list from data at TriageTrak. However, this process may introduce changes.

**Workaround for now if you want to retain local app data UNCHANGED:** You must manually copy it BEFORE the update (or uninstall), and then copy it back AFTER the update (or reinstall).  See "[[Retaining Local Data when Updating or Uninstalling then Reinstalling]]" for details. This workaround implies that your Windows Store settings disable automatic updating.

### Main Pages and Navigation
TriagePic can be used in landscape or portrait full-screen orientations.  It should also work well in partial-screen landscape modes, on tablets or other screens of average-to-large size and resolution. Testing to date on small tablets or low-resolution devices has been more limited. The appearance of the app can mutate with screen mode, and so differ from representative screenshots shown below.

After starting the app, on the "Home" page, you will see 5 main tiles:
* Checklist
* New Report
* Outbox
* All Stations
* Statistics

**Figure 3. Home Page**
![home cropped 719w 959h](https://cloud.githubusercontent.com/assets/5719321/6586270/a6ec6736-c74e-11e4-8a94-8e5d2b1060ed.png)

Also, when you swipe up from the bottom or down from the top bottom, you will generally see top and bottom app bars appear.  In most cases throughout the app, these will contain icons to jump quickly to these 5 main category pages. In addition, the Home Page's bottom app bar has a Help (?) button that opens your browser with this User Manual.

Many pages throughout the app will have the usual back-arrow icon in the upper-left corner, to take you back to where you were.

There are also 2 Modern UI "charms" supported, visible with a leftward swipe from the right edge:
* Search
* Settings

Each of the 5 main categories (plus Search and Settings, and a variant of "New Report" called "Edit Report"), and navigating within their subpages, is discussed below.

### Settings
When you tap the "Settings" charm, there appears the standard narrow flyout panel, with these items:
* My Credentials
* Policy Options, Set Centrally
* Options Set Here
* My Organization
* Data Privacy
* About + Support
* Permissions

Tap on any of these to get the related topic panel, which can then be dismissed with the left-arrow icon next to the title.  Or tap outside the panel area to close Settings.

_My Credentials._  Here you enter your TriageTrak username and password.  As you type, the syntax is checked locally.  When done, hit the "Validate" button to confirm that your credentials are recognized.

Also shown is your Windows login name and tablet name.  These are included in patient reports that you send.

_Policy Options, Set Centrally._  This shows the particular policy options for your organization that affect the behavior of TriagePic.  These are read-only here, and can only be changed on the TriageTrak web site.  They are:

* The enforced format of the Patient ID aka Mass Casualty ID.  There can be an optional fixed character-string prefix, then either a variable number of digits, or a particular fixed number with leading zeroes.
* The total number of triage zones, and for each the short name, meaning, and color.  [Note that TriageTrak does not yet fully support the flexibility that TriagePic-WinStore has.  The TriageTrak default is 6 zones: Green, BH Green, Yellow, Red, Gray, Black, where "BH" is Behavioral Health, e.g., needs counseling.]

_Options Set Here._ 
This pane also shows the URL of the TriageTrak web services to which TriagePic reports.  By default, a new download of TriagePic-WinStore will report to the NLM demo location and the latest production version of web services, e.g.:

  triagetrak.nlm.nih.gov/plws?wsdl

This is fine for evaluation, but once you get your own version of TriageTrak, you will need to point to it instead (e.g., through app customization).

As for active controls in this pane, this is limited so far to a control that blocks web service communications, of interest mainly for app testing.

_My Organization_.  Here you can select your organization (or hospital or facility) from those known to TriageTrak.  This will be the organization of record on reports you submit.  For the selected organization, also shown is related contact and organization ID information, as known to TriageTrak.  It is read-only here.

_Data Privacy._  This informational text is an abbreviated version of a longer version available in the Store's description.

_About + Support._ You'll find here a link to the GitHub Wiki's Home page, which in turn will have links to this User Manual and other documents.

_Permissions._  Unlike the above sections, this page has a standard Microsoft format.  The app needs 3 permissions at this time:
* Webcam - to take patient pictures.  (This is selectable as an on/off control.)
* Picture library - to pick up patient images that another app may have stored.
* Internet - to exchange information with TriageTrak.

### Checklist
Start here when a disaster event occurs and you set up your triage station.  Choose the disaster event from the list known to TriageTrak.  (You may need to ask your hospital's TriageTrak administrator to set up a new event.)

**Figure 4. Checklist**
![checklist](https://cloud.githubusercontent.com/assets/5719321/5602934/853c2d9c-933c-11e4-85c7-ab15915c6597.png)

IMPORTANT:  You will see only events visible with your role.  For instance, hospital staff can see hospital and public events.  Furthermore, at this time, the list will show ONLY events that are open for reporting from the app.  If you want to see previous events that are now closed, you must go to the TriageTrak web site.

It is recommended that you choose a hospital event rather than a public event for reporting.  The default hospital event is (usually) "Test with TriagePic", and there probably will be no open public event.

Also, provide information about who is operating the triage station, and their role(s).  You may either:

  * Leave this blank; or
  * Using "Pick", select one or more staffer names from any other apps on your device that supports the standard Win8 Person Contact Picker feature.  These will be separated by semicolons, and then you may optionally edit them further, e.g., to indicate roles; or
  * Type name(s) and optional role(s) as free text.

In the current implementation, the roster will be quietly appended to the patient's Notes field upon Send (but not ReSend), where it will be seen whenever you re-inspect the record.

[In the future, it would be desirable to allow you to pick multiple known people from other people lists, e.g., provided by your hospital, and associate them with known roles chosen by your hospital.  The Win7 version of TriagePic defines 4 fixed roles.]

### New Report
After Checklist, go to New Report, configure the first Patient ID number to use (if known), and await triage station arrivals.

**Figure 5.  New Report**
_As of Release 7, the Caption field (shown in this figure immediately below the photo) is no longer present; a caption can now be burned into a photo instead._
![new report](https://cloud.githubusercontent.com/assets/5719321/5602901/4d6413dc-933a-11e4-97e9-e805e1b7e6bb.png)

_Mass Casualty ID aka Patient ID._  The allowed format of this number will be constrained by policy (see Settings/Policy Options...).  By default, it's numeric part will start with "1" (within the specified format).  Usually, you'll have to change it from the default, because, for example:

* you are using your own paper triage forms with pre-printed mass casualty ID numbers, so the number in the app's Mass Casualty ID field must match your first paper form.
* there are multiple triage stations pre-assigned to different ranges of mass casualty IDs.
* Mass casualty IDs are assigned to the individuals before they get to the station; out-of-numeric-order arrivals are expected.
* You are continuing patient ingest that was started by an earlier station or staffer for this disaster event.

The Mass Casualty ID can be adjusted by direct editing or by using the "+" or "-" buttons, which may be tapped or (to run up or down) held.  This field will auto-increment after a new report is sent.

Whenever the value in the Mass Casualty ID field changes, a check is made with the Outbox and TriageTrak to see if the candidate ID has already been reported, in order to avoid duplicate IDs.  If there is a conflict, the text and checkbox fields will turn orange and you will see a message in orange above the ID field, e.g. "Used - in Outbox" or "Used - TriageTrak".

Regarding duplicate detection: To date, a ID has to be unique within the disaster event, but not across events. This conception will be changing in 2016 (supported by new web services), to require global (across event) ID uniqueness. Excluded from this check will be IDs that have already expired or been deleted at TriageTrak. This approach will make treatment of manual and AUTO-generated IDs (discussed below) more similar.

[Note that the Win 7 version of TriagePic (TP7) has additional features lacking in the current TP8 release:

* Patient ID bar coding reading.  TP7 has a separate dialog tool to use with an external barcode reader. This is less necessary in TP8. TP7 also has some experimental webcam barcode capability using the webcam, not present in TP8.
* A separate "Practice" mode, that can use a separate enumeration for Patient ID with a "Practice-" prefix.
]

[Also, TriagePic versions on other platforms are taking the lead on an alternative method, in cases where it's preferable to ask TriageTrak to generate a block (e.g., 32) of Mass Casualty IDs in advance. These are reserved for use by the requesting app, which remembers them and subsequently doles them out. They start with the string "AUTO", followed by the organization-assigned prefix and a number guaranteeing uniqueness across events. At this time, such numbers are chosen by TriageTrak and cannot be specified by the app user. While the current version of TP8 does not support this method, you may see "AUTO" IDs in the All Stations list or Search results, if your hospital uses the other platforms with TriagePic. Also, a particular ID without AUTO and with it are considered to be the same patient. So when New Report checks to see if an ID is already in use, and colors fields accordingly, it checks both with and without "AUTO".]

_Patient First and Last Name_.  A name can be collected but is not required.

_Photo By Webcam_.  To use the device camera to take a photo, tap the New Report box.  (If the TriagePic app is in narrow mode, you will immediately see a message asking you to make it wider for photo-taking.)  You'll then see the real-time image, where you can compose your shot. (There are additional controls at the bottom, whose contents may change depending on the nature of your tablet hardware. In particular, if you have both front-facing and back-facing cameras, pick the desired one.) Tap the screen anywhere to take the picture. (Details are slightly different under Windows 10.) After capture, there are 3 round icon buttons:
* "Crop" to manually crop it.
* "OK" to complete.
* "Retake" to try again

After "OK", check the image again (which will now be enlarged if you cropped it).  There are 3 rectangular buttons with left-arrow or right-arrow icons within them, plus (as of 3.7) a text box:
* (left-arrow) "Save Image".  Return to New Report page with photo.
* (left-arrow) "Cancel".  Return to New Report page without photo.
* Text box with hint: "Optional bottom caption. Burned in when Saved". As you type each key, it appears in white font atop the bottom of the photo. The caption will wrap if necessary. When you hit "Save Image", the text is burned into the image, and cannot be subsequently changed.
* (right-arrow) "Retake" to try again.

An alternative way to invoke this process is to swipe to reveal the bottom app bar and its "Webcam" icon button.

[Note that TriagePic on Win 7, iOS, and Android devices support multiple photos+captions per report.]

_Photo By Browsing._  Swipe to reveal the bottom app bar, and tap the "Pictures" icon button.  This goes to the standard Modern UI file-picking method, starting with the Files/Pictures folder and any subdirectories from which to pick. (As of Release 7, a burned-in caption cannot yet be added to a picked photo.)

_Notes._ Optional free text associated with the patient.  TriagePic will in some cases generate additional text, that will be combined with anything in this field into a "structured note" when viewed subsequently at TriageTrak or TriagePic's "Edit Report" page.  [Details of this subject to change.]

_Zone Choice._  Tap on one of the colored zone buttons (e.g., green, behavioral-health green, yellow, red, gray, black) based on severity of injuries.  As mentioned above, available zones can differ among different organizations.

_Gender._  Given the two checkboxes, obvious choices are:
* "Male"
* "Female"
Other choices are:
* "Unknown" (neither checked)
* "Complex" (both checked).
If you leave the gender unchecked, when you hit the Send button, there will be a confirmation dialog.

_Age Group._  Given the two checkboxes, obvious choices are:
* "Adult" (interpreted at TriageTrak as age of 18+)
* "Peds" (Pediatric/Youth, interpreted at TriageTrak as age of 0-17.)
Other choices are:
* "Unknown" (neither checked)
* "Other (e.g., Expectant)" (both checked).
If you leave the age group unchecked, when you hit the Send button, there will be a confirmation dialog.

_Send Button._  The large circular "Send" button becomes active when the minimum reporting requirements are met.  [Currently, a zone must be selected.]  When you tap it:
* the report is queued for sending (during which you'll see the moving dots progress bar), and if possible sent immediately.
* the page is readied for the next report, by incrementing the Patient ID and clearing the fields including the photo.

_Traffic Light._  Next to the Send button is a column of 3 colored squares, abstractly a "traffic light".  TriagePic repeatedly "pings" TriageTrak, to check the internet connectivity (typically over WiFi).  If round-trip internet connectivity is "red" (missing or very slow), attempting to send reports in the send queue is postponed until the traffic light shows "green" (under 1/2 second) or "yellow" (under 3 seconds).

_Abandoning an Unsent Report._  Swipe to reveal the bottom app bar, and choose "Delete".  This will clear fields except for Patient ID.

### Edit Report
#### Viewing, Changing, Resending
Further below, we will discuss how to find a particular report to edit.  Once it is found, you will be back in a page that appears much like "New Report", titled "Edit Report" (though maybe all you want to do is view it.)

It differs in these ways from "New Report":
* Above the Send button is text saying when the report was previously sent.
* If you change the record in any way, the "Edit Report" title turns red (with a asterisk appended) and the Send button is enabled.
* You can edit not just the text, but replace the photo too.
* If you decide not to send the changed report, navigate away the "Edit Report" page, e.g., to Home.  You'll get a confirmation dialog warning you that if you do so, you'll lose the edit.
* You can discard a report, as discussed next.

[Unlike Win 7 TriagePic, the current release for WinStore:
* does not support editing the Mass Casualty ID;
* does not prevent resending of an unchanged photo to conserve bandwidth.
]

#### Discarding a Previously-Sent Report
[This feature can be used at this time only with records found in the Outbox view, or the Outbox category of Search results.  Use with All Stations will be blocked.][Hmmm, still true? Maybe not]

Swipe to reveal the bottom app bar, and choose "Discard".  This will bring up a small dialog menu right above the button, with choices:
* "From outbox only".  Choosing this will then show "Discard from Outbox: Done".  The report will still exist on TriageTrak, but no longer in your Outbox list.
* "From TriageTrak too".  This will first try to delete the report from TriageTrak (actually, by expiring it), then, only if successful, delete it from the Outbox too.  As part of the process, an additional dialog will first come up, asking you to add to the comment field the reason why you want to delete it.  This  is optional, to aid the audit trail of changes.  You will be asked to press "Send" to forward the delete request to the web site.  Once that is confirmed, the local Outbox delete will occur as well.

### Outbox
The Outbox has reports that were sent, or re-sent, from this device only, and that are remembered on local disk.  Furthermore, it has two filter checkboxes at top, to limit reports shown to just my current organization (for people reporting from more than one facility, or with multiple "hats") and to just the current disaster event.  By default, these limits are both in effect.

The reports are shown as a vertically-scrolling list of cards.  In landscape mode, this list is to the left, with the currently selected report shown in more detail at right.  In some modes, the list and detail views are on separate screens, that you can navigate back and forth.

The detail view includes (revised in Release 6) the date and time when the patient "Arrived" (or more precisely, when the first report was sent), expressed in both local-timezone and universal (UTC) times.  If you edited and resent the report from the same device, then the most-recent "Updated" local and UTC times are also shown.

In the upper-right hand corner (of whichever view has the list), there's a Sort icon button.  This brings out a flyout panel that allows the sort order in the list to be changed.  There is an ascending/descending control, and a carousel control with various sort fields lists.  The list is not sorted until the flyout is dismissed (done by tapping on the main page).

The choice for filters and sort will be indicated in abbreviated form in the subtitle, and the post-filtering number of items.

If you want to edit (or delete) the selected item, swipe to get the bottom app bar.  You will see the Edit icon button, that takes you to the "Edit Report" page.  A faster way to go to "Edit Report" is to tap the photo area, whether or not a real photo is present.

If you need more advanced filtering, including by patient name or ID, use the Search charm instead.

### All Stations
The "All Stations" view is broadly similar to "Outbox", but the reports are potentially more numerous, and are fetched from TriageTrak. To make this tractable, in the current release:
  * The view is always limited to the current event. That is, unlike the Outbox, there is no "Current Event Only" checkbox that could be unchecked, only "My Org Only".
  * At most 250 reports will be fetched and shown; these will be the most recently sent or updated.  This is to minimize user wait time and the effects of memory loading.

To minimize stale data, a fresh fetch is performed, if possible, taking a few seconds, whenever
  * the app starts;
  * the All Stations view is visited from another page;
  * the app is on the All Stations page, then Windows suspends and later resumes it;
  * the sort option is changed, or the "My Org Only" checkbox toggled.

By "if possible", we mean if connectivity is adequate, not "red". If a fresh fetch is not possible, the last successful fetch will be shown instead. Other aspects:
  * If a fetch is in progress, the report count in the All Stations title usually will show "(...)".  Also, the subtitle that ordinarily shows the sort order will momentarily give you a progress message about the fetch, e.g., "Get reports for this event [step 2 of 5]".  
  * There is local disk caching of all-station reports for the current event.  If you change the current event, the cache will be flushed.
  * For now, you are not allowed to edit and resend a report item found in All Stations.  If it is not available in the Outbox, go to the TriageTrak web site to alter it. 
  * Be aware that TriageTrak does not dynamically notify TriagePic when a new or updated report occurs; nor does TriagePic constantly poll for such updates.  

### Search
When in TriagePic, swipe from the right edge to bring up the charm bar, and tap Search.  In the Search flyout panel, enter a string, typically a (partial) name or mass casualty ID.  As you type, beneath the entry field, a few suggestions for completion may appear.

Or leave this field blank to show all (but results may be large).

Launching the search, by [Enter] or the button at the right of the entry field, returns the results. You may have no results, or results in the Outbox or All Stations groups (selectable in the subtitle).  Results for one of these groups is shown as a time, as small items that fill top-to-bottom, then wrap to the next column to the right.  If a large number, horizontal swiping may be needed to see them all.

**Figure 6. Example Search Results**
![search results](https://cloud.githubusercontent.com/assets/5719321/5603069/92103654-9340-11e4-9a9f-a177a74071be.png)

These may be sorted (using the same Sort method as with Outbox and All Stations views).  In addition, there is a Filter icon button, not found with the Outbox and All Stations views.  This brings up a flyout with quite a few filter controls.  You can adjust what the search string denotes, filter on a particular event or subset of zones, and so on.  Such changes take effect when the flyout is dismissed (tap on the main page).

Tapping on a particular patient result will bring it up as a detail in flip view.  Flipping left or right horizontally will show its predecessors or successors in the list as ordered.  Use the back arrow icon to return to the results view.

**Figure 7. Example Detail Record from Search Results**
![search results detail](https://cloud.githubusercontent.com/assets/5719321/5603203/0b41509e-9346-11e4-813f-cd1e02690b18.png)

For a given detail [and this is recommended only when within the Outbox group at this time), tap on the photo area, or use the bottom app bar's Edit icon button, to bring up appropriate the Edit Report page.  As discussed earlier, from there the report may be deleted as well.

### Statistics
This provides graphical visualization of the Outbox data.  Tapping the Statistics tile will bring up a series of 7 pages, that are flipped through by horizontal swiping (or with a keyboard, left or right arrow).  We discuss them in appearance order. In some cases (e.g., wedges of pie charts), one can mouse-hover or touch-and-hold to see additional information about a datum. Data is grouped (revised in Release 6) using the local arrival date at the time and place of report (not UTC date). 

**Figure 8. First page of Statistics**
As of version 3.4, the layout is different than shown here... a new top subtitle is "Arrivals through this Station (in Outbox)", and the above-chart titles are a bit shorter but more meaningful.
![statistics](https://cloud.githubusercontent.com/assets/5719321/6515940/48a6137a-c35c-11e4-94f1-4b048a32a44a.png)

With 4 Pie Charts on a Page (percentages; also item counts shown next to keys)
* For All Open or Closed Events (shown above, with charts: By Assigned Triage Zone, By Gender, By Age Group, By Event)
* For _Current Event_ (with charts as previous, except last is By Date)

With 4 Horizontal Bar Charts on a Page (where the X axis shows counts)
* For All Open or Closed Events (with charts: By Assigned Triage Zone, By Gender, By Age Group, By Event)
* For _Current Event_ (with charts as previous, except last is By Date)

The final 3 are line graphs, with date as the X axis and daily count as the Y axis.  They will look like spike graphs when the date interval spanned is long. More typical short spans will be centered within a somewhat larger date range.
* Per Day, for Current Event
* Per Day, for All Open and Closed Events
* Per Day, Itemized by Event (Open Only).  This graph can have multiple lines.

###Credits
Contents of this document are by Glenn Pearson for NLM.  Screenshots are from winter 2014-15.