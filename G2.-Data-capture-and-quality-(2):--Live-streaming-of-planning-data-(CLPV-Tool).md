## Live Streaming and Visualisation: Planning Application Data

Case study project/proof of concept: 'Colouring London Planning Visualisation (CLPV) Tool: Live Streaming and Visualisation of Planning
Application Data' 

* The CLPV Tool project has been awarded by Loughborough University’s Enterprise Projects Group (EPG) with funding by the Engineering and Physical Sciences Research Council (EPSRC) Impact Acceleration Account (IAA).

### Purpose of Colouring London Planning Visualisation (CLPV) Tool
* To provide open code for a Colouring Cities feature that increases accessibility to open planning data- demoed for London using data released by the GLA
* To enable communities, developers, local authorities, and others to gain instant accessto visual info onthe location and status of planning applications, as well as weblinks to application details
* To collect information, on the location/rate and type of new build and demolitions occurring o provide live data on urban metabolism and on energy and waste flows
* To provide greater transparency on what is being approved/rejected and why? to understand how this links to sustainable planning policies, and what types of finite resource are being lost
* To identify where appeals are occurring e.g. locations of conflict between communities and/or local authorities, and developers, to widen debate.
* To provide live open data on housing completions

### First stage design brief for UK test case
* Work out live applications (greater London Authority planning up to location 
Issues arising: - No open address data, to UPRN? centroid building footprint? could be multiple building footprint on site.  INSPIRE polygon? point on UPRN centroid plus coloured land parcel?
* Create system that enables colour to change as planning status changes as follows
* **Click if you think a planning application is _likely_ to be submitted here**? (PINK); 'Create date of entry' box; Create verification button; Create auto colour fade to duller tone after 3 months; create pop up text saying 'colour needs to refreshed after 3 months'; add to both COMMUNITY section and PLANNING section; create pop-up text to say 'click PLANNING category for visualisation of live planning applications' 
* Has a **planning application has been submitted**? (Turn parcel/footprint YELLOW) Live stream from GLA planning hub but also have manual verification. Should we have a manual option back up if live stream doesn't work?
* If **listed building or conservation area application** add colour highlight (check how easy  to extract from GLA appplications)
*  Will most of the building be **demolished?** Yes/no. Probably has to be crowdsourced (need to check) no colour but add verification button (not visualised)
* is the **application approved**? If Yes GREEN. If No/ Rejected - RED. Live stream from GLA planning hub but also have manual verification
* Has approved work begun? If Yes- change to Green, If No - leave orange
* Add date (not visualised)
* Is there in **appeal**? Add RED OUTLINE to GREEN approval. Appeals important as likely to show significant community concern
* If **multiple appeals**- thicken or change  outline with each appeal-multiple appeals show v serious community concern.
* Is the new work **completed** and the building in use, Change to TURQUOISE (colour shows for say 6 months only and then changes to a dulled colouring so we can see historical applications from a specific date?)


**Key Questions arising**

* What should we be visualising- parcel. footprint - need to avoid points as hard to see.
* How long should approved applications be visualised for?
* How is historical data stored?
* Is streamed data comprehensive/adequate? 
* Signpost limitations of live streaming for users
* Test whether data can be streamed using code from another regional authority

See ![image](https://user-images.githubusercontent.com/42236514/168865617-cab27862-dfbb-49fb-b7fe-6448da21f679.png) Link no longer works was for  London Borough of Hackney. Find My Nearest (Map). Web. Accessed March 21, 2021. https://hackney.gov.uk/find-my-nearest-map. 


### Launching planning application data streaming service in another location

To launch this service in another city following are necessary
- update Colouring Cities platform to version including livestreaming this data (note: this is not available for now and is being implemented)
- planning permission data must be made available to public
- data must be available in a machine readable form (for example, scanned documents works require enormous, massive effort to process)
- it is necessary to write a custom downloader code
- if permission lifecycle is distinct from already implemented then special support would need to be implemented

### Data source in London

It is provided by [The Planning London Datahub](https://www.london.gov.uk/what-we-do/planning/digital-planning/planning-london-datahub)

### Impact of data quality on design decisions

Data is available only for part of the London. Only in some boroughs data is available at all.

Listed application include detailed information split into separate fields. For visualisation location and geometry of affected area is especially crucial. Unfortunately, property with geometry representing an affected area is always empty. This makes representation of data much more problematic. 

Data includes also centroid location data, unfortunately in several cases this data was clearly wrong, with location set in an Atlantic Ocean far away from London.

For example extract from one of entries presented below exhibits both missing polygon and invalid location: 

```
          "uprn": "000128045097",
          "centroid": {
            "lon": -7.55716,
            "lat": 49.766807
          },
          "polygon": null,
          "id": "Kingston-20_02589_FUL",
          "description": "Application for Variation of Condition 2 (Approved Plans) of Planning Permission ref: 16/13202/FUL (Erection of a terrace of 4 dwellings with associated car parking and landscaping on the main part of the site; and the erection of a replacement and enlarged office building following demolition of existing buildings) dated 23/01/2017. Amendments sought are to change floor to floor heights\r\r\r",
```

Data includes also UPRN identifiers which implicitly locate places. In many cases it may allow to locate objects without valid centroid data and without provided polygon geometry.

As result, data should be augmented by implied location implied by UPRN - at least where centroid data is clearly invalid.

But some entries contains no valid UPRN

```
          "centroid": {
            "lon": -7.55716,
            "lat": 49.766807
          },
          "id": "Tower_Hamlets-PA_22_00889_NC",
          "uprn": null,
```

Provider of data was asked about missing data.
