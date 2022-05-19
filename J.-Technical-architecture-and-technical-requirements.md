Semi active Editing in progress.

This section describes technical set up and open licences and is written for both technical and non-technical users. 

## Key links
* * [Documentation on setting up a development environment](https://github.com/colouring-cities/colouring-london/blob/master/docs/setup-dev-environment.md)
* * [Colouring London code repository](https://github.com/colouring-london/colouring-london/)
* * [Colouring Cities GitHub organisation](https://github.com/colouring-cities)

## **Technical diagram and summary description**

![tom2](https://user-images.githubusercontent.com/42236514/161728942-4e8640af-2ca1-4b7d-aab7-4a4b4278fe75.JPG)
ADD description

## **Languages**
The main language used is TypeScript, with Python scripts for some data preparation. The database uses PostgreSQL and repository also contains various SQL scripts used for setup.

## **CCRP demonstration platform set up requirements**
Note to CCRP partner RSE teams: Please add any information here that could help others with demo set up
e.g. approx number of days required, key challenges etc.

## **CCRP Colouring platform estimated ongoing annual maintenance costs/requirements**
ADD (note as above)

## **Software engineering skills required for platform set up and management**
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
Turing can provide city or country.colouringcities.org at no cost as we own colouringcities.org already (purchased in 2019). We can also and point domain names using research institution info - i.e. colouringathens.ntua.gr - to the same site.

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

## **Translation tools**
ADD

## **Backups and security**
ADD

## **Anticipated ongoing technical costs**
ADD

## **Open Licences**
The process of granting open licences is essential to give users of the platform, and GitHub, the right to share, use and build on open data and open code respectively. Recommendations for open data and open code licences were made in 2016 by Tom Russell. 

For open data platforms, open licences are required for both data and for software. In terms of data sharing, owing to the fact that built environment stakeholders span the private, public and third sectors, open licences need to ensure third party use, to permit innovative collaborative working with commercial firms. All open data generated by Colouring London were therefore released under an OKF Open Database Licence (ODbL). This type of licence is also used by OSM (OpenStreetMap Wiki, 2021d). It is similar to the Creative Commons CC BY licence, but is designed for databases rather than individually collected records (Creative Commons 2021). It allows users to copy, distribute, transmit and adapt data, as long as Colouring London and its contributors are credited. To maximise openness, the licence requires that data can be altered or built on and that the result may only be distributed under the same licence type. 

Information on Colouring London’s ODbL licence is provided on the Contributor Agreement page (add link).  The Contributor Agreement also states that data sources need to be included where possible to improve accuracy. This ODbL agreement, like the Code of Conduct, has to be accepted on the platform’s sign-up page, along with the Data Accuracy Agreement (see below), before users can edit data. The latter agreement was considered necessary by the author to protect host institutions against claims relating to data inaccuracy.
Copyright on Colouring London open code, released via GitHub, is shared among all contributors and licenced under a GNU General Public Licence (GPL), version 3 or later.  This is a commonly used open software licence published by the Free Software Foundation. It was selected by Russell as it ensures that code can be reproduced at no cost and allows end users the freedom to run, share and modify the software, provided that the source is credited and that the code is released on the same or equivalent licence terms. 

(Open data licences were first released in 2002 by Creative Commons, a non-profit organisation in the US (Creative Commons 2021). 
Creative Commons (CC) licences provide flexibility for authors (and can include options for non-commercial or commercial use). These also help protect users from copyright infringement. The most permissive is the CC BY licence. In 2014 CC licences were approved by the Open Knowledge Foundation (OKF) (Open Knowledge Foundation 2021b and 2021c), founded in the UK in 2004 to promote open knowledge. These conform to the OKF’s open requirement which states that data must be available at no more than reproduction cost, accessible in easily modifiable form, be able to be reused, redistributed and mixed with other data, and must not discriminate against fields of endeavour, people or groups (ibid.)). 

## **Use of GitHub**
We'd like to encourage collaboration amongst the codebases represented in https://github.com/colouring-cities

A long term ambition will be to develop a `Colouring-CityX` repository, which new cities can easily use a starting point via creating a fork on GitHub. Current recommended best practice is to fork the [London repo](https://github.com/colouring-cities/colouring-london) instead, though this will require more development effort. Some teams have found it easier to copy parts of the code over to their new repo without creating a fork directly, but we'd like to encourage the use of forking in GitHub, as this will make it easier to merge newly added features from one city to another in future.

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


## **Key challenges in findings and challenges in sustaining high quality core software engineering teams 

Key findings from Colouring London prototype development undertaken between 2016 and 2022 can be summarised as follows: 
* High quality research software engineering (RSE) input is integral to platform success
* RSE expertise and building stock expertise should be viewed as of equal importance in platform design
* RSE interest in open data, multidisciplinary collaboration, and communication, are also vital. Not all engineers will be interested in specialists from the humanities and the arts. This interest is however essential for project success. 
* Reliable, high quality SE teams are hard to put together and very difficult to sustain if they are run outside academic departments, using freelance engineers. Good freelance engineers will often want to experiment with a range of projects. Money is also not a major incentive for engineers interested in open data to stay on projects and therefore additional funding is unlikely to solve the problem of SE knowledge loss. Ongoing change of SEs on CCRP teams is likely to occur.In house academic software engineering teams are a more reliable source of high quality research software engineers but changing priorities of RSE teams over time should be anticipated in CCRP platform SE staffing strategies;
* High quality software engineering is expensive, and the scale of funds required to be raised to pay for even small amounts of engineering time means that highly experimental work on platforms is in fact hard to carry out;
* Significant costs may be occurred by platform hosts in repeated change overs appointment, with each new engineer requiring time to get up to speed.
* For CCRP PIs, SE expertise management is likely to be the most time consuming and difficult aspect of project direction unless platform are co-developed with reliable academic research teams committed to long-term involvement. PI's are heavily reliant on the quality of SE teams. These operate in the commercial and academic contexts in a highly competitive environment. Sorting shortages of reliable SE expertise is not straightforward and not easily solvable. Colouring platform hosts should be aware in advance of the importance of prioritising SE quality and continuity.

Colouring London prototype design involved very detailed working between software engineers and PI's who may have no previous experience with engineering teams.  A very good working relationship between engineers and building stock specialists leading CCRP platforms is essential. Patience is critical as    constant incremental adjustment of interface details, subcategory titles and question phrasing is needed when developing interfaces for multiple audiences operating at multiple levels. The creative process of co-working on code for Colouring London was seen as analagous in some ways to sculptural modelling to form repeatedly manipulated and constantly adjusted often minutely, with parts added and taken away until the whole full expresses the concept.  This will also involve perhaps repeated attempts to produce a specific detail which are created, rejected and then begun again.  Where this is involves a single designer this is relatively straightforward. However in coding platform features is equivalent to the designer having their hands tied with direct access neither to tools nor materials but replying on an expert in these tools and materials to deliver the design concept despite the fact that this is at first poorly defined. The analogy  trues to explain the complex working relationship that has had to be developed within the project to facilitate cross disciplinary working and the constant dialogue and tweaking and rewriting, and checking in consultation with partners.  required which for engineers can be frustrating.  The development of multidisciplinary teams therefore also requires the appointment of specific types of engineer where extreme patience and interest in the subject is also required in order to justify the investment not only of time but of having to accept a different type of creative process.  This is also unlikely to be a process that engineers will want to sustain and therefore a large pool of outstanding specialists needs to be built up over time  which, where engineering time is increasingly sought is difficult.  
For the Colouring Cities core team, and for reproduction teams as part of the It is concluded that a wider pool of exceptional Masters students or PhD students would be required.

### **Approaches to support sustainable RSE teams currently being tested** 
* Prioritisation of pppointment and retention of research software engineers.
* Collaboration with academics in computer science departments within CCRP host institutions, or with specialist SE research institutions within countries,to allow for as much research software engineering (RSE) continuity as possible. This also allows as much project funding as possible to be fed directly into research; 
* Appointment of RSEs as staff within academic teams, rather than freelance software engineers or commercial support is recommended to support continuity, facilitate SE management, support knowledge retention and reuse, open knowledge sharing, and advance research goals; 

**Recommendations**
 Appointment of Research sofware engineers, i.e. those working within research teams is strongly recommended over commercial support to maximise continuity and retain knowledge and advance research goals, and minimise costs of admin time appointing new engineers ad getting them up to speed. This approach also allows as much project funding as possible to be fed directly into research;

Following requests from CCRP partners, Turing is currently trying to put in place a system allowing CCRP partners to have to find only a small amount of internal funds (e.g. for 4 days SE time) to allow Colouring Cities open-source code to be forked and for a demo for a specific country to be activated. Where internal SE assistance cannot be found it is intended that Turing will either recommend a UK based RSE team or SE time could be bought in from participating countries (boosting CCRP partner research income). Demos can then be used by CCRp partners to lever stakeholder and funding support;
2 years f/t SE engineering support should ideally be sought initially, and then topped up by other grants (see governance model). However half time support for 18 months would also likely be sufficient for the many platform applications to be demoed to relevant stakeholders and for second stage grants to be secured.

* Regular meetings are run with CCRP international RSE teams by Turing/University of Oxford. These are designed to support platform set up and to enable skills and ideas to be shared, and technical problems, which may also often be similar for many partners, to be solved collaboratively. The meetings also help increase SE team efficiency and reduce overall SE costs; 
* A job spec is provided for CCRP partners clearly explaining range of technical and non technical skills required (Non-technical skill include reliability, good communication skills, willingness to change and adapt code wherever necessary to support project aims, interest in multidisciplinary work, open data and the interest in the sustainability agenda (see also above);
* CCRP partners are advised to encourage engineers to identify areas of particular interest to them and encourage/make time for experimentation in these areas, within platforms, alongside other tasks;
* Following requests from CCRP partners, Turing is currently trying to put in place a system allowing CCRP partners to have to find only a small amount of internal funds (e.g. for 4 days SE time) to allow Colouring Cities open-source code to be forked and for a demo for a specific country to be activated. Where internal SE assistance cannot be found it is intended that Turing will either recommend a UK based RSE team or SE time could be bought in from participating countries (boosting CCRP partner research income).  Demos can then be used by CCRp partners to lever stakeholder and funding support;
* 2 years f/t SE engineering support should ideally be sought initially, and then topped up by other grants (see governance model). However half time support for 18 months would also likely be sufficient for the many platform applications to be demoed to relevant stakeholders and for second stage grants to be secured.


## **Colouring Cities software engineering history 2016- present**
Technical architecture for Colouring London was set up by Tom Russell at the Centre for Advanced Spatial Analysis, UCL in 2017 (funded initially by the first of two Historic England grants). Russell also recommended use of GitHub and of specific open licences. The platform’s back-end was initially designed to perform four main technical functions, to meet the brief for a free platform able to use restricted OSMM polygons to capture and visualise building attribute data.  Functions were as follows: storing OSMM footprints and source metadata; rendering map tiles from collected data to allow data to be visualised on the platform (in a way that did not compromise Crown copyright restrictions on OSMM geometry or footprint coordinate release); permitting crowdsourcing and public editing of building-attribute data; and facilitating access to open data downloads. The platform was also made mobile friendly, with an API built in 2019. The prototype’s database was initially stored at UCL and moved to Turing in 2020. In 2019 an Innovate UK grant brought in funding for additional engineering input from Maciej Ziarkowski (later funded by Historic England) who worked on the project between 2019 and 2021, making a significant contribution to many areas, particularly user interface operation and design. Since the set up of the CCRP at Turing in 2020 work has increasingly involved collaboration with CCRP international software engineering teams. 
