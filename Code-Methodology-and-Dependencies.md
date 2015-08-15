TriagePic is written in C#/XAML and built with VS Express 2012 for Windows 8.1 or its successor, with the NuGet package manager extension for 3rd party libraries.

## Credentials

To perform a build, the developer will have to self-generate (e.g., in Visual Studio) a certificate file "TP8_TemporaryKey.pfx" associated with the login account. To release to the Store, the developer will have to login into Visual Studio with a valid Microsoft Store account, and generate (VS and the Store in collaboration) a "TP8_StoreKey.pfx" certificate file. These files are NOT distributed through github.com.  (If you rename the Solution/Project file to something other than "TP8", then these files will be correspondingly named.)

NLM CEB developers ONLY have access to TP8_StoreKey.pfx at https://wiki.nlm.nih.gov/confluence/display/PL/TP8+Code+Signing+Information .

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

A drawback of this library is that documentation for it is diffuse on the web, mainly taking the form of third-party developers posting examples.  When looking at the examples, one will need to determine whether they represent the Silverlight, WFC, or RT variants.  The non-RT examples will need to be adapted for RT (e.g. Win 8 and 8.1) use.  Below are some useful links, gathered before mid-2013 (so mostly pre-8.1), when the TP8 charting code was largely built.  

_Examples for WinRT, Win 8_
* [windows 8 - How to change the palette colors of WinRT XAML Toolkit Chart controls? - Stack Overflow](http://stackoverflow.com/questions/14689031/how-to-change-the-palette-colors-of-winrt-xaml-toolkit-chart-controls)
* [WinRT XAML Toolkit Charting: Styling Legend](http://stackoverflow.com/questions/14855075/winrt-xaml-toolkit-charting-controls-how-to-style-legend-items)

_Examples for Silverlight_
* [Solution For Multi Color BarChart depends on the Value Using WCF](http://social.msdn.microsoft.com/Forums/en-US/silverlightcontrols/thread/dd46b472-5bc3-4e14-a72a-9cd1aff6149d/)
* [How to apply Multiple colours to the Bars in bar chart?](http://social.msdn.microsoft.com/Forums/en-US/silverlightnet/thread/a0c51534-1dd7-4c0d-8e99-8859b40d86e1/)
* [Databinding Multi-Series Charts | Beat Kiener's Blog](https://bkiener.wordpress.com/2010/02/07/databinding-multi-series-charts).  Note: Before 2015, domain was blog.thekerners.com.  It is now https bkiener.wordpress.com, and if downloading files, use new domain rnd.glauxsoft.ch.

_Examples for WPF_
* [c# - Multiple Series Charts with WPFtoolkit - Stack Overflow](http://stackoverflow.com/questions/5002786/multiple-series-charts-with-wpftoolkit)

_Other Alternative Libraries?_
* [Modern UI (Metro) Charts for Windows 8, WPF, Silverlight - Codeplex](http://modernuicharts.codeplex.com).  This project is claimed to be from-scratch code, but seems at the least inspired by WinRT XAML Toolkit.
* [Windows 8 Toolkit - Charts and More - Home](http://modernuitoolkit.codeplex.com/).  Mainly piecharts.

_Related ASP.Net Controls with Similar Properties to WinRT XAML Toolkit Objects_
* [Chart.Palette Property (System.Web.UI.DataVisualization.Charting)](http://msdn.microsoft.com/en-us/library/system.web.ui.datavisualization.charting.chart.palette.aspx)
* [Chart Controls](http://msdn.microsoft.com/en-us/library/dd456632.aspx)

