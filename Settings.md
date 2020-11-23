## Settings

There are some DueUI settings, apart from layout configuration, that must be
configured like the hostname or IP address of the Duet or the SBC hosting
the DuetSoftwareFramework (DSF).

When you access DueUI for the first time, you'll be presented with
a Settings page that looks like the following:
[[img/Screenshot_Settings.png]]

|Setting Name|Parameter Name|Default Value|Description|
|---|---|---|---|
|Backend Type|backend_type||The type of installation: "standalone" for direct connection to a Duet board or "dsf" for a connection to an SBC hosting the DSF.|
|Duet or SBC hostname or IP address|duet_host|||
|Duet Password|duet_password|"reprap"|
|DueUI config file URL|dueui_config_url||The URL of your dueui_config.json file.|
|Polling Level 1 interval (ms)|duet_poll_interval_1|1000|Polling level 1 contains most of the frequently changing printer variables.  You can set it lower if you want more frequent UI updates but don't set it too low or your Duet might not be able to keep up. N/A for "dsf" mode.|
|Polling Level 2 interval (ms)|duet_poll_interval_2|0|There's no longer anything of interest in Polling level 2. N/A for "dsf" mode.|
|Polling Level 3 interval (ms)|duet_poll_interval_3|5000|Polling level 3 contains variables related to the currently printing file. N/A for "dsf" mode.|
|Theme|theme|Cerulean|
|Debug Polling|duet_debug_polling_enabled|0 (off)|If set, you can use the browser's console to view the poll results in real time.  Not recommended.|
|Simulate GCode|dueui_settings_dont_send_gcode|0 (off)|If set, GCode commands will not be set to the Duet.|
|Test Mode|dueui_test_mode|0 (off)|If set, allows you to design and do limited testing of your layout without being connected to a Duet or SBC|
|Polling|duet_polling_enabled|0 (off)|Set for normal operation|

The Settings page isn't the only way to set these parameters.  You can also set them as query parameters in the URL when you load DueUI.  For example, let's say you're operating in standalone mode and you installed DueUI on your Duet which has 192.168.0.222 as its IP address.  Let's also say that your dueui_config file is located on another web server.  You could enter the following URL in your browser's address bar:

```
http://192.168.0.222/dueui.html?backend_type=standalone&dueui_config_url=http://<your_server>/dueui_config.json
```

There's even a third way to set the parameters... put them _in_ your dueui_config.json file.  Let's say you're hosting DueUI on your own web server and that's where your dueui_config.json file is as well.  If you follow the instructions at the top of the [[Configuration]] page to add the DueUISettings class to the top of your dueui_config.json file, you could enter the following URL in your browser's address bar to get both the layout configuration and teh settings in one go:
```
http://<your_web_server>?dueui_config_url=dueui_config.json
```






