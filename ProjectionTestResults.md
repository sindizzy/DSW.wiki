# Projection Test Results

The projection test the geographic coordinate system and the projection coordinate system, each test uses a base line of a WGS1984 Geographic Coordinate System and projects that coordinate to various geographic and projected coordinate systems.  The tests project each coordinate in the Proj4 and the DotSpatial.Projection libraries and compare the results.  If the results are within 0.00000001 of a decimal degree (~1 mm) the test passes.  

Overall results:  3244 passed, 74 failed
Total Tests: 3318

![](ProjectionTestResults_Green Color Stamp.jpg) 100% of tests passed
![](ProjectionTestResults_Yellow Color Stamp.jpg) Greater than 90% of tests passed
![](ProjectionTestResults_Red Color Stamp.jpg) Less that 90% of tests passed

**Geographic Coordinate System Test Results**
![](ProjectionTestResults_Green Color Stamp.jpg) [Africa: 76/76 passed ](Africa) 
![](ProjectionTestResults_Green Color Stamp.jpg)  [Antarctic: 5/5 passed ](Antarctic) 
![](ProjectionTestResults_Green Color Stamp.jpg) [Asia: 68/68 passed ](Asia)
![](ProjectionTestResults_Green Color Stamp.jpg) [Australia:  6/6 passed ](Australia)
![](ProjectionTestResults_Green Color Stamp.jpg) [County Systems: 158/158 passed ](CountySystems)
![](ProjectionTestResults_Green Color Stamp.jpg) [Europe: 73/73 passed ](Europe)
![](ProjectionTestResults_Green Color Stamp.jpg) [North America:  27/27 passed ](North_America)
![](ProjectionTestResults_Green Color Stamp.jpg) [Oceans: 90/90 passed ](Oceans)
![](ProjectionTestResults_Green Color Stamp.jpg) [Solar System: 71/71 passed ](Solar_System)
![](ProjectionTestResults_Green Color Stamp.jpg) [South America: 26/26 passed ](South_America)
![](ProjectionTestResults_Green Color Stamp.jpg) [Spheroid Based: 43/43 passed ](SpheroidBased)
![](ProjectionTestResults_Yellow Color Stamp.jpg) [World:  15/16 passed ](World)


**Test results for transformations from a projected to geographic coordinate systems**
![](ProjectionTestResults_Green Color Stamp.jpg) [Africa: 4/4 passed ](Africa_II)
![](ProjectionTestResults_Green Color Stamp.jpg) [Asia: 7/7 passed ](Asia_II)
![](ProjectionTestResults_Red Color Stamp.jpg) [Europe: 5/7 passed ](Europe_II)
![](ProjectionTestResults_Green Color Stamp.jpg) [GausKrugerBeijing1954: 64/64 passed ](GausKrugerBeijing1954)
![](ProjectionTestResults_Green Color Stamp.jpg) [GausKrugerOther:  15/15 passed ](GausKrugerOther)
![](ProjectionTestResults_Green Color Stamp.jpg) [GaussKrugerPulkovo1942:  178/178 passed ](GaussKrugerPulkovo1942)
![](ProjectionTestResults_Green Color Stamp.jpg) [KrugerXian1980:  64/64 passed ](KrugerXian1980)
![](ProjectionTestResults_Green Color Stamp.jpg) [MinnesotaCounties:  188/188 passed](MinnesotaCounties)
![](ProjectionTestResults_Green Color Stamp.jpg) [Nad1983IntlFeet:  15/15 passed ](Nad1983IntlFeet)
![](ProjectionTestResults_Yellow Color Stamp.jpg) [National Grids: 262/275 passed ](NationalGrids)
![](ProjectionTestResults_Green Color Stamp.jpg) [NationalGridsAustralia: 45/45 passed ](NationalGridsAustralia)
![](ProjectionTestResults_Yellow Color Stamp.jpg) [NationalGridsCanada: 87/91 passed ](NationalGridsCanada)
![](ProjectionTestResults_Green Color Stamp.jpg) [NationalGridsIndia:  25/25 passed ](NationalGridsIndia)
![](ProjectionTestResults_Green Color Stamp.jpg) [NationalGridsJapan:  38/38 passed ](NationalGridsJapan)
![](ProjectionTestResults_Yellow Color Stamp.jpg) [NationalGridsNewZealand:  67/68 passed ](NationalGridsNewZealand)
![](ProjectionTestResults_Green Color Stamp.jpg) [NationalGridsNorway:  19/19 passed ](NationalGridsNorway)
![](ProjectionTestResults_Green Color Stamp.jpg) [NationalGridsSweden:  25/25 passed ](NationalGridsSweden)
![](ProjectionTestResults_Green Color Stamp.jpg) [NorthAmerica: 11/11 passed ](NorthAmerica_II)
![](ProjectionTestResults_Red Color Stamp.jpg) [Polar:  13/17 passed ](Polar)
![](ProjectionTestResults_Green Color Stamp.jpg) [SouthAmerica: 3/3 passed ](SouthAmerica_II)
![](ProjectionTestResults_Green Color Stamp.jpg) [SpheroidBased: 2/2 passed ](SpheroidBased_II)
![](ProjectionTestResults_Green Color Stamp.jpg) [StatePlaneNad1927: 123/123 passed ](StatePlaneNad1927)
![](ProjectionTestResults_Green Color Stamp.jpg) [StatePlaneNad1983: 123/123 passed ](StatePlaneNad1983)
![](ProjectionTestResults_Green Color Stamp.jpg) [StatePlaneNad1983Feet: 124/124 passed ](StatePlaneNad1983Feet)
![](ProjectionTestResults_Green Color Stamp.jpg) [StatePlaneNad1983Harn: 111/111 passed ](StatePlaneNad1983Harn)
![](ProjectionTestResults_Green Color Stamp.jpg) [StatePlaneNad1983HarnFeet: 69/69 passed ](StatePlaneNad1983HarnFeet)
![](ProjectionTestResults_Green Color Stamp.jpg) [StatePlaneOther:  16/16 passed ](StatePlaneOther)
![](ProjectionTestResults_Green Color Stamp.jpg) [StateSystems: 15/15 passed ](StateSystems)
![](ProjectionTestResults_Green Color Stamp.jpg) [TransverseMercator:  18/18 passed ](TransverseMercator)
![](ProjectionTestResults_Green Color Stamp.jpg) [UtmNad1927: 24/24 passed ](UtmNad1927)
![](ProjectionTestResults_Green Color Stamp.jpg) [UtmNad1983: 120/120 passed ](UtmNad1983)
![](ProjectionTestResults_Green Color Stamp.jpg) [UtmOther: 289/289 passed ](UtmOther)
![](ProjectionTestResults_Green Color Stamp.jpg) [UtmWgs1972: 120/120 passed ](UtmWgs1972)
![](ProjectionTestResults_Yellow Color Stamp.jpg) [UtmWgs1984: 120/131 passed ](UtmWgs1984)
![](ProjectionTestResults_Green Color Stamp.jpg) [Wisconsin:  144/144 passed ](Wisconsin)
![](ProjectionTestResults_Red Color Stamp.jpg) [World:  15/35 passed ](World_II)
![](ProjectionTestResults_Red Color Stamp.jpg) [WorldSpheroid:  13/31 passed ](WorldSpheroid)

## Unit Test Results that test projections using the ESRI .prj files
The following tests compare the DotSpatial Projection libraries to the equivalent ESRI projection libraries.  

Overall results:  2495 passed, 21 failed
Total Test:  2516
	* Note:  The method to read ESRI prj files can't read all of those files.  The test write to write the .cs files for this test crashes when the attempting to read some ESRI prj files.
	*  Take the UtmNAD1983 Projected Coordinate System, the ReadESRI String method could only read 1 of the prj files in this group.  The remaining subset through exceptions and stopped the program.

**Geographic Unit Tests Results**
![](ProjectionTestResults_Green Color Stamp.jpg) [Africa: 75/75 passed ](ESRIAfrica) 
![](ProjectionTestResults_Green Color Stamp.jpg)  [Antarctic: 5/5 passed ](ESRIAntarctic) 
![](ProjectionTestResults_Green Color Stamp.jpg) [Asia: 68/68 passed ](ESRIAsia)
![](ProjectionTestResults_Green Color Stamp.jpg) [Australia:  6/6 passed ](ESRIAustralia)
![](ProjectionTestResults_Green Color Stamp.jpg) [County Systems: 86/86 passed ](ESRICountySystems)
![](ProjectionTestResults_Green Color Stamp.jpg) [Europe: 71/71 passed ](ESRIEurope)
![](ProjectionTestResults_Green Color Stamp.jpg) [North America:  10/10 passed ](ESRINorth_America)
![](ProjectionTestResults_Green Color Stamp.jpg) [Oceans: 90/90 passed ](ESRIOceans)
![](ProjectionTestResults_Green Color Stamp.jpg) [Solar System: 71/71 passed ](ESRISolar_System)
![](ProjectionTestResults_Green Color Stamp.jpg) [South America: 26/26 passed ](ESRISouth_America)
![](ProjectionTestResults_Green Color Stamp.jpg) [Spheroid Based: 43/43 passed ](ESRISpheroidBased)
![](ProjectionTestResults_Green Color Stamp.jpg) [World:  14/14 passed ](ESRIWorld)

**Projected Unit Test Results**
![](ProjectionTestResults_Green Color Stamp.jpg) [Africa: 4/4 passed ](ESRIAfrica_II)
![](ProjectionTestResults_Green Color Stamp.jpg) [Asia: 7/7 passed ](ESRIAsia_II)
![](ProjectionTestResults_Green Color Stamp.jpg) [Europe: 7/7 passed ](ESRIEurope_II)
![](ProjectionTestResults_Green Color Stamp.jpg) [MinnesotaCounties:  188/188 passed](ESRIMinnesotaCounties)
![](ProjectionTestResults_Green Color Stamp.jpg) [National Grids: 211/211 passed ](ESRINationalGrids)
![](ProjectionTestResults_Green Color Stamp.jpg) [NationalGridsAustralia: 45/45 passed ](ESRINationalGridsAustralia)
![](ProjectionTestResults_Green Color Stamp.jpg) [NationalGridsCanada: 87/87 passed ](ESRINationalGridsCanada)
![](ProjectionTestResults_Green Color Stamp.jpg) [NationalGridsIndia:  25/25 passed ](ESRINationalGridsIndia)
![](ProjectionTestResults_Green Color Stamp.jpg) [NationalGridsJapan:  38/38 passed ](ESRINationalGridsJapan)
![](ProjectionTestResults_Green Color Stamp.jpg) [NationalGridsNewZealand:  68/68 passed ](ESRINationalGridsNewZealand)
![](ProjectionTestResults_Green Color Stamp.jpg) [NationalGridsNorway:  19/19 passed ](ESRINationalGridsNorway)
![](ProjectionTestResults_Green Color Stamp.jpg) [NationalGridsSweden:  25/25 passed ](ESRINationalGridsSweden)
![](ProjectionTestResults_Green Color Stamp.jpg) [NorthAmerica: 11/11 passed ](ESRINorthAmerica_II)
![](ProjectionTestResults_Green Color Stamp.jpg) [Polar:  13/13 passed ](ESRIPolar)
![](ProjectionTestResults_Green Color Stamp.jpg) [SouthAmerica: 3/3 passed ](ESRISouthAmerica_II)
![](ProjectionTestResults_Green Color Stamp.jpg) [StatePlaneNad1983: 126/126 passed ](ESRIStatePlaneNad1983)
![](ProjectionTestResults_Green Color Stamp.jpg) [StatePlaneNad1983Feet: 123/123 passed ](ESRIStatePlaneNad1983Feet)
![](ProjectionTestResults_Green Color Stamp.jpg) [StatePlaneNad1983Harn: 110/110 passed ](ESRIStatePlaneNad1983Harn)
![](ProjectionTestResults_Green Color Stamp.jpg) [StatePlaneNad1983HarnFeet: 69/69 passed ](ESRIStatePlaneNad1983HarnFeet)
![](ProjectionTestResults_Green Color Stamp.jpg) [StatePlaneOther:  16/16 passed ](ESRIStatePlaneOther)
![](ProjectionTestResults_Green Color Stamp.jpg) [StateSystems: 15/15 passed ](ESRIStateSystems)
![](ProjectionTestResults_Green Color Stamp.jpg) [UtmNad1927: 24/24 passed ](ESRIUtmNad1927)
![](ProjectionTestResults_Green Color Stamp.jpg) [UtmNad1983: 1/1 passed ](ESRIUtmNad1983)
![](ProjectionTestResults_Green Color Stamp.jpg) [UtmOther: 284/284 passed ](ESRIUtmOther)
![](ProjectionTestResults_Green Color Stamp.jpg) [UtmWgs1972: 120/120 passed ](ESRIUtmWgs1972)
![](ProjectionTestResults_Green Color Stamp.jpg) [UtmWgs1984: 120/120 passed ](ESRIUtmWgs1984)
![](ProjectionTestResults_Green Color Stamp.jpg) [Wisconsin:  144/144 passed ](ESRIWisconsin)
![](ProjectionTestResults_Red Color Stamp.jpg) [World:  15/25 passed ](ESRIWorld_II)
![](ProjectionTestResults_Red Color Stamp.jpg) [WorldSpheroid:  12/23 passed ](ESRIWorldSpheroid)







