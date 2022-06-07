## Live streaming: Colouring London Planning Visualisation (CLPV) Tool: Live Streaming and Visualisation of Planning Application Data

### Design brief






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
