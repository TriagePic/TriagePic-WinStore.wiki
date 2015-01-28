TriagePic is written in C#/XAML and built with VS Express 2012 for Windows 8.0 or its successor, with the NuGet package manager extension for 3rd party libraries.

## NuGet Packages

The following libraries were installed into VS and the TP8 project using the NuGet Package Manager within VS:

  * Callisto, by Tim Heuer.  Use in TP8 project: subcategory flyouts for main App Settings
    * WARNING for Win8.0 branch.  Latest Callisto didn't load into Win 8.0.  Had to use back-dated one.  Main trunk (when pushed to GitHub) will use latest Callisto.
  * Json.Net [Newtonsoft.Json] by James Newton-King.  Use in project:  Parse results from TriageTrak web service calls, e.g., SearchWithAuth().
  * WinRT Xaml Toolkit [WinRTXamlToolkit]  Silverlight XAML/C# controls ported first to WFC then RT.  Pre-requisite for next item.
  * WinRT Xaml Toolkit - Data Visualization Controls [WinRTXamlToolkit.Controls.DataVisualization] Also ported.  Use in project: "Statistics" charting

## Other Libraries

Besides packages downloadable with NuGet, TP8 uses a separately-built popup/flyout library, PopupHelpers.Lib.  A description of it is [here](http://socialeboladev.wordpress.com/2012/10/14/turn-any-usercontrol-into-a-pleasing-dialogflyout-in-windows-8/), which includes a link to the .zipped VS project [here](https://app.box.com/s/0dmu5fqx4tpfw4l528j9).  This was built as a separate local project (not included here in this GitHub project).  For initial debug, the resulting .dll, .pdb, and .pri were copied over to TP8/bin/Debug and a reference to the dll created in the TP8 project.  Later, TP8 just used a reference to PopupHelpers/Release/...

It should be noted that PopupHelpers was integrated long before Callisto, and maybe the latter's flyouts would do the job as well.  Didn't feel like reprogramming.  And maybe a Win 8.1 version of TP8 has other options.  (PopupHelpers.Lib must be separately targeted and compiled for Win8.0 branch and main 8.1 trunk.)

## About the Charting Package.
As mentioned above, TP8 uses "WinRT Xaml Toolkit", and its "Data Visualization Controls" extension, for piecharts, bar charts, and line charts.  This is an OK library, chosen because it is both no-cost and open-source.  It was originally developed by a Microsoft Silverlight team, since disbanded when Silverlight development was stopped.  It was ported first to WFC, then (by a different developer) to RT. (It is vaguely recalled that there is a version of this in Callisto, but the stand-alone version integrated more easily.  In theory, if there's any further development of this library, it is more likely in Callisto.)

A drawback of this library is that documentation for it is diffuse on the web, mainly taking the form of third-party developers posting examples.  When looking at the examples, one will need to determine whether they represent the Silverlight, WFC, or RT variants.  The non-RT examples will need to be adapted for RT (e.g. Win8.1) use. 

 WinRT Xaml Toolkit [WinRTXamlToolkit]  Silverlight XAML/C# controls ported first to WFC then RT.  Pre-requisite for next item.
  * WinRT Xaml Toolkit - Data Visualization Controls [WinRTXamlToolkit.Controls.DataVisualization] Also ported.  Use in project: "Statistics" charting
