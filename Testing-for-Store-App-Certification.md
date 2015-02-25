General tools and methodologies to test an app prior to App Store submission are documented by Microsoft.  We point out at few TP8-specific considerations here.

## When Creating a New App Package in Visual Studio
This is via top-menu Store/"Create App Packages..."
  * Be sure to first log into VS using the Windows Store account responsible for (your version of) this app, which is typically different than the Microsoft account you usually use during VS development. 
  * When a new app package is created and run locally, it will be a new install, which will wipe out all the "local app data" persistent XML files.  That means the TP8 startup wizard will fire, asking for TT credentials.  This is normally what you will observe during app certification testing (e.g., launched from VS/Store/"Create App Packages...").
  * Be sure to close VS's simulator before trying to run the app certification test.  Otherwise, you'll immediately get an obscure error 80073D05, about failure to delete package's previously existing application data.

If you would prefer to run the app certification test against TP8 already past the startup wizard (not required): 
  * Run TP8 from the VS debugger, and enter the TT credentials. When you get to, say, the TP8 main screen, stop the debug session.
  * run app cert test, but not from within VS (to avoid building a new app package and ending up at square 1 again).  Instead, run it from the standalone "Windows App Cert Kit", part of the Windows SDK Kit.  Within the latter app, after you choose "Validate Windows Store App", you may have to browse to find TriagePic to run.

## If Store Certification Fails
You will get a "failed" html report, and there usually will be one or more minidumps.  The latter can be viewed in VS or other debuggers such as WinDbg (part of the Windows SDK Kit).

Experience decoding minidumps generated during the App Cert Kit "hang and crash" test failures has been frustrating.  The top-level error is an opaque C000027b error.  How to attempt digging below that, using WinDbg, to the real error is detailed in the 2-part "Debugging a Windows 8.1 Store App Crash Dump" (on the msdn Ntdebugging blog) as well as several channel9 videos.  Following that procedure was unsuccessful, either because the minidump was ill-formed, or there was some mismatch of analytic tools.  Your mileage may vary.

An ultimately more successful approach was to run the Debug version to TriagePic under VS, select the "Suspend and Terminate" toolbar option, then start the app again.  This revealed some assertion failures, uncaught exceptions, and other problems to fix.

####For Reference:  Minidump Debugging
[Channel 9 videos in the "Defrag Tools" Series.]
(http://channel9.msdn.com/Shows/Defrag-Tools/)
In particular, see those about Windows 8.1 hangs and crashes: #67 Background Task Cash, #68 HTTP Request Crash, #69 XML Load Crash  

Debugging a Windows 8.1 Store App Crash Dump [Part 1]
(http://blogs.msdn.com/b/ntdebugging/archive/2014/01/13/debugging-a-windows-8-1-store-app-crash-dump.aspx)
 [Part 2]
(http://blogs.msdn.com/b/ntdebugging/archive/2014/01/13/debugging-a-windows-8-1-store-app-crash-dump-part-2.aspx)

[Analyzing a User-Mode Dump File with WinDbg]
(https://msdn.microsoft.com/en-us/library/windows/hardware/ff538058%28v=vs.85%29.aspx)

[Symbol path for Windows debuggers]
(https://msdn.microsoft.com/en-us/library/windows/hardware/ff558829%28v=vs.85%29.aspx)

[What are .ni.dll and .ni.exe files in a minidump?]
(http://stackoverflow.com/questions/15894662/what-are-ni-dll-and-ni-exe-files-in-a-minidump)

[SOS.dll (SOS Debugging Extension)]
(https://msdn.microsoft.com/en-us/library/bb190764%28v=vs.110%29.aspx)

[Force windbg to load symbols (old post)]
(http://seclib.blogspot.com/2005/07/force-windbg-to-load-symbols.html)

[Wintellect PowerShell Module
(includes Add-NgenPdbs command to create pdbs for .ni. files)]
(https://github.com/Wintellect/WintellectPowerShell)

[STOWED_EXCEPTION_INFORMATION_V2 structure]
(http://msdn.microsoft.com/en-us/library/windows/desktop/dn600343(v=vs.85).aspx)