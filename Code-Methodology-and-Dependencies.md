TriagePic is written in C#/XAML and built with VS Express 2012 for Windows 8.0 or its successor, with the NuGet package manager extension for 3rd party libraries.

## NuGet Packages

The following libraries were installed into VS and the TP8 project using the NuGet Package Manager within VS:

  * Callisto, by Tim Heuer.  Use in TP8 project: subcategory flyouts for main App Settings
    * WARNING.  Latest Callisto didn't load into Win 8.0.  Had to use back-dated one.
  * Json.Net [Newtonsoft.Json] by James Newton-King.  Use in project:  Parse results from TriageTrak web service calls, e.g., SearchWithAuth().
  * MyToolkit by Rico Suter.  Use in project: FindVisualChild function.  (Some non-sticky experiments with other functions too.)  SOME PROBLEM... Temporarily dropped (with loss of function to display "n of m" in title during report flipping)
  * WinRT Xaml Toolkit [WinRTXamlToolkit]  Silverlight XAML/C# controls ported first to WFC then RT.  Pre-requisite for next item.
  * WinRT Xaml Toolkit - Data Visualization Controls [WinRTXamlToolkit.Controls.DataVisualization] Also ported.  Use in project: "Statistics" charting

## Other Libraries

Besides packages downloadable with NuGet, TP8 uses a separately-built popup/flyout library, PopupHelpers.Lib.  A description of it is [here](http://socialeboladev.wordpress.com/2012/10/14/turn-any-usercontrol-into-a-pleasing-dialogflyout-in-windows-8/), which includes a link to the .zipped VS project [here](https://app.box.com/s/0dmu5fqx4tpfw4l528j9).  This was built as a separate local project (not included here in this GitHub project).  The resulting .dll, .pdb, and .pri were copied over to TP8/bin/Debug and a reference to the dll created in the TP8 project.

It should be noted that PopupHelpers was integrated long before Callisto, and maybe the latter's flyouts would do the job as well.  Didn't feel like reprogramming.