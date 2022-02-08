Editor polly64. Editing in progress

Four data capture methods are tested within the Colouring Cities programme, as well as feedback loops between these. Each is discussed below.



# **Data Capture methods**


## **Bulk third party open data uploads**

Bulk third party open data uploads


## **Crowdsourcing**

Crowdsourcing


## **Computational approaches using inference and feedback loops**

Computational approaches 



## **Live streaming**

Live streaming

Experimenting with data capture using semi-automated methods and methods of collecting longitudinal data. 
8.1 Introductory remarks
In this chapter, sample data captured in Chapter 6, and findings from earlier chapters, are brought together to begin to explore automated methods of data generation, to allow the prototype platform to release large-scale open age datasets from the outset. Simple methods of analysing dynamic behaviour using Camden/Westminster sample data, and data generated from historical maps described below, are also tested. These illustrate the speed that insights can be made into stock composition and dynamics where microspatial data are available. Owing to time constraints, and the scale of work involved in platform set-up (including stakeholder consultation; software engineering fundraising and management; and interface design) only limited experimentation has been possible. Methods described below, of a number tested, are those considered to warrant further research. 
The chapter describes exploratory work relating to:
•	semi-automated methods of generating age and land-use data;
•	rapid assessment methods relating to the speed of densification in plots in London; 
•	methods testing a building’s propensity to convert its use or to host mixed uses; 
•	the use of age diversity as a potential indicator of resilience, and of vulnerability to demolition;
•	the value of longitudinal data in identifying locked-in cycles of demolition in London spanning over 100 years.
Within the first four areas, methods data capture relating to ‘elastic’, ‘static’ and ‘campus’ dynamic tissue types for London are also described. 
8.2 Generating open land-use data using semi-automated methods & geolocating ‘elastic’ tissue in London
The association of retail with high accessibility routes in London has already been recorded in a number of studies (Hiller, 1996; Crook and Smith, 2010; Stanilov and Batty, 2011; Masucci et al.,2013). The geolocation of non-domestic and mixed-use buildings along high accessibility routes has been illustrated by the LBSM. Stanilov and Batty have also identified links between high accessibility routes and preurban networks (Chapter 3), describing these, in their work with Masucci, as forming the ‘backbone’ of London (Masucci, 2013, p.3). Scheer (Chapter 4) has shown that high accessibility routes are characterised by ‘elastic’ tissue, which is a heterogeneous dynamic tissue type along which retail clusters. Torma et al. (Chapter 4) have visualised, at building level, the ongoing cycle of incremental demolition and construction operating on London’s suburban high streets, and along this type of route. The association of retail with mixed use, and the spatial distribution of retail/residential building along high accessibility/preurban routes was also identified and illustrated in Chapter 6, using the Camden/Westminster sample, and in work with Kalla, described in Chapter 4.
In Figure 8.1, preurban routes are visualised for Greater London for the Roman period in red, the medieval period in blue, and for the post medieval period up to 1786 in yellow. (The choice of 1786 as a cut-off point for the preurban period is based on Stanilov and Batty’s 2011 definition, which itself is based on the availability of London-wide maps from around the turn of the 18th century.) 
Saxon sites, from which many of London’s high streets were to spring, are shown as black dots. Roman, Saxon and medieval data were provided by Peter Rauxloh at the Museum of London Archaeology (MOLA), and 1786 data by Kiril Stanilov. These networks can be seen to compare with OS’s London high street distribution (Ordnance Survey, 2019a) as shown in Figure 8.2.


In this first experiment, the hypothesis tested was that preurban networks could be used to generate open datasets, for London, relating to retail and mixed land use. Mixed use buildings from the Camden/Westminster sample, observed during collection to often contain retail use, were first mapped in ArcGIS alongside 1786 network data. In Figure 8.3, mixed use, shown in red, can be seen clustering along the preurban network, shown in turquoise (much of which overlaps with much earlier medieval routes). In contrast, little mixed use appears to cluster along 1830 streets, shown in yellow (the next year for which Stanilov’s street network data are available).
An anomaly was however found in Park Street, a small, diverse, shopping street forking west off Camden high street, shown boxed in Figure 8.3. Here mixed retail/residential buildings were found to cluster along the 1830 rather than 1786 route. It was therefore hypothesised that the route might be in fact much older and had perhaps been omitted from the map from which Stanilov’s 786 network data were generated. To test this, MOLA’s medieval archaeology map for Greater London map (Museum of London Archaeology, 2015) was checked. As shown in the inset image in Figure 8.3. This shows that Park Street does in fact represent the shortest path between two Saxon settlements, likely to have developed over time into a well-used route. MOLA’s maps were also used to check a second anomaly slightly to Park’s Street’s north. This was also found to run along the shortest path between two Saxon sites. 
Owing to the observed spatial relationship between retail/residential and the preurban network the hypothesis was tested that preurban networks could be used to rapidly generate open retail and mixed use data for Greater London.  As mixed use data for Greater London were not available to the study for verification, the hypothesis was able only to be tested in relation to retail. This was done by using OS’s AddressBase Plus product (accessed 7 December 2017) to measure the percentage of retail buildings in Greater London clustering along the preurban route. 
The AddressBase Plus dataset for London comprised (in 2017) 240,451 OSMM ‘commercial’ footprints (CR code, 102357). The commercial class is in fact very broad and includes many types of non-domestic land use (Ordnance Survey, 2021f). From the commercial dataset, 102,357 OSMM polygons were extracted for the secondary description of ‘retail’. 50 and 75m wide buffers were then generated in ArcGIS from the centreline of Stanilov’s 1786 network, for the whole of London. The 50m buffer was designed to capture buildings facing directly onto commercial roads, and the 75m buffer to also capture buildings set immediately to their rear. A spatial join was then generated between OSMM polygons within both preurban network buffer sizes, using the OS AddressBase Plus ‘commercial’ dataset, and then repeated for the AddressBase Plus ‘retail’ dataset. The method was also repeated for 1830 and 1880 networks to allow clustering to also be compared with later routes. The number of ‘commercial’ and ‘retail’ polygons falling within each size of buffer, for each network age was then tabulated, as shown in Table 8.1. The spatial join was kindly carried out by Bin Chi at CASA, as the join was quick to execute, and Chi had already secured permission to access the OS AddressBase Plus product, and had OSMM polygons downloaded for the whole of Greater London. 
Table 8.1  Number of commercial and retail OSMM AddressBase Plus polygons found within London within a 50m and 75m buffer of 1786. 1830 and 1880 networks
Percentage of commercial and retail polygons falling within fifty- and seventy-five-metre buffers of Stanilov’s vectorised street network data for Greater London, 1786, 1830 and 1880
Polygon type	All 1786 network	All 1830 network	All 1880 network	
	No. OSMM polygons assessed within 50m buffer 	No. OSMM polygons assessed within 75m buffer 
	No. OSMM polygons assessed within 50m buffer 	No. OSMM polygons assessed within 75m buffer	No. OSMM polygons assessed within 50m buffer	No. OSMM polygons assessed within 75m buffer	Total OSMM polygons assessed in Greater London
Commercial 	156,606	169,729	172,724	184,614	190,296	201,735	240,451

Retail	79,107	82,580	85,337	88,151	90,439	93,082	102,357


Street network 	% commercial polygons in 50m buffer	% commercial polygons in 75m buffer 	% retail polygons in 50m buffer	% retail polygons in 75m buffer
1786 network	65.13%	70.59%	77.29%	80.68%
1830 network	71.83%	76.78%	83.37%	86.12%
1880 network	79.14%	83.90%	88.36%	90.94%
% falling along new streets built 1786–1830 	6.7 %	6.19%	6.08%	5.44%
% falling new streets built 1830–1880 	14.01%	13.31%	11.07%	10.26%
Nearly 81% of all polygons classified in AddressBase Plus as ‘retail’ were found to fall within a seventy-five-metre buffer of the 1786 route, and 77% within the fifty-metre buffer. For ‘commercial’ buildings as a whole, this was slightly lower, with 71% found within the seventy-five-metre buffer and 65% within the fifty-metre buffer. Only around 6% more ‘commercial’ and ‘retail’ OSMM polygons were found on new road segments built between 1786 and 1830, for either of the buffer sizes, and only around 12% on segments built between 1786 and 1880. 
The results confirmed that vectorised data for preurban routes has potential value in supporting the generation of open retail datsets. The method is considered sufficiently robust to warrant testing in other cities, and is easily reproducible where late-18th-century maps (from which streetnetworks can georeferenced and vectorised) and OSMM footprints are available. It is also considered useful for the rapid geolocation of ‘elastic’ tissue, and the capture and release of data on dynamic properties of buildings built along these routes (Chapter 4). 
Suggested second stage work includes more detailed analysis of the number of pure retail buildings, compared to mixed use retail buildings, falling along preurban routes. To support this, the author is currently working with Stephen Law at the Alan Turing Institute to design an algorithm using the 1786 network data, and ‘rules’ in relation to footprint size, shape and relation to plot. Verification is possible using OS’s highstreet dataset for London, available to universties under a public mapping agreement licence. 
Tracking fluctuations in the proportion of retail, and size of retail buildings falling along preurban routes, and the socio-economic impact of this, will also be important in future, particularly in the light of recent planning policies which will encourage the replacement of high street retail in London with residential stock (Gardiner and Hopkirk, 2020). An obvious question arising, based on findings above, is: Where are new shops, which have a natural affinity to preurban routes/ along which retail uses have clustered for centuries, meant to go in future?
8.3 Measuring volatility and transformation of land uses
The capacity of land uses to convert and mix has been described by Jacobs, Page and Moffatt (Chapter 3) as an important characteristic of resilient and sustainable urban form. The LBSM has illustrated the extent to which such mixing is occurring in London’s stock today, and work with Matthias Kalla (Chapter 4) has shown the propensity for residential use to transition to mixed retail and residential use along pre-urban routes/’elastic’ tissue. Conversion to pure commercial use along ‘elastic’ tissue, where ‘elastic’ tissue is denser (such as the historic core), was also observed during Camden/Westminster sample collection. 
In this section a method for measuring the ‘volatility’ of different building typologies, and their propensity to adapt through mixing or converting is presented. This involves a comparison of ‘original land use’ and ‘current land use’ data from the Camden/Westminster sample. An assessment is also made of the likelihood of conversion occurring along preurban routes. 
NLUD ‘Order’ and ‘Group’ categories for ‘original use’ data and for ‘current land use’ were first accessed from the Camden and Westminster sample, with only current land-use groups represented by over fifty OSMM polygons extracted. Data were then exported into an Excel pivot table and percentage change between original use and current use calculated for all land-use types. Buildings were sorted from highest to lowest percentage change to show the propensity of each land use for conversion. These were then grouped into those falling within a 50m buffer of the 1786 network for the sample area and those not.
Results are shown in Table 8.2 (by land use [NLUD ‘Order’]) and Table 8.3 (by building type [NLUD ‘Group’]). Residential stock can be seen to be particularly stable and resistant to change, with 90% of polygons (of a sample of over 15,714) retaining their residential use within the whole sample, regardless of date of construction. This is in line with Scheer’s description of ‘static’ tissue as being exceptionally stable. Where change did occur, it was concentrated along pre-urban routes, where, as Kalla had recorded (Chapter 4) front gardens had often been built over and ground floors converted to retail use. This is demonstrated by the fact that only 69% of residential polygons in the sample area, built along these specific routes, have sustained pure residential use over time, compared to 90% for the sample as a whole. In the table, 100% of original retail/residential use, i.e. where shops were purpose built with dwellings above (in some cases also used for offices or storage) remained unchanged by 2016. This reflects the observation (made during sample data collection) that purpose built retail/residential buildings are a particularly stable, flexible and useful typology which should be retained where possible.
The most unstable land uses in the sample related to manufacturing buildings (factories) and storage buildings (warehouses), where only 39% and 30% of all polygons retained their original use respectively. Both were found to have converted to a range of activity uses, including offices, dwellings and cultural centres. 
Polygon description by land use (NLUD ‘Order’) 	% polygons with same original use and current use (2016) within 1786 50m buffer only	% polygons with same land-use original and current use (2016) within whole sample	No. polygons assessed within 1786  
50m buffer	No. polygons assessed in whole sample
INDUSTRY AND BUSINESS/RECREATION AND LEISURE	100	100	1	1
INDUSTRY AND BUSINESS/RETAIL	100	100	301	572
INDUSTRY AND BUSINESS/TRANSPORT	100	100	1	11
RESIDENTIAL/INDUSTRY AND BUSINESS/RETAIL	100	100	14	40
RESIDENTIAL/INDUSTRY AND BUSINESS/TRANSPORT	100	100	4	5
RESIDENTIAL/RETAIL	100	100	1,036	1,428
TRANSPORT	97	97	244	1,080
RETAIL	94	92	205	329
RECREATION AND LEISURE	93	97	59	132
COMMUNITY SERVICES	88	91	425	868
INDUSTRY AND BUSINESS	85	81	635	1,195
UTILITIES AND INFRASTRUCTURE	84	82	64	106
RESIDENTIAL	72	90	4,054	15,714
DEFENCE	20	83	5	40
AGRICULTURE	0	0	8	11
RESIDENTIAL/INDUSTRY AND BUSINESS	0		1	8
RESIDENTIAL/TRANSPORT	0	0	120	238
TRANSPORT/RETAIL	0	17	6	6
RESIDENTIAL/UTILITIES AND INFRASTRUCTURE	n/a	100	n/a	1
COMMUNITY SERVICES/RETAIL	n/a	100	n/a	3
MIXED *	n/a	100	n/a	2
RESIDENTIAL OR INDUSTRY AND BUSINESS/RETAIL (discounted)	n/a	n/a	107	109
UNKNOWN	n/a	n/a	13	29
Totals	n/a	n/a	7,303	21,928
*Discounted as data requires further disaggregation
Table 8.3  Volatility of land uses within the Camden/Westminster sample by building typology (NLUD Group)
Polygon description by building type (NLUD ‘Group’)	% polygons with same original use and current use (2016) within 1786 50m buffer only	% polygons with same land-use original and current use (2016) within whole sample	No. polygons assessed within 1786  50m buffer	No. polygons assessed in whole sample
DWELLINGS/SHOPS	100	100	1,022	1,414
OFFICES/SHOPS	100	100	301	572
TRANSPORT TERMINALS	100	100	37	86
WHOLESALE DISTRIBUTION	100	100	2	81
DWELLINGS INSTITUTIONS	100	100	39	62
VEHICLE STORAGE	96	98	207	977
SHOPS	97	97	88	135
HOTELS, BOARDING AND GUEST HOUSES	95	96	61	75
EDUCATION	89	94	104	327
PLACES OF WORSHIP	84	89	50	113
DWELLINGS	69	90	3,952	15,574
COMMUNITY SERVICES	86	88	198	284
PUBLIC HOUSES and BARS	117	87	91	194
MEDICAL AND HEALTHCARE SERVICES	100	85	73	144
OFFICES	86	80	398	676
MANUFACTURING	31	39	172	338
STORAGE	16	30	63	98
DWELLINGS/VEHICLE STORAGE	0	0	120	237
The method was concluded to be of value in simulating discussion on mixed use stock and on the type and location of buildings able to extend their lifespans though mixing uses and conversion. The method was quick and easy. Its main limitation was that buildings were not weighted by age. The greater time available for older buildings to convert needs to be taken into account, as does designation which will inhibit change. Availability of open land use and original use data for the whole of Greater London would mean that the method could be tested incorporating all land uses found in the city, not just those represented in the sample. Future comparison of data across cities and countries would be of particular value to understanding whether universal rules in relation to mixing and conversion may exist.
8.4 Generating open age data using semi-automated methods & geolocating ‘static’ tissue in London
In this section, a method is developed to geolocate ‘static’ residential tissue in London and to estimate its date of construction. 
‘Static’ tissue makes up most of Greater London; Smith and Crooks describe the city as being essentially suburban in character, ‘dominated by residential functions, with small-scale local retail and service centres’ (Smith and Crooks, 2010, p.39).  Masucci, Stanilov and Batty point out how spaces between the preurban/‘elastic’ network in London have been gradually filled by residential tissue, mainly from the centre outwards until constrained by the Green belt (Masucci et al., 2013). These residential streets function primarily as access routes to-and-from homes rather than as connectors, as in the case of ‘elastic’ tissue, between commercial locations. 
In Figure 8.4, the growth of London between 1786 and 2010, is shown by visualising Stanilov’s historical street network data chronologically. A detailed web of routes can already be seen by 1786. Between 1786 and 1830, densification can be seen concentrated around the periphery of the ancient
core (though expansion of medieval villages is not visible at this scale). Between 1830 and 1900, development can be seen occurring across Inner London, reflecting growth in population, and house building, during the Industrial Revolution. In the interwar period, rapid suburban development is visible in Outer London. From the post-war period, clear patterns of development can no longer be seen.
In Figure 8.5, the location of new roads constructed during each survey interval is made clearer by erasing one network from the next, in chronological order. This is done using the Arc ‘erase’ tool, for example, the 1786 network is first erased from the 1830 network to generate only roads built between 1786 and 1829, the 1830 network erased from the 1880 network etc. The process, which took only a few hours to complete, and was able to generate a dataset showing the position of all new roads built in Greater London within eight temporal intervals, from 1786 to 2010.
Based on Masucci et al.’s finding that residential tissue fills spaces between high accessibility older routes, it was felt it could be reasonably assumed that all routes other than pre-1786 routes would be likely to represent residential streets. Furthermore, that the majority of dwellings built along these could be reasonably expected to have been constructed at approximately the same time. Based on these assumptions it was hypothesised that if a 50m buffer was used to capture OSMM polygons/ buildings falling along these streets, then buildings could be approximately dated simply by assigning the street network date interval to each polygon/building. For example, a construction date interval of 1900–1919 would be assigned to buildings built along Stanilov’s 1920 network. This was also viewed a useful and quick method of geolocating ‘static’ tissue in London. 
The method was kindly tested for the whole of London by Flora Roumpani, using Stanilov’s street network data for 1900 (representing the interval 1880–1899 interval), for 1920 (the 1900–1919 interval) and 1940 (the 1920–1939 interval). This generated around 750,000 building age dates. These were later uploaded onto the Colouring London as described in Chapter 8, and a sample is shown in Figure 8.6. On the platform, estimated age is derived from the beginning of the interval, i.e. 1920, and the earliest and latest possible construction date given as 1920 and 1939 respectively. 
Accuracy was checked in two limited ways owing to time constraints. Firstly a rapid visual assessment was made using EDINA Digimap Ancient Roam, to see whether age generated for the selected time intervals roughly corresponded with blocks of new development arising on historical maps, within corresponding interval dates. Areas, in the north, south, west and east of London were spot checked, for each of the three time intervals. 
A number of individual road segments in outer London were also analysed to gain some idea of the scale of error that might be occurring owing to the amount of infill and redevelopment occurring since the main construction phase. Analysis of Birkbeck Road, shown in Figure 8.7, gives an idea of the time-consuming process of manually checking and correct data. Here, pale blue represents buildings for which age has been auto-generated, using the above method, for the period 1880–1899. Buildings in other colours, which were also initially also pale blue, have all required correction. Those in purple fall into the next age interval but also represent new build on greenfield sites. Those in orange and yellow represent later replacement buildings built between 1960 and 1999. Dates were checked by first comparing the earliest and latest 
EDINA OS Historical Roam maps, this being considered the quickest method available (as identified in Chapter 5) of estimating approximate date. The author also used facade images from Google Street View, and knowledge of map footprint shape to assess whether buildings had been replaced. For Inner London areas, London County Council (LCC) bomb damage maps were also considered useful. The dating method was not as detailed as that described in Chapter 6.
From these cursory assessments, it was observed that rebuilding and infilling, in a piecemeal fashion, at small-scale, was relatively common Outer London, between semi-detached and small-detached buildings. In Inner London (based on observation of the Camden/Westminster sample only), patterns of redevelopment were found to be different. Demolition of nineteenth- and early-twentieth-century streets tended to have occurred as groups, often as a result of bomb damage or social housing estate insertion. Where older terraces had managed to survive they appeared to also have often retained their integrity as a unit, with redevelopment and infilling seemingly inhibited by the tight row structure and sharing of party walls. Where small-scale demolition did occur, end of terraces appeared most vulnerable. Mid-terrace demolition in the sample, when checked against LCC bomb damage maps, was also found to often have been a result of bomb damage. 
The test concluded that relatively reliable, baseline volume age data for ‘static’ residential tissue for London, could be generated using the semi-automated method extremely quickly. Roumpani estimates that it took around half a day to fully process data for each age interval, ready for upload to Colouring London. However it was concluded that to develop the most accurate datasets possible, all data may have to be checked to pick up later small infill and rebuilding. This process was found to be extremely time consuming, requiring expert knowledge, with the correcting of the Birkbeck Road sample alone taking around half a day, i.e. the same time it took Roumpani to auto-generate approximate data for an entire age interval. Finding methods of encouraging historians and building specialists to collaboratively check data at local level, for the city as a whole, was therefore confirmed as critical. Once auto-generated data have been checked by a network of historic environment specialists working at the local level, open age data of unprecedented accuracy and quality will be able to be, relatively quickly, produced for London. Furthermore open training data, able to be used in computational methods designed to reduce reliance on expert checking of age in other UK cities, will also be made available. Provided that Krenz’ method of spatially tracking demolition, or alternative approaches to demolition tracking can be applied, the age dataset’s shelf life will be unlimited, with historians also able to fine tune entries as-and-when new information becomes available. 
Three future areas of work arose. The first, in relation to tapping into the historic environment ecosystem, to encourage checking of age entries at the earliest date; the second, to assess auto-generated data against the Camden/Westminster sample, for which the age of buildings has already been checked manually; the third, to explore ways in which feedback loops between historians, and data scientists could be supported and extended to include algorithm design. As Flora Roumpani has suggested, algorithms able to identify and classify buildings in the ‘static’ tissue, based on footprint shape and position, which do not match their neighbours would be very useful. However, though algorithms could potentially limit inaccuracies and narrow down the number of buildings needing to be manually verified, expert checking and enrichment of data categories, and the adding of links to sources of age information, will still be required. 
