# Welcome to DueUI 3.0

This is a lightweight user interface for the Duet family of 3D printing
electronics.  For more information on the Duet products, visit
http://duet3d.com and the forums at http://forum.duet3d.com.

This user interface is not meant to replace the full fledged
[DuetWebControl (DWC)](https://github.com/chrishamm/DuetWebControl)
interface but rather to complement it.  I needed something more
compact, kind of like the PanelDue user interface and had started
looking at ways to make the PanelDue more user-customizable.
Unfortunately, while the PanelDue is great at what it does, trying to develop
a framework that would let it be more customizable without recompiling
the firmware every time just wasn't feasable.  It then dawned on me 
that 7" Android tablets with serviceable browsers were ridiculously cheap
so I started down the road of creating a custmizable widget based
user interface that could run on any modern browser:  The DueUI.

### Sample Screens:

[[img/Screenshot_Print.png]]

[[img/Screenshot_Movement.png]]

[[img/Screenshot_Heightmap.png]]

[[img/Screenshot_Control.png]]

#### Everything on the screens above is user-customizable:

* **Widgets**
* **Labels**
* **Colors**
* **Placement**
* **Number of panels**

In fact, with no customization, all you'll get is a settings panel. :)

Here's a screen that was created by user 'thwe' on the
Duet Forums.  
[[img/thwe_homescreen.jpg]]

It doesn't look much like mine does it?  He implemented that
solely using the config file.

### Installation

* Don't install it.  Run it from the web.

	If your display device is connected to the Internet, you don't have to install
any software at all.  Just go to the [DueUI Online](http://dueui.org/v3) website!.
http://dueui.org/v3 hosts the DueUI 3.0 software only. 
Your settings are always stored locally in your browser and your
config file is located on your Duet or SBC.  All communication with
your printer travels directly between your browser
and your printer.  No data is EVER sent to [DueUI Online](http://dueui.org/).

* Install DueUI on your Duet2, Maestro or Duet3 in standalone mode:
	*  Download the latest DueUI Standalone zip file from https://github.com/gtjoseph/DueUI/releases
	   Use the file named: DueUI-Standalone-x.x.x.zip.
	*  Upload the zip file to your Duet using Duet Web Control (DWC) / File Management/ System / Upload Files.
	*  Point your browser at http://<your_duet>/dueui.html

* Install DueUI on the SBC running the Duet Software Framework:
	*  Log into an SSH session on the SBC.
	*  Download the latest DueUI zip file for the DSF from https://github.com/gtjoseph/DueUI/releases

     `wget https://github.com/gtjoseph/DueUI/releases/DueUI-DSF-x.x.x.zip`
     
	*  Navigate to /opt/dsf/sd/www/
	*  Unzip the downloaded file. 
	*  Point your browser at http://<your_sbc>/dueui

* Install DueUI in the webserver enviuronment of your choice

   DueUI doesn't have any active server-side components.  All it needs is
a place where its files can be served to the browser.

* Install DueUI on an Android tablet

   Download the APK from http://dueui.org/v3/DueUI.apk and install it.
   It's just a simple wrapper around the Android WebView.  You can
   configure it to load DueUI from any of the above installation locations.


### Configuration

* [[Printer State]]: These are the state objects provided by RepRap Firmware (RRF)
directly or by the Duet Software Framework (DSF) running on a Single
Board Computer (SBC). The configuration depends on them so you should familiarize yourself
with them before attempting to create a configuration. 
* [[Configuration]]: General information about the configuration process and
details of all of the objects and capabilities of DueUI.

### First Start

Regardless of how you installed DueUI, when you connect to it for the first
time from a browser, you'll get the following settings screen:

[[img/Screenshot_Settings.png]]

* **Backend Type**: Select either:
  * **Standalone** for any Duet in standalone mode.  I.E.  No SBC/DSF.
  * **DSF** for a Duet contriolled with an SBC and the DSF.
* **Duet hostname or IP address**: This is the hostname or
IP address of the Duet or the SBC/DSF.
* **Duet password**: If you've set a password with `M551`, enter it here otherwise
leave it blank or at "reprap".
* **DueUI config file URL**:  The DueUI config file doesn't have to
reside on the Duet, or SBC/DSF, or even on the server that hosts DueUI.  Most folks will
have it there though.  You can leave it blank if your config file is at 
`/sys/dueui_config.json` on either the Duet or SBC/DSF.  Otherwise specify
the full URL.
* **Status poll intervals**: In Non-DSF mode, DueUI has to poll the Duet
to get status information.  These fields control the interval.
Beware!  Polling consumes resources from the Duet itself and each instance of the
DWC and DueUI has to poll when not in DSF mode.  If you're going to have mutiple
clients running at the same time, you may wish to increase the intervals.
The intervals will be hidden if then "DSF" backend is selected.
  * **Level 1**: This level has most of the status information in it
  and should be polled between every 500 and 1000 milliseconds.
  * **Level 2**: For testing purposes.  Leave at "0" (disabled).
  * **Level 3**: Contains the print status info like elapsed times.  Between 2000 and 5000 milliseconds is usually fine.
* **Theme**:  Select a pleasing theme from the drop down
* **Debug Polling**:  Enabling this causes the status messages to be dumped to the browser's
JavaScript console.  Leave this disabled unless you need it.
* **Simulate GCode**: This is NOT the same as simulating a print.  It simply
tells DueUI to send GCode commands to the console and NOT to the Duet.  This is
useful for checking the commands sent from widget actions.
* **Polling**: Turns the polling and processing of status messages on or off.
You can turn polling off without refreshing but if you turn it on again, you'll
need to refresh to avtivate it.

