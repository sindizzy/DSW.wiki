<div class="wikidoc">
<p><strong></p>
<h1><span style="color:#3f529c">Extent</span></h1>
</strong><br>
<strong>Summary</strong>
<p></p>
<p>Extent works like an envelope but is faster acting, has a minimum memory profile, only works in 2D and has no events.</p>
<h1><span style="color:#3f529c">Methods</span></h1>
<table border="0" style="width:758px; height:318px">
<tbody>
<tr style="background-color:#b0c4de">
<th></th>
<th>Name</th>
<th>Description</th>
</tr>
<tr>
<td><a href="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176176"><img title="Method" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176177" border="0" alt="Method" width="16" height="13" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border:0px"></a></td>
<td><a href="http://dotspatial.codeplex.com/wikipage?title=DotSpatial.Data.Extent.Clone">Clone</a></td>
<td>Produces a clone, rather than using this same object.</td>
</tr>
<tr style="background-color:#e6e6fa">
<td><a href="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176184"><img title="MethodBlue" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176185" border="0" alt="MethodBlue" width="16" height="13" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border:0px"></a></td>
<td><a href="http://dotspatial.codeplex.com/wikipage?title=DotSpatial.Data.Extent.Constructor">Constructor</a></td>
<td>This function has 5 overloads.</td>
</tr>
<tr>
<td><a href="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176176"><img title="Method" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176177" border="0" alt="Method" width="16" height="13" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border:0px"></a></td>
<td><a href="http://dotspatial.codeplex.com/wikipage?title=DotSpatial.Data.Extent.Contains">Contains</a></td>
<td>This function has 3 overloads.</td>
</tr>
<tr style="background-color:#e6e6fa">
<td><a href="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176184"><img title="MethodBlue" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176185" border="0" alt="MethodBlue" width="16" height="13" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border:0px"></a></td>
<td><a href="http://dotspatial.codeplex.com/wikipage?title=DotSpatial.Data.Extent.CopyFrom">CopyFrom</a></td>
<td>Copies the MinX, MaxX, MinY, MaxY values from extent.</td>
</tr>
<tr>
<td><a href="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176176"><img title="Method" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176177" border="0" alt="Method" width="16" height="13" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border:0px"></a></td>
<td><a href="http://dotspatial.codeplex.com/wikipage?title=DotSpatial.Data.Extent.Equals">Equals</a></td>
<td>Allows equality testing for extents that is derived on the extent itself.</td>
</tr>
<tr style="background-color:#e6e6fa">
<td><a href="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176184"><img title="MethodBlue" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176185" border="0" alt="MethodBlue" width="16" height="13" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border:0px"></a></td>
<td><a href="http://dotspatial.codeplex.com/wikipage?title=DotSpatial.Data.Extent.ExpandBy">ExpandBy</a></td>
<td>This function has 2 overloads.</td>
</tr>
<tr>
<td><a href="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176176"><img title="Method" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176177" border="0" alt="Method" width="16" height="13" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border:0px"></a></td>
<td><a href="http://dotspatial.codeplex.com/wikipage?title=DotSpatial.Data.Extent.ExpandToInclude">ExpandToInclude</a></td>
<td>This function has 2 overloads.</td>
</tr>
<tr style="background-color:#e6e6fa">
<td><a href="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176184"><img title="MethodBlue" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176185" border="0" alt="MethodBlue" width="16" height="13" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border:0px"></a></td>
<td><a href="http://dotspatial.codeplex.com/wikipage?title=DotSpatial.Data.Extent.GetHashCode">GetHashCode</a></td>
<td>Spreads the values for the basic X, Y extents across the whole range of int. Repetition will occur, but it should be rare.</td>
</tr>
<tr>
<td><a href="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176176"><img title="Method" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176177" border="0" alt="Method" width="16" height="13" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border:0px"></a></td>
<td><a href="http://dotspatial.codeplex.com/wikipage?title=DotSpatial.Data.Extent.Intersection">Intersection</a></td>
<td>Calculates the intersection of this extent and the other extent. A result with a min greater than the max in either direction is considered invalid and represents no intersection.</td>
</tr>
<tr style="background-color:#e6e6fa">
<td><a href="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176184"><img title="MethodBlue" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176185" border="0" alt="MethodBlue" width="16" height="13" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border:0px"></a></td>
<td><a href="http://dotspatial.codeplex.com/wikipage?title=DotSpatial.Data.Extent.Intersects">Intersects</a></td>
<td>This function has 5 overloads.</td>
</tr>
<tr>
<td><a href="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176176"><img title="Method" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176177" border="0" alt="Method" width="16" height="13" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border:0px"></a></td>
<td><a href="http://dotspatial.codeplex.com/wikipage?title=DotSpatial.Data.Extent.IsEmpty">IsEmpty</a></td>
<td>If this is undefined, it will have a min that is larger than the max, or else any value is NaN. This only applies to the X and Z terms. Check HasM or HasZ higher dimensions.</td>
</tr>
<tr style="background-color:#e6e6fa">
<td><a href="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176184"><img title="MethodBlue" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176185" border="0" alt="MethodBlue" width="16" height="13" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border:0px"></a></td>
<td><a href="http://dotspatial.codeplex.com/wikipage?title=DotSpatial.Data.Extent.Parse">Parse</a></td>
<td>This allows parsing the X and Y values from a string version of the extent as: 'X[-180|180], Y[-90|90]' Where minimum always precedes maximum. The correct M or MZ version of extent will be returned if the string has those values.</td>
</tr>
<tr>
<td><a href="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176176"><img title="Method" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176177" border="0" alt="Method" width="16" height="13" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border:0px"></a></td>
<td><a href="http://dotspatial.codeplex.com/wikipage?title=DotSpatial.Data.Extent.SetCenter">SetCenter</a></td>
<td>This function has 3 overloads.</td>
</tr>
<tr style="background-color:#e6e6fa">
<td><a href="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176184"><img title="MethodBlue" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176185" border="0" alt="MethodBlue" width="16" height="13" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border:0px"></a></td>
<td><a href="http://dotspatial.codeplex.com/wikipage?title=DotSpatial.Data.Extent.ToEnvelope">ToEnvelope</a></td>
<td>Creates a geometric envelope interface from this</td>
</tr>
<tr>
<td><a href="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176176"><img title="Method" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176177" border="0" alt="Method" width="16" height="13" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border:0px"></a></td>
<td><a href="http://dotspatial.codeplex.com/wikipage?title=DotSpatial.Data.Extent.ToString">ToString</a></td>
<td>Creates a string that shows the extent.</td>
</tr>
<tr style="background-color:#e6e6fa">
<td><a href="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176184"><img title="MethodBlue" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176185" border="0" alt="MethodBlue" width="16" height="13" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border:0px"></a></td>
<td><a href="http://dotspatial.codeplex.com/wikipage?title=DotSpatial.Data.Extent.TryExtract">TryExtract</a></td>
<td>Attempts to extract the min and max from one element of text. The element should be formatted like X[1.5, 2.7] using an invariant culture.</td>
</tr>
<tr>
<td><a href="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176176"><img title="Method" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176177" border="0" alt="Method" width="16" height="13" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border:0px"></a></td>
<td><a href="http://dotspatial.codeplex.com/wikipage?title=DotSpatial.Data.Extent.TryParse">TryParse</a></td>
<td>This reads the string and attempts to derive values from the text.</td>
</tr>
<tr style="background-color:#e6e6fa">
<td><a href="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176184"><img title="MethodBlue" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176185" border="0" alt="MethodBlue" width="16" height="13" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border:0px"></a></td>
<td><a href="http://dotspatial.codeplex.com/wikipage?title=DotSpatial.Data.Extent.TryParseExtremes">TryParseExtremes</a></td>
<td>This method converts the X and Y text into two doubles.</td>
</tr>
<tr>
<td><a href="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176176"><img title="Method" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176177" border="0" alt="Method" width="16" height="13" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border:0px"></a></td>
<td><a href="http://dotspatial.codeplex.com/wikipage?title=DotSpatial.Data.Extent.Within">Within</a></td>
<td>This function has 2 overloads.</td>
</tr>
</tbody>
</table>
<h1><span style="color:#3f529c">Properties</span></h1>
<table border="0" style="width:758px; height:318px">
<tbody>
<tr style="background-color:#b0c4de">
<th></th>
<th>Name</th>
<th>Description</th>
</tr>
<tr>
<td><a href="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176178"><img title="Property" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176179" border="0" alt="Property" width="16" height="14" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border:0px"></a></td>
<td>HasM</td>
<td>Gets or sets whether the M values are used. M values are considered optional,and not mandatory. Unused could mean either bound is NaN for some reason, orelse that the bounds are invalid by the Min being less than the Max.</td>
</tr>
<tr style="background-color:#e6e6fa">
<td><a href="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176186"><img title="PropertyBlue" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176187" border="0" alt="PropertyBlue" width="16" height="14" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border:0px"></a></td>
<td>HasZ</td>
<td>Gets or sets whether the M values are used. M values are considered optional,and not mandatory. Unused could mean either bound is NaN for some reason, orelse that the bounds are invalid by the Min being less than the Max.</td>
</tr>
<tr>
<td><a href="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176178"><img title="Property" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176179" border="0" alt="Property" width="16" height="14" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border:0px"></a></td>
<td>Height</td>
<td>Gets MaxY - MinY. Setting this will update MinY, keeping MaxY the same. (Pinned at top left corner).</td>
</tr>
<tr style="background-color:#e6e6fa">
<td><a href="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176186"><img title="PropertyBlue" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176187" border="0" alt="PropertyBlue" width="16" height="14" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border:0px"></a></td>
<td>MaxX</td>
<td>Max X</td>
</tr>
<tr>
<td><a href="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176178"><img title="Property" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176179" border="0" alt="Property" width="16" height="14" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border:0px"></a></td>
<td>MaxY</td>
<td>Max Y</td>
</tr>
<tr style="background-color:#e6e6fa">
<td><a href="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176186"><img title="PropertyBlue" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176187" border="0" alt="PropertyBlue" width="16" height="14" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border:0px"></a></td>
<td>MinX</td>
<td>Min X</td>
</tr>
<tr>
<td><a href="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176178"><img title="Property" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176179" border="0" alt="Property" width="16" height="14" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border:0px"></a></td>
<td>MinY</td>
<td>Min Y</td>
</tr>
<tr style="background-color:#e6e6fa">
<td><a href="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176186"><img title="PropertyBlue" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176187" border="0" alt="PropertyBlue" width="16" height="14" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border:0px"></a></td>
<td>Width</td>
<td>Gets MaxX - MinX. Setting this will update MaxX, keeping MinX the same. (Pinned at top left corner).</td>
</tr>
<tr>
<td><a href="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176178"><img title="Property" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176179" border="0" alt="Property" width="16" height="14" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border:0px"></a></td>
<td>X</td>
<td>Gets MinX. Setting this will shift both MinX and MaxX, keeping the width the same.</td>
</tr>
<tr style="background-color:#e6e6fa">
<td><a href="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176186"><img title="PropertyBlue" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=176187" border="0" alt="PropertyBlue" width="16" height="14" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border:0px"></a></td>
<td>Y</td>
<td>Gets MaxY. Setting this will shift both MinY and MaxY, keeping the height the same.</td>
</tr>
</tbody>
</table>
</div><div class="ClearBoth"></div>