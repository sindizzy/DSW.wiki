<div class="wikidoc">
<p>Sample code to project a point using the ESRI Projection File<br>
This sample is now out of date, but may be used as a starting point.<br>
<br>
VB.Net Sample Code</p>
<div style="color:black; background-color:white">
<pre><span style="color:blue">Imports</span> DotSpatial.Projections

<span style="color:green">'Sample code that will conduct a reprojection by reading in the ESRI.prj file</span>
<span style="color:blue">Private</span> <span style="color:blue">Sub</span> btnProjection_Click(sender <span style="color:blue">As</span> <span style="color:blue">Object</span>, e <span style="color:blue">As</span> EventArgs)
       <span style="color:green">'declares a new ProjectionInfo for the startind and ending coordinate systems</span>
        <span style="color:green">'sets the start GCS to WGS_1984</span>
        <span style="color:blue">Dim</span> pStart <span style="color:blue">As</span> ProjectionInfo = KnownCoordinateSystems.Geographic.World.WGS1984
        <span style="color:green">'reads the end coordinate system from the ESRI .prj file</span>        <br>        <span style="color:blue">Dim</span> pESRIEnd <span style="color:blue">As</span> ProjectionInfo = ProjectionInfo.Open(<span style="color:#a31515">&quot;C:\Program Files\ArcGIS\Coordinate Systems\Projected Coordinate Systems\UTM\WGS 1984\WGS 1984 UTM Zone 1N.prj&quot;</span>)
        <span style="color:green">'declares the point(s) that will be reprojected</span>
        <span style="color:blue">Dim</span> xy <span style="color:blue">As</span> <span style="color:blue">Double</span>() = <span style="color:blue">New</span> <span style="color:blue">Double</span>(1) {}
        <span style="color:blue">Dim</span> z <span style="color:blue">As</span> <span style="color:blue">Double</span>() = <span style="color:blue">New</span> <span style="color:blue">Double</span>(0) {}
        <span style="color:green">'calls the reprojection function</span>
        Reproject.ReprojectPoints(xy, z, pStart, pESRIEnd, 0, 1)
        MessageBox.Show(<span style="color:#a31515">&quot;Points have been projected successfully.&quot;</span>)
<span style="color:blue">End</span> <span style="color:blue">Sub</span>

</pre>
</div>
<p><a name="c"></a></p>
<p><br>
<br>
C# Sample Code</p>
<div style="color:black; background-color:white">
<pre><span style="color:blue">using</span> DotSpatial.Projections;

        <span style="color:green">//Sample code that will conduct a reprojection by reading in the ESRI.prj file</span>
        <span style="color:blue">private</span> <span style="color:blue">void</span> btnProjection_Click(<span style="color:blue">object</span> sender, EventArgs e)
        {
            <span style="color:green">//declares a new ProjectionInfo for the startind and ending coordinate systems</span>
            <span style="color:green">//sets the start GCS to WGS_1984</span>
            ProjectionInfo pStart = KnownCoordinateSystems.Geographic.World.WGS1984;
            ProjectionInfo pESRIEnd = ProjectionInfo.Open(<span style="color:#a31515">&quot;C:\\Program Files\\ArcGIS\\Coordinate Systems\\Projected Coordinate Systems\\UTM\\WGS 1984\\WGS 1984 UTM Zone 1N.prj&quot;</span>); <br><span style="color:green">            //declares the point(s) that will be reprojected</span> <br>            <span style="color:blue">double</span>[] xy = <span style="color:blue">new</span> <span style="color:blue">double</span>[2]; <br>            <span style="color:blue">double</span>[] z = <span style="color:blue">new</span> <span style="color:blue">double</span>[1]; <br><span style="color:green">            //calls the reprojection function</span> <br>            Reproject.ReprojectPoints(xy, z, pStart, pESRIEnd, 0, 1); <br>            MessageBox.Show(<span style="color:#a31515">&quot;Points have been projected successfully.&quot;</span>); <br>        }</pre>
</div>
</div><div class="ClearBoth"></div>