## Settings

There are some DueUI settings, apart from layout configuration, that must be
configured like the hostname or IP address of the Duet or the SBC hosting
the DuetSoftwareFramework (DSF).

When you access DueUI for the first time, you'll be presented with
a Settings page that looks like the following:
[[img/Screenshot_Settings.png]]

|Setting Name|Parameter Name|Default Value|Description|
|---|---|---|---|
|Duet or DSF hostname or IP address|duet_host|||
|Duet Password|duet_password|"reprap"|
|DueUI config file URL|dueui_config_url||The URL of your dueui_config.json file.|
|Status poll interval|duet_poll_interval_1|1000|Interval at which the Duet's model is polled|
|Theme|theme_name|Cerulean|
|Debug Polling|duet_debug_polling_enabled|0 (off)|If set, you can use the browser's console to view the poll results in real time.  Not recommended.|
|Simulate GCode|dueui_settings_dont_send_gcode|0 (off)|If set, GCode commands will not be set to the Duet.|
|Test Mode|dueui_test_mode|0 (off)|If set, allows you to design and do limited testing of your layout without being connected to a Duet or SBC|
|Polling|duet_polling_enabled|0 (off)|Set for normal operation|

As each setting is changed, the value is saved in the browser's "session" storage.  As long
as you keep the tab open, the settings will survive across tab reloads.  If you want to save
the settings more permanently, click the "Save Settings" button.  This will save the settings
in the browsers "local" storage and will survive bwoser restarts.  To delete the settings and
start over, use your browser's "delete cookie" functionality.

The Settings page isn't the only way to set these parameters.  You can also set them as query parameters in the URL when you load DueUI.  For example, let's say you're operating in standalone mode and you installed DueUI on your Duet which has 192.168.0.222 as its IP address.  Let's also say that your dueui_config file is located on another web server.  You could enter the following URL in your browser's address bar:

```
http://192.168.0.222/dueui.html?dueui_config_url=http://<your_server>/dueui_config.json
```

There's even a third way to set the parameters... put them _in_ your dueui_config.json file.  Let's say you're hosting DueUI on your own web server and that's where your dueui_config.json file is as well.  If you follow the instructions at the top of the [[Configuration]] page to add the DueUISettings class to the top of your dueui_config.json file, you could enter the following URL in your browser's address bar to get both the layout configuration and teh settings in one go:
```
http://<your_web_server>?dueui_config_url=dueui_config.json
```

Here's the order in which settings are applied:
* The internal settings defaults are loaded.
* Then settings saved in the configurationjjson file are applied.
* Then settings saved in the browser's local (permanent) storage are applied.
* Then settings saved in the browser's session (tab) storage applied.
* Then settings specified in the browser query string are applied.

The _last_ setting applied wins. 

Here's the order in which configuration files are located. The search will stop
when a valid file is found.

* If the dueui_config_url starts with "http", that exact URL is retrieved and if
its not found, an error popup will be presented and you'l be taken to the Settings page.

* An attempt will be made to connect to the current duet_host.  If it's _not_ detected as
a Duet or a DSF, then it's probably an external web server...
    * If the dueui_config_url starts with "/", then the specified path will be
    retrieved from the current duet_host.
    * If the dueui_config_url doesn't start with "/", then the path is retrieved
    relative to the dueui.html page you initially loaded.
    * If we've still not found a config file, "dueui_config_default.json" is
    retrieved from the same directory as dueui.html.

* If duet_host _is_ detected as a Duet or DSF...
    * If the dueui_config_url starts with "/", then the specified path will be
    retrieved from the current duet_host relative to the Duet's root filesystem.
    Example: "/sys/duet_config.json".
    * If the dueui_config_url doesn't start with "/", the the specified file
    will be retrieved from the "/sys" directory.
    * If we've still not found a config file, "/sys/dueui_config_default.json"
    will be retrieved.

After all this, if we still haven't located a good config file, you'll get an error popup
and will be taken to the Settings page.
    
    
    
    






