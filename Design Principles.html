<div class="wikidoc">
<h1>Design Principles<img src="http://download.codeplex.com/download?ProjectName=dotspatial&DownloadId=217865" alt="Image licensed from BigStockPhoto.com" width="328" height="221" style="float:right"></h1>
<p>This page describes DotSpatial software design principles and project policies related to coding conventions, naming and namespaces, compiling and build settings, unit testing, deployment, etc.</p>
<h2>Source Code Management</h2>
<p>This project source code is managed through TFS (Team Foundation Server). To use the TFS connection, you need developer permissions. For read only access, use SVN.</p>
<h2>Coding Conventions</h2>
<ul>
<li>An overarching goal is to develop tools that look and feel like the .NET framework. Therefore we try to follow the standardized .NET convention e.g. as described in The Framework Design Guidelines Book (http://www.amazon.com/Framework-Design-Guidelines-Conventions-Libraries/dp/0321545613)
 and as defined by the FxCop tool for Visual Studio or Gendarme for MONO. We also encourage following coding conventions defined by StyleCop.
</li><li>All source code files should include the copyright notice header. </li><li>Contributors are encouraged note major code contributions and changes with a date in the header. This is primarily to help recognize contributions.
</li><li>Our preferred language for the core components is C#. Extensions and applications can be written in C# or VB.NET or other .NET language.
</li><li>U.S. English will be used for all internal documentation, exception strings, enumerations, and ToString methods in the core components. Internationalization will generally occur only at the application level.
</li><li>Don't commit broken code. </li></ul>
<h2>Naming, Namespaces, Assembly, General Architecture</h2>
<ul>
<li>DotSpatial is the root of the namespace. Namespaces should be descriptive of function not of sub-project. In other words &quot;Topology&quot; not &quot;NTS&quot;. This requires more integration of projects - but will also help meet the goal of a well-integrated project.
</li><li>Assemblies should be named to match the associated namespace - e.g. DotSpatial.Topology.dll should contain the DotSpatial.Topology namespace.
</li><li>Extensions of a namespace can be compiled to a separate assembly such as DotSpatial.Topology.Foo.dll. Extensions might also include project names such as DotSpatial.Data.Raster.GDAL.dll as a wrapper for the GDAL unmanaged code/data provider.
</li><li>Maintain clear separation (e.g. in namespacing and assemblies - following MVVM style) of GUI code from core functionality - this is to help support unit testing as well as UI portability (e.g. use of WPF versus Silverlight versus Windows forms).
</li><li>The core libraries including data, topology, tools, interfaces, and controls will not reference or require any external libraries beyond the .net framework. &nbsp;
</li></ul>
<h2>Compiling and Build Settings</h2>
<ul>
<li>In Visual Studio 2010 Warning Level should be set to Level 4 and treat warnings as errors (find equivalent setting for Mono). We don't want code that generates lots of warnings.
</li><li>Build Configurations: If a specific project contains only managed code, by default we should build using the anycpu compiler switch. The resulting managed module is PE32/agnostic, running on x86 Windows as a 32-bit application and on x64 Windows as a 64-bit
 application. Things are different when a project contains methods that call unmanaged code. We really have 2 cases here: If a specific project interoperates with unmanaged code (x86 library) we should build using the x86 compiler switch. The resulting managed
 module is PE32/x86, running on x86 Windows as a 32-bit application and on x64 Windows as a WoW64 application. If a specific project interoperates with unmanaged code (x64 library) we should build using the x64 compiler switch. The resulting managed module
 is PE32/x64, doesn't run on x86 Windows, and runs on x64 Windows as a x64 application.
</li></ul>
<h2>Unit Testing</h2>
<ul>
<li>We will write extensive unit tests for all functions to test functionality against appropriate standards.
</li><li>Use of multiple data sets for testing. </li></ul>
<h2>Deployment</h2>
<ul>
<li>Our goal is zip file based deployment. In other words, all current assemblies can be downloaded in a single zip file for use by third party programmers.
</li><li>Applications can/should be deployed using an installer (e.g. MSI, Click Once, Inno Setup)
</li></ul>
<h2>Assembly and Versioning Info</h2>
<ul>
<li>All Assembly information should be provided in every DotSpatial assembly as follows (either in the VersionInfo.cs, AssemblyInfo.cs, AssemblyInfo.vb):
<ul>
<li>&lt;Assembly: AssemblyTitle(&quot;DotSpatial.MyAssembly&quot;)&gt; </li><li>&lt;Assembly: AssemblyDescription(&quot;Brief statement of purpose of the assembly.&quot;)&gt;
</li><li>&lt;Assembly: AssemblyCompany(&quot;DotSpatial Project Team&quot;)&gt; </li><li>&lt;Assembly: AssemblyProduct(&quot;DotSpatial - www.dotspatial.org&quot;)&gt; </li><li>&lt;Assembly: AssemblyCopyright(&quot;Copyright (C) 1998-2013 DotSpatial Project Team&quot;)&gt;
</li><li>&lt;Assembly: AssemblyTrademark(&quot;DotSpatial is a trademark of the DotSpatial Project Team&quot;)&gt;
</li><li>&lt;Assembly: AssemblyConfiguration(&quot;32 bit versus 64 bit or any CPU build/release&quot;)
</li><li>&lt;Assembly: AssemblyCulture(if non-gui then state &quot;Culture Neutral&quot;, otherwise state approach for handling languages)
</li><li>&lt;Assembly: ComVisible(false)&gt; </li><li>&lt;Assembly: CLSCompliant(true)&gt; </li><li>&lt;Assembly: AssemblyVersion(major.minor)&gt; This is where other assemblies that reference the assembly will look. If this number changes, other assemblies have to update their references to this assembly! The AssemblyVersion is required.
</li><li>&lt;Assembly: AssemblyFileVersion(major.minor.revision.build)&gt;Used for deployment. Increase this number for every deployment. It is used by setup programs. Use it to mark assemblies that have the same AssemblyVersion, but are generated from different
 builds. </li><li>&lt;Assembly: AssemblyInformationalVersion(Friendly Version Name)&gt;This is the version we use when talking to users or for display on the website. This version can be a string, like '1.0 Release Candidate'. (see&nbsp;<a href="http://stackoverflow.com/questions/64602/what-are-differences-between-assemblyversion-assemblyfileversion-and-assemblyin">http://stackoverflow.com/questions/64602/what-are-differences-between-assemblyversion-assemblyfileversion-and-assemblyin</a>)
</li></ul>
</li></ul>
<h2>Sample Code, Applications, and Programmer Documentation</h2>
<ul>
<li>Every assembly should have a short (paragraph) relatively static description on the CodePlex wiki.
</li><li>All libraries and functions should have well documented sample code on the CodePlex web site.
</li><li>A few small sample applications will be built that can be downloaded and explored as a means to study the API.
</li><li>Internal code should be documented with the /// comment notation. </li></ul>
<h2>Copyright:</h2>
<ul>
<li>When you commit code to DotSpatial you are transferring your copyright of that code to the DotSpatial project copyright holders.
</li></ul>
</div><div class="ClearBoth"></div>