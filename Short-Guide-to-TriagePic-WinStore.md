## Introduction
This guide covers the main features of TriagePic-WinStore, **anticipated** for the first Win-Store release.

(For the version of TriagePic to use with the traditional Windows desktop, XP - Win 8, first get TriageTrak hospital staff credentials, then using them, log on to triagetrak.nlm.nih.gov.  In the left column, select "TriagePic", and follow further instructions in the tabbed sections.)

TriagePic, a hospital-based Windows Store app, helps quickly gather photos and minimal information about disaster victims arriving at a perimeter triage station, particularly to assist with family reunification. Photos can be gathered using the tablet's webcam (or from your Pictures library if provided by other sources). TriagePic offers auto-incrementing of mass casualty ID numbers, and can be used with a hospital's preprinted triage forms. As each patient is routed to a color-coded zone for treatment, information about that patient is sent to your hospital's specific instance of the TriageTrak web site, where it may be accessed by hospital reunification counselors and emergency managers.

Thus, there are two main components of the system:

1) An instance of the TriageTrak web site, where
* Accounts are managed for hospital staff (including volunteers and councilors) to use the system.
* A new disaster event is defined for TriageTrak.
* Hospital staff such as Emergency Operation Center personnel and family-reunification councilors can perform searches for patients that have arrived or have been reported to councilors by family members.
* Displays of reported people and of hospital-arrival statistics can be arranged.
* Staffers can report and edit arrivals.

2) TriagePic, a mobile app to report and edit mass casualty arrivals to the hospital (considered "found" people in the missing-person sense).  A disaster event must first be defined, and selected at TriagePic.  Victims that arrive at the hospital's perimeter triage station have their picture taken, a mass casualty ID assigned (which is not necessarily the same as a regular admitted-patient ID), and a routing quickly assigned to a colored zone (e.g., green, yellow, red, gray) based on severity. Because time is of the essence, little info is collected at this station, only:
* Picture (limited to one per patient in the first WinStore release)
* ID (e.g., which should match preprinted mass casualty forms if those are provided)
* Gender
* Pediatric versus adult patient

A patient name can also be collected but is not required.  Each patient's information is immediately sent to the TriageTrak web site by web service, typically over a WiFi connection.  If internet connectivity is missing or very slow, reports are queued for sending later.

TriagePic can also browse earlier sent reports (in the Outbook) or those sent from other devices (in All Stations).  Simple sorting and filtering controls are provided.  Alternatively, the Search charm supports text search by patient name or mass casualty ID, or using more advanced filtering.  Once a report of interest has been found, it can be viewed in more detail and if desired (and permitted), updated or deleted.

## Using TriagePic-WinStore
### Main Pages and Navigation
After starting the app, on the "Home" page, you will see 5 main tiles:
* Checklist
* New Report
* Outbox
* All Stations
* Statistics

Also, when you swipe up from the bottom or down from the top bottom, you will generally see top and bottom app bars appear.  In most cases, these will contain icons to jump quickly to these 5 main category pages.

Many pages will have the usual back-arrow icon in the upper-left corner, to take you back to where you were.

There are also 2 Modern UI "charms" supported, visible with a leftward swipe from the right edge:
* Search
* Settings

Each of the 5 main categories (plus Search and Settings), and navigating within their subpages, is discussed below.

### Settings
When you tap the "Settings" charm, there appears the standard narrow flyout panel, with these items:
* My Credentials
* Policy Options, Set Centrally
* Options Set Here
* My Organization
* Data Privacy
* Permissions

Tap on any of these to get the related topic panel, which can then be dismissed with the left-arrow icon next to the title.  Or tap outside the panel area to close Settings.

_My Credentials._  Here you enter your TriageTrak username and password.  As you type, the syntax is checked locally.  When done, hit the "Validate" button to confirm that your credentials are recognized.

Also shown is your Windows login name and tablet name.  These are included in patient reports that you send.

_Policy Options, Set Centrally._  This shows the particular policy options for your organization that affect the behavior of TriagePic.  These are read-only here, and can only be changed on the TriageTrak web site.  They are:

* The enforced format of the Patient ID aka Mass Casualty ID.  There can be an optional fixed character-string prefix, then either a variable number of digits, or a particular fixed number with leading zeroes.
* The total number of triage zones, and for each the short name, meaning, and color.  [Note that TriageTrak does not yet fully support the flexibility that TriagePic-WinStore has.  The TriageTrak default is 6 zones: Green, BH Green, Yellow, Red, Gray, Black, where "BH" is Behavioral Health, e.g., needs counseling.]

_Options Set Here._ 
This pane also shows the URL of the TriageTrak web services to which TriagePic reports.  By default, a new download of TriagePic-WinStore will report to the NLM demo location and the latest production version of web services, e.g.:

  triagetrak.nlm.nih.gov/?wsdl&api=31

This is fine for evaluation, but once you get your own version of TriageTrak, you will need to point to it instead.  (The pane gives a hint how the install person should do that in the current release.)

As for active controls in this pane, this is limited so far to a control that blocks web service communications, of interest mainly for app testing.

_My Organization_.  Here you can select your organization (or hospital or facility) from those known to TriageTrak.  This will be the organization of record on reports you submit.  For the selected organization, also shown is related contact and organization ID information, as known to TriageTrak.  It is read-only here.

_Data Privacy._  [informational text - to do]

_Permissions._  Unlike the above sections, this page has a standard Microsoft format.  The app needs 3 permissions at this time:
* Webcam - to take patient pictures.  (This is selectable as an on/off control.)
* Picture library - to pick up patient images that another app may have stored.
* Internet - to exchange information with TriageTrak.

### Checklist
Start here when a disaster event occurs and you set up your triage station.  Choose the disaster event from the list known to TriageTrak.  (You may need to ask your hospital's TriageTrak admin to set up a new event.)

Also, provide information about who is operating the triage station, and their roles.  [This code needs more build out currently; for now, the rostering may be left blank. It is intended to allow you to pick known people from separate apps with people lists, e.g., provided by your hospital, and associate them with known roles.]

### New Report
....more to come

### Outbox
### All Stations
### Statistics