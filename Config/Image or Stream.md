Derived from [[Element]] -> [[Widget]]

"Image" isn't just for still images.  It's also
used for embedding Motion JPEG (MJPEG) video streams! 

Here's an example of how to display a 640x480
stream from "ustreamer".  

```javascript
{
	"id": "video_html",
	"type": "image",
	"src": "http://duet3:8080/stream",
	"style": {
		"width": "640px",
		"height": "420px",
		"border": "2px solid red",
	}
},

```

If you want to stream video in other formats,
use the [[HTML]] widget and construct your
own "<video>" element.  There are too many
variations for me to create a specific widget
for it.
