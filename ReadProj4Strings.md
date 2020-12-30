<div class="wikidoc">
<h2>Sample code that demonstrates how to read a prog4 string and then project a point</h2>
<p>C# Code</p>
<div style="color:black; background-color:white">
<pre><span style="color:blue">using</span> DotSpatial.Projections;

        <span style="color:green">//Code that allows the user to input a Proj4 string and reproject a WGS 1984 GCS to a Proj4 PCS</span>
        <span style="color:blue">private</span> <span style="color:blue">void</span> btnProjection_Click(<span style="color:blue">object</span> sender, EventArgs e)
        {
            <span style="color:green">//Declares a new ProjectionInfo and sets it to GCS_WGS_1984</span>
            ProjectionInfo pStart = <span style="color:blue">new</span> ProjectionInfo();
            pStart = KnownCoordinateSystems.Geographic.World.WGS1984;
            <span style="color:green">//Declares a new ProjectionInfo and allows the user to directly input a Proj4 string</span>
            ProjectionInfo pEnd = ProjectionInfo.FromEsriString(<span style="color:#a31515">&quot;&#43;proj=aea &#43;lat_1=20 &#43;lat_2=-23 &#43;lat_0=0 &#43;lon_0=25 &#43;x_0=0 &#43;y_0=0 &#43;ellps=WGS84 &#43;datum=WGS84 &#43;units=m &#43;no_defs &quot;</span>);
            <span style="color:green">//Declares the point to be projected, starts out as 0,0</span>
            <span style="color:blue">double</span>[] xy = <span style="color:blue">new</span> <span style="color:blue">double</span>[2];
            <span style="color:blue">double</span>[] z = <span style="color:blue">new</span> <span style="color:blue">double</span>[1];
            <span style="color:green">//calls the reproject function and reprojects the points</span>
            Reproject.ReprojectPoints(xy, z, pStart, pEnd, 0, 1);
            MessageBox.Show(<span style="color:#a31515">&quot;Reprojection is complete.&quot;</span>);          
        }      
</pre>
</div>
<p><a name="vb"></a></p>
<p><br>
VB.net Code</p>
<div style="color:black; background-color:white">
<pre><span style="color:blue">Imports</span> DotSpatial.Projections

<span style="color:green">'Code that allows the user to input a Proj4 string and reproject a WGS 1984 GCS to a Proj4 PCS</span>
<span style="color:blue">Private</span> <span style="color:blue">Sub</span> btnProjection_Click(sender <span style="color:blue">As</span> <span style="color:blue">Object</span>, e <span style="color:blue">As</span> EventArgs)
	<span style="color:green">'Declares a new ProjectionInfo and sets it to GCS_WGS_1984</span>
	<span style="color:blue">Dim</span> pStart <span style="color:blue">As</span> <span style="color:blue">New</span> ProjectionInfo()
	pStart = KnownCoordinateSystems.Geographic.World.WGS1984
	<span style="color:green">'Declares a new ProjectionInfo and allows the user to directly input a Proj4 string</span>
	<span style="color:blue">Dim</span> pEnd <span style="color:blue">As</span> ProjectionInfo = ProjectionInfo.FromEsriString(<span style="color:#a31515">&quot;&#43;proj=aea &#43;lat_1=20 &#43;lat_2=-23 &#43;lat_0=0 &#43;lon_0=25 &#43;x_0=0 &#43;y_0=0 &#43;ellps=WGS84 &#43;datum=WGS84 &#43;units=m &#43;no_defs &quot;</span>)
	<span style="color:green">'Declares the point to be projected, starts out as 0,0</span>
	<span style="color:blue">Dim</span> xy <span style="color:blue">As</span> <span style="color:blue">Double</span>() = <span style="color:blue">New</span> <span style="color:blue">Double</span>(1) {}
	<span style="color:blue">Dim</span> z <span style="color:blue">As</span> <span style="color:blue">Double</span>() = <span style="color:blue">New</span> <span style="color:blue">Double</span>(0) {}
	<span style="color:green">'calls the reproject function and reprojects the points</span>
	Reproject.ReprojectPoints(xy, z, pStart, pEnd, 0, 1)
	MessageBox.Show(<span style="color:#a31515">&quot;Reprojection is complete.&quot;</span>)
<span style="color:blue">End</span> <span style="color:blue">Sub</span>
</pre>
</div>
</div><div class="ClearBoth"></div>