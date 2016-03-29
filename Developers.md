## Developers, start here.

Here one can find information on code structure, conventions, and other useful information developers can use to improve this application. Any questions you may have that aren't answered on this page can be asked below.

### Storing config parameters

User preferences and persistent data needs to be stored in a global, independent location. In my application, this location is a config file called config.ini. Config file I/O is handled by the SafeConfigParser class from the ConfigParser module. On creation of the MainWindow, processConfigFile() gets called, which handles the creation/processing of our config file. If the file hasn't yet been created, we create it, add a section header called 'main', and initialize a few values, such as summonerId and apiKey.

Reading from the config file:

Create an instance of SafeConfigParser; I usually name it 'config'. Use the following commands to create a variable with the path to the config file, which is the working directory of the application + '\config.ini':

    configFileLocation = os.path.realpath(os.path.join(os.getcwd(), os.path.dirname(__file__)))
    configFileLocation = configFileLocation + "\config.ini"

Call config.read(configFileLocation). This reads the config file into our config instance variable. We can now do things like call .add_section(), .set(), and .get() on our instance variable. Once you are done changing the config parameters you wish to change, use the following code to write to the file:

    with open(configFileLocation, 'w') as f:
        config.write(f)