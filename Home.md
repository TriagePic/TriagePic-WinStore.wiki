Welcome to the TriagePic for Windows Store (TriagePic-WinStore) Wiki!
![squarecameralogo 150x150](https://cloud.githubusercontent.com/assets/5719321/5603302/f922186a-934c-11e4-8b14-2d1a0c37529c.png)

### Important Abbreviations
  * NLM.  The National Library of Medicine, Bethesda, MD, USA.
  * VS.  Visual Studio, the development environment.
  * TP8. The VS name of this project, and an informal name for the software.  Also, "TP8" appears internally as a prefix to a number of C# classes.
  * TT.  TriageTrak, the web site to which TP8 reports.

### Overview
TP8 is under development, and will be submitted shortly to the Store.  Consider it a beta release, for which your patience is appreciated.

The code was first developed under Windows 8.0 on Intel devices, and conversion to 8.1 begun in mid-2014, under Visual Studio Express 2013. As of December, 2014, there are two forks under parallel development:
* The original fork, called "TriagePic-WinStore", which started as a "minimal port to 8.1".  This works, but has compile-time warnings about deprecated functionality.  This will be released to the Store shortly.
* The alternative fork, called "TriagePic-8.1", which can be considered as "maximal port to 8.1" (but is not yet working, particularly split screens).  It tries to handle partial-screen landscape mode better.  Some capabilities from this have been copied over to TriagePic-WinStore, a process expected to continue.

At this time, it is not planned to test or certify for ARM devices prior to first Store release.

TriagePic is not a standalone product, although it can be used in offline mode.  To be useful, it must report using "PLUS" custom web services to an instance of NLM's "TriageTrak".  By default, the code reports to the demonstration instance https://triagetrak.nlm.nih.gov.  The TriagePic user will need "hospital staff" (or, if your own instance, "hospital administrator") credentials at TriageTrak in order to report there.

TriageTrak (TT) is a customization of NLM's People Locator (PL), particularly focused on hospital support for mass-casualty events.  PL and TT are related to the Sahana Software Foundation's "Vesuvius" open-source project, but differences in the provided web services and architecture means that TriagePic Windows Store will not work with Vesuvius at this time.  Institutions that want to adopt their own instance of TT should contact and work with NLM to achieve this.

The "Release Notes" (and predecessor "Pre Release Notes") below are actively maintained and the best place to see a chronological high-level overview of work in progress.  These are supplemented by the Github Issues tracker.

### More Info for Everyone
  * [[How To Get TriageTrak Credentials]]
  * [[User Guide to TriagePic from the Windows Store]]
  * [[Retaining Local Data when Updating or Uninstalling then Reinstalling]]
  * [[App and System Permissions, Privacy, and Security]]
  * [[Operational Issues, including Device-Specific Notes]]

### More Info for Developers
  * [[Code Methodology and Dependencies]]   
  * [[Overview of Code Structure]] 
  * [[Potential Future Features]] 
  * [[Release Notes]] and [[Pre Release Notes]]
  * [[Testing for Store App Certification]]
  * [[Handling Trademarks, Credits, Endorsements, Certificates, and End User Support]] 
  * [[Contacts]]