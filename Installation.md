## Installation

You have several options for installing DueUI:

### Don't install it.  Run it from the web!

If your display device is connected to the Internet, you don't have to install
any software at all.  Just go to the [DueUI Online](http://dueui.org/v3) website!.
http://dueui.org/v3 hosts the DueUI 3.x software only. 
Your settings are always stored locally in your browser and your
config file is located on your Duet or SBC.  All communication with
your printer travels directly between your browser
and your printer.  No data is EVER sent to [DueUI Online](http://dueui.org/).

### Install DueUI on your Duet2, Maestro or Duet3 in standalone mode:
*  Download the latest DueUI Standalone zip file from https://github.com/gtjoseph/DueUI/releases.  Use the file named: DueUI-Standalone-x.x.x.zip.
*  Upload the zip file to your Duet using Duet Web Control (DWC) / File Management/ System / Upload Files.
*  Point your browser at http://<your_duet>/dueui.html

### Install DueUI on the SBC running the Duet Software Framework:
*  Log into an SSH session on the SBC.
*  Download the latest DueUI zip file for the DSF from https://github.com/gtjoseph/DueUI/releases with the following command: 
`wget https://github.com/gtjoseph/DueUI/releases/DueUI-DSF-x.x.x.zip`
*  Navigate to /opt/dsf/sd/www/
*  Unzip the downloaded file. 
*  Point your browser at http://<your_sbc>/dueui

### Install DueUI in the webserver environment of your choice:
DueUI doesn't have any active server-side components.  All it needs is
a place where its files can be served to the browser.

### Install DueUI on an Android tablet
This option is no longer supported.  It was too hard to maintain.
You can still use your tablet's browser though, just like you'd use
a desktop browser.
