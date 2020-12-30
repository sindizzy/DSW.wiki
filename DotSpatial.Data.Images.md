<div class="wikidoc">
<h1>Images</h1>
<table border="0" cellspacing="0" cellpadding="0" width="301">
<tbody>
<tr>
<td valign="top" width="150"><a href="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=165548"><img title="Images" border="0" alt="Images" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=165549" width="244" height="219" style="border-bottom:0px; border-left:0px; padding-left:0px; padding-right:0px; display:inline; border-top:0px; border-right:0px; padding-top:0px"></a></td>
<td valign="top" width="150">
<table border="0" cellspacing="0" cellpadding="0" width="213">
<tbody>
<tr>
<td valign="top" width="211">
<p align="center"><strong>WORLD FILE</strong></p>
</td>
</tr>
<tr>
<td valign="top" width="211">Dx (usually positive Cell Width)</td>
</tr>
<tr>
<td valign="top" width="211">Horizontal Skew (usually 0)</td>
</tr>
<tr>
<td valign="top" width="211">Vertical Skew ( usually 0)</td>
</tr>
<tr>
<td valign="top" width="211">Dy (usually negative Cell Height)</td>
</tr>
<tr>
<td valign="top" width="211">X of Top Left Corner Cell Center</td>
</tr>
<tr>
<td valign="top" width="211">Y of Top Left Corner Cell Center</td>
</tr>
</tbody>
</table>
</td>
</tr>
</tbody>
</table>
<p>&#160;</p>
<p>Images represent everything from a standard RGB image like we conventionally use with computers to multi-layered hyperspectral images that must have certain bands selected before it can be constructed into a representation on the screen.&#160; Small images
 are usually stored in png, jpg, bmp, gif, tif or other common image formats.&#160; However for really large images, it becomes more and more advantageous to use a better compression algorithm.&#160; These algorithms are not commonly used yet, but offer better
 compression ratios and allow access to parts of the image faster than would be true for a conventional image compression method.&#160; The most popular extensions for this type of wavelet compression include jp2, ecw and sid.&#160; Some image formats like
 geotiff include georeferencing information that is necessary to draw the image in the correct location on the map in tags within the image itself.&#160; Most images, however, provide that information in an external “world” file which consists of 6 values listed
 on separate rows making up the affine transform coefficients.&#160; Word files usually have the first and last letter of the image format extension followed by a w.&#160; For instance jpg becomes jpw.&#160; The values are listed as follows:</p>
<p>The Basic data structure for working with images is the “InRamImageData” object.&#160; This is easy to use and provides all the basic capabilities of the .Net Image class but with the benefit of an added WorldFile.&#160; Expert classes include a PyramidImage,
 which can work with large file-based images, but is an internal format only, and not a public standard, as well as the GdalImage, which requires the use of the GDAL image libraries, which are compiled for x86.</p>
<p><a href="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=165550"><img title="Beginner" border="0" alt="Beginner" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=165551" width="460" height="76" style="border-bottom:0px; border-left:0px; padding-left:0px; padding-right:0px; display:inline; border-top:0px; border-right:0px; padding-top:0px"></a></p>
<a href="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=165552"><img title="expert" border="0" alt="expert" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=165553" width="461" height="78" style="border-bottom:0px; border-left:0px; padding-left:0px; padding-right:0px; display:inline; border-top:0px; border-right:0px; padding-top:0px"></a></div><div class="ClearBoth"></div>