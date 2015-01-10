General tools and methodologies to test an app prior to App Store submission are documented by Microsoft.  We point out at few considerations here.

## When Creating a New App Package in Visual Studio
This is via Store/"Create App Packages..."

  * Be sure to first log into VS using the Windows Store account responsible for (your version of) this app, which is typically different than the Microsoft account you usually use during VS development. 
  * When a new app package is created and run locally, it will be a new install, which will wipe out all the persistent XML files.  That means the TP8 startup wizard will fire, asking for TT credentials.  If this happens during app certification testing (e.g., launched from VS/Store/"Create App Packages...", that in itself will cause the "crash and hang" test to fail (as well as the less-relevant Direct3D Trim after Suspend test).  The solution:
    * let it fail (or initially deselect those tests);
    * then run the app from the debugger, and enter the TT credentials. When you get to the main screen, stop the debug session;
    * run the app cert test again, but this time (to avoid building a new app package and ending up at square 1 again), run it from the standalone "Windows App Cert Kit" (part of the Windows SDK Kit).  Within the latter app, after you choose "Validate Windows Store App", you may have to browse to find TriagePic to run.