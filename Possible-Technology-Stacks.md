The unified field application will be used by hydrographers at field sites to perform their work, validate, and record the results. There might be further analysis and validation done in the office, and then the recorded data will be submitted to its final data systems. In order to do their field work, hydrographers need to have access in the field to a significant amount of operational data about the sites where they are working, including past data measurements, physical and geographic information about the site and its instruments, notes from previous site visits, and more.

Because field sites often have no internet connectivity and the operational data is highly stateful, this application is not well suited for a typical web application where the operator uses a browser to interact with a web server that is connected to various data systems. This application needs to be completely useful without any internet connection, but also needs to be able to update its local cache of operational data when an internet connection is available.

This is a brief discussion of some different technology stacks for creating an application with these requirements.

## Python and Qt

Python is a popular and mature programming language that is open source and very actively being improved. USGS already uses it for some of its existing field data collection applications (QRev and RIVRS). Skilled Python developers should be readily available. While much Python development is used for server-side applications, Python is an able "glue language" which allows it to be used to develop desktop applications by using existing user interface libraries. Qt is a modern and very complete open-source user interface library that can be easily interfaced with Python. (QRev and RIVRS use the Qt library for their user interfaces.) Because of Python's wide range of library support, storage of local operational data could happen in many different ways including XML files, SQLite databases, or other structured file formats.

### Pros

- Open source languages and libraries are highly accessible and cost-effective
- Python developers are readily available
- USGS already has familiarity with this technology stack
- USGS already has experience packaging and deploying applications in this stack
- Python's strong library support gives flexibility in supporting other technologies (web APIs, XML, SQL, etc.)

### Cons

- Python development on Windows can be more challenging to set up for developers
- Python/Qt is not a mainstream choice for desktop application development
- Care is needed to not rely on dated user interface patterns

## Disconnected Web Application

Browser-based web applications can run without internet connectivity by loading an HTML file and its associated Javascript code locally. This is not the most common way of writing 

### Pros

### Cons

## Local Javascript Application


### Pros

### Cons

## Local Windows Application (.NET)


### Pros

### Cons