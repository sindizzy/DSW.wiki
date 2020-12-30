<div class="wikidoc">
<p><span style="font-size:xx-large">FeatureSet in IndexMode</span></p>
<table border="0" cellspacing="0" cellpadding="0" width="743">
<tbody>
<tr>
<td width="269" valign="top"><img title="IndexWhiteShadow" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176064" border="0" alt="IndexWhiteShadow" width="240" height="171" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border:0px"></td>
<td width="472" valign="top">When the featureset is in index mode, it is designed to work using less memory and only supporting the values needed for drawing.&nbsp; To preserve this lower memory state, avoid accessing the &ldquo;Features&rdquo; list.&nbsp;
 In order to work with the coordinates for shapes and parts, use the ShapeIndices, which lists the actual shapes as ShapeRange objects.&nbsp; Each ShapeRange can have multiple Parts, which are PartRange objects.&nbsp; The PartRange can enumerate Vertex values
 using a foreach statement.</td>
</tr>
<tr>
<td width="269" valign="top"><img title="FeatureSetIndexMode" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176008" border="0" alt="FeatureSetIndexMode" width="240" height="103" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border-width:0px"></td>
<td width="472" valign="top">&nbsp;</td>
</tr>
<tr>
<td width="269" valign="top"><img title="AttributesPopulated" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176010" border="0" alt="AttributesPopulated" width="240" height="17" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border-width:0px"></td>
<td width="472" valign="top">True if the DataTable has been filled with attributes.</td>
</tr>
<tr>
<td width="269" valign="top"><img title="CoordinateType" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176012" border="0" alt="CoordinateType" width="240" height="17" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border-width:0px"></td>
<td width="472" valign="top">Regular, M or Z.</td>
</tr>
<tr>
<td width="269" valign="top"><img title="DataTable" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176014" border="0" alt="DataTable" width="240" height="16" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border-width:0px"></td>
<td width="472" valign="top">A System.Data.DataTable which can be loaded with attributes.</td>
</tr>
<tr>
<td width="269" valign="top"><img title="Extent" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176016" border="0" alt="Extent" width="240" height="14" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border-width:0px"></td>
<td width="472" valign="top">The geographic bounds of all the shapes.</td>
</tr>
<tr>
<td width="269" valign="top"><img title="FeatureType" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176018" border="0" alt="FeatureType" width="240" height="14" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border-width:0px"></td>
<td width="472" valign="top">Point, Line or Polygon.</td>
</tr>
<tr>
<td width="269" valign="top"><img title="Filename" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176020" border="0" alt="Filename" width="240" height="18" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border-width:0px"></td>
<td width="472" valign="top">The string filename, ending with a .shp for shapefiles.</td>
</tr>
<tr>
<td width="269" valign="top"><img title="IndexMode" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176022" border="0" alt="IndexMode" width="240" height="14" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border-width:0px"></td>
<td width="472" valign="top">True if the Features list has not yet been created.</td>
</tr>
<tr>
<td width="269" valign="top"><img title="M" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176024" border="0" alt="M" width="240" height="15" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border-width:0px"></td>
<td width="472" valign="top">An array of double M values if CoordinateType is M or Z.</td>
</tr>
<tr>
<td width="269" valign="top"><img title="Shapeindices" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176026" border="0" alt="Shapeindices" width="240" height="16" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border-width:0px"></td>
<td width="472" valign="top">A list of ShapeRange objects for cycling parts and vertices.</td>
</tr>
<tr>
<td width="269" valign="top"><img title="Vertex" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176028" border="0" alt="Vertex" width="240" height="16" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border-width:0px"></td>
<td width="472" valign="top">The array of interleaved X, Y coordinates like X1, Y1, X2, Y2 &hellip; Xn, Yn</td>
</tr>
<tr>
<td width="269" valign="top"><img title="Z" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176030" border="0" alt="Z" width="240" height="16" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border-width:0px"></td>
<td width="472" valign="top">The array of Z coordinates if CoordinateType is Z.</td>
</tr>
<tr>
<td width="269" valign="top"><a href="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176031"><img title="Methods" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176032" border="0" alt="Methods" width="240" height="20" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border-width:0px"></a></td>
<td width="472" valign="top">&nbsp;</td>
</tr>
<tr>
<td width="269" valign="top"><img title="AddShape" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176034" border="0" alt="AddShape" width="240" height="15" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border-width:0px"></td>
<td width="472" valign="top">Adds a single Shape to the end of the FeatureSet.</td>
</tr>
<tr>
<td width="269" valign="top"><img title="AddShapes" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176036" border="0" alt="AddShapes" width="240" height="17" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border-width:0px"></td>
<td width="472" valign="top">Adds multiple shapes to the end of the FeatureSet.</td>
</tr>
<tr>
<td width="269" valign="top"><img title="CopyTableSchema" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176038" border="0" alt="CopyTableSchema" width="240" height="16" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border-width:0px"></td>
<td width="472" valign="top">Copies column name and type information from a DataTable or FeatureSet</td>
</tr>
<tr>
<td width="269" valign="top"><img title="GetFeature" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176040" border="0" alt="GetFeature" width="240" height="17" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border-width:0px"></td>
<td width="472" valign="top">Translates a Shape of the specified index into an IFeature.</td>
</tr>
<tr>
<td width="269" valign="top"><img title="GetShape" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176042" border="0" alt="GetShape" width="240" height="14" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border-width:0px"></td>
<td width="472" valign="top">Gets the Shape at the specified index.</td>
</tr>
<tr>
<td width="269" valign="top"><img title="Open" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176044" border="0" alt="Open" width="240" height="15" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border-width:0px"></td>
<td width="472" valign="top">Opens the specified file, shapefiles should end in .shp.</td>
</tr>
<tr>
<td width="269" valign="top"><img title="RemoveShapeAt" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176046" border="0" alt="RemoveShapeAt" width="240" height="14" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border-width:0px"></td>
<td width="472" valign="top">Removes the shape from the specified index location.</td>
</tr>
<tr>
<td width="269" valign="top"><img title="RemoveShapesAt" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176048" border="0" alt="RemoveShapesAt" width="240" height="18" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border-width:0px"></td>
<td width="472" valign="top">Removes multiple shapes, given the index locations.</td>
</tr>
<tr>
<td width="269" valign="top"><img title="Reproject" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176050" border="0" alt="Reproject" width="240" height="16" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border-width:0px"></td>
<td width="472" valign="top">Reprojects the vertices stored in-ram.&nbsp; This does not update the file.</td>
</tr>
<tr>
<td width="269" valign="top"><img title="SaveAs" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176052" border="0" alt="SaveAs" width="240" height="15" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border-width:0px"></td>
<td width="472" valign="top">Saves the in-ram content to a file using the extension to pick a format.</td>
</tr>
<tr>
<td width="269" valign="top"><img title="Select" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176054" border="0" alt="Select" width="240" height="15" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border-width:0px"></td>
<td width="472" valign="top">Selects features based on the specified geographic extent.</td>
</tr>
<tr>
<td width="269" valign="top"><img title="SelectIndexByAttribute" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176056" border="0" alt="SelectIndexByAttribute" width="240" height="18" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border-width:0px"></td>
<td width="472" valign="top">Retrieves the feature index values for matching attributes.</td>
</tr>
<tr>
<td width="269" valign="top"><img title="SelectIndices" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176058" border="0" alt="SelectIndices" width="240" height="13" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border-width:0px"></td>
<td width="472" valign="top">Selects the shapes using index values.</td>
</tr>
<tr>
<td width="269" valign="top"><img title="UpdateExtent" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176060" border="0" alt="UpdateExtent" width="240" height="16" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border-width:0px"></td>
<td width="472" valign="top">Updates cached extents for shapes or the FeatureSet after changes.</td>
</tr>
<tr>
<td width="269" valign="top"><a href="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176061"><img title="Bottom" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176062" border="0" alt="Bottom" width="240" height="16" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border-width:0px"></a></td>
<td width="472" valign="top">&nbsp;</td>
</tr>
</tbody>
</table>
</div><div class="ClearBoth"></div>