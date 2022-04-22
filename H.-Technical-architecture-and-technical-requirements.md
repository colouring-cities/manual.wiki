Editors: Tom Russell and Ed Chalstrey PH. Editing in progress.

This section describes technical set up and open licences and is written for both technical and non-technical users. 

## Key links
* [Documentation on setting up a development environment](https://github.com/colouring-cities/colouring-london/blob/master/docs/setup-dev-environment.md)
* [Colouring London code repository](https://github.com/colouring-london/colouring-london/)
* [Colouring Cities GitHub organisation](https://github.com/colouring-cities)

## Technical summary 

![tom2](https://user-images.githubusercontent.com/42236514/161728942-4e8640af-2ca1-4b7d-aab7-4a4b4278fe75.JPG)

The main language used is TypeScript, with Python scripts for some data preparation.

## **CCRP demonstration platform set up requirements, stages and typical time frame**
....

## **Engineering skills required for platform set up and management**
Colouring Cities Technical Requirements 

For a “Programmer”, “Software Developer” or “Research Software Engineer” who will be able to contribute to Colouring Cities software development, set up and customise a Colouring Cities site and engage with the research from a technical standpoint. 

**Essential** 

* Programming knowledge of JavaScript and/or TypeScript. 

* Web development experience, including knowledge of NodeJS, using Express and React or similar libraries for frontend and backend development. 

* Experience using Git and GitHub for version control. 

* Knowledge of setting up and maintaining cloud-based web applications (for example with AWS EC2 or Azure VMs and related services). 

* Commitment to working openly and collaboratively on the project. 

* Positive approach to and interest in a range of types of problem solving. 

**Desirable** 

* Experience developing backend web applications using PostgreSQL, Nginx, NodeJS. 

* Interest in user experience (UX), frontend web and user interface (UI) design. 

* Interest or experience in working with geospatial data and interactive visualisation, particularly web-maps (tools like Mapnik, tileservers, Leaflet.js, MapboxGL.js). 

* Interest in open geospatial data generally (OpenStreetMap, government and public open data initiatives). 

* Ability to break down features into focussed tasks/stories and deliver incrementally. 

* Excellent interpersonal skills, easy to work with, patient. 

* Ability to work in an efficient and focussed way. 

* Interest in identifying ways to facilitate engagement with diverse audiences (including public and private sector organisations, schools, community groups and academics). 


## **Use of Colouring Cities domain name**
Turing can provide citycountry.colouringcities.org at no cost as we own colouringcities.org already (purchased in 2019). We can also and point domain names using research institution info - i.e. colouringathens.ntua.gr - to the same site.

## **Server and storage requirements**

Cloud services suggested for running a Colouring Cities application. 

Virtual Machines 

For Colouring London, we use Microsoft Azure and find that the “burstable” instances are cost-efficient because the site sees uneven usage and goes through relatively quiet periods. 

B series: https://docs.microsoft.com/en-us/azure/virtual-machines/sizes-b-series-burstable 

For development, we use local desktops or laptops. 

The current setup runs everything in a single virtual machine: 

    NodeJS application 

    PostgreSQL database 

    Nginx reverse proxy server 

For internal demonstrations and testing, we have a “dev” virtual machine (B2s) which we only run for perhaps a few days in a month. 

For deployment, we have a “staging” virtual machine (also B2s) which runs the latest version of the code, and can be used for testing before making an update live. 

B2s specification: 

    2 cores 

    4GB RAM 

    30GB disk 

For live, we have a “production” virtual machine (B4ms). 

    4 cores 

    16GB RAM 

    32GB disk 

    additional 256GB disk attached for local storage of backups and data extracts, before moving these to long-term blob storage 

Blob Storage 

Blob storage (Azure blob storage, Amazon S3 Simple Storage Service) is used for long-term storage of database backups and data extracts. This is a pay-what-you-use service with no need to specify storage space or bandwidth up front, and no practical limits on storage capacity (up to 5PiB).     

Pricing 

The pricing calculator is useful for estimates: https://azure.microsoft.com/en-gb/pricing/calculator/ 

A similar setup to the one described above on Azure would budget at around GBP 150-200 per month. The virtual machines are the largest component of that cost – the smaller B2S instances should be sufficient to start with, and 40-60% discounts are available if you can commit to a contract for a year or three years. 

Other cloud providers have very similar services for similar prices. 
## **Translation tools**
....

## **Backups and security**


## **Anticipated ongoing technical costs**
...,

## **Open Licences**
The process of granting open licences is essential to give users of the platform, and GitHub, the right to share, use and build on open data and open code respectively. Recommendations for open data and open code licences were made in 2016 by Tom Russell. 

For open data platforms, open licences are required for both data and for software. In terms of data sharing, owing to the fact that built environment stakeholders span the private, public and third sectors, open licences need to ensure third party use, to permit innovative collaborative working with commercial firms. All open data generated by Colouring London were therefore released under an OKF Open Database Licence (ODbL). This type of licence is also used by OSM (OpenStreetMap Wiki, 2021d). It is similar to the Creative Commons CC BY licence, but is designed for databases rather than individually collected records (Creative Commons 2021). It allows users to copy, distribute, transmit and adapt data, as long as Colouring London and its contributors are credited. To maximise openness, the licence requires that data can be altered or built on and that the result may only be distributed under the same licence type. 

Information on Colouring London’s ODbL licence is provided on the Contributor Agreement page (add link).  The Contributor Agreement also states that data sources need to be included where possible to improve accuracy. This ODbL agreement, like the Code of Conduct, has to be accepted on the platform’s sign-up page, along with the Data Accuracy Agreement (see below), before users can edit data. The latter agreement was considered necessary by the author to protect host institutions against claims relating to data inaccuracy.
Copyright on Colouring London open code, released via GitHub, is shared among all contributors and licenced under a GNU General Public Licence (GPL), version 3 or later.  This is a commonly used open software licence published by the Free Software Foundation. It was selected by Russell as it ensures that code can be reproduced at no cost and allows end users the freedom to run, share and modify the software, provided that the source is credited and that the code is released on the same or equivalent licence terms. 

(Open data licences were first released in 2002 by Creative Commons, a non-profit organisation in the US (Creative Commons 2021). 
Creative Commons (CC) licences provide flexibility for authors (and can include options for non-commercial or commercial use). These also help protect users from copyright infringement. The most permissive is the CC BY licence. In 2014 CC licences were approved by the Open Knowledge Foundation (OKF) (Open Knowledge Foundation 2021b and 2021c), founded in the UK in 2004 to promote open knowledge. These conform to the OKF’s open requirement which states that data must be available at no more than reproduction cost, accessible in easily modifiable form, be able to be reused, redistributed and mixed with other data, and must not discriminate against fields of endeavour, people or groups (ibid.)). 

## Use of GitHub



## **CCRP software engineering international group**
* Technical Lead: Tom Russell (Alan Turing Institute, University of Oxford)
* Software engineering: Ed Chalstrey (Alan Turing Institute Research Engineering Group)
* Colouring London prototype special projects: Mateuz Konieczny
* Colouring Australia:
* Colouring Lebanon/Beirut:
* Colouring Bahrain:
* Colouring Greece:
* Colouring Indonesia:
 

## **Colouring Cities software engineering history 2016- present**

Technical architecture for Colouring London was set up by Tom Russell in 2017 (funded initially by the first Historic England grant). Russell also recommended use of GitHub and of specific open licences. The platform’s back-end was initially designed to perform four main technical functions, to meet the brief for a free platform able to use restricted OSMM polygons to capture and visualise building attribute data.  Functions were as follows: storing OSMM footprints and source metadata; rendering map tiles from collected data to allow data to be visualised on the platform (in a way that did not compromise Crown copyright restrictions on OSMM geometry or footprint coordinate release); permitting crowdsourcing and public editing of building-attribute data; and facilitating access to open data downloads. The platform was also made mobile friendly, with an API built in 2019. The prototype’s database was initially stored at UCL and moved to Turing in 2020. 

In 2019 an Innovate UK grant brought in funding for additional engineering input from Maciej Ziarkowski (later funded by Historic England) who worked on the project between 2019 and 2021, making a significant contribution to many areas, particularly user interface operation and design......  


## **CCRP Findings re: Sustaining high quality engineering teams, and doing this in an affordable way** 
### Issues identified

* High quality software engineering (SE) teams are very difficult to maintain and significant change in is likely to occur in teams over time
* Money is not a major incentive for software engineers interested in open data projects and therefore additional funding is unlikely to solve the problem of SE knowledge loss
* Very good engineers often want to experiment on a range of projects
* Not all engineers will be interested in working on code with those working in the humanities and the arts

**Solutions being tested**: 
* Collaborate with academics in computer science departments either within host and/or with partner universities interested in the specific research applications to allow for as much continuity as possible. 
* Where appointments need to be made provide job specs clearly explaining range of non technical skills required (Reliability, good communication skills, willingness to change and adapt code wherever necessary to support project aims,interest in multidisciplinary work, open data and the interest in the sustainability agenda have all been found to be important.(see example in Section x)
* Find funding that allows for as much flexibility as possible enabling engineers to work part time, and to also in the longer term leave and return to work on other projects maintain the knowledge base
* Encourage engineers to identify areas of particular interest to them and encourage/make time for experimentation in these areas alongside other tasks
* Create manageable sized engineering teams ideally we think at present, for national projects, 2 part time and 1 full time post plus additional support from CCRP group 
* Avoid use of funds to employ commercial contractors to minimise costs and knowledge loss, though encourage voluntary contributions to code, in  areas of  specific to the commercial sector, from commercial engineering teams.
* Set up an international CCRP group to allow engineers to meet and discuss and work on specific aspects of prototype code to share knowledge and reduce costs

