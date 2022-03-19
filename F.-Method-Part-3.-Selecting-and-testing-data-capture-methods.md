
* # **Suitability of specific data capture methods for specific data types**

Four types of method of data capture were identified during the literature review and public consultation process. These are:

* **Bulk upload of existing open datasets**
* **Crowdsourcing**
* **Computational generation using inference**
* **Live Streaming**

Potential for combining these methods to improve the quality of data was also identified and is discussed further below,
This multi-pronged approach to building attribute capture and dissemination has not been found to have been tested before but, has during testing been identified as the most effective way to produce the highest-quality data possible, at the fastest speed, for the city as a whole, as well as to update and maintain. Bulk upload collation, computational generation, and crowdsourcing methods were tested between 2016 and and 2019 both pre and post platform development. Live-streaming has not yet been tested, however live streaming and visualisation of planning data (providing information on short-term dynamics) within the Colouring London prototype has been has been submitted to Loughborough university and if successful will be undertaken in 2022.  

## **Bulk uploads, benefits and limitations**

The advantage of bulk uploads from trusted sources is that their quality has been checked and is the responsibility of, or of interest to, the contributing organisation. This is for example the case with UK open datasets released by government agencies/departments tested on Colouring London which included such protected building data (Historic England), and Energy Performance Certificates (Department for Levelling Up, Housing and Communities). It was also true of data donated by academic departments such as adjacency data, and cleaned LiDAR/height data (provided by UCL Energy Institute and accessed original from The Environment Agency). An additional advantage is that these datasets are already known to be of interest and relevance to a specific audience groups. 

Open data availability however varies considerably across countries, an area of particular interest in CCRP research  The disadvantage of bulk uploads in countries such as the UK is these are very limited at the availability of these open bulk uploads varies considerably across countries (see Appendix 2). This is most evident with regard to current building attribute data. In nations where property tax databases are accessible, existing bulk uploads are highly significant as these appear to be the richest source of data on stock composition for many countries. They are open in the US, Netherlands, Slovenia, Netherlands and Iceland for example but heavily restricted, even to academia and government departments, in Britain. In Britain's property tax database for example contains building level records for multiple attributes for around 27 million taxable buildings (i.e. virtually the entire stock) offering well over 100 million data points. These data must also be updated and maintained to a sufficiently high standard to withstand legal challenges to taxation decisions. Colouring Cities platforms able to access to property tax data will therefore be able to advance Stock composition categories and subcategories far faster those that do not. For these alternative methods of data capture are required. 

Co-working on bulk uploads is also extremely important in the context of a proposed collaborative maintenance systems where individual bodies take responsibility for the upkeep of specific datasets of value to them, but where the CCRP platform hosts can provide support for national and regional partners wishing to improve the quality and visibility of their data, and to see it integrated into a national public system. This approach continues to be tested through a collaboration between Turing and Historic England which has explored  the disaggregation and cleaning of data on protected assets (focusing on isted buildings) for London for upload onto the Colouring London prototype. The work was necessary for the platform to allow  data to be mapped at building level. From Historic England's point of view the work had the potential to make their data more useful and accessible and accurate. The work originally tested automated approach involving address matching. However it was concluded that accuracy levels were insufficient and was agreed that the most efficient way to maximise accuracy was to run it as a combined bulk upload/crowdsourcing approach in which point data is uploaded as a guide for crowdsourcing, with local civic groups asked to add and verify data (see below). 

Moderation of bulk uploads by CCRP was concluded to be essential to prevent malicious activity in upload and overwriting of existing data. A queuing system, allowing datasets to be submitted for checking and uploaded in-house, is proposed. Examples of existing bulk datasets gathered to date are shown in Table 9.5. These were either identified by the in-house team or recommended by partners (although not all of those listed below have yet been uploaded). 


## **Computational generation using inference: benefits and limitations**

Computational approaches offer huge opportunities for rapid population of many categories open data platforms on the stock. In the context of computer vision, satellite imagery has been used in the extraction land-use and height data for a number of years (Ehrlich et al., 2012). More recently AI has been used to extract building façade data from Google Street View (Law et al., 2019), and to support extraction and analysis at a much more detailed scale (Postadjiana et al., 2017; Schlosser, 2020). Light imaging, detection and ranging (LiDAR) data has also been used generate height data for cities, and low-cost 3D, rapid stock visualisations, as shown in Figure 1.5, and to infer storey number (Evans et al, 2017). 

Automated classification methods in which training data are used to teach the computers to recognise and classify building features using rules predefined by expert knowledge, have been used since 2004 in heat analysis in Germany, to predict the geolocation of specific types and ages of building (Neidhart and Sester, 2004). Machine learning has also been used to classify street-blocks types, from topographical maps (Meinel et al. 2009) and have been applied to historical maps to study the persistence and resilience and change to form over long periods of time (Hecht et al., 2015; 2019; Herold, 2015).  Computer-assisted approaches to volume data generation, based on interdependencies, and mathematical relationships between building components have also been experimented with, since the late 1960s, within the science of built form (Steadman, 2016). In the UK, large-scale building adjacency datasets for example (showing whether a building is detached, semi-detached etc.) have been created using this approach (Orford and Ratcliffe, 2007; Smith and Crooks, 2010; Evans et al., 2017). In the international context, Berghauser Pont reference examples of automated classification work relating to buildings, streets and plots (Berghauser Pont et al., 2019). 
However if significant potential is considered to exist Computational generation is considered relevant to most data categories and is likely to become the main data production and updating method for most data types. Since 2018, 4.7 million edits to Colouring London have been made, of which all but 200,000 have been generated using computational approaches. Expert checking through crowdsourced feedback loops is, as previously discussed, also essential, in order to maximise quality and accuracy.  Crowdsourcing is also necessary to capture historical data that cannot be extracted using automated processes. 
In Table 9.4, data generation methods are summarised for each Colouring London grid category, along with target uploaders. 
Table 9.4  Main Colouring London data upload methods for core category types
Category	Main anticipated 
upload method	Main anticipated data providers
Location	Bulk uploads	OS
Current Use 	Computational generation 	In-house (Colouring London team)
	Crowdsourcing	Communities, schools and other 
Type	Computational generation	In-house
	Crowdsourcing	Historic environment sector
Age	Computational generation	In-house 
	Crowdsourcing	Historic environment sector and 
construction industry
Size 	Computational generation	In-house
	Crowdsourcing (minor)	Construction industry (new build) and historic environment sector
Construction	Computational generation	In-house
	Bulk uploads	Construction industry, energy research
	Crowdsourcing	Historic environment sector and 
construction industry
Streetscape	Computational generation	In-house
	Crowdsourcing (minor)	Citizens
Team	Crowdsourcing	Historic environment sector
	Bulk uploads	Award bodies
Planning	Bulk uploads 	Planning and historic environment sector
	Crowdsourcing 
(for demolitions)	Citizens
	Live-streaming (proposed)	GLA
Sustainability	Computational generation	In-house
	Bulk uploads	UCL Energy Institute, MHCLG, BEIS 
	Crowdsourcing (minor)	Citizens
Dynamics	Crowdsourcing 	Historic environment sector
Community	Crowdsourcing	Citizens
9.13.2 Bulk upload of existing open datasets

Table 9.5  Colouring London, examples of bulk uploads
Category	Dataset	Source	Cleaning required
Location	Open TOIDs	OS	No
	Open UPRNs	OS	Some
	OSM IDs	OSM	No
Current use 	Land use (NLUD) group	Camden/Westminster sample	No
Type	Type (NLUD) group	Camden/Westminster sample	No
Age	Type (NLUD) group	Author’s Camden/Westminster sample	No
Size 	Height	Environment Agency (prepared by UCL Energy Institute) 	Yes
Construction	-	-	
Streetscape	-	-	
Team	BREAM
awards	BRE, RIBA, etc.	
Planning	Listed buildings (aggregated) 	Historic England	Yes
	Conservation areas	Historic England and individual London local authorities	No
Sustainability	DEC	MHCLG	No
	EPCs	MHCLG
	Yes
Dynamics	n/a	n/a	n/a
Community	n/a	n/a	n/a
9.13.3 Computational generation using inference
Most attribute data has been generated to date – and will likely be generated for Colouring London overall – using automated methods and inference. In Summer 2020, 750,000 age data points produced by Flora Roumpani  using Kiril Stanilov’s road network data and the author’s method were uploaded onto Colouring London. Algorithms for mixed-use retail data geolocation are also being worked on with Stephan Law.  Historic environment sector ecosystem links required to facilitate the development of expert checking feedback loops are being developed with Historic England. 
Computationally generated height and adjacency data have also kindly been provided by UCL Energy Institute, coordinated by Steve Evans and Dominic Humphrey. Examples of open datasets proposed for computational generation during the second stage are starred in Table 9.6.
Table 9.6  Colouring London, potential for computational uploads
Category	Dataset	Generator	Derived from/using
Location	OSM centroid coordinates	In-house	OSM/open UPRN
Current Use 	Domestic buildings default	In-house	Made default for all buildings
	Retail buildings*	S. Law (ATI) 
with author 	Inferred using OSMM and historical network data
Type	Building adjacency type	UCL Energy Institute 	UCL Energy Institute data
Age	Construction date	In-house: F. Roumpani (FR) with PH 	Inferred from historical 
network data
Size 	Storeys*	In-house (FR and PH) 	To be inferred from using age data and footprint

	Roof shape* 	In-house (FR and PH)	
Construction	Construction system*	In-house (FR and PH)	
	Main materials*	In-house (FR and PH)	
	Secondary materials*	In-house (FR and PH)	
Streetscape	Modal height	UCL Energy Institute 	UCL Energy Institute
	Pavement width (average)*	N. Palominos	N.Palominos
	Street width* 	N.Palminos	N.Palminos
	Gardens/
Greenery*	tbc	tbc
	Proximity to public green spaces*	Colouring London spatial join	Use OS open greenspace data  
	Block permeability*	tbc	tbc
Team	n/a	n/a	n/a
Planning	n/a	n/a	n/a
Sustainability	Lifespan and repairability*	tbc	tbc
Dynamics	n/a	n/a	n/a
Community	n/a	n/a	n/a
9.13.4 Crowdsourcing and the importance of the historic environment sector
Crowdsourcing has been identified within this study as of considerable value in terms of checking accuracy of computationally generated building attribute data, especially in areas such as age. It has also been found to be important in the generation of types of building attribute data (that cannot be generated using automated methods) relating to dynamics or to whether communities think particular buildings operate well, or where a specific degree of precision (as in the case of age data) is required. Crowdsourcing is also necessary if a whole-of-society approach to emissions reduction and urban sustainability is to be advanced as it allows many different types of audience to easily become practically involved. 
In terms of crowdsourced entries to Colouring London so far, age is the data type that has been most commonly uploaded. Indeed, as the Leaderboard shows, over 40,000 age data entries have been made by a single user (with spot checks finding these to have a high degree of accuracy, but that sources are not included). Colouring London age data (produced through computational generation and crowdsourcing) has also been described by UCL Energy Institute London as the age data of choice for its London Building Stock Model (Steadman et al., 2020).
Table 9.6 highlights categories and subcategories to which crowdsourcing has been identified as of particular relevance. 
Table 9.6  Colouring London, data categories relevant to crowdsourcing
Category	Subcategories to which crowdsourcing is relevant	Main anticipated data sources
Location	Building Name only	Diverse user groups 
Land use 	All subcategories 	Diverse user groups but including schools 
Type	Original Use;
Date of Last Change of Use	Historic environment sector
Age	All subcategories combined with computational generation	Historic environment sector and construction industry
Size 	Storeys (especially attics and basements) – combined with computational generation	Historic environment sector
Construction	Enhancement of computationally generated data	Historic environment sector and construction industry
Streetscape	Enhancement of computationally generated data	Diverse user groups
Team	All subcategories	Historic environment sector and construction industry (new build)
Planning	Demolitions threats and completions, and completions of new build only	Historic environment sector, residents, commercial owners
Sustainability	Retrofit only	Residents and commercial owners
Dynamics	All categories	Historic environment sector 
Community	All categories	Residents
For crowdsourcing platforms to be successful, voluntary contributions of data must be of mutual benefit, the submitter gaining satisfaction from giving data while the platform benefits from receiving it (Estellés-Arolas and González-Ladrón-de-Guevara, 2012). This requires clear and well-thought-out mechanisms to deal not only with the management and storage of collected data but also with issues such as malicious engagement and the tailing-off of user interest (Lauriault and Mooney, 2014). Attracting and sustaining high-quality reliable editors is known to be difficult. Wikipedia records that only 0.4% of its users are also contributors and that only 0.04% of these are regular contributors (Wikipedia, 2019). The vast majority of edits on Wikipedia and OSM also made by men (Wikipedia, 2021; Gardner et al., 2019).  
The main to harnessing the vast body of expertise held within the historic environment and community planning sector shown in Table 9.6), and to facilitating a whole-of-society approach as found in the development of the Building Exploratory, is to design an easy-to-use, attractive platform where both high-quality colour graphic design and simplicity are core components, and where editing tools are all specifically designed for non-technical audiences interested in adding data on buildings and their history. Examples of features designed in response to requests from this sector include the lifespan feature within the Dynamics section (for lifespan data), the Team and Community categories, and weblinks allowing additional historical information to be provided. (Issues of lack of building numbers and the need for better integration of images were raised but have not yet been addressed.)  
Work has begun to develop a schools land-use data upload programme  and to engage construction industry bodies in supplying information for the Construction and Team sections. However, most effort to date has been given to linking into and working with London’s trusted historic environment and community planning network, as this network holds expert knowledge of local building stocks and their evolution and has the skills and motivation to help build and maintain a high-quality building attribute database for the city. 
In 2016, the author highlighted opportunities for the historic environment sector to collaborate with data scientists and to radically reposition itself at the forefront of the sustainable and intelligent city debate, owing to its ‘unrivalled knowledge of the building stock and its evolution and of the impact of change’ (Historic England, 2016). Since this time, Historic England has committed strategic grants to Colouring London totalling £150,000, indicating the potential its sees the project as having in delivering conservation sector goals. As discussed in Chapter 2, questions of key interest and relevance to this sector are sustainable city development through incremental adaptation; retention of uniqueness; building reuse and lifespan extension; demolition tracking and designation. All of these are dealt with by Colouring London. The voluntary conservation movement, which has operated in London for over a century (as noted in Chapter 5), is at local level extremely well organised, well informed, practical, creative, forward-thinking, community-focused and effective. Data contributions are likely to be sustained with few prompts.  Consultations with community planning groups in Camden and Islington have shown substantial interest in using Colouring London to record and visualise data. 
Colouring London in turn offers the historic environment community a unique 
tool, allowing it, without any technical know-how, and through the simple, collaborative, and enjoyable process of colouring buildings, to create and manage a public database on the evolution and current composition of the stock. This database is relevant to this community’s work in monitoring and managing older buildings, in celebrating built heritage, and in promoting lifespan extension and reuse. It also allows historians, for the first time, to help scientists build more accurate models and simulations on the performance and dynamics of the stock. 
Coleman et al. describe drivers of ‘deliberate’ (as opposed to ‘accidental’) crowdsourced uploads as including altruism; professional or personal interest; intellectual stimulation; protection or enhancement of personal investment; social reward; enhanced personal reputation; finding an outlet for creative and independent self-expression; and pride of place (which could simply mean adding detail about your street or building on the map) (Coleman et al., 2009). All of these drivers are relevant to the historic environment sector. 
In Table 9.7, historic environment groups, and those interested in this area, are classified, following Coleman et al., as Neophyte contributors (having interest and time but no background); interested amateurs (having begun background reading); expert amateurs (knowing a lot but not earning a living from it); expert professional contributors (having studied and practiced a subject and relying on it for a living, and that can be used in relation to opinions); and expert authority contributors (having an established record, reputation and livelihood that can be lost if their credibility is even temporarily damaged). Of these, the expert amateur class, represented by local amenity societies, is considered likely to provide the most data.   
Table 9.7 Grouped contributor classes for Colouring London relevant to the collection of building age data. 
Relevant historic environment stakeholders and potential contributors to building-attribute data based on Coleman et al. classifications	Stakeholder classification
Home owners/occupiers of older properties	Neophyte (with a small percent overlapping other categories)
Primary and secondary school children involved in local history studies	
Heritage site visitors	
Students of architecture, architectural history, planning, or historic building conservation	Expert amateur
Local arts, architecture and history societies/groups	
Historic-building and Blue Badge guides	
Neighbourhood fora	
Local civic societies, local amenity societies and community-led planning groups	
Historic-building and preservation trusts	
National amenity societies	
Architectural historians (outside academia)	Expert professional
Independent heritage organisations (e.g. National Trust)	
Specialist educators (university/school/freelance) 	
Architectural journalists	
Construction industry professionals (practising and retired)	
Professional bodies – RIBA, RICS, Royal Institute of Engineering etc.	
Local authority officers in planning, housing, conservation	
University departments/research relating to building conservation; historic building surveys and architectural history; urban morphology; architecture; surveying; civil engineering	Expert authority
Government departments and advisory bodies, including Historic England, VOA, MHCLG and BEIS	




5.4.2.4 Computational classification of dynamic tissue types
Scheer’s dynamic tissue classification offers a simple method, able to be used within open building attribute data platforms, to spatially group buildings, streets and plots within cities according to their dynamic behaviour. For this data on land use, building type (especially adjacency) and specific street characteristics (e.g. location of arterial routes to locate ‘elastic’ and ‘static’ tissue; and of parcels containing access roads to locate ‘campus’ tissue) are required. Once dynamic tissue types have been geolocated, a dynamic classification can be assigned to each building in the city to indicate likely change to physical form over time, and the rhythm and relative speed at which this is predicted to occur. The potential value of dynamic classification data, for stock forecasting models, and for procedural models discussed below, is considerable. Dynamic classifications can also be verified using recent historical planning data, and/or longitudinal data (e.g. vectorised footprints as described in Stanilov and Batty’s 2011 study). In Chapter 8, semi-automated methods of geolocating dynamic tissue types for London are tested. 

5..5 Typology subcategories proposed for open data platforms 
The chapter concludes with a second draft table, Table 5.3 (which in Chapter 6 this table is merged with Table 5.2 above), which proposes subcategories for the ‘Type’ category, within the prototype open data platform, based on discussion in this second section of the chapter. Owing to the category’s complexity and the need for further detailed consultation with organisation and disciplines represented within the workshop, the main development of this category is postponed to the prototype second development stage.
Table 5.3   Examples of data subcategories proposed for the typology section
Open typology subcategories proposed. 
All to include dropdown options 	Sample descriptions
Base form 
(after Steadman et al., 2000)	e.g. Daylit (sidelit) cellular strip 1–4 storeys 
Base form density classification 
(after Berghauser Pont and Haupt, 2005)	e.g. Low rise compact strip development blocks 
Local typology description 
(after regional urban morphology classification)	e.g. London Victorian terraced house 
Adjacency description	e.g. Terraced, Semi-detached or detached
Parasite forms 
(after Steadman et al., 2000)	e.g. Basement 
Dynamic mutations observed 
(after Kostourou, 2021) 	e.g. Extrude + extend 
Dynamic tissue classification 
(after Scheer, 2010)	e.g. ‘Static’
##  **Problems of complexity**