The unified field application will be used by hydrographers at field sites to perform their work, validate, and record the results. There might be further analysis and validation done in the office, and then the recorded data will be submitted to its final data systems. In order to do their field work, hydrographers need to have access in the field to a significant amount of operational data about the sites where they are working, including past data measurements, physical and geographic information about the site and its instruments, notes from previous site visits, and more.

Because field sites often have no internet connectivity and the operational data is highly stateful, this application is not well suited for a typical web application where the operator uses a browser to interact with a web server that is connected to various data systems. This application needs to be completely useful without any internet connection, but also needs to be able to update its local cache of operational data when an internet connection is available.

This is a brief discussion of some different technology stacks for creating an application with these requirements.

## Python and Qt

Python is a popular and mature programming language that is open source and very actively being improved. USGS already uses it for some of its existing field data collection applications (QRev and RIVRS). Skilled Python developers should be readily available. While Python is often used for server-side applications, Python is a very capable "glue language" which allows it to be used to develop desktop applications using existing user interface libraries. Qt is a modern and very complete open-source user interface library that can be easily interfaced with Python. (QRev and RIVRS use the Qt library for their user interfaces.) Because of Python's wide range of library support, storage of local operational data could happen in many different ways including XML files, SQLite databases, or other structured file formats.

### Pros

- Open source languages and libraries are highly accessible and cost-effective
- Python developers are readily available
- USGS already has familiarity with this technology stack
- USGS already has experience packaging and deploying applications in this stack
- Python's strong library support gives flexibility in supporting other technologies (web APIs, XML, SQL, etc.)

### Cons

- Python development on Windows can be more challenging to set up for developers
- Python/Qt is not the most common choice for desktop application development so developers may be less familiar with it
- Care is needed to avoid relying on dated user interface patterns

## Disconnected Web Application

Browser-based web applications can run without internet connectivity by opening an HTML file and its associated Javascript code locally. This is not the most common way of writing web applications and there are many patterns that aren't available to developers (like opening another page). Modern browsers' local storage APIs can be used to store local operational data, however due to browser sandboxing these local files can't be inspected or debugged from the laptop. The browser can open and save individual files, but again the sandboxing model that makes internet browsers safe limits the interaction to individual files, not entire directories.

### Pros

- HTML, CSS, and Javascript are probably the most common languages now for application development
- Javascript developers are widely available
- Web application user interface patterns are very familiar to users

### Cons

- Developing web applications without any internet connection to a web server is an uncommon and less proven technique
- Sandboxed local storage is not available for manual inspection and debugging.

## Local Javascript Application

With the success of Javascript for web applications, there have been efforts to bring the same runtimes to the desktop. Electron and React Native are two of the more popular frameworks for making Javascript desktop applications. In some ways, this option is a balance between the previous two options. Electron allows access to the local file system for storing operational data (most easily in JSON format) while also using the very common Javascript, HTML, and CSS languages that are also used for web applications. Electron has a track record of success in many popular desktop applications including Slack and the Atom and Visual Studio Code text editors.

### Pros

- Javascript, HTML, and CSS are very popular languages for application development
- Javascript developers are widely available
- HTML user interface patterns are familiar to users from their usage in common web applications
- Applications can access the local filesystem, both files and directories

### Cons

- Electron, while successful with some applications, is not as widely used as browser-based Javascript environments
- Multi-window workflows are not as immediately supported as single-page web-like patterns.

## Local Windows Application (.NET)

Finally, for desktop applications, there is a great deal of experience and support for building these applications on Microsoft's .NET platform. This is the language and user interface patterns that have supported many ordinary Windows applications over the last 
ten years. C# is the first-class language on this platform, but there are also opportunities to use Javascript and VisualBasic in some situations. USGS has some experience with building .NET applications and an existing commitment to Windows as a platform.

### Pros

- Very mature platform for desktop application development
- C# developers are readily available

### Cons

- User interface patterns are not completely consistent because of the evolution of Windows software over time
- Microsoft's Visual Studio full version requires buying licenses for developers, although free alternatives exist (VS Code, Visual Studio Community edition)
- Open source libraries may be relatively less common, so technologies may need to stay within what the .NET Framework provides

# Key Considerations

All of the technology stacks listed above can be effectively used to make a modern desktop application that will serve hydrographers well in the field. The key to making that application great for users is the research and design work that is done, not the technology that the application is built on.  

Instead, the key factors to consider when choosing the technology stack are (1) the confidence and comfort of the vendor team for working in that environment and (2) the comfort and commitment of USGS ETO for supporting an application in that language over the long term. With those two factors combined with effective user-centered research and design, this application can be successful at fulfilling its vision.