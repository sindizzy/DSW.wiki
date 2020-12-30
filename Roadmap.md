<div class="wikidoc">
<p><strong>Immediate Goals</strong></p>
<p>Goals for 1.5 are generally related to enhanced stability (list bug numbers here that we should target):</p>
<ul>
<li><a href="http://dotspatial.codeplex.com/workitem/23782" target="_blank">Issue 23782</a>&nbsp;- GDAL Extension and GeoTiff files error
</li><li><a href="http://dotspatial.codeplex.com/workitem/23848" target="_blank">Issue 23848</a>&nbsp;- Feature selection
</li></ul>
<p>&nbsp;</p>
<p>Version 1.4 was released in November 2012.</p>
<p>&nbsp;</p>
<p><strong>Seeking Functionality</strong></p>
<p>In Fall 2010, Anderson Sandes did a survey of over 300 GIS professionals in an effort to assess the relative importance of selected GIS functionality. The results of his survey are currently in preparation for publication in a GIS journal. Results indicate
 the following ranking of GIS functionality (with average &quot;importance rating&quot; in parentheses.):&nbsp;</p>
<p>(1) view vector data: 6.51, (2) view attribute data: 6.48, (3) display data on map: 6.42, (4) support different projections and coordinates systems: 6.40, (5) edit attribute data: 6.35, (6) save edited attribute data: 6.34, (7) edit vector data: 6.32, (8)
 save edited vector data: 6.32, (9) view raster data: 6.14, (10) perform basic analyses (e.g. clip features and create buffers): 6.06, (11) connect to databases: 5.94, (12) perform joins and spatial joins: 5.91, (13) allow printing of maps: 5.9, (14) allow
 customization of map symbology: 5.80, (15) perform georeferencing: 5.76, (16) perform advanced analyses (e.g. density, interpolation): 5.5, (17) support web-based data sources (e.g. support conversion to KML format and create web mapping services: 5.29, (18)
 perform statistic analyses (e.g. analyses of patterns and clusters): 5.10, (19) save edited raster data: 5.08, (20) edit raster data: 4.8, and (21) geocode: 4.78.&nbsp;</p>
<p>The following table lists each of these categories of functionality together with specific DotSpatial details and tasks, in the context of a road map for releases of the DotSpatial library.&nbsp;</p>
<table border="0">
<tbody>
<tr>
<td><strong>Feature/Functionality</strong></td>
<td><strong>Associated Issue(s)</strong></td>
<td><strong>Version </strong></td>
<td><strong>Version</strong></td>
<td><strong>Version</strong></td>
<td><strong>Version</strong></td>
<td><strong>Version&nbsp;</strong></td>
</tr>
<tr>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>0.7<br>
1 Oct 2010</td>
<td>0.8<br>
31 Jan&nbsp;2011</td>
<td>0.9<br>
31 Mar 2011</td>
<td>1.0 <br>
13 June 2011</td>
<td>&nbsp;1.1</td>
</tr>
<tr>
<td><strong>Read and Write Vector Data</strong></td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;&nbsp; - Shapefiles (Read/Write)</td>
<td>&nbsp;</td>
<td>&nbsp;X</td>
<td>&nbsp;X</td>
<td>&nbsp;X</td>
<td>&nbsp;X</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;&nbsp; - WFS (Read)</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;X</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;&nbsp; - ESRI Personal Geodatabase (Read/Write)</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td><br>
</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;&nbsp; - Other</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td><strong>Read and Write Raster Data</strong></td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;&nbsp; - Binary Grid, BGD (Read/Write)</td>
<td>&nbsp;</td>
<td>&nbsp;X</td>
<td>&nbsp;X</td>
<td>&nbsp;X</td>
<td>&nbsp;X</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;&nbsp; - GeoTIFF (Read/Write)</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;X</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;&nbsp; - ESRI Coverage (Read)</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;&nbsp; - Web Coverage Service, WCS (Read)</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;X</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;&nbsp; - NetCDF (Read/Write)</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;X</td>
<td>&nbsp;</td>
</tr>
<tr>
<td><strong>Map Display and Interaction</strong></td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;&nbsp; - Symbology&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;X</td>
<td>&nbsp;X</td>
<td>&nbsp;X</td>
<td>&nbsp;X</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;&nbsp; - Zoom and Pan Navigation&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;X</td>
<td>&nbsp;X</td>
<td>&nbsp;X</td>
<td>&nbsp;X</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;&nbsp; - Layer Management&nbsp;</td>
<td>&nbsp;250</td>
<td>&nbsp;X</td>
<td>&nbsp;X</td>
<td>&nbsp;X</td>
<td>&nbsp;X</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;&nbsp; - Complex&nbsp;Symbology&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;X</td>
<td>&nbsp;X</td>
<td>&nbsp;X</td>
<td>&nbsp;X</td>
<td>&nbsp;</td>
</tr>
<tr>
<td><strong>Labeling</strong></td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;&nbsp; - Simple Feature labeling</td>
<td>&nbsp;</td>
<td>&nbsp;X</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;&nbsp;&nbsp;- Label Rotation Based on&nbsp; a Feature Attribute</td>
<td>&nbsp;246</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td><strong>Attribute Tables</strong></td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;&nbsp; - DBF (shapefile) (Read/Write)</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;&nbsp; - ODBC Database Connection (Read/Write)</td>
<td>&nbsp;206</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td><strong>Topology and Topological Analyses</strong></td>
<td>&nbsp;</td>
<td>&nbsp;X</td>
<td>&nbsp;X</td>
<td>&nbsp;X</td>
<td>&nbsp;X</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;&nbsp; - NTS integration&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;X</td>
<td>&nbsp;X</td>
<td>&nbsp;X</td>
<td>&nbsp;X</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;&nbsp; - Topological analyses&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;X</td>
<td>&nbsp;X</td>
<td>&nbsp;X</td>
<td>&nbsp;</td>
</tr>
<tr>
<td><strong>Plugins/Extensions</strong></td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;X</td>
<td>&nbsp;X</td>
<td>&nbsp;X</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;&nbsp; - GPS&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;X</td>
<td>&nbsp;X</td>
<td>&nbsp;X</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;&nbsp; - Model Builder and tools</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;X</td>
<td>&nbsp;X</td>
<td>&nbsp;X</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;&nbsp; - GPS Integration</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;X</td>
<td>&nbsp;X</td>
<td>&nbsp;X</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;&nbsp; -&nbsp;Improved Feature/Raster/Image Identifier</td>
<td>&nbsp;249</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;X</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;X</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td><strong>Projections</strong></td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;&nbsp; - Support all MW4 Projections and better Projection info</td>
<td>&nbsp;194, 247, 245</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td><strong>Project Management</strong></td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;&nbsp; - Support all MW4 Project Files and Symbology Files</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;&nbsp; - DotSpatial Project files (dspx)</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td><strong>Documentation</strong></td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;&nbsp; -&nbsp;End user/GUI documentation&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;&nbsp; - Programmer documentation</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;&nbsp; -&nbsp;Demonstration Code &nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
</tbody>
</table>
</div><div class="ClearBoth"></div>