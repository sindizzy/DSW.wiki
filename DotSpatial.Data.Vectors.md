<div class="wikidoc">
<h1>Vector Data Classes</h1>
<table border="0" width="301" cellspacing="0" cellpadding="0">
<tbody>
<tr>
<td valign="top" width="150"><img title="Vectors" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=165525" alt="Vectors" width="219" height="190" border="0" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border:0px"></td>
<td valign="top" width="150"><img title="table" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=165527" alt="table" width="217" height="189" border="0" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border:0px"></td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<p><strong>Description</strong> <br>
Vectors are geographic features that are represented by storing graphical information as vertex locations that are connected by lines, or in the case of points, as a symbol centered on the location.&nbsp; The advantage of vector graphics is that they don't
 become pixelated as you zoom in and out.&nbsp; The major categories are Points, Lines and Polygons.&nbsp; The simplest data format that is used for these types of geographic elements is called the shapefile.&nbsp; This is a public format that was originally
 pioneered by ESRI, but has subsequently released as an open standard.&nbsp; The Shapefile does not have any topologic information, that is information about the relationships between different elements.&nbsp; Shapes in a shapefile are distinguished as different
 file types for Point, MultiPoint, Line and Polygon.&nbsp; Each shape can be paired with a row of ancillary information, called attributes, from a dbf file.&nbsp; The ancillary information is organized like a database table, with specific fields or columns
 of information that contain values that have the same meaning and data type.&nbsp; The combination of a shape (or geometry) with a row of attributes is called a Feature.&nbsp;</p>
<p>The basic data access member is the FeatureSet.&nbsp; It has a collection of Features.&nbsp; Each feature has a &ldquo;BasicGeometry&rdquo; property and a &ldquo;DataRow&rdquo; property to access the vector and attribute information.&nbsp; The DataRows are
 also stored in a table, which is in the DataTable property of the FeatureSet.&nbsp; More information about what a Geometry is can be found under the documentation for the Topology module.&nbsp; Under development are more advanced classes like FeatureRow and
 FeatureTable.&nbsp; A FeatureRow is organized with the well known binary stored in one of the fields as a &ldquo;BLOB&rdquo; or &ldquo;binary large object&rdquo;.&nbsp; This binary can be translated into geometric features with the help of the WKBFeatureReader
 class, but the FeatureRow hosts external properties for the Shape or Geometry to perform this translation for you and cache the result so that you don&rsquo;t perform a lot of unnecessary translation.</p>
<p>The following tables contain information about loading times for various sizes of shapefiles.</p>
<h4>Line Shapefiles</h4>
<table width="621" style="height:135px">
<tbody>
<tr>
<td>File Name</td>
<td>Size of shp</td>
<td>Size of shx</td>
<td>Size of dbf</td>
<td>Number of Shapes in the file</td>
<td>Time to Load and Display File</td>
</tr>
<tr>
<td><a href="http://gis.utah.gov/data/">Utah Roads</a></td>
<td>128&nbsp;MB</td>
<td>3&nbsp;MB</td>
<td>308&nbsp;MB</td>
<td>400,000</td>
<td>10 Seconds</td>
</tr>
<tr>
<td><a href="http://download.geofabrik.de/asia.html">India Roads</a></td>
<td>300&nbsp;MB</td>
<td>&nbsp;8&nbsp;MB</td>
<td>&nbsp;97&nbsp;MB</td>
<td>1 Million</td>
<td>20 Seconds</td>
</tr>
<tr>
<td><a href="http://download.geofabrik.de/europe.html">Great Britain&nbsp;Roads</a></td>
<td>671&nbsp;MB</td>
<td>28&nbsp;MB</td>
<td>347&nbsp;MB</td>
<td>3.6 Million</td>
<td>50 Seconds</td>
</tr>
<tr>
<td><a href="http://download.geofabrik.de/asia.html">Japan Roads</a></td>
<td>1.3 GB</td>
<td>52 MB</td>
<td>647 MB</td>
<td>&nbsp;6.8 Million</td>
<td>1 Minute 47 Seconds</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<h4>Polygon&nbsp;Shapefiles</h4>
<table width="621" style="height:135px">
<tbody>
<tr>
<td>File Name</td>
<td>Size of shp</td>
<td>Size of shx</td>
<td>Size of dbf</td>
<td>Number of Shapes in the file</td>
<td>Time to Load and Display File</td>
</tr>
<tr>
<td><a href="http://download.geofabrik.de/north-america.html">California Land Use</a></td>
<td>90&nbsp;MB</td>
<td>2&nbsp;MB</td>
<td>25&nbsp;MB</td>
<td>340,000</td>
<td>13 Seconds</td>
</tr>
<tr>
<td><a href="http://download.geofabrik.de/asia.html">Buildings in Japan</a></td>
<td>363&nbsp;MB</td>
<td>18&nbsp;MB</td>
<td>172&nbsp;MB</td>
<td>2.3 Million</td>
<td>1 Minute</td>
</tr>
<tr>
<td><a href="http://download.geofabrik.de/europe.html">Buildings in&nbsp;Great Britain</a></td>
<td>600&nbsp;MB</td>
<td>29&nbsp;MB</td>
<td>280&nbsp;MB</td>
<td>3.8 Million</td>
<td>2 Mintues</td>
</tr>
<tr>
<td><a href="http://download.geofabrik.de/asia.html">Buildings in Russia (Asia)</a></td>
<td>793 MB</td>
<td>43 MB</td>
<td>409 MB</td>
<td>5.5 Million</td>
<td>3 Mintues 44 Seconds</td>
</tr>
</tbody>
</table>
<p>Times were calculated using the included DemoMap application.&nbsp;</p>
<p>Processor: Intel i7-3770 CPU 3.40 GHz</p>
<p>Ram: 8 GB</p>
<p><span style="font-size:x-large">Vector Data Classes And Sample Code</span></p>
<p><a title="Beginner" href="http://dotspatial.codeplex.com/wikipage?title=DotSpatial.Data.Vectors.Beginner"><img title="Beginner" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=165513" alt="Beginner" width="495" height="81" border="0" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border-width:0px"></a></p>
<p><img title="expert" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=165515" alt="expert" width="501" height="84" border="0" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border-width:0px"></p>
</div><div class="ClearBoth"></div>