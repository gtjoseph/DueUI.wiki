Derived from [[Element]] -> [[Widget]] -> [[Button]]

A "status" widget is a specialized convenience widget derived from [[Button]]
which displays the current status of the printer.

[[img/status.png]]

You can easily create your ownusing [[Button]] and "state". 

```javascript
{
	"id": "status",
	"type": "status",
	"style": {
		"width": "15ch"
	}
}
```