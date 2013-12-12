## Introduction
This guide covers the main features of TriagePic-WinStore, **anticipated** for the first Win-Store release.

(For the version of TriagePic to use with the traditional Windows desktop, XP - Win 8, first get TriageTrak hospital staff credentials, then using them, log on to triagetrak.nlm.nih.gov.  In the left column, select "TriagePic", and follow further instructions in the tabbed sections.)

TriagePic, a hospital-based Windows Store app, helps quickly gather photos and minimal information about disaster victims arriving at a perimeter triage station, particularly to assist with family reunification. Photos can be gathered using the tablet's webcam. TriagePic can be used with a hospital's preprinted triage forms, auto-incrementing mass casualty ID numbers. As each patient is routed to a color-coded zone for treatment, information about that patient is sent to your hospital's specific instance of the TriageTrak web site, where it may be accessed by hospital reunification counselors and emergency managers.

Thus, there are two main components of the system:

1) An instance of the TriageTrak web site, where
* Accounts are managed for hospital staff (including volunteers and councilors) to use the system.
* A new disaster event is defined for TriageTrak.
* Hospital staff such as Emergency Operation Center personnel and family-reunification councilors can perform searches for patients that have arrived or have been reported to councilors by family members.
* Displays of reported people and of hospital-arrival statistics can be arranged.
* Staffers can report and edit arrivals.

2) TriagePic, a mobile app to report and edit mass casualty arrivals to the hospital (considered "found" people in the missing-person sense).  A disaster event must first be defined, and selected at TriagePic.  Victims that arrive at the hospital's perimeter triage station have their picture taken, a mass casualty ID assigned (which is not necessarily the same as a regular admitted-patient ID), and a routing quickly assigned to a colored zone (e.g., green, yellow, red, gray) based on severity. Because time is of the essence, little info is collected at this station, only:
* Picture (limited to one per patient)
* ID (e.g., which should match preprinted mass casualty forms if those are provided)
* Gender
* Pediatric versus adult patient
A patient name can also be collected but is not required.  Each patient's information is immediately sent to the TriageTrak web site by web service.

## Using TriagePic-WinStore
After starting the app, on the "Home" page, you will see 5 main tiles:
* Checklist
* New Report
* Outbox
* All Stations
* Statistics

Also, when you swipe up from the bottom or down from the top bottom, you will generally see top and bottom app bars appear.  In most cases, these will contain icons to jump quickly to these 5 main category pages.

There are also 2 Modern UI "charms" supported, visible with a leftward swipe from the right edge:
* Search
* Settings

### Adjusting Settings on First Install
By default, a new download of TriagePic-WinStore will report to the demo location http://triagetrak.nlm.nih.gov.  This is fine for evaluation, but once you get your own version of triagetrak, you will need to point to it instead.

### Checklist
Start here when a disaster event occurs and you set up your triage station.  Choose the disaster event from the list known to TriageTrak.  (You may need to ask your hospital's TriageTrak admin to set up a new event.)

Also, provide information about who is operating the triage station, and their roles.  [This code needs more build out currently; for now, the rostering may be left blank. It is intended to allow you to pick known people from separate apps with people lists, e.g., provided by your hospital, and associate them with known roles.]

### New Report
....more to come