In processing of editing.

## Introduction 
This section is written as an introduction for technical and non-technical CCRP academic collaborators wishing to set-up and run Colouring Cities platforms, as well and those wishing to understand step-up steps. 

### Key links
* * [Documentation on setting up a development environment](https://github.com/colouring-cities/colouring-london/blob/master/docs/setup-dev-environment.md)
* * [Colouring London code repository](https://github.com/colouring-london/colouring-london/)
* * [Colouring Cities GitHub organisation](https://github.com/colouring-cities)
* * [CCRP Technical meeting discussion notes](https://github.com/colouring-cities/colouring-london/discussions/799)
* * [The Turing Way handbook to reproducible, ethical and collaborative data science](https://the-turing-way.netlify.app/welcome).


***


## **Summary description of platform operation**

Colouring Cities platforms primarily operate as open databases that use building footprint data to collate, crowdsource, verify, visualise and release twelve categories data relating to composition, performance and dynamics of the building stock. Importantly, building attribute data are released at building level. Key questions that databases are designed to answer include: How many buildings exist ? What are the physical characteristics of each? What types of building are located where? How well do they perform in environmental terms? Who built them? How adaptable are they? How long will they last? Which buildings are currently being demolished/changed and where? How many buildings have ever been built on each site since sites were first developed, and what was the lifespan of each? How well do they perform for the community? Do users feel specific building typologies work better for cities than others?

Repositories contain open-source code which:

* store building footprint polygons and source metadata
* serve building footprints 
* allow site users to record building attribute data and make footprints colour
* allow site visitors to download the collected building attribute data

In the case of the prototype platform, Colouring London, high quality, comprehensive, vectorised building footprints, accessed from the UK's national mapping agency are served as raster map tiles, as a condition of use.   

Building attribute data collected as part of the project is made available for download under a liberal open data license [ODbL](https://opendatacommons.org/licenses/odbl/1.0/).

![tom2](https://user-images.githubusercontent.com/42236514/161728942-4e8640af-2ca1-4b7d-aab7-4a4b4278fe75.JPG).
_Image produced by Tom Russell 2017_.


***

## Use of GitHub and Summary description of development flow of interconnected Colouring Cities platforms
Our aim is to encourage collaboration amongst the codebases represented in https://github.com/colouring-cities. Below are two diagrams showing current and proposed development flow, for open code development and platform testing. The CCRP strategy for 2023 involves  a transition from CCRP partners forking and adapting Colouring London prototype to suit national/regional requirements, to a model allowing CCRP PI and engineering teams to co-work on Colouring Cities core code to increase efficiency, lower engineering costs for countries, and maximise skills and knowledge sharing.

(Current recommended best practice is to fork the [London repo](https://github.com/colouring-cities/colouring-london) instead, though this will require more development effort. Some teams have found it easier to copy parts of the code over to their new repo without creating a fork directly, but we'd like to encourage the use of forking in GitHub, as this will make it easier to merge newly added features from one city to another in future).

![Ed current development flow](https://user-images.githubusercontent.com/42236514/184835367-d65695c7-bf55-42bb-9d7f-e9ebe55d3af8.JPG)

![ed long term development flow](https://user-images.githubusercontent.com/42236514/184835398-5d81923a-abfb-49b1-81fd-23deb70b116a.JPG)
_Image produced by Ed Chalstrey 2022_



***


## **Languages**
The main language used is TypeScript, with Python scripts for some data preparation. The database uses PostgreSQL and repository also contains various SQL scripts used for setup.


***

## **Software engineering skills required for platform set up and management**
For a “Programmer”, “Software Developer” or “Research Software Engineer” who will be able to contribute to Colouring Cities software development, set up and customise a Colouring Cities site and engage with the research from a technical standpoint. Academic/research software engineers based in collaborating CCRP partner institutions, or collaborating with them are strongly recommended (see also below) to maximise skills and knowledge sharing, and continuity within software engineering teams.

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


***

## **CCRP demonstration platform set-up steps**
ADD Note to CCRP partner RSE teams: Please add any information here that could help others with demo set up
e.g. approx number of days required, key challenges etc.

**Pre-technical set-up**
* Commitment by CCRP participating academic institution to CCRP aims and protocols, and to funding/help-in kind sufficient for set-up of platform demo;
* Inclusion of CCRP partner on the Alan Turing Colouring Cities website page, and open manual pages-including a dedicated country page;
* Appointment of software engineer by CCRP partner;

**Demonstration model (national/city level) set-up steps**
* Secure access to open building footprint data as coordinated by CCRP partner (ADD link to CCRP footprints page);
* Software engineer (s/e) to coordinate server access and credits;
* S/e to access to Colouring Cities open-source code and documentation and set up environment;
* S/e to free Colouring Cities domain name from the Alan Turing Institute;
* S/e to gain access to advice where needed from research engineering teams at the Alan Turing Institute, in participating CCRP countries 
* Translate core text; PI to edit to specific country; CCRP partner institution legal team to check wording and inclusion of any appropriate legal disclaimers. .... 
ADD


***

###  Current model for research software engineer engagement with GitHub Colouring London repository 

![image](https://user-images.githubusercontent.com/42236514/186218734-cf946c53-5c4d-490c-9b36-9fc863fb8f8c.png)
_Image Ed Chalstrey. Alan Turing Institute. 2022_


***

## **Use of Colouring Cities domain name**
The Alan Turing Institute provides CCRP collaborators with access to domain name at no cost, with city/country.colouringcities.org is available to all partners. (colouringcities.org was purchased for the project in 2019). We can also and point domain names using research institution info - i.e. colouringathens.ntua.gr - to the same site.

***


## **Server and storage requirements**

Cloud services suggested for running a Colouring Cities application. 

### Virtual Machines 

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

### Blob Storage 

Blob storage (Azure blob storage, Amazon S3 Simple Storage Service) is used for long-term storage of database backups and data extracts. This is a pay-what-you-use service with no need to specify storage space or bandwidth up front, and no practical limits on storage capacity (up to 5PiB).     

### Pricing 

The pricing calculator is useful for estimates: https://azure.microsoft.com/en-gb/pricing/calculator/ 

A similar setup to the one described above on Azure would budget at around GBP 150-200 per month. The virtual machines are the largest component of that cost – the smaller B2S instances should be sufficient to start with, and 40-60% discounts are available if you can commit to a contract for a year or three years. 

Other cloud providers have very similar services for similar prices. 


***


## **Open Licences**
The process of granting open licences is essential to give users of the platform, and GitHub, the right to share, use and build on open data and open code respectively. Recommendations for open data and open code licences were made in 2016 by Tom Russell. 

For open data platforms, open licences are required for both data and for software. In terms of data sharing, owing to the fact that built environment stakeholders span the private, public and third sectors, open licences need to ensure third party use, to permit innovative collaborative working with commercial firms. All open data generated by Colouring London were therefore released under an OKF Open Database Licence (ODbL). This type of licence is also used by OSM (OpenStreetMap Wiki, 2021d). It is similar to the Creative Commons CC BY licence, but is designed for databases rather than individually collected records (Creative Commons 2021). It allows users to copy, distribute, transmit and adapt data, as long as Colouring London and its contributors are credited. To maximise openness, the licence requires that data can be altered or built on and that the result may only be distributed under the same licence type. 

Information on Colouring London’s ODbL licence is provided on the [Contributor Agreement page](https://colouringlondon.org/contributor-agreement.html)).  The Contributor Agreement also states that data sources need to be included where possible to improve accuracy. This ODbL agreement, like the Code of Conduct, has to be accepted on the platform’s sign-up page, along with the Data Accuracy Agreement (see below), before users can edit data. The latter agreement was considered necessary by the author to protect host institutions against claims relating to data inaccuracy.
Copyright on Colouring London open code, released via GitHub, is shared among all contributors and licenced under a GNU General Public Licence (GPL), version 3 or later.  This is a commonly used open software licence published by the Free Software Foundation. It was selected by Russell as it ensures that code can be reproduced at no cost and allows end users the freedom to run, share and modify the software, provided that the source is credited and that the code is released on the same or equivalent licence terms. 

(Open data licences were first released in 2002 by Creative Commons, a non-profit organisation in the US (Creative Commons 2021). 
Creative Commons (CC) licences provide flexibility for authors (and can include options for non-commercial or commercial use). These also help protect users from copyright infringement. The most permissive is the CC BY licence. In 2014 CC licences were approved by the Open Knowledge Foundation (OKF) (Open Knowledge Foundation 2021b and 2021c), founded in the UK in 2004 to promote open knowledge. These conform to the OKF’s open requirement which states that data must be available at no more than reproduction cost, accessible in easily modifiable form, be able to be reused, redistributed and mixed with other data, and must not discriminate against fields of endeavour, people or groups (ibid.). 

***


## **Translation tools**
ADD


## **Info on number of edits**
The easiest way to get an approximate answer for edits is to look at the leaderboard (top 100, all time): https://eur01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fcolouring.london%2Fleaderboard.html&data=05%7C01%7Cphudson%40TURING.ac.uk%7C40523e8883874885524308daef198821%7C4395f4a7e4554f958a9f1fbaef6384f9%7C0%7C0%7C638085190187922163%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=1sq1ctZtHfI4m5YgSKQLcWltPLIvMmzmQV4LcmGwiLU%3D&reserved=0 and pop the numbers in a spreadsheet.

See also https://eur01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fgithub.com%2Fcolouring-cities%2Fcolouring-london%2Fissues%2F1020&data=05%7C01%7Cphudson%40TURING.ac.uk%7C40523e8883874885524308daef198821%7C4395f4a7e4554f958a9f1fbaef6384f9%7C0%7C0%7C638085190187922163%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=VpR2JJfP73imf9jpuRhyTtS4vb5wjkMLCBTTsof0TY4%3D&reserved=0

Once tagged edits should ideally be split on the Leaderboard into i) Open bulk uploads from official sources, 2) streamed form official sources, 3) manually entered/crowdsourced, 4) automated using inference. 

## **Personal data and data security for Colouring London**

Users are actively discouraged from providing the CCRP with personal data. Users are not required to add personal information to use the site. The site is free to view. For those wishing to edit only a username and password are required. The email address is optional. If provided this allows us to send the user an email to reset their password if they forget it, and in exceptional circumstances  contact a user directly if it looks like they are misusing the site, for example to let them know if we plan to disable or remove their account.

The email address is stored in a database which can only be accessed from within the local network of the Colouring London application server, which is only accessible to select developers working on the project. Users of the Colouring London site can only access their own information (there is no "admin panel" or other kind of user with special access) and connect to the site using standard HTTPS encrypted communications. Documentation of crypt and gen_salt used can be found [here]( https://eur01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fwww.postgresql.org%2Fdocs%2Fcurrent%2Fpgcrypto.html%23id-1.11.7.37.8&data=05%7C01%7Cphudson%40turing.ac.uk%7C1639c688fecc4ae7704908daef372d97%7C4395f4a7e4554f958a9f1fbaef6384f9%7C0%7C0%7C638085317507168086%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=HLtHPbbLfasD2N3SKBmvQ515bGBzz%2FoabV0GbwFPgq0%3D&reserved=0). 


## **Backups**
ADD

* Q. Can Turing provide email addresses to support communication with stakeholders e.g. team@colouring.athens or athens@colouring.cities and/or dataprotection@colouring.athens?
* Response:

* Q. Are there any alternatives to Mailgun that are recommended and free?
* Response:


***


## **CCRP software engineering international group**

Regular meetings are run with CCRP international RSE teams coordinated by Turing and the University of Oxford. These are designed to support platform set up and to enable skills and ideas to be shared, and technical problems, which may also often be similar for many partners, to be solved collaboratively. Meetings also help increase SE team efficiency and reduce overall platform maintenance and development costs;

* Technical Lead: Tom Russell (Alan Turing Institute, University of Oxford)
* Colouring Australia: Alireza Shamakhy and Dr Henry Peterson (UNSW)
* Colouring Britain (prototype): Tom Russell; Ed Chalstrey (Alan Turing Institute Research Engineering Group)
* Colouring Lebanon/Beirut: New appointment be confirmed once programme reactivated
* Colouring Bahrain: Ali Naser
* Colouring Germany: Theodor Rieche(IOER)
* Colouring Greece: Yiorgos Panagiotopoulos (NTUA)
* Colouring Indonesia: Currently being appointed 


***

## Key challenges in findings and challenges in sustaining high quality core software engineering teams 

Key findings from Colouring London prototype development undertaken between 2016 and 2022 can be summarised as follows: 
* High quality research software engineering (RSE) input is integral to the success of CCRP platforms
* RSE expertise and building stock expertise should be viewed as of equal importance in platform design
* RSE interest in open data, multidisciplinary collaboration, and communication, are vital. Not all engineers are interested in working with specialists from the humanities and the arts. This interest is however essential for project success. 
* Reliable, high quality SE teams are hard to put together and very difficult to sustain if they are run outside academic departments. Good freelance engineers often want to experiment with a range of projects. Money is also not a major incentive for engineers interested in open data  therefore additional funding is unlikely to solve the problem of SE skills/knowledge loss. Ongoing change of SEs on CCRP teams is likely to occur. In house academic software engineering teams are a more reliable source of high quality research software engineers but changing priorities of RSE teams over time should also be anticipated in software engineering planning;
* High quality software engineering is expensive. The scale of funds required to be raised to pay for even small amounts of engineering time also means that large amounts of highly experimental work on platforms are quite hard to carry out;
* Significant costs may be occurred by platform hosts in repeated change overs appointment, with each new engineer requiring time to get up to speed.
* For CCRP PIs, SE expertise management is likely to be the most time consuming and difficult aspect of project direction unless platform are co-developed with reliable academic research teams committed to long-term involvement. PI's are heavily reliant on the quality of SE teams. These operate in the commercial and academic contexts in a highly competitive environment. Sorting shortages of reliable SE expertise is not straightforward and not easily solvable. Colouring platform hosts should be aware in advance of the importance of prioritising SE quality and continuity.

***

### **Approaches designed to create sustainable RSE CCRP teams that are currently being tested** 
* Prioritisation of appointment and retention of research software engineers.  Appointment of Research software engineers, i.e. those working within research teams is strongly recommended over commercial support to maximise continuity and retain knowledge and advance research goals, and minimise costs of admin time appointing new engineers ad getting them up to speed. This approach also allows as much project funding as possible to be fed directly into research;

* Collaboration with academics in computer science departments within CCRP host institutions, or with specialist SE research institutions within countries,to allow for as much research software engineering (RSE) continuity as possible. This also allows as much project funding as possible to be fed directly into research; 

* Following requests from CCRP partners, Turing is currently trying to put in place a system allowing CCRP partners to have to find only a small amount of internal funds (e.g. for 4 days SE time) to allow Colouring Cities open-source code to be used to create national level/city/scale demos. Where internal SE assistance cannot be found it is intended that Turing will either recommend a UK based RSE team or SE time could be bought in from participating countries (boosting CCRP partner research income). Demos can then be used by CCRp partners to lever stakeholder and funding support;

* 2 years f/t SE engineering support should ideally be sought initially, and then topped up by other grants (see governance model). However half time support for 18 months would also likely be sufficient for the many platform applications to be demoed to relevant stakeholders and for second stage grants to be secured.

* Regular meetings are run with CCRP international RSE teams by Turing/University of Oxford. These are designed to support platform set up and to enable skills and ideas to be shared, and technical problems, which may also often be similar for many partners, to be solved collaboratively. The meetings also help increase SE team efficiency and reduce overall SE costs; 

* A job spec is provided for CCRP partners clearly explaining range of technical and non technical skills required (Non-technical skill include reliability, good communication skills, willingness to change and adapt code wherever necessary to support project aims, interest in multidisciplinary work, open data and the interest in the sustainability agenda (see also above);

* CCRP partners are advised to encourage engineers to identify areas of particular interest to them and encourage/make time for experimentation in these areas, within platforms, alongside other tasks. The hope is that software engineers that have formed an integral part of set-up teams will, even if they move to other posts,  continue to be interested in being part of the team as informal advisors to the projects, as and when suits them, and to potentially work on short or longer term collaborations in the future.

* Development of long-term collaborations with freelance engineers with a background in developing open source platform and open databases for the public good.



***

## **Colouring London prototype software engineering history notes 2016**
Technical architecture for Colouring London was set up by Tom Russell at the Centre for Advanced Spatial Analysis, UCL in 2017 (funded initially by the first of two Historic England grants). Interface design and content was produced with Polly Hudson, with graphic design input from Louis Jobst. Russell also recommended use of GitHub and of specific open licences. The platform’s back-end was initially designed to perform four main technical functions, to meet the brief for a free platform able to use restricted OSMM polygons to capture and visualise building attribute data.  Functions were as follows: storing OSMM footprints and source metadata; rendering map tiles from collected data to allow data to be visualised on the platform (in a way that did not compromise Crown copyright restrictions on OSMM geometry or footprint coordinate release); permitting crowdsourcing and public editing of building-attribute data; and facilitating access to open data downloads. The platform was also made mobile friendly, with an API built in 2019. The prototype’s database was initially stored at UCL and moved to Turing in 2020. In 2019 an Innovate UK grant brought in funding for additional engineering input from Maciej Ziarkowski (later funded by Historic England) who worked on the project between 2019 and 2021, making a significant contribution to many areas including disaggregation of protected asset data. Since 2021 software engineering team has comprised Tom Russell (technical lead, based at the University of Oxford), Ed Chalstrey (Turing REG) and Mateusz Konieczny, working also with the PI Polly Hudson on interface and content briefs.  Mateusz was also responsible for open code relating to the upgraded planning section including streaming of planning data. Since 2021 the team has also begun to increase work with CCRP international software engineering teams. In 2022 Tom Russell was awarded a Software Sustainability Institute fellowship which included an allocation of funded time to coordinate CCRP international engineering meetings. Dr Mike Simpson, from Newcastle University's research engineering team, also took over from Ed Chalstrey and in 2023 will be working towards the Colouring Britain launch and the release of the new core-colouring cities code repository facilitating co-working across international CCRP teams.

During the development of the Colouring London prototype design, very focuseed working was required between software engineers and the content designer/PI who came from a non-technical background. Patience and a very good working relationship between software engineers and  content designers was critical in the development of Colouring London owing to the need for ongoing, incremental adjustment of interface details, subcategories, question phrasing etc. needed to develop a prototype interface able to operate across multiple subcategories/data types, be relevant to multiple audiences and applications cross many sectors/disciplines and span spatiotemporal scales. The creative process of co-working on code for Colouring London, can be seen as analogous to clay modelling, where form is manipulated, with parts added and taken away, and then added and removed again and again until the whole makes sense. This process required and for an acknowledgement that design brief steps had to be as clearly defined up front as was possible but also that these may be altered over in response to stakeholder/audience and research goal needs.


***
Additional notes from s/e to be incorporated 

* Q. Can you clarify how verification button works?: 
* Response: Verification relates to current edit only. Where an entry is verified 5 times but then is replaced by a new edit/entry the old enrty and associated verifications will be stored under 'edit history' and verifications for the new edit only displayed (PH). However we should in fact have a system where if the current edit is overwritten with a new edit that matches an historical one, then the old verifications should also be restored with one extra verification also added for the original editor's entry. 

* Q. Why there are two Yes/No widgets in the platform. Is there a difference with regard to the values registered at the table (true/false/null)? 
* Response: 
