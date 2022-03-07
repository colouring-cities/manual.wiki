Editor polly64. editing in progress 

* # **Summary of data classes and categories collected**
Three main classes of data have been identified as critical to open data platforms on the building stock in order to:
* **advance scientific research into the urban environment to support stock sustainability and resilience**
* **monitor and improve the quality and performance of the stock and help reduce energy and waste flows**
* **engage stakeholders in this process**. 

These relate to data on: 
* **Stock composition/current building attributes** 
* **Performance and quality** 
* **Dynamic behaviour** - both **Short-term dynamic behaviour & adaptability** & **Long-term dynamic behaviour including lifespan and survival rates.**

Classes are split into the following 12 data categories - which form the CCRP logo and the platform's interactive keypad. (add image). The ordering of these categories is explained further in Chapter x (Interface design)
1.  **Location**
2.  **Use**
3.  **Type**
4.  **Age**
5.  **Size**
6.  **Construction & Materials**
7.  **Streetscape**
8.  **Team**
8.  **Planning**
9.  **Sustainability**
11. **Dynamics**
12. **Community**

Main categories include:
* **quantitative data** e.g. under 'Size' (building height, storeys, footprint area), 'Streetscape' (road width) and 'Dynamics' (lifespan). 
* **categorical data (nominal)**, e.g. under 'Location' (building name), 'Team' (development team names), and 'Landuse' (dropdown menus)
                & (ordinal) (though rarer)**, e.g. under 'Age' (earliest and latest dates a building could have been built) 
* **qualitative data (non-narrative/statistical only)** specifically relating to how well people think a building or typology works.


# **Data selection method**

Both data classes, categories and subcategories, have been selected based on the literature review (Chapter 2) and London/UK consultation programme first phase ( Chapter 3) undertaken at The Centre for Advanced Spatial Analysis UCL between 2016 and 2019. Categories and subcategories have also been influenced by the iterative process of action research, and experimention with data collection pre and post Colouring London's release (see also Appendices). The limited number of main data categories has also been influenced by two platform needs. Firstly the need to create a simple to understand interface accessible to all built environment stakeholders; for this the use of a limited number of categories and a clear graphic has been important. The second the desire to test the hypothesis that the same fixed number of main data categories are required across all countries to support sustainable urban development, and related research, and that if these categories of data can be identified and ordered in a specific way (and then populated with data), then, as in the Periodic table, then underlying relationships between specific building characteristics and constraints to sustainable trajectories may be better understood (see also work by Steadman and Berghauser Pont on use of 2D graphics to infer building form and refs). 

As part of the iterative process of design, main categories were repeatedly renamed and moved and edited (see Appendix 2). New subcategories were introduced, and categories removed or temporarily reintroduced  with a slightly different focus between 2016 and 2019. Subcategory change fall into four areas. 

* **Subcategory change caused by shifts to open data policy/new data availability**: For example in terms of 'Location' data new subcategories for London have been able to be added over the years owing to a gradual change in UK government attitude towards the economic value of open data (add Geospatial Commission ref). Here Ordnance Survey polygon/building footprint reference information could be included  from the outset but centroid coordinates (held in Unique Property Reference Numbers) allowing captured open data to be mapped were not released until 2020. 

* **Subcategory change caused by detailed consultation with experts in relevant sectors**: For example in terms of 'Age' data, subcategories were added in response to historic environment sector concerns that different age facades and major accretions should also be recorded, and saw the option to add sources extremely important in ensuring accurate data was provided. In time more feedback from the general public on ideas for new categories or requests for clarity are expected.

* **Subcategory change caused by ethical requirements**s relating to data release and the privacy and security of platform users, and of building occupiers and owners. The category most affected by this has been 'Community'  which allows the public and other stakeholders to colour buildings they think perform well, and where numerous iterations of questions have occurred owing to concerns regarding potential threats to inclusivity and in the worst case scenario geospatial bulling.  (This is further discussed under 'Phrasing of subcategory questions in Chapter x: 'Interface Design).'

* **Awareness of the opportunity to release new types of data in future**, to support sustainable development and that thee could still have value as proposed subcategories without being activated. This was most relevant to the 'Sustainability' category where information as repairability, adaptability and longevity of buildings was considered extremely useful, and able to be inferred by combining current attribute subcategories such as age, typology, footprint, plot size, with 'Dynamics data' such as dynamic tissue type, and construction and demolition dates for typologies of demolished buildings.

Of key importance to this iterative process of data selection within the prototype is an awareness that as though subcategories may be swapped within main category headings, and be added or removed, changes to subcategories may cause new data collected to longer match with previously captured data, and which cause these data to become redundant. Though agility and ability to adapt are critical characteristics for this type of platform, it should be stressed that work on data subcategory selection needed largely carried out up front, using the literature review and focused stakeholder consultation approach to be carried out over a long period, to minimise risks in this regard. The current second phrase of platform testing with CCRP partners will provide detailed information on the extent to which these categories translate across countries, and on other categories and subcategories that may need to be included.

* # **Relationship of data classes to categories and subcategories, and to research questions**
 
## **1. Data on Stock Composition**
Data on stock composition category looks to answer the question: What kind of buildings exist in the city/country, how many? and where? What are the used for? How old are they? What shape and size are they? What are they made of? and what type of urban context have they been built in? Can up to date information on these produce a live, free, public audit of the stock? Location data for example is a foundational data category with building footprints and centroid coordinates required to capture, visualise and disseminate all spatial data. Land use data helps answer what type of space, where, is available to provide specific services, and is likely to be able to be drawn on in future to meet specific socio-economic and cultural needs? Typology and age data answer how can we rapidly geolocate buildings of a similar 3D form to sud open 3D rule-based city models able to support planning simulations, and for the targeting of appropriate retrofit and solar energy interventions. Age data are also essential for dynamics data collection (below). (Sources are also sought for each attribute as are links to further information, and uncertainty features included as discussed in Chapter x). Other data categories and subcategories relating to current stock composition are listed below:

* **i)   Location**:
    Footprint geometry, address, coordinates, OpenStreetMap ID (for open platform integration), UK national mapping TOID & UPRN
* **ii)  Land use**:
    Land use (class e.g. flat; group e.g dwelling; order e.g residential) including mixed use.
* **iii) Typology data**:
    Adjacency (e.g. semi-detached/detached), architectural type, roof type, original building use and date of change of use 
* **iv)  Age**:
    Principal construction date (earliest possible /latest possible),facade date, major extension date, possible cladding
    date 
* **v)   Size**:
    Height (to apex & eaves), floor area, volume, storeys (including basement and attic), frontage width, FAR ratio 
* **vi)  Materials and Construction systems**:
    Primary materials, secondary materials, roof materials, construction system type

## **2. Data on Stock Performance and Quality**
Data on Stock Performance and Quality looks to to answer the question of how well individual buildings, and typologies, and urban tissues perform in socio, economic, cultural and environmental terms? Subcategories include energy performance certificates - which allowing energy performance  across cities to be visualised; Information on developers/architects which allow the relationship between performance and developer, and on awards won by developers,  to be tracked and analysed (designed to incentivise developers to construct better performing/longer lasting building; and spatial statistics on how well those using and living next to buildings think individual buildings, and specific typologies work, and to give a voice to, and capture local knowledge from, citizens themselves. During the development of this category it was also realised that the potential existed to make available new types of datasets (inferred from other data collected within the platform) to inform demolition, reuse policies, and future design and construction policies,  by increasing understanding of buildings that work well and that don't. Relevant categories/subcategories are as follows:  

* **i)   Team**: Name of developer/architect
* **ii)   Sustainability/Resilience**:
    Adaptability rating, repairability rating, ease of retrofit rating, potential typology lifespan, economic performance rating, energy performance rating
* **iii)   Community**:
         Community assessment of value/usefulness of building and building typology (includes info on history of community use/ownership here) 

## **3. Data on Dynamics**

3a. **Short-term dynamics - Churn/Current constraints to change/current adaptation**
The third type of data collected looks specifically at tracking current rates of churn in the stock and ensuring citizens and communities (also local built environment quality experts) are able to engage as fully as possible in decisions on change and loss in their areas. It also provides data on constraints to development e.g protected building or site status. Ownership data (captured under community) is also collected to enable potential aids or impediments to adaptation to be factored in. Information on the type of urban tissue to which the building belongs, and the dynamic characteristics associated with this tissue type, has also been identified as important in predicting dynamic behaviour.  
* **i)  Planning**: Current planning status, historic planning application links, designation status, other information on development constraints
* **ii) Streetscape/Urban Context**:
        Plot and land parcel locations and dimensions, urban tissue typology, distance to pavement, distance to street centreline
* **iii)  Ownership (recorded under 'Community)**:
    Buildings owned by state, non-profit housing bodies, community groups/charities, companies, other private ownership

**4. Long term Dynamics-lifespans/survival rates** 
The fourth type of data relates to long-term stock dynamics and captures data necessary to analyse survival rates for typologies and age cohorts. 
* **i)   Dynamics**: Constructions and demolition dates for all buildings ever built on the site, links to additional historical information.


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








  
Urban morphology developed as a scientific discipline in the late 19th century, in Central Europe, out of geography, to distinguish, characterise and explain urban landscapes (Whitehand, 2007). Karl Kropf, in his Handbook of Urban Morphology – a much needed guide to this complex and multifaceted subject – describes urban morphology as involving ‘the study of human settlements, their structure and the process of their formation and transformation’ (Kropf, 2017, p. 9), where tools are developed to answer the question, ‘what is really going on in the built environment?’ (ibid., p.5). As in the work of Jacobs and Alexander, interest in the impact of the built environment on people is central to urban morphology research.
Anne Moudon describes the three basic components studied in urban morphology as being ‘form’, ‘scale’ and ‘time’; time/historical context are seen as critical to understanding the process of formation and transformation of urban form (Moudon, 1997, p.7). Cycles and hierarchies, and relationships and interdependencies between urban components, are core areas of study, as are inheritance, persistence, and capacity for adaptation, and the form, evolution and mutation of building typologies over time. These are studied through the processes of analysis, comparison and synthesis (Kropf, 2017). Spatial information on building age, and on changes occurring to building form at plot level, are also of specific interest, ‘The positioning of a building in an urban nucleus not only depends on the building date of the manmade construction that still exists, but largely derives most of its characteristics from the first building date from which it inherits its position and the size of the built lot’ (Whitehand, 2003).
Classification of urban form and fabric are undertaken principally at building, plot, street block and street level to provide ‘a consistent and rigorous descriptive language’ (Kropf, 2017, p.10). Together these components form what is known as the ‘urban tissue’, which itself creates ‘a pattern of patterns that lies at the heart of the built environment as a form of organised complexity’ (ibid., p.15). Here, knowledge is combined of ‘process’; ‘configuration’ (the way in which parts are arranged); ‘hierarchy’, and ‘modularity’ (where the same pattern or configuration of elements is consciously reproduced) to create ‘types’ (ibid, p.14). 
5.2.2 Patterns, hierarchies and cycles of change
Within urban morphology, much time is spent studying patterns and hierarchies of change. This work is now overlapping with findings from sustainability science, within mortality studies (as described in Chapters 2), and urban science, within the study of urban complexity and microdynamics (as discussed in Chapter 3), and is also relevant to the development of 3D ‘procedural’ city models as discussed further below. 
Examples of overlaps can be seen, for example, with regard to ‘rules’ identified in relation to relative rates of change of urban components. In urban morphology, Brenda Case Scheer describes how site topography and hydrology will change more slowly than streets and land parcels, followed in turn by infill streets, plots and buildings and finally vegetation (ibid., 2017). She also notes that streets are ‘notoriously difficult to change, because they are the boundaries of property and they constitute access to property that is essential for development’ (Scheer, 2010, p.56). M.R.G Conzen observes how land uses change faster than plots, with plot boundaries often surviving for hundreds of years, and street networks able to persist for over a thousand years (Conzen, 1960). Jeremy Whitehand also describes how very old street systems ‘constitute a framework that powerfully influences the long-term historical development of the city’s conformation. Land and building utilization, in contrast, tends to be much more ephemeral. Buildings are, on average, intermediate in their resistance to change’ (Whitehand, 2007, ii–06). 
In urban science, Batty and Stanilov, have also illustrated the long lasting impact of the preurban street structure on urban growth (and different rates of change between land uses) (Batty and Stanilov, 2011), while in sustainability science, Kohler and Yang also record that infrastructure, including street networks, changes more slowly than the stock (Kohler and Yang, 2007).  Dijst et al. comment on ‘the very slow processes of changing physical transport, communication and utility infrastructures and distribution of land uses’ (Dijst et al., 2018, p. 190). In Reyna and Chester’s study of urban metabolism in Los Angeles, the hypothesis was put forward that different demolition rates, and thus different lifespans, could occur for the same land use (Reyna and Chester, 2015). This is confirmed within urban morphology by Whitehand’s finding that detached houses have a faster rate of change than semi-detached (owing to the greater opportunity for developers to profit from densification) (Whitehand, 2001).  
Findings in urban morphology, with regard to relative rates of change between the domestic and non-domestic stock are also now being supplemented with those from sustainability science. In urban morphology, Whitehand’s research into building cycles, identified that non-domestic building booms coincide with domestic building slumps, and that non-domestic buildings are demolished at a faster rate than domestic (Whitehand, 1994). In sustainability science, higher rates of non-domestic demolition have been recorded in Japan (Tanikawa and Hashimoto, 2014), Switzerland (Aksözen et al., 2016; 2017), Germany (Bradley and Kohler, 2007), Finland (Huukha and Lahdensivu, 2014) and China (Liu et al. 2014). This is explained by Aksözen et al. as the result of a ‘faster pace of change of use in non-domestic building and by the generally higher flexibility of domestic buildings’ (Aksözen e al., 2017, p. 269). Kohler and Hassler observe that domestic buildings generally survive three time longer than non-domestic (Hassler, 2009). In Finland, non-domestic demolitions between 2000 and 2010 were four times higher than domestic, with commercial demolitions twice as high as for industrial and public buildings (Huuhka and Lahdensivu, 2014). In Germany, non-domestic stock in Ettlingen was found to be demolished at ten times the domestic rate (Bradley and Kohler, 2007). Relative rates of change were also identified as relating to location, with, Finnish and Chinese studies finding, for example, buildings to have shorter lifespans where located in central business districts (Huuhka and Lahdensivu, 2014; Liu, 2014). In terms of age, Swiss and Finnish studies found (in the case of mature cities) that newer buildings were demolished at a faster rate than old (Huuhka and Lahdensivu, 2014; Aksözen et al., 2017), with some age cohorts, such as early post-war buildings (as discussed in Chapters 1 and 7) identified as having a higher probability of demolition than others. 
Findings however also differ, for example on whether smaller buildings might be more likely to be demolished than large, with this appearing to depend on building type (Porta and Romice, 2010; 2015; Hassler, 2009; Liu, 2014; Aksözen et al., 2017). Aksözen et al., also raise the interesting question of whether combinations of building attributes might increase or decrease the probability of building survival (Aksözen, 2017). 
5.2.3 The importance of data on plots
In urban morphology, detailed information on plots and parcels, and streets, not just buildings, is considered essential to describe urban form and its dynamic behaviour. Moudon, like Batty and Xie, talks of the ‘cells’ of a city, the smallest being the ‘individual parcel of land, together with its building or buildings and open spaces. The characteristics of the cell define the urban form’s shape and density, as well as its actual and potential use over time’ (Moudon, 1997, p.7). Kropf highlights that no clear consensus exists for the definition of plots (or lots), but that a plot is commonly considered a small piece or area of land; described by M.R.G Conzen as a parcel of land representing a land-use unit defined by boundaries on the ground, and by units of property holding (Kropf, 2018). Jeremy Whitehand sees the plot as the basic element in land division patterns (Whitehand, 2001) and Scheer as the ‘game board’ of all action: ‘Streets, rights of way and property lines will endure for centuries; even a cataclysmic event… will not alter the underlying and invisible web of property boundaries’ (Scheer, 2010, p. 47). Peter Bibby in his work on land use notes that once the land has been enclosed, parcel boundaries ‘tend to endure even when the land cover and activity changes’ (Bibby, 2009, p. 53). Frank Brown also found land parcels and property boundaries to be ‘an essential element of continuity in the landscape, tying together the building patterns of successive periods’; acting as constraints to development, and able to reveal the underlying logic of urban systems (Brown, 1985, p.82). Whitehand observes how historical land-use patterns, embedded in the tissue of streets and plots, can also serve as a constraint on more drastic change (Whitehand, 2001). Data on plot and parcels, and land ownership are therefore extremely important in understanding constraints on, and forecasting change to, building stocks. They will therefore need to be made accessible within open building attribute data platforms, alongside data on buildings. 
5.2.4 The importance of data on adaptability and typology evolution
Within urban morphology, detailed observations of change are made at the microlevel. Kropf differentiates between the two interrelated dynamic processes of ‘development’ and ‘evolution’ (Kropf, 2017, p. 37). ‘Development’ is described as relating to the life history of a building and the generic processes of foundation, incremental extension within its plot, internal transformation, and abandonment or destruction (ibid., p. 37). ‘Evolution’, on the other hand, is described as relating to the generation and mutation of building types, and the ‘reproduction, development and modification of many individual examples of the type over time’ (ibid., p. 36). Types of data required to analyse each of these processes, and methods of their capture, for incorporation in open data platforms, form the focus of the remaining section of this chapter. Data relating to the process of ‘development’ within plots is first described.
5.3 Tracking incremental development within plots
5.3.1 M.R.G. Conzen, historico-geographic methods
In 1960, a year before Jacobs’ Death and Life of Great American Cities was released, M.R.G. Conzen, published his study of the English town of Alnwick (Conzen, 1960). Many of Conzen’s interests overlapped with those of Jacobs. Indeed his method of tracking physical change within plots provides a formal description and illustration of the process of age diversity creation, of which Jacobs writes so eloquently. 
Conzen and Jacobs were both interested in the repetition and persistence of identifiable urban phenomena, and both considered that the logic of urban areas could not be understood simply through a set of aggregated statistics; instead study was required at a range of scales, including at building level. Conzen commented on the ‘crudeness’ with which the evolution of towns was studied in Britain in the mid-20th century, and how geographers ‘took account merely of the broad stages of outward growth and missed the variety of the phenomenon they cover, as well as the significant modern changes inside the street blocks…’ (ibid., 1960, p. 4). He noted the way in which focus was placed on streets and street spaces rather than on the structure of blocks and the form and uses of buildings themselves (ibid.). 
Conzen pioneered methods of visualising and recording change to the urban fabric, in 2D, at plot level. Some of the first examples were generated by early proponents of a rigorous, scientific approach to the study of the built environment (ibid.), including Walter Geisler, who in 1918 produced colour-coded maps of land use and building storeys for Danzig (Gdansk), and the Austrian geographer Hugo Hassinger,  whose 1916 map of Vienna, shown in Figure 1.9, was one of the first to use colour to show the relationship of building age to physical form (ibid.). Their work was to form the foundation of the scientific discipline of urban morphology (discussed further in the context of dynamics data in Chapter 4), and developed in Britain by M.R.G Conzen. In his early career in Germany in the 1930s, Conzen mapped building types for twelve towns (Whitehand, 2007). Here the power of colour in data visualisation was experimented with; with, number of storeys shown mapped by colour depth (ibid.) .  
 

As well as advancing work into the classification of buildings, and the use of colour, Conzen, in his study of Alnwick, demonstrated through the application of micro-visualisation techniques, how age and form are mixed, over time, to create areas that are ‘strictly unique’ (Conzen, 1960, p. 6). He revealed – through historical research and meticulous comparison of historical maps – hierarchies and cycles of change, relationships between buildings, plots, blocks and streets, and an underlying logic to the urban fabric. He sought, through the study of processes at different geographic scales and across long periods of time, to generate ‘a theoretical base yielding concepts of general application’ (ibid., p. 3); ‘By investigating a specific case which promises results of general significance and by adopting an evolutionary viewpoint, [the method] seeks to establish some basic concepts applicable to recurrent phenomena in urban morphology’ (ibid., p. 4).
Historico-geographical methods developed by Conzen, and advanced within the British School of Urban Morphology, have been seen as crucial by Jeremy Whitehand, in helping planners understand not only the composition and history of the urban fabric, but also constraints on its operation. In his 2007 paper, Whitehand stated that ‘awareness just of the existence of historical features is not enough. How they fit together is critical’ (Whitehand, 2007, ii–04). He also argued that greater integration of science and technology was needed in the study of the built environment, as well as the accommodation of diverse methods of analysis (ibid.). 
In 1974, Whitehand set up the Urban Morphology Research Group at the University of Birmingham, as the main centre for urban morphology research in Britain in the historico-geographical tradition (Pinho and Oliveira, 2009). In 1994, Whitehand and Peter Larkham founded the journal of the International Seminar of Urban Form (ISUF), Urban Morphology, to widen research and practice in fields concerned with built form (International Seminar on Urban Forum, 2020). Originally comprising around twenty geographers, historians, architects and planners, ISUF was recorded in 2020 as having over six hundred individual and institutional members representing more than fifty countries (ibid.). It therefore curates a unique repository of knowledge on the structure and dynamic behaviour of the built fabric. This knowledge base is set to become increasingly important as interest in stock dynamics grows, and as advances in AI and machine learning, and microsimulation, are made. Ensuring that open building attribute data platforms are useful to, and designed in consultation and collaboration with ISUF members, is therefore important. 

5.3.2 Conzen and the burgage cycle
In his Alnwick study, Conzen visually recorded the step-by-step process by which building plots, in urban centres, are densified over long periods of time. His research led to his theory of the ‘burgage cycle’, a variation of this general phenomenon in which plots are filled in as a result of development pressure (Whitehand, 2001, p.105). Here, by mapping incremental additions, Conzen showed how, plots in city centres, were gradually built over (where incremental development was possible) until such time as the plot was completely or almost completely filled. At this point, constraints on further adaptation imposed by property boundaries resulted in complete demolition, with the development cycle then beginning again (ibid.). 
In 2002, M.R.G Conzen’s burgage cycle theory was tested by M. P. Conzen in the US. In Figure 5.1, a 200-year plot cycle from the Alnwick study, is compared with a 200-year plot cycle for Cincinnati. 
Patterns of subdivision, amalgamation and finally clearance can be seen to be remarkably similar in both, despite their geographic distance, providing evidence for the cycle being a general phenomenon of urban densification (Conzen, 2002). For historical and current incremental development and plot densification to be analysed, data on the geometry and dimensions of plots and the ratio of building to plot, need to be accessible. Spatial data on incremental change for multiple time points are also required. 

5.3.3 Peter Larkham and 2D graphic representation of change 
In the 1990s Peter Larkham, published a very different visual method of quantifying change at plot level (Larkham,1996). 
Here, historical planning applications were assessed for a number of British high streets, spanning more than twenty-five years. From these, data were manually extracted on relative amounts of demolition, refurbishment, facade alteration, internal alteration, and new build, and on whether schemes had been implemented or not. These were then recorded on charts as illustrated in Figure 5.2. 
Larkham’s method is particularly interesting in terms of the type of data captured and the scale at which it is collected. His identification of the importance of information on whether or not planning schemes have been implemented also raises the question of whether live planning data could potentially be streamed into open data platforms, and colour-coded depending on the stage of the planning process reached. (This is further discussed in Chapter 5). The way in which data are illustrated is also of relevance to platform design in the context of the possible future inclusion of data analytics dashboards. Figure 5.2 shows how similar graphics could potentially provide users with live insights into the metabolism of a city and into relative rates and quantities of adaptation, demolition and new build occurring. 
 

5.3.4 Micromorphological methods of quantifying change in 3D (Torma) 
In Torma et al.’s longitudinal research into suburban high street development in London, construction, demolition, plot merging and plot generation are recorded in 3D for five time points between 1880 and 2013, as shown in Figure 5.3 (Torma et al. 2016). The study in part explores the morphological properties of buildings that lend themselves to adaptation. Through the use of Conzenian and Space Syntax methods,  the authors demonstrated how close spatial integration between urban components, and high accessibility (in areas such as town centres) results in higher rates of adaptation and densification over time.  Here the term ‘changeability’ is used, instead of adaptability, to describe the capacity of an urban system to undergo transition in a way that allows it to remain fit for purpose and resilient (ibid., p.5).
Owing to the labour-intensive nature of accessing and working with historical data, as noted in Chapter 2, only small sections of urban tissue were able to visualised and analysed; a key problem for historico-geographical studies in general. Three main data types were identified as necessary by the authors: demolition data, building modification data  and change of use at ground-floor level. The first two were derived from historical map comparisons and on-site surveys. Current age data were accessed from local authority records, and spatial change within plots from changes to footprints as shown on historical maps. Historical business directories and aerial and street photos were also used (Torma et al. 2016). 
The approach allowed for the number of changes, and type of change, since original construction, as well as change to plot coverage, to be tracked and measured, and for analysis to be also undertaken on changes to the accessibility of plots. Small plot divisions, with high permeability, good access, and space for incremental development were shown to enable buildings to remain relevant and
 
fit for purpose for very long periods. For this, data on street networks, plot and building area, plot perimeter, and street frontage width were also all required. 
As well as identifying data types of importance in studying ‘development within plots’, the study is also interesting in its finding, as also observed by Jacobs, that to support long-term vitality, some demolition must occur, but that the speed and scale at which this happens is critical. Width of streets was identified as an important indicator of vitality, with high-accessibility roads found to generate too much demolition and change over time, to maintain sufficient diversity of form, and what the authors describe as an ‘equilibrium’ or balance of continuity and change. Street width was therefore also noted as important to collect. Predictors of the capacity of buildings to adapt were identified as: a) small plot size b) a history of repeated use change, c) the ability to accommodate non-domestic use in domestic buildings, d) the presence of adjacent non-domestic buildings, e) the number of historical modifications on the same street segment, and f) the amount of choice, in terms of land use, within a specific distance. These, data types closely compare to those used in Porta and Romice’s work (Porta and Romice, 2015) on Plot Based Urbanism (PBU).  They are all considered necessary to be collected within open data platforms and are incorporated into Table 5.1 below. 
5.3.5 Micromorphological methods of quantifying change in 3D (Kostourou)
The last, and most recent study discussed, relating to the process of ‘development’ in stocks, was undertaken by Fani Kostourou, and quantified incremental development and densification within the suburban residential area of Cite Ouvriere, in Mulhouse, France. Here adaptation was analysed and visualised, not in terms of precise historical modifications (as in the case of Torma et al. and M.R.G Conzen), but by studying types of dynamic change occurring over a long period of time (Kostourou, 2021).
The research involved 1,253 dwellings and four domestic typologies, with change to plot analysed for 520 plots, for sixteen time points over a 165 year timespan. To understand the dynamic process, historical planning applications, historical maps, texts and images, archive photographs, and testimonials were all drawn from. Through meticulous observation of change between each time point, eight ‘dynamic mechanisms’ facilitating adaptation were able to be identified. These were defined as ‘join’, ‘extrude’, ‘extend’, ‘subdivide plot’, ‘add shed’, ‘alter roof’, ‘change entrance place’ and ‘chamfer corner plot’ (ibid.). 
Kostourou’s visualisation of these mechanisms, as abstracted forms, is shown in Figure 5.4. Her method also employed ‘Space Matrix’, a tool developed by Meta Berghauser Pont and Per Haupt in Sweden to investigate the relationship of built form to density. This uses four variables: ground coverage of plot area, built intensity of plot area, average number of storeys and open space ratio (accounting for pressure on unbuilt on land). These variables can be plotted on a 2D chart able to graphically represent the mathematical relationship between each, and leading to the automatic grouping of similar types of built form (Kostourou, 2021.; Berghauser Pont et al. 2019). Growth within individual plots was also calculated by Kostourou in terms of the capacity of the 3D unbuilt-on space to accommodate change in future, with ‘potential volume’ afforded by building regulations compared to actual volume. Through this process Kostourou was able to show the impact of individual ‘dynamic mechanisms’ on the intensification of open space consumption, and the cumulative impact on the density and compactness of the area as a whole (Kostourou, 2021). Owing to the study’s 165 year timespan, insights were also able to be gained into the long-term effect of specific policies and planning constraints on the way buildings changed in plots, and typologies muted (Kostouoru and Psarra, 2017). 
Kostourou’s unique visualisations illustrate with unprecedented clarity the way in which small-scale updates to domestic buildings are able to occur on an as-needed, when-affordable basis, provided there is sufficient space and the right to extend. These also show how plots can accommodate change and remain fit for purpose (as M.R.G Conzen had also shown) for very long periods of

socio-economic and technological change. Her ‘dynamic mechanisms’ are also important in illustrating how areas of homogenous age can increase their age diversity, and transform themselves from a ‘top-down, all-at-once, monotonous plan to a bottom-up, piecemeal, and formally diverse scheme’, provided the above conditions are in place, and that sufficient time is made available for this process to occur (Kostourou, 2019, p.91). 
Data on building adaptability in plots therefore also need to be collected within open data platforms to support resilience and lifespan/mortality analysis. This includes information on the type of ‘dynamic mechanism’ operating in plots and, ideally, their date of construction. These mechanisms are also relevant to microsimulation models discussed in Chapter 3, to rule-based ‘procedural’ typology models discussed below, and to the visualisation of diversity within ‘static’ tissue though their colour coding.



5.3.6 Summary of data requirements for quantifying incremental adaptation within plots 
Based on this small selection of studies, an additional list of data types to those identified in Table 2.2 (Chapter 2) is developed to inform platform prototype design as shown in Table 5.2. The table also groups data types into a small number of main categories to begin to try to structure information on the stock in a clear and logical way. For example data on plots is included within a main category named ‘Plot & Street’ and height and storey data under ‘Size’. ‘Dynamic mechanisms’ are placed under ‘Dynamics’, also considered suitable for data on historical construction and demolitions required for lifespan calculations. ‘Age’, ‘Land use’ and building ‘Type’, are seen as sufficiently important to warrant their own categories. (Subcategories to be collected within ‘Type’ are tabulated at this chapter’s end). Whether the data type is likely to be included with Stage 1 of platform development (i.e. within the scope of the thesis), or Stage 2 (beyond the thesis period), is also recorded. Building attribute data considered easier to generate or access are prioritised in the first stage, with plot and adaptation data, for example, assigned to the second.
Table 5.2  Grouping of attribute data required for analysis of adaptive change
Large-scale data types required to analyse incremental adaptation	Possible open data category title	Are data on 2D or 3D geometry required?	Open data platform development stage
Footprint	Location	Yes, 2D	1
Plot shape	Streetscape	Yes, 2D	1
Current street centreline and width	Streetscape	Yes, 2D, requires current geometry	1
Plot area	Streetscape	No	1
Street block type	Streetscape 	No	1
Number of dwellings within plot	Streetscape	No	1
Number of access points from building to street (‘permeability’)	Streetscape	No	2
Building street frontage width	Streetscape	No	2
Densification measures i.e. ground space index etc. (possibly)	Streetscape or Sustainability 	No	2
Height and storeys (required to calculate floorspace)	Size	No	1
Current demolitions	Planning	No	1
Typology (e.g. dwelling)	Type	No	1
Land use 	Land use	No	1
Presence of active/animated street front/ground floor	Land use	No	1
2D modifications over time/historical footprints 	Dynamics	Yes, 2D, requires longitudinal geometries data	2
3D modifications over time	Dynamics	Yes, 3D requires longitudinal geometries built from images and building history	2
Building Age	Age	No	1
Number of historical demolitions 	Dynamics	No	1 or 2
Type of modifications 	Dynamics	No	2
Dynamic mechanisms	Dynamics or Sustainability	Yes 3D	2
Number of historical land use changes over time	Dynamics	No	2
Ownership	Unsure, with plot? 	No	2
5.4 Building typologies and dynamic classifications

5.4.1 Introductory remarks
In this second section of the chapter, the importance of collecting data on typologies, and their mutation over time, is discussed and illustrated by a diverse selection of urban morphology studies.
Kropf describes how the process of evolution of types of element within the built fabric generates complex urban systems (Kropf, 2017). Scheer defines building types – known as typologies when systematically classified – as components having common formal characteristics, within which a wide range of variations may occur (Scheer, 2010). Moudon explains how similar basic typologies can be identified across cities and countries; ‘basic elements of urban form are the same and formative and transformative processes share the same basis’ (Moudon, 1997, p. 9). Steadman makes a clear distinction between ‘activity types’, which describe land uses in buildings, and ‘the geometrical forms in which activities can occur’, which he describes as ‘built form types’ (Steadman, 2014, p.1). These are viewed as ‘historical entities, made up of institutions-in-buildings that are reproduced though copying, with variations’, and which ‘may appear at some date, grow in numbers over time, persist, or else decline and disappear’ (Steadman, 2014, p.3). 
In urban morphology, the description of typologies and the study of their mutation has largely been undertaken as part of the ‘typo-morphological’ tradition led by the Italian school of urban morphology. This developed in the 1950s out of the work of Saverio Muratori, whose theories on typologies were largely informed by his work, after the Second World War, coordinating the renovation of Italian historic cities and towns (Cataldi et al., 2002). Muratori felt, at the time, that Italian planners and architects had failed to see the city as an organism (for which an understanding of scale and of the evolution of form was vital) and that because of this the ‘complexity and originality’ of Italian architecture was in danger of becoming lost (ibid., p.4). He set in motion a bottom-up approach to planning, described by Shuyi Xie as ‘redevelopment by tradition’ through ‘a slow and organic piece-by-piece development process’ (Xie, 2019, p.1). 
In the late 1970s, Gianfranco Caniggia and Gian Luigi Maffei built on Muratori’s work in their book Interpreting Basic Buildings, in which they explored ‘the dialectic relationship between supporting types and fabrics and the changes that occur at the same time in different places… and the same place at different times’ (Caniggia and Maffei, 2001, p.9). Here, basic building forms are first identified from the study of characteristics of the locality (ibid.). Typologies are then abstracted in 2D, or parameterised, with dimensions removed. Through a step-by-step ‘procedural’ process, driven by what is described as a generative code, derived types are generated, from the base type, through a process of ‘diachronic mutations’. This, as shown in Figure 5.6, mainly involves the repetition of elements horizontally and vertically, with mutations also compared across cities. Through this step-by-step process, complex derived types are created in a way considered to lead, in terms of a block or locality, to a coherent whole (ibid.). An illustration of the practical application of this approach, to support area conservation/reuse/ lifespan extension, is provided by Xie’s 2019 study of Schio (Xie, 2019).  


5.4.2 Dynamic urban tissue types
In 2010, Brenda Case Scheer, in her book The Evolution of Urban Form called for a more sophisticated understanding, in architecture and planning, of the way in which types of urban components originate, evolve and transform, to support the development of more sustainable urban design strategies (Scheer, 2010). Whereas Caniggia and Maffei focused on the stages of mutation of specific typologies, Scheer divided the urban tissue as a whole into just three ‘dynamic tissue’ types. The purpose of this dynamic classification was to show how specific configurations of plots, buildings and streets in cities behaved, and were likely to behave over time (ibid.). 
Like Batty, Scheer described the way in which most urban designs are based on a ‘static understanding’ of the built environment which she saw as wholly inadequate to support sustainable strategies that need to take account of structural patterns of change (ibid, 2010, p. 2). Like Alexander and Steadman, her particular interest lay in identifying and defining underlying constraints on the development of urban form in order to allow designers and planners to optimise design quality and maximise efficiency. 
Scheer divided the built fabric into three dynamic tissue types which she called ‘elastic’ tissue, ‘static’ tissue and ‘campus’ tissue (Scheer, 2010). Each is described below. 

5.4.2.1 ‘Elastic’ tissue
‘Elastic’ tissue is defined by Scheer as a ‘fundamentally disordered’ tissue that commonly forms along arterial routes. Within this tissue type, commercial, and particularly retail buildings are closely packed, with plot shapes and building typologies of diverse form, size, age and orientation (ibid, 2010, p.53). Her description compares closely to Stanilov’s definition of ‘strip’ development in the US, where high concentrations of non-domestic buildings cluster owing to the ease of access to them along these high-access route (Stanilov, 2002). Scheer describes ‘elastic’ tissue has having no clear pattern since it is ‘created directly by subdivision of individual farm fields or aggregation of small pre-urban houses, without the establishment of a road network’ (Scheer, 2010, p.53). It is ranked as the least stable of the three dynamic tissue types, with buildings described as varying significantly in age due to rapid turnover and obsolescence. However demolition cycles, cited by Scheer as being as short as 20 years in the US, can also, as shown by M.R.G. Conzen, M.P. Conzen and Torma et al., be much longer along this type of commercial route. Stanilov, like Torma et al., observes higher rates of change are likely to occur on wider routes, and views commercial land uses as ‘the leading form-generating element in the evolution of metropolitan form’ (Stanilov, 2002, p. 193). 

5.4.2.2 ‘Static’ tissue
‘Static’ tissue, in contrast, is defined by Scheer as a homogenous tissue relating primarily to residential stock found in suburban locations, and is composed of small plots often of uniform size (Scheer, 2010). Streets in ‘static’ tissue, have a high connectivity to buildings, but a lower rate of footfall than along commercial, ‘elastic’ routes (ibid.). Masucci et al. have shown how in London, smaller ‘space filling’ residential road networks, with which this tissue type is associated, will locate themselves in the gaps between, and created by these ‘elastic’ tissue routes (Masucci et al., 2013). This is further discussed in the context of London in Chapter 7. 
‘Static’ tissue (seen represented in Kostourou’s study) is characterised by small single-family houses. Plots and streets are ‘planned together, surveyed at about the same time, and originally built on within a period of 10 to 20 years’ (Scheer, 2010, p.51). Scheer, like Kostourou, identifies this type of tissue as highly adaptable owing to the capacity of buildings to extend within plots, at low cost, ‘the simplest buildings, divided into increments of small ownership…have nearly infinite adaptability due to their building configuration, and it does not take enormous capital to alter them’ (Scheer, 2010, p.86).
Scheer argues that the capacity of ‘static’ tissue for adaptation, the regular spacing, repetition, and small size of plots, and the fact that development in plots is often controlled by individual owners creates ‘the most stable urban form that exists’ (ibid., p.51) and a ‘persistent element of urban form’ (ibid., p.51). She also argues that the consistency and conformity of the tissue acts as a brake on change, inhibiting radical, large-scale change and discouraging subdivision and churn (and that though domestic land functions may convert and combine, they will not become obsolete, as may occur with non-domestic uses), ‘redevelopment that is inconsistent with the existing fabric is discouraged because it is less marketable and has a chilling effect on nearby properties’ (Scheer, p. 51).  
The use of the term ‘static’ refers to this inertia, though it belies the scale of adaptation and plotsprawl that may be occurring in this tissue type, as illustrated, in Chapter 7, in the context of London.

5.4.2.3 ‘Campus’ tissue
Scheer’s third dynamic tissue type is ‘campus’ tissue’. This comprises large land parcels containing isolated buildings and internal roads, disconnected from the street network ‘except at limited entrances’ (Scheer, 2010, p.52). Additional characteristics are that parcels are not subdivided when new buildings are added or changed, and are normally under the control of a single individual or body (ibid.). Land use may be domestic or non-domestic. ‘Campus’ tissue is typical of large government-controlled sites such as prisons, offices and housing estates; large private developments such as housing estates, shopping estates and business parks; independently run, public facing institutions such as museums, law courts and universities; and core infrastructure uses, such as airports and public transport buildings and utilities, where a complex public/private ownership/delivery structure may exist. 
In Stanilov and Batty’s London study, residential, commercial and industrial sites are described as subject to incremental, organic growth, (in line with Scheer’s ’elastic’ and ‘static’ classifications above), while large hospitals, prisons and airports, typical of ‘campus’ tissue, are described as controlled by centralised decisions and as appearing ‘instantaneously in the landscape and change little over time’ (Stanilov and Batty, 2011, p. 261). Here demolition may be sudden and transformative, causing radical change to an urban area far more quickly than in ‘static’ or ‘elastic’ tissue. Bibby describes decision-making in relation to these types of land use as ‘autonomous’ (Bibby, 1997, p.98). In contrast, where ‘campus’ tissue, is controlled by independent institutions such as museums, law courts, and universities, these follow a ‘general pattern of quasi-organic development that occurs widely on major institutional sites’, and are represented by several morphological periods (Whitehand, 1994, p. 12). The impact of land use and ownership on the scale and speed of development within ‘campus’ tissue parcels, is further discussed in the context of London in Chapter 7.
Scheer observes how in the centre of cities ‘campus’ tissue is less common and parcels smaller (Scheer, 2010, p.84). Simon Jenkins has described the way in which large detached buildings in large plots in central London have, historically, been vulnerable to transformative change (Jenkins, 1975), as pressure to demolish will be higher where higher land values can be realised by subdivision into smaller plots. Scheer, like Jacobs, comments on how merging plots to create large parcels can reduce their resilience and effectiveness of operation, ‘tearing apart of the existing fabric to create a large project, the owner may actually harm the ability of the city to heal itself incrementally through small organic changes. The large parcel may become a long-term problem, since it now requires a powerful or very resourceful entity to adapt it to a new life when it comes to do so’ (Scheer, 2010, p.59–60). She warns that ‘Huge change is risky. Given the choice it might always be better to subdivide rather than to aggregate.’ (ibid., p.87).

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
