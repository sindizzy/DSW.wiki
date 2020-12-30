<div class="wikidoc"><p><strong><span style="font-size:x-large">Convert Raster to Raster&lt;int&gt;</span></strong></p>
<p>A Raster works in two separate capacities.&nbsp; Firstly it works like a factory that enables you to open a file, even if you don&rsquo;t know what datatype is in the file yet.&nbsp; It also works like a base class that is responsible for providing default implementations of some code.&nbsp; It even provides the Value property, allowing access to values, so long as the raster is small enough to fit into memory and you don&rsquo;t mind converting the values to doubles.&nbsp; But what if you want to work directly with the values, say in their integer form.</p>
<p>Raster encapsulates an internal IRaster, in this case a BgdRaster&lt;int&gt;.</p>
<p><a href="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=148284"><img style="display:inline;border:0px" title=RasterEncapsulation src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=148285" border=0 alt=RasterEncapsulation width=453 height=182></a></p>
<p>The Raster class is also the base class for our existing raster libraries, though the IRaster interface is used to allow for the chance that someone might not inherit from the same base class.&nbsp; The RasterEM provides extension methods that are valid for all rasters.&nbsp; The Raster&lt;T&gt; class gives a generic version of the Raster that has more specific data accessors.&nbsp; This can work as an in memory data object, but in most cases, this is the base class that will be used by raster classes that match a specific file format or underlying data access library (like GDAL).&nbsp;</p>
<p><a href="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=148286"><img style="display:inline;border:0px" title=RasterInheritance src="http://download.codeplex.com/download?ProjectName=DotSpatial&DownloadId=148287" border=0 alt=RasterInheritance width=506 height=337></a></p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>Since the easiest way to start working with any raster is to simply open a new raster, the question is how can you get access to the strong typed data objects underneath for better performance.&nbsp; In the following code, we don&rsquo;t yet know what file accessor we are using, and we really don&rsquo;t care, as long as there is one.&nbsp; This means that you must have used the Raster.New or Raster.Create methods in order to start up the new raster.&nbsp; Just instantiating a &ldquo;New&rdquo; Raster&lt;int&gt;, for instance would produce a valid data element that could not be used to open or read values from a file yet, since it doesn&rsquo;t actually have any code for file access by itself.&nbsp; However, it was provided at the Raster&lt;T&gt; level so that you could write a single block of code, regardless of what file access class was actually used.&nbsp; This allows for open ended inheritance for file access, while still allowing access to the ReadRaster method.</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<pre class=csharpcode><span class=kwrd>Public</span> <span class=kwrd>Sub</span> OpenIntegerRaster()
    <span class=kwrd>Dim</span> r <span class=kwrd>As</span> <span class=kwrd>New</span> Raster()
    r.Open()
    <span class=rem>' this is valid even with no filename.  It will launch a dialog.</span>
    <span class=kwrd>If</span> r.DataType = <span class=kwrd>GetType</span>(<span class=kwrd>Integer</span>) <span class=kwrd>Then</span>
        <span class=kwrd>Dim</span> intRaster <span class=kwrd>As</span> Raster(Of <span class=kwrd>Integer</span>) = r.ToIntRaster()
        <span class=kwrd>If</span> intRaster.IsInRam <span class=kwrd>Then</span>
            <span class=rem>' Access data values on a raster small enough to fit in memory</span>
            <span class=kwrd>For</span> row <span class=kwrd>As</span> <span class=kwrd>Integer</span> = 0 <span class=kwrd>To</span> intRaster.NumRows - 1
                <span class=kwrd>For</span> col <span class=kwrd>As</span> <span class=kwrd>Integer</span> = 0 <span class=kwrd>To</span> intRaster.NumColumns - 1
                    <span class=kwrd>Dim</span> value <span class=kwrd>As</span> <span class=kwrd>Integer</span> = intRaster.Data(row)(col)
                <span class=kwrd>Next</span>
            <span class=kwrd>Next</span>
        <span class=kwrd>End</span> <span class=kwrd>If</span>

        <span class=rem>' Read data values from a huge raster</span>
        <span class=kwrd>Dim</span> startX <span class=kwrd>As</span> <span class=kwrd>Integer</span> = 0
        <span class=kwrd>Dim</span> startY <span class=kwrd>As</span> <span class=kwrd>Integer</span> = 0
        <span class=kwrd>Dim</span> sizeX <span class=kwrd>As</span> <span class=kwrd>Integer</span> = 1000
        <span class=kwrd>Dim</span> sizeY <span class=kwrd>As</span> <span class=kwrd>Integer</span> = 1000
        <span class=kwrd>Dim</span> data <span class=kwrd>As</span> <span class=kwrd>Integer</span>()() = intRaster.ReadRaster(startX, startY, sizeX, sizeY)
        <span class=kwrd>For</span> row <span class=kwrd>As</span> <span class=kwrd>Integer</span> = 0 <span class=kwrd>To</span> 999
            <span class=kwrd>For</span> col <span class=kwrd>As</span> <span class=kwrd>Integer</span> = 0 <span class=kwrd>To</span> 999
                <span class=kwrd>Dim</span> value <span class=kwrd>As</span> <span class=kwrd>Integer</span> = data(row)(col)
            <span class=kwrd>Next</span>

        <span class=kwrd>Next</span>
    <span class=kwrd>End</span> <span class=kwrd>If</span>
<span class=kwrd>End</span> Sub</pre></div><div class="ClearBoth"></div>