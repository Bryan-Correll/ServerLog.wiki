# ServerLog API Usage

Here is an overview of the [ServerLog](https://www.spigotmc.org/resources/server-log.64978/) API and how you can use this to log other things with the plugin that aren't already included (Other Spigot events, custom API's, etc). Make sure to follow the guide to make sure no errors happen to you!

**How to get the API**

It is as simple as getting the main class of ServerLog, and using the _getAPI()_ method from there to access the public methods!

This is how I would access the API:

    ServerLog serverLog = (ServerLog) Bukkit.getPluginManager().getPlugin("ServerLog");
And from there, all you would have to do is access the API methods by doing this:

    serverLog.getAPI().appendString(directory, configString);
    serverLog.getAPI().initiateDirectories();
## **Public API Methods**

Currently, those are the only methods that are in the API (besides the event). For the method _appendString(String, String)_, the strings are pretty straightforward. _directory_ is the folder directory after `plugins/ServerLog/`. For instance, for a directory string `plugins/ServerLog/Server Information/Chunks Loaded/world/`, to write to the text file in the "world" directory, the input for _directory_ would be `"Server Information/Chunks Loaded/world/"`. Make sure not to add "plugins/ServerLog/" in front or else it will create that subdirectory inside the ServerLog folder. The _configString_ is just the string that will be used from the selected language file and written to the text file. Then for _initiateDirectories()_, it just creates a fresh directory if it does not exist to begin with.

## **Custom ServerLogEvent**

The plugin has its very own event that is triggered when all the events that it is called in are triggered. For example, if the PlayerJoinEvent was fired, the ServerLogEvent would be fired and information can be gained from it. The methods that are currently in the event are:

    @EventHandler
    public void onLog(ServerLogEvent e) {
        e.getDirectory()     <- Returns the directory that the text file was written in.
        e.getEventLogged()   <- Returns a string of the event name that was triggered.
        e.getLogMessage()    <- Returns the text was was written to the file.
        e.getLogTime()       <- Returns the time the file was logged.
        e.getLogDate()       <- Returns the date the file was logged on.
    }
This can be used however the developer needs to get the information needed for their projects.

### **Please Note**

I do not condone the use of taking the code and adding stuff to sell yourself. This is open sourced to provide a learning opportunity to others and to let people see my coding style as well as show documentation of the API.