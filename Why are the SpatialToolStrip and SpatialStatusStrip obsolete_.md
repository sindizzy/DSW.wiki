<div class="wikidoc">
<p>Not only are the SpatialToolStrip and SpatialStatusStrip obsolete, they haven't been supported since the first official release v1.0. They was left in version 1 only to help those that had used a prerelease version migrate to the first official release.
 They will be removed in v2.0.<br>
<br>
Because these controls were a significant part of the prerelease versions, there are, naturally, questions that have arisen.</p>
<h2>Why Was SpatialStatusStrip Replaced?</h2>
<p>SpatialStatusStrip implemented IProgressHandler, which allows the framework to communicate progress updates to the user. Unfortunately, it required the developer to perform quite a bit of setup, such as adding a label control and progress bar control. It
 was also somewhat difficult to use if more than one label control was desired (for example, to display coordinates). Instead of overhauling this control, a new arrangement was made, using the extension framework.</p>
<h2>Why Was SpatialToolStrip Replaced?</h2>
<p>SpatialToolStrip provided a menu and toolbar system. Since some applications used it and others used a ribbon control, pages of code were required for extensions to add menu items. IHeaderControl was added to provide additional flexibility and improve conciseness
 of code.</p>
<h2>I want to drop a control on my form (I don't want to add a dll)</h2>
<p>If the built-in functionality doesn't meet your needs, you are always free to drop a ToolStrip or StatusStrip on your form and start from there.<br>
If you like a legend and map interface and don't need to worry about the default layout, you can
<a href="http://mudnug.wordpress.com/2012/04/20/how-to-customize-branding-of-mapwindow-6/">
Customize the Branding of MapWindow 6</a></p>
<h2>I'm just trying to display a simple map inside my application</h2>
<p>In this case, you may only want to set the MapFunctionMode to Pan. The user will be able to use their mouse to pan and the scrollwheel to zoom. If you want them to have additional options, you are free to drop a ToolStrip or StatusStrip on your form and
 add the desired functionality.</p>
<h2>What is recommended for GIS applications?</h2>
<p>We recommend that you use the extension framework, because of the added flexibility. There are many examples that do this:</p>
<p>DemoMap<br>
HydroDesktop<br>
MapWindow 6</p>
<p>You no longer need to drop a toolstrip on your form and wire a map to it. Just drop the MenuBar dll in your plugins folder. The MenuBar dll includes instructions to add a number of useful buttons to your header control (ribbon or menu). If you would like
 to help localize the MenuBar, help us translate&nbsp;DotSpatial.Plugins.MenuBar.<br>
<br>
<br>
</p>
<p><a href="http://mudnug.wordpress.com/2011/11/23/how-to-support-loading-extensions-in-dotspatial/">How to Support Loading Extensions</a>&nbsp;(Loading GDAL)</p>
<p><a href="http://mudnug.wordpress.com/2012/04/20/how-to-add-support-for-loading-dotspatial-plugins-ribbon/">How to Add Support for Loading DotSpatial.Plugins.Ribbon</a></p>
<p><a href="http://mudnug.wordpress.com/2012/01/31/how-to-load-dotspatial-extensions-into-my-toolbar/">How to Load DotSpatial Extensions Into My&nbsp;Toolbar</a></p>
<p><a href="http://mudnug.wordpress.com/2012/04/17/composing-an-application-by-using-extensions/">Composing an Application by Combining Extensions</a></p>
<p><a href="http://www.codeproject.com/Articles/376033/From-Zero-to-Proficient-with-MEF">Getting started with MEF</a>&nbsp;(Managed Extension Framework)</p>
</div><div class="ClearBoth"></div>