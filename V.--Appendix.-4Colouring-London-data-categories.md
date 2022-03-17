This section provides details of data categories, subcategories, weblinks to interactive maps, web information pages, Github links - and discussions on category development, and reasons for data collection.
	
## **1. BUILDING LOCATION DATA** 

The basic building blocks for CCRP platforms that collect, collate, clearly visualise and disseminte building level spatial data on buildings stocks are comprehensive building footprint geometries and location data (e.g. address data and building coordinates). These are also essential for any detailed spatial analysis and spatial modelling of the building stock. In the UK, footprints for the entire country are contained within the OS MasterMap Topography Layer product (OSMM), overseen by The Department for Business, Energy and Industrial Strategy (BEIS) and managed by Ordnance Survey, the UK’s national mapping agency (Ordnance Survey, 2021a). These provide information on spatial location, building geometry, area, perimeter, and number and size and shape of walls, and can act as mini filing cabinets, within Geographic Information Systems (GIS), within which attribute data can be visualised and stored. Building footprints also support inference of other characteristics, such as age, height and 3D form (as discussed in Chapters 4, 5 and 7). Extrusions from footprints can also be used to generate simple 3D models. 

OSMM provides 100% footprint coverage in for Britain, geometric precision, systematic updating, and the tracking of footprint lifecycles (Ordnance Survey, 2021b). OSMM footprints will be therefore most one of the most important ingredients in any open data platform on the stock, Without these spatial data on buildings, current and historical, cannot be collated, captured, visualised or released, nor can spatial patterns relating to composition and change be clearly understood (with point data in visualisations being of much more limited use).Though OpenStreetMap footprints are available for UK cities these cannot currently compare with the accuracy, coverage or systematic updating of OSMM. The more accurate and comprehensive the footprint data,  the more accurate the analysis and modelling has he potential to be. 

Microsoft/Bing’s current application of artificial intelligence to satellite imagery, generating open footprints including for the US, Canada, Uganda and Australia now being integrated by OSM, alongside open street-network and international national mapping agency data (where available), and other types of open, crowdsourced, geoinformation (Microsoft, 2019; 2020). The OSM/Microsoft partnership is important in that it means that footprints, which are the basic building block for open data platforms, are likely to become increasingly available at global scale. OSM therefore forms an extremely important repository of building footprint data which forms the basic building block for reproduction of CCRP open code by other cities and countries. OSM building IDs are therefore included as part of Colouring London location data, and maximise platform/data interoperability.

This research looks, in the first instance, to access OSMM footprints from OS, as the basic building block of the open platform prototype, and to visualise, and through doing this, to show how prototypes can be built that can make multiple types of building attribute data for UK cities, easily accessible for the first time. This will require significant to work to overcome existing restrictions. 

Colouring London 'Info' page description providing background to capture for readers:
__'For Colouring London to be able to map the data you donate, and for you to be able see your building or buildings colour, we use up-to-date information on the location, and 'footprint' or ground plan outline of every building in London. Footprints act as mini filing cabinets, storing, locating and visualising contributed data. Since 2016 permission has been given by Ordnance Survey, the Uk's national mapping agency, to use OSMasterMap footprints (OSMM) for London for this specific purpose. A separate agreement has also had to be set up with The Greater London Authority to allow Colourng Londonto use its OSMM data via the GLA's licence. 

Colouring London is a product of the open data movement, driven in large part driven by the pioneering work of organisations such as Wikipedia, OpenStreetMap and The Open Data Institute. As a result also of sustained pressure on the UK government to release location data and footprint geometries data, from many sectors over many years, in 2017 the UK Treasury announced that, owing to the potential significance of OS MasterMap to the UK economy, its premium product, OSMM would begin to be opened up for public use. In 2019 The Geospatial Commission, was also set to increase use of geospatial data. Further information this can be found here https://www.ordnancesurvey.co.uk/business-government/public-sector-geospatial-agreement https://www.geoplace.co.uk/new-freedoms-to-share-uprns-and-usrns. Though we visualise spatial data, and offer downloads, and since 2020 have been permitted (using UPRNs) provide centroid coordinates, current OS copyright restrictions mean that, we still cannot release footprint geometries derived from OSMM.

The CCRP's collaboration with Ordnance Survey has allowed us to demonstrate how and why the open release of comprehensive, updated national mapping agency data at building level is now essential to meet urban sustainability and resilience goals, and  to show how the release of national mapping data has the capacity to unlock vast repositories of currently untapped knowledge about the city's buildings, held by the public and by diverse sectors and organisations, and able to be used, and willing to be donated, for the common good.'. _  


​

Out data is also being linked to Open Street Map  to  OSM building ID's and lat/long data. The greater the number of location categories filled on our map, including building address, lat/long, OSMM UPRN and TOID, and OSM subcategories,  the darker the buildings  become to you allow you to see easily where more data are required. 

**Address**   - Building Name
              - Building Number
              - Street Name 
              - Town
              - Postcode
- Ordnance Survey TOID (UK national mapping agency Topographic Identifier/ building polygon ID)
- Unique property reference number (UPRN) (unique UK government property ref)
- OpenStreetmap ID
- Latitude (Polygon centroid)
- Longitude (Polygon centroid)

https://colouringlondon.org/view/location
https://github.com/colouring-london/colouring-london/issues/565
https://www.pages.colouring.london/location	

Examples of location data uses:
* Address data and UPRNs allows captured data to be linked with other socio-economic & environmental information
* Building numbers are also particularly important in crowdsourcing to help users colour-in information for the correct building
* Building footprint polygons provide:
•	Spatial ‘filing cabinets’ allowing geolocated data to be captured, collated and visualised 
•	Clearer and more dramatic colour visualisations than possible with point data 
•	Ground floor outline plan data
•	Ground floor area data
•	Footprint geometry data
•	Building perimeter data
•	Total floorspace area data (when combined with data for other floors)calculation
•	Baseline data to track footprint change over time
•	Baseline data to assess capacity of buildings to adapt within plots
•	Baseline data to measure accessibility from street 
•	Building adjacency and streetblock structure information (when combined with streetblock data)
•	A rough metric for counting buildings (In OSMM multiple polygons may be attached to a single address for a lage estate/building)
•	Data to infer internal layout (with age data)
•	Data to infer number of storeys (with age and height data) 
•	Data to infer total floorspace (with age and storeys data)
•	Data to infer dynamic tissue type (with land use and adjacency data)


## **2. CURRENT USE**
* **Current Use** (Group (e.g. dwelling) including mixed use - sub-group (e.g. flat) to be added in time)
* **Current Use** (Order (e.g. residential) autogenerated from group)

https://colouringlondon.org/view/use	
https://github.com/colouring-london/colouring-london/issues/606
https://www.pages.colouring.london/use 

Examples of information provided by current building use data:
•	Describes current activities in a building 
•	Allows land use diversity to be analysed and predicted in relation to vitality (see Jane Jacobs)
•	Helps to infer long-term dynamic behaviour 
•	Allows propensity for specific land uses to mix and convert to be analysed
•	Allows propensity for specific land uses to mix and convert in specific locations to be analysed


## **3. TYPE**
- Base type classification
- Local typology/architectural style
- Original building use
- Roof type
- Adjacency/configuration
- Local typology mutations
3D procedural model classifications
Dynamic tissue classification  Original Building Use (NLUD description)
- Date of Change 
- Adjacency	


https://colouringlondon.org/view/type
https://github.com/colouring-london/colouring-london/issues/610
https://www.pages.colouring.london/buildingtypology

•	Defines abstract 3D geometry 
•	Infers constraints to performance/operation 
•	Infers constraints to dynamic behaviour
•	Defines detailed 3D form
•	Infers age (with footprint)
•	Infers construction system and materials (with age and footprint)
•	Infers size (with footprint)
•	Infers local 3D typology (with age, storeys and footprint)
•	Defines specific 3D roof shape
•	Infers capacity for adaptation upwards
•	Provides information on capacity for solar panels 
•	Defines ‘parasite’ form, and number and types of 3D accretions to base form
•	Defines dynamic mechanisms
•	Infers adaptability
•	Defines whether detached, semi-detached or terraced etc.
•	Infers dynamic tissue type
•	Infers footprint (with age and height)
•	Infers vase/local 3D form (with footprint and age)
•	Provides classification linked to future open 3D procedural typology database


## **4. AGE**
- Year Built
- Latest Possible Start Date
- Earliest Start Date
- Facade Year
- Source of Info
- Source Details

https://colouringlondon.org/view/age
https://github.com/colouring-london/colouring-london/issues/607
https://www.pages.colouring.london/age

## **5. SIZE**
- Storeys (Core; Attic; Basement)
- Height (to Apex; to Eaves)
- Floor Area (Ground Floor; Total)
- Frontage Width
- Plot Area
- FAR Ratio
- Adjacency
- Roof Shape 
- Number of Bedrooms
	
https://colouringlondon.org/view/size
https://github.com/colouring-london/colouring-london/issues/584
https://www.pages.colouring.london/shapeandsize

## **6. CONSTRUCTION** 
- Core Material
- Secondary Material
- Main Roof Covering
- Construction System	

https://colouringlondon.org/view/construction
https://github.com/colouring-london/colouring-london/issues/605
https://www.pages.colouring.london/construction

## **7. STREETSCAPE**
- Pavement Width (Average)
- Street Width (Average)
- Gardens
- Proximity to Green Spaces and Trees
- Modal Building Height
- Block Permeability

https://colouringlondon.org/view/streetscape	
https://github.com/colouring-london/colouring-london/issues/609
https://www.pages.colouring.london/greenery

## **8. TEAM**
Where applicable:
- Builder/Developer - Client/Developer
- Landowner
- Architect/Design - 
- Builder (Not Developer)
- Engineer
- Surveyor
- Other Relevant Contractors
- Awards	

https://colouringlondon.org/view/team
https://github.com/colouring-london/colouring-london/issues/406
https://www.pages.colouring.london/team

## **9. PLANNING**
- Planning Portal Link
- Planning Application Status
- Demolition Proposals If Any
- Conservation Area Status
- Listed Building Status/Grade
- World Heritage Site Status
- Heritage at Risk Status
- Historic Environment Record Link
- Architectural Priority Area
- Local List Link

https://colouringlondon.org/view/planning	
https://github.com/colouring-london/colouring-london/issues/538
https://www.pages.colouring.london/planning

## **10. SUSTAINABILITY** 
- BREAM Rating
- DEC Rating
- EPC Rating
- Green Walls/Solar Panels
- Last Significant Retrofit Date
- Expected Typology Lifespan
- Repairability Rating	

https://colouringlondon.org/view/sustainability
https://github.com/colouring-london/colouring-london/issues/435
https://www.pages.colouring.london/sustainability

## **11. DYNAMICS**
- Pairs of Dates for Years of Construction and Demolition of All Buildings Ever Built on Site
- Lifespans Derived from Pairs
- Original Use for All Pairs
- Text and Image Links	

https://colouringlondon.org/view/dynamics
https://github.com/colouring-london/colouring-london/issues/545
https://colouringlondon.org/view/dynamics

## **12. COMMUNITY** 
- Do You Think This Building Contributes to Local Area/City?
- Do You Think This Type of Building Is Generally Worth Keeping?
- Is/Has This Building Been Used For Community Activities?
- Is the Building Publicly Owned?

https://colouringlondon.org/view/community	
https://github.com/colouring-london/colouring-london/issues/602
https://colouringlondon.org/view/community

Centroid 
coordinates	•	
	Address data	•	Allows attribute data to be linked to specific address
	Building footprint geometry (OSMM)	Provides:
•	Ground floor outline plan
•	Ground floor area 
•	Footprint geometry
•	Building perimeter
•	Component for total floorspace area calculation
•	Baseline data to track footprint change
•	Baseline data to assess capacity of buildings to adapt within plots
•	Baseline data to measure accessibility from street 
•	Building adjacency and streetblock structure (with adjacent footprints)
•	Unit allowing buildings to be counted 
Can be used to infer:
•	Internal layout (with age)
•	Storeys (with age and height) 
•	Total floorspace (with age and storeys)
•	Dynamic tissue type (with land use and 
adjacency data)
Is also important:
•	As a mini ‘filing cabinet’ allowing data to be collated
•	To allow data to be clearly visualised 
•	As a potential tool to enable data to be crowdsourced 
Land use	Land use general 	•	Describes current activities in a building 
•	Allows land use diversity to be analysed and predicted in relation to vitality (see Jacobs)
•	Helps to infer dynamic behaviour 
	Mixes of 
land use	•	Allows propensity for specific land uses to mix and convert to be analysed
•	Allows propensity for specific land uses to mix and convert in specific locations to be analysed
•	Infers dynamic behaviour (see Chapter 7)
Typology and 3D form	Base 3D form classification	•	Defines abstract 3D geometry 
•	Defines constraints to performance/operation 
•	Defines constraints to dynamic behaviour
	Local
architectural classification (e.g. Victorian terraced house)	•	Defines detailed 3D form
•	Can be used to Infer age
•	Can be used to Infer construction system and materials
•	Can be used to Infer size (with footprint)
	Original use	•	Can be used to Infer local 3D typology (with age, storeys and footprint)
	Roof type	•	Defines specific 3D roof shape
•	Infers capacity for adaptation upwards
•	Provides information on capacity for solar panels 
	Local typology adaptations/
additions 	•	Defines ‘parasite’ form, and number and types of 3D accretions to base form
•	Defines dynamic mechanisms
•	Infers adaptability
	Adjacency	•	Defines whether detached, semi-detached or terraced etc.
•	Infers dynamic tissue type
•	Infers footprint (with age and height)
•	Infers vase/local 3D form (with footprint and age)
	3D Procedural model classification 	•	Provides classification linked to future open 3D procedural typology database
Age	Date of construction of main structure	•	Provides baseline data from which lifespans can be calculated
•	Provides start-of-life data for extant stock
Can be used to infer:
•	Typology/3D form (with footprint & land use) 
•	Land use (with footprint)
•	Height (with footprint and typology)
•	Materials and construction system (with local typology)
•	Internal layout (with footprint and local typology)
•	Roof type (with local typology)
•	Plan complexity (with local typology)
•	External detailing (with typology)
•	Internal detailing (with typology) 
•	Required to analyse age diversity of areas
•	Dynamic classification (with land use and adjacency)
•	Designation/protection level 
•	Building standards to which building built
	Façade age	•	Required as core building may have been hollowed out
	Extension/s age/s	Infers
•	Diversity of age in plots infers resilience and adaptability
•	Construction and energy performance and building standards
Size 	Ground floor area	•	Provides data to calculate land use coverage
•	Supports floorspace calculation
	Total floor area 
(and per floor)	•	Required to calculate space and material volumes
•	Required for calculations relating to energy and waste flows
•	Required for quantification of domestic and non-domestic floorspace available in cities for specific activities in relation to amount needed
•	Required for valuation (with age, typology, land use, storeys)
•	Can be used to infer height (with storeys) 
	Ground floor area and perimeter 
	•	Provides data for accessibility and adaptability analysis
	Building and storey heights	•	Required to calculate volume 
•	Infer typology (with footprint and age)
	Number of storeys	•	Provides approximation of floorspace (with ground floor area)
	Frontage width	•	Required for accessibility and adaptability analysis
•	Can be used to infer height (with local typology/age)
	Opening dimensions	•	Provides data for heat loss analysis 
•	Increases accuracy of material volume calculations
Construction systems and materials 	Construction system type and materials	•	Provides information method of construction
•	Required in material waste flow calculation
Can be used to infer:
•	Age
•	Building longevity 
•	Complexity of repair
•	Capacity for adaptation
•	Potential health related issues
Plot and Street

	Plot geometry defined by physical boundary	•	Provides data for density/adaptability analysis
•	Provides data to measure accessibility from 
street 
•	Infer dynamic tissue type
	Land ownership parcels	•	Required to assess adaptability 
•	Can be used to quickly geolocate ‘campus’ tissue  
•	Acts as a proxy for plot geometry
	Land ownership	•	Provides information on constraints on 
adaptability 
•	Infers potential resilience to demolition
	Street network geometry	•	Required for procedural typology generation
•	Required to measure accessibility from street
•	Required to measure capacity for adaptability/densification/resilience
•	Infers land use
•	Infers dynamic tissue type
	Street network width 	•	As above
Planning and Designation data	Designation/
Protection status	•	Can be used to infer resilience to demolition/longevity
•	Can be used to infer age (with footprint)
•	Recognises value to city life
	Demolitions	•	Updates age data
•	Provides end-of-life data
•	Provides data for lifespan/metabolism rates 
•	Provides data for calculating survival rates 
•	Can be used to infer typology vulnerability
•	Can be used to infer geolocation of new build in capacitated systems
	New build insertions	•	Provide information on additions to the stock as a system 
•	Also provides age of new insertions
Sustainability	Energy rating	•	Provides information of energy performance r
	Retrofit status	•	Provides information on retrofit undertaken
•	Can be used to infer retrofit still required
	Repairability rating	•	Can be used to indicate repairability of the buildings based on typology and construction type
	Adaptability rating	•	Adaptability based on capacity to adapt within plot
Dynamics (non-spatial data)
	Number and date of all historical construction and demolition pairs on site	
•	Provides comprehensive lifespan data 
	Historical land use change 	•	Provides comprehensive land use change data
	Dynamic tissue type 	•	Infers 3D form
•	Infers rates and rhythms of turnover 
	Longitudinal historical footprint data link (layered raster maps) 	•	Provides visual data on 2D adaptation/mutations 
•	Provides data on historical densification patterns and adaptability
•	Provides data on changes to floorspace availability over time 
•	Can infer historical land use
•	Can infer historical typology and form
•	Geolocates all buildings in original age cohort
•	Geolocates surviving cohort examplesSupports lifespan analysis/can be used to infer start and end of life
	Longitudinal historical footprint data link 
(vectorised) 	As above


