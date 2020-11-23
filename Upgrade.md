## Please read these notes carefully!

## 3.2.0
There are no changes necessary to upgrade to 3.2.0 from 3.0.2.

## 3.0.2


### Changes

#### There are no more defaults!  
Because of the differences between combinations of devices,
RepRapFirmware versions, and the use of the Duet Software Framework,
it's no longer possible for me to code defaults for certain widgets.
Check the wiki page for each widget to see any changes you might
need. 

#### In Settings, you must select Backend Type  
You have to select `DSF` or `Non-DSF` to indicate whether you're running
a Single Board Computer(SBC) with the Duet Software Framework(DSF) running on it,
or are connecting directly to a Duet device.

#### The basic format of the config file has changed.  
   The format of the file has changed from a JSONP response format to
a standard Javascript Class.  To make the config parseable you have to make a few
simple changes.
     
```javascript
// The first line is now a class declaration
class DueUIConfig {

// Remove the double quotes around the top level
// element names and replace the ":" with an "="
	dueui_content = {
		"id": "dueui",
		"type": "tabbed_panel",
		
		/* All content goes here */
// Replace the ',' at the end of the dueui_config
// section with a ';'		
	};

// Same for status_map	
	status_map = {
		/* Map of status codes to display names */
	};
// End with just a single '}' instead of '})'	
}
```  
  The content of the dueui_content and status_map objects requires no further reformatting.  
  Read the [[Configuration Overview|Configuration]] page for more information.

#### The machine state (status) has been renamed to "state"  
   For instance, `${status.params.atxPower}` must change to
   `${state.params.atxPower}`.  You should be able to do a global replace
   of "status." to "state.".

#### Widget style and actions based on state have been changed  
**Old**
```javascript
"state": {
	"field": "${status.params.atxPower}",
	"classes": [
		"btn btn-danger",
		"btn btn-success"
	]
},
"actions_type": "state",
"actions": [
	[
		{"type": "gcode", "gcode": "M80", "label": "Power ON"},
		{"type": "log", "severity": "I", "value": "Power ON"}
	],
	[
		{"type": "gcode", "gcode": "M81", "label": "Power OFF"},
		{"type": "log", "severity": "I", "value": "Power OFF"}
	]
]
```
**New**
```javascript
"state": {
	"states": [
		{ "state": false, "classes": "btn-danger", "value": "ATX is<br>Off",
			"actions": {"type": "gcode", "gcode": "M80", "message": "Power ON"}
		},
		{ "state": true, "classes": "btn-success", "value": "ATX is<br>On",
			"actions": {"type": "gcode", "gcode": "M81", "message": "Power OFF"}
		}
	],
	"field": "${state.state.atxPower}"
},
```
You'll notice that the state related actions are now combined into the `state` object.


#### Actions have been rearranged slightly  
**Old**
```javascript      
"actions_type": "choose",
"actions": [
	{"type": "gcode", "gcode": "M666 Something", "label": "Send M666" },
	{"type": "gcode", "gcode": "M666 Something Else", "label": "Send M666 Else" },
]
```
**New**
```javascript      
"actions_chooser": [
	{"type": "gcode", "gcode": "M666 Something", "label": "Send M666" },
	{"type": "gcode", "gcode": "M666 Something Else", "label": "Send M666 Else" },
],
```
Nothing complicated.

### Problems?
Check the wiki page for the widget you're having issue with.
