<div class="wikidoc">
<h1>DotSpatial.Topology</h1>
<p>Documentation on the new DotSpatial.Topology library.&#160; This is derived from the Java Topology Suite originally by the efforts of Diego Guidi.&#160; The particular branch that makes up DotSpatial.Topology was refactored into MapWindow 6, where it was
 incorporated into the larger framework that has now become the large initial base for the DotSpatial project.</p>
<table border="0" cellspacing="0" cellpadding="0" width="301">
<tbody>
<tr>
<td valign="top" width="150">
<table border="0" cellspacing="0" cellpadding="0" width="149">
<tbody>
<tr>
<td valign="top" width="149">
<p align="center"><a href="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=168954"><img title="Overlay2" border="0" alt="Overlay2" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=168955" width="244" height="171" style="border-bottom:0px; border-left:0px; padding-left:0px; padding-right:0px; display:inline; border-top:0px; border-right:0px; padding-top:0px"></a></p>
</td>
</tr>
<tr>
<td valign="top" width="149">
<p align="center"><a href="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=168956"><img title="Geometries2" border="0" alt="Geometries2" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=168957" width="244" height="182" style="border-bottom:0px; border-left:0px; padding-left:0px; padding-right:0px; display:inline; border-top:0px; border-right:0px; padding-top:0px"></a></p>
</td>
</tr>
</tbody>
</table>
</td>
<td valign="top" width="150">
<table border="0" cellspacing="0" cellpadding="0" width="50">
<tbody>
<tr>
<td valign="top" width="50"><br>
<br>
<br>
</td>
</tr>
<tr>
<td valign="top" width="50"><a href="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=168958"><img title="Relate" border="0" alt="Relate" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=168959" width="244" height="213" style="border-bottom:0px; border-left:0px; padding-left:0px; padding-right:0px; display:inline; border-top:0px; border-right:0px; padding-top:0px"></a></td>
</tr>
<tr>
<td valign="top" width="50">&nbsp;</td>
</tr>
</tbody>
</table>
</td>
</tr>
</tbody>
</table>
<p><br>
<br>
<a href="/wikipage?title=SampleCode&referringTitle=System.Spatial.Topology">Unit Test Results</a></p>
<p><a href="/wikipage?title=NTSCompare&referringTitle=System.Spatial.Topology">NetTopology Suite.dll Comparison</a></p>
<p><a href="/wikipage?title=SampleCode&referringTitle=System.Spatial.Topology"><img alt="" src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=168943"></a>
<br>
<br>
Before posting a bug about DotSpatial.Topology, understand that with Topology, none of us .Net types are actually responsible for writing the tangled, deeply nested labyrinth of topology methods, so we are not in a great position to have an idea of what it
 is supposed to be doing at that location, much less what went wrong in your particular case. We want you to report problems, but in this case it is absolutely critical that we have the offending data, along with the steps used to produce the exception or there
 is utterly no hope of ever fixing it. It is very unlikely that any of us are going to find the time to do a fresh port of JTS to C# any time soon, as to my knowledge there are no really good automatic tools for doing this. What we have was created by the hard
 work and sweat and tears of Diego Guidi. Dan Ames is in the process of hiring a new programmer who will be doing some side by side tests between JTS, NTS, and DotSpatial.Topology to evaluate both function and performance to see how we can improve DotSpatial.Topology
 in the future. The effort will be to try to track down and fix any problems that have been fixed in one version but not another. Problems that exist in all three represent a much more challenging goal and will be much lower priority than cases where we can
 simply grab the latest approach from another source. <br>
<br>
In order to do that all of that, however, we will need to start building a list of data that triggers exceptions, along with reproducible steps that provoked the bug so that the programmer can test in each case to see if it is reproduced. You can report this
 type of event on the Issue Tracker site. If the data and steps are clear enough, we can also turn it into a unit test, (designed to fail initially) and so progress on updating that case could be found by checking out the unit test sweet showing problems. I
 will update the Topology page with a notice that basically repeats this information.</p>
</div><div class="ClearBoth"></div>