The current constellation of field data collection applications arose from a variety of scientific disciplines (surface water, groundwater, water quality, etc.) and those applications prepare data for a variety of target data systems. In order to accommodate that scientific and data storage reality, the new application that will be developed needs to be very flexible. A software development pattern that works well for systems like this are extensions or plug-ins. The new field data application should be created to host various extensions that perform the data collection for various disciplines and extensions that can output data for the different data stores.

A plugin may need access to data from another plugin, so some attention needs to be given to designing an interface for inter-plugin communication. In addition, completely separate plugins would still give a disjointed experience for field staff on a single site visit. To prevent that, user interface design and user feedback should focus on making a seamless experience while still allowing extensibility.

In addition to accommodating the existing diverse landscape, a pluggable architecture for this application can provide a platform that hydrographers and other staff can use for innovation. If the developer experience is well-designed and effort is made to document how new developers can get involved with the platform, then technically capable staff within USGS could develop innovative solutions inside of this application rather than in, for example, Microsoft Excel. However, in order to avoid support problems, the application should be distributed with a consistent set of extensions in each version.

# Field Data Collection plugin architecture example

The USGS field data collection modernization effort needs to incorporate many
different scientific disciplines, different field activities, and different
data systems.  18F has recommended using a plugin-based architecture for this
new application in order to account for this complexity.

This gist gives an example of a very small Python and Qt application that
demonstrates this architecture.

<img width="565" alt="example application" src="https://user-images.githubusercontent.com/443389/167451145-97d94756-62ad-4b0a-8f0a-cf653ad88856.png">

## Concept

There is a top-level Qt application defined in [main.py](https://github.com/18F/usgs-field-data-modernization/blob/main/main.py). That
application looks in the [plugins/](https://github.com/18F/usgs-field-data-modernization/tree/main/plugins) directory and loads all of those
subdirectories as Python packages called _plugins_. Each plugin exports two
items that the host application needs to interact with it, a window object
called `this_window` and a function called `clicked_function` that runs when
the user click a button in the main window to open the plugin.

The top-level application includes some very basic interfaces for plugins to
access global information. Each plugin gets a reference to the top-level
application that it can use to access that global information. In this basic
example, there is just a dictionary called `config_info` that plugins can
access.

## Usage

You need Python and `pipenv` installed on your compute. Create a Python
virtual environment for this application using `pipenv install`. Then run the
application with `pipenv run python ./main.py`.

## Next Steps

This is an extremely basic example. For an actual field application, more
featureful capabilities and interfaces between the host application and
plugins would need to be designed and implemented. 

As an example, a plugin that loads configuration information from disk could
be built to populate the main `config_info` site list. Or that plugin could
load site information from an online data system using API calls.

As another example, a plugin that records data from an activity could store
the results in the host application and a separate plugin could output those
results in an output format that can be loaded into another system.