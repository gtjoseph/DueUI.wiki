## Installation

You have several options for installing DueUI:

### Install DueUI directly on your Duet2, Maestro, Duet3, Duet3-Mini, etc.
*  Download the latest DueUI zip file from https://github.com/gtjoseph/DueUI/releases.
*  Upload the zip file to your Duet using Duet Web Control (DWC) / File Management/ System / Upload Files.
*  Point your browser at http://<your_duet>/dueui.html

### Install DueUI on the SBC running the Duet Software Framework:
* It's now the same as installing on a Duet directly  Use the DWC to upload the DueUI zip file.
* Point your browser at http://<your_sbc>/dueui.html

### Install DueUI in the webserver environment of your choice:
DueUI doesn't have any active server-side components.  All it needs is a place where its files can be served to the browser.  Just unzip the DueUI zip file in the location of your choice and update your web server config to point to it.
