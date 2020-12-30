<div class="wikidoc">
<h1><span style="color:#3f529c">Dissolve</span></h1>
<p><strong>Syntax</strong></p>
<table border="0" style="width:758px">
<tbody>
<tr style="background-color:#e6e6fa">
<td><span style="font-family:Courier New">Dissolve(DotSpatial.Data.<span style="color:#2b91ae">IFeatureSet</span> self,
<span style="color:#0000ff">string</span> fieldName)</span></td>
</tr>
</tbody>
</table>
<p><strong>Summary</strong></p>
<table border="0" style="width:758px">
<tbody>
<tr style="background-color:#e6e6fa">
<td>Calculates a union of any features that have a common value in the specified field. The output will only contain the specified field. Example: Disolving a county shapefile based on state name to produce a single polygon shaped like the state.</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<h1><span style="color:#3f529c">Parameters</span></h1>
<table border="0" style="width:758px">
<tbody>
<tr style="background-color:#b0c4de">
<th>Name</th>
<th>Description</th>
</tr>
<tr>
<td>self</td>
<td>The original featureSet to disolve the features of</td>
</tr>
<tr style="background-color:#e6e6fa">
<td>fieldName</td>
<td>The string field name to use for the disolve operation</td>
</tr>
</tbody>
</table>
<p><strong>Returns</strong></p>
<p>A featureset where the geometries of features with the same attribute in the specified field have been combined.</p>
</div><div class="ClearBoth"></div>