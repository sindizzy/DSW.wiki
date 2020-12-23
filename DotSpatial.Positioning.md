<div class="wikidoc">
<h1>DotSpatial.Positioning</h1>
<p>DotSpatial.Positioning was originally <a href="http://geoframework.codeplex.com/">
GeoFramework </a>and <a href="http://gps3.codeplex.com/">GPS.Net</a> - formerly commercial .NET components maintained by GeoFrameworks, LLC from 2004 to 2009. In 2009 the original developer
<a href="http://www.codeplex.com/site/users/view/jperson">Jon Person</a> decided to release the full source code of GPS.NET to the public domain for the benefit of the open source development community. Thanks Jon!</p>
<p style="padding-left:30px">GPS.NET version (3.0) is the latest release which had a short commercial debut before being released here on CodePlex. The purpose of this framework is to deliver intuitive real-time GPS functionality with maximum
<del>laziness</del> efficiency for all possible computers, mobile devices and NMEA-compliant GPS devices.</p>
<p style="padding-left:30px">GeoFramework&nbsp;version (2.0) is a project containing classes designed to simplify the task of writing Location-Based Services as well as mapping applications. The most frequently used classes in this project are
<strong>Angle</strong>, <strong>Latitude</strong>, <strong>Longitude</strong>, and
<strong>Position</strong>. These classes represent coordinates on Earth's surface and provide functions for calculating distance and bearing to other points on Earth. Other classes such as
<strong>Speed</strong> and <strong>Distance</strong> encapsulate measurements as well as conversions to other unit types. The entire library is globalized, supporting multiple numeric formats and cultures, and includes design-time type converters to add support
 for Windows Forms designers. Most classes also support conversion of values to and from string values. For example, the
<strong>Position</strong> class can output values in a specific format and parse formatted values back into an object. This project has no dependency on specific UI platforms, allowing it to be used in both GDI&#43; and WPF applications.</p>
<p>In 2009 BigStickCarpet and tidyup (GPS.NET and GeoFramework developers) lost contact with Jon Pearson (where are you Jon?)&nbsp;so they decided in the interests of keeping the projects alive the projects should be refactored and merged with DotSpatial. All
 the classes and libraries migrated from GeoFramework 2.0 and GPS.Net 3.0 to the DotSpatial project have been brought in&nbsp;under the DotSpatial.Positioning namespace. We've taken great care to ensure backward compatibility during this transition, so other
 than the new namespace, there should be little or no changes needed for your applications that were previously using GeoFramework and GPS.Net. The namespaces may get a little more refactoring yet as the projcts are melded together for consistency with DotSpatial.<br>
<br>
The existing GeoFramework 2.0 and GPS.Net 3.0 projects will remain on CodePlex for legacy purposes, but all future development will take place within the DotSpatial project. For this reason, we strongly encourage you to migrate your GPS.NET and GeoFrameworks
 applications to DotSpatial.<br>
<br>
As DotSpatial doesn&rsquo;t currently support the compact framework (and there is quite a bit of uncertainty about its future) we have included refactored working versions of GPS.NET and GeoFramework in the repository folder DotSpatial\DotSpatial.Positioning\DotSpatial.Positioning.Compact.
 This folder will be retained for the purpose of providing compact framework developers a place to keep this platforms version alive.</p>
<h2>GPS Features</h2>
<ul>
<li>Automatic detection of serial GPS devices (or devices found via a virtual serial port).
</li><li>Automatic detection of Bluetooth devices (when using the Microsoft Bluetooth stack.)
</li><li>Support for newer devices using the QualComm GPS chipset (namely, HTC devices such as the TyTn II, P3300 and AT&amp;T Tilt)
</li><li>Automatic baud rate detection. </li><li>Automatic recovery of lost connections. </li><li>A single code base which supports .NET Framework 2.0/3.x and .NET Compact Framework 2.0/3.x.
</li><li>Advanced GPS precision via Kalman filtering. </li><li>Support for desktops and mobile devices. </li><li>Support for the GPS Intermediate Driver on Windows Mobile 5.0&#43; </li><li>Support for real-time GPS data without relying on Microsoft's GPS API. </li><li>Support for control and monitoring of precision. </li><li>A set of animated gauge controls for desktops and mobile devices (Altimeter, Compass, Speedometer, SatelliteViewer, SatelliteSignalBar).&nbsp;This screen shot is captured from a desktop application. The
<strong>DoubleBufferedControl</strong> and <strong>PolarControl</strong> base classes are used to deliver smooth, flicker-free animations.<br>
<br>
<img title="ToolboxBig.png" src="http://i3.codeplex.com/download?ProjectName=gps3&DownloadId=77077" alt="ToolboxBig.png">
</li></ul>
<h2>Other Features</h2>
<ul>
<li>Supports any culture in any numeric format. </li><li>Supports formatting of objects to string values and vice-versa. </li><li>Supports geodetic equations such as calculating distance, bearing, travel time, and minimum travel speed.
</li><li>Supports distance and speed measurements and conversions in Imperical and Metric systems.
</li><li>Supports PROJ4-compliant datum and ellipsoids, referenced by EPSG number. </li><li>Supports XML serialization (and deserialization) to Geographic Markup Language (GML).
</li><li>Thorough use in a commercial, production environment. </li><li>Full IntelliSense documentation including remarks and examples. </li></ul>
<p>DotSpatial.Positioning&nbsp;includes source code for a project which is used to detect and resolve common GPS connectivity issues, it also provides a great&nbsp;way to get the hang of using the libraries. Built using DotSpatial.Positioning, the utility will
 scan the local machine for GPS devices then make suggestions on what could be improved. Suggestions are in clear English and can be clicked to attempt a fix. This utility can:</p>
<ol>
<li>Configure the GPS Intermediate Driver to correct COM: port and baud rate settings.
</li><li>Detect when Microsoft Bluetooth is installed but turned off. </li><li>Suggest ideal COM: port and baud rate settings to use. </li><li>Recommend one device as &quot;most reliable&quot; when multiple devices are detected. </li><li>Generate log files which can (with some tweaking of code) be sent to you for further study.
</li></ol>
<p>&nbsp;... the source code for this utility is provided in both C# and VB.NET for .NET Framework 2.0/3.5/4.0 and .NET Compact Framework 2.0/3.5. It can be found in the DotSpatial.Positioning solution.</p>
<p>Some connectivity issues to be aware of are:</p>
<ol>
<li>Check Windows Mobile 5.0&#43; devices for the correct GPS Intermediate Driver settings.
</li><li>Check that&nbsp;the Bluetooth radio is turned on. </li><li>Check the configuration of&nbsp;virtual serial ports if required by your GPS device.
</li></ol>
<p>&nbsp;</p>
<p>Below are a few screen shots from the utility running on&nbsp;the Visual Studio Windows Mobile emulator.</p>
<p><img title="Welcome1.png" src="http://i3.codeplex.com/download?ProjectName=gps3&DownloadId=79530" alt="Welcome1.png"><img title="Scan.png" src="http://i3.codeplex.com/download?ProjectName=gps3&DownloadId=79529" alt="Scan.png"><img title="Finish1.png" src="http://i3.codeplex.com/download?ProjectName=gps3&DownloadId=79527" alt="Finish1.png"><img title="Log1.png" src="http://i3.codeplex.com/download?ProjectName=gps3&DownloadId=79528" alt="Log1.png"></p>
<p>&nbsp;</p>
</div><div class="ClearBoth"></div>