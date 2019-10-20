Derived from [[Element]] -> [[Panel]]

The "jog" widget is probably the most complicated composite widget there is
so pay attention. :)

[[img/jog_x.png]]

The "jog" widget itself is the row of horizontal buttons.  The companion widgets
are important though.
* A "[[label]]" widget for "X Speed".
* A "[[select]]" widget that controls the speed of the moves.
* A "[[button]]" widget that controls the movement scale.
* A "[[select]]" widget that controls endstop sensing.

### jog

```javascript
{
	/*
	 * All attributes of Element and Panel apply here
	 */

	"id": "jog_x",
	"type": "jog",
	
	/* The defaults for the movement buttons */
	"element_defaults": {
		"style": {
			"width": "5ch",
			"height": "2em",
			"padding": "5px",
			"margin": "5px"
		}
	},
	
	/* The GCode axis designator */
	"axis": "X",
	
	/*
	 * The command to send when a button is clicked.
	 * M120: Save state
	 * G91: Relative movements
	 * G1...: The move.  
	 *** axis: The axis specified above.
	 *** position: The value of the button clicked.
	 *** speed: The current value of the speed select widget.
	 *** sense: The current value of the endstop sense select widget.
	 * M121: Restore state
	 *
	 * This is the default jog command so you don't need to specify it
	 * unless you need to change it.
	 */ 
	"jog_command": "M120;G91;G1 ${axis}${position} F${speed} ${sense};M121",
	
	/*
	 * The values to assign to the buttons.  There's an outer array and
	 * several inner arrays.  Each of the inner arrays is a set of values
	 * that create the buttons.  You change which inner array is active by
	 * sending this widget the DUEUI.EVENTS.JOG_SCALE event.  Each time
	 * the event is received, the next inner array becomes active.  After the
	 * last one, the first one becomes active again.  You can also select a
	 * specific scale if needed.  See the example below.
	 *
	 * Notice that the middle button is just a blank ("&nbsp").  It doesn't have
	 * to be.  It just makes the widget look nicer.  If the value isn't a number
	 * clicking on it does nothing. 
	 */ 
	"values": [
		[-50,-25,-10,-5,-1,"&nbsp",1,5,10,25,50],
		[-100,-50,-25,-10,-1,"&nbsp",1,10,25,50,100],
		[-400,-300,-200,-100,-50,"&nbsp",50,100,200,300,400],
		[-1.0,-0.5,-0.2,-0.1,-0.05,"&nbsp",0.05,0.1,0.2,0.5,1]
	],
	
	/* How do yo want the buttons laid out? */
	"orientation": "horizontal"
}
```

### speed

In this example, the widget that controls the speed of the moves is a [[select]]
box.  You don't have to use a drop down though.  In the end, all that
matters is that you send a DUEUI.EVENTS.JOG_SPEED event to the jog widget with
the speed.  This is directly passed as the `F` parameter in the `G1` command
so it MUST be in mm/minute.

```javascript
{
	"id": "jog_x_speed",
	"type": "select",
	
	/*
	 * Notice the difference between the labels and values.
	 * The labels can be anything you want but the values MUST
	 * be in mm/minute.
	 */
	"options": [
		{"label": "10", "value": 600},
		{"label": "20", "value": 1200},
		{"label": "30", "value": 1800},
		{"label": "60", "value": 3600},
		{"label": "90", "value": 5400},
		{"label": "120", "value": 7200}
	],
	
	/* Automatically perform the actions when the selection changes */
	"submit_on_change": true,
	
	/*
	 * We're actually going to perform 2 actions whenever the select box
	 * changes.  The first action saves the new value in the DueUI settings
	 * so that the next time you open DueUI, the last value is restored.
	 * The second action sends the new value to the jog widget.
	 * Both actions have "fire_on_startup" set so that the last value is
	 * restored, and so that the jog widget is initialized with the last value.
	 */ 
	"actions": [
		{"type": "setting", "setting": "jog_x_speed", "fire_on_startup": true},
		{"type": "event", "event": DUEUI.EVENTS.JOG_SPEED,
			"target": "#jog_x", "fire_on_startup": true}
	]
	
	/*
	 * Oh, If you're not using a select box and want to set the speed, you can 
	 * set a "value" on the event as follows:
	 */
	"actions": [
		{"type": "event", "event": DUEUI.EVENTS.JOG_SPEED, "value": 6000,
			"target": "#jog_x", "fire_on_startup": true}
	]
}
```

### scale

A simple [[button]] that sends the DUEUI.EVENTS.JOG_SCALE event to the jog widget.
Click the button and the jog widget will cycle to the next set of button values.

```javascript
{
	"id": "jog_x_scale",
	"type": "button",
	"value": "+/-",
	"style": {
		"width": "5ch",
		"height": "2em",
		"padding": "5px",
		"margin": "5px"
	},
	"actions": {"type": "event", "event": DUEUI.EVENTS.JOG_SCALE,
		"target": "#jog_x"}
	
	/* 
	 * Like above, you can set the scale explicitly if you want to use something
	 * other than a simple toggle button.
	 * All arrays are "zero" based so sending 0 will select the jog widget's
	 * first inner array.
	 */
	"actions": {"type": "event", "event": DUEUI.EVENTS.JOG_SCALE,
		"value": 0, "target": "#jog_x"}
}
```

### sense

The "sense" widget is another [[select]] widget that directly controls
the `H` parameter sent in the `G1` command.

```javascript
{
	"id": "jog_endstop_sense",
	"type": "select",

	"options": [
		{ "value": "H0", "label": "Ignore Endstops"},
		{ "value": "H1", "label": "Sense Endstops"},
		{ "value": "H2", "label": "Individual Motors"},
		{ "value": "H3", "label": "Sense Length (delta only)"}
	],
	
	"submit_on_change": true,
	
	/*
	 * We're going to save the current value as above but this widget is
	 * going to control the endstop sensing for multiple jog widgets.
	 * In this case, the "target" has a comma-separated list of widget ids
	 * to which the event will be sent.  You can certainly create a separate
	 * select widget for each axis if you choose. 
	 */
	"actions": [
		{"type": "setting", "setting": "jog_endstop_sense", "fire_on_startup": true},
		{"type": "event", "event": "jog_sense",
			"target": "#jog_x,#jog_y,#jog_z,#jog_e", "fire_on_startup": true}
	]
}
```

### Controlling direction and button order

The buttons are assigned values from left to right and bottom to top.
This snippet will produce a vertical column of buttons where the negative
numbers are at the bottom.

```javascript
{
	"axis": "Y",
	"values": [
		[50,25,10,5,1,"&nbsp",-1,-5,-10,-25,-50],
		[100,50,25,10,1,"&nbsp",-1,-10,-25,-50,-100],
		[400,300,200,100,50,"&nbsp",-50,-100,-200,-300,-400],
		[1.0,0.5,0.2,0.1,0.05,"&nbsp",-0.05,-0.1,-0.2,-0.5,-1]
	],
	"direction": "column"
}
```
[[img/jog_y.png]]

If you have a printer where the XY gantry moves UP to increase the Z position,
you might want the jog widget laid out the same way.

[[img/jog_y.png]]

Clicking one of the upper buttons increases Z and moves the gantry up.

What if you have a printer where the XY gantry is stationary and the bed
moves _down_ to increase Z?  You could use the same button ordering but if
you're like me, clicking an upper button to move the bed down is awkward.
This might be better...

[[img/jog_z.png]]

So how do you get that?

```javascript
{
	"axis": "Z",
	"values": [
		[-50,-25,-10,-5,-1,"&nbsp",1,5,10,25,50],
		[-100,-50,-25,-10,-1,"&nbsp",1,10,25,50,100],
		[-400,-300,-200,-100,-50,"&nbsp",50,100,200,300,400],
		[-1.0,-0.5,-0.2,-0.1,-0.05,"&nbsp",0.05,0.1,0.2,0.5,1]
	],
	"direction": "column",
}

```

### Extruder

An extruder is just another axis to the jog widget.

### Baby Steps

You can also use a jog widget to control baby stepping.

```javascript
{
	"id": "babystep_z",
	"type": "jog",
	"button_defaults": {
		"style": {
			"width": "5ch",
			"height": "2em",
			"padding": "5px",
			"margin": "5px"
		}
	},
	"axis": "Z",
	
	/*
	 * The button values should look familiar but if you'll notice,
	 * the center button isn't just a blank button ("&nbsp"), it's actually
	 * a button widget that clears the baby stepping!
	 */
	"values": [
		[-1.0,-0.5,-0.2,-0.1,-0.05,{
			"type": "button",
			"id": "babystep_reset",
			"value": "Clr",
			"label": "Clr",
			"actions": {"type": "gcode", "gcode": "M290 R0 S0;M290", "get_reply": true}
		},0.05,0.1,0.2,0.5,1]
	],
	
	/*
	 * The jog_command is an M290 to set the baby stepping followed
	 * by a plain M290 which reports the current value.
	 */ 
	"jog_command": "M290 ${axis}${position} R1;M290",
	
	"direction": "column"
}
```

### Speed and Extrusion Adjustment

Yep, you can use a jog widget to control those as well.

```javascript
{
	"id": "speed_override",
	"type": "jog",
	
	/*
	 * The button values should look familiar but if you'll notice,
	 * the center button isn't just a blank button ("&nbsp"), it's actually
	 * a "100" to set it back to 100%.
	 */
	"values": [
		[125,110,105,101,100,99,95,90,75]
	],
	
	/*
	 * The jog_command is an M220 to set the speed override followed
	 * by a plain M220 which reports the current value.
	 */ 
	"jog_command": "M220 S${position} ; M220",
	
	"direction": "column"
}
```
 




  




