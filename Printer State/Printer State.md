These are the state objects returned from either RepRap Firmware or the
Duet Software Framework depending on what your installation looks like.  If
you're running a Duet2/Maestro or a Duet3 in standalone mode, you'll get
an object that _should_ be the same as what you'd get if you're running a
Duet3 with the DSF on a SBC.  There _have_ been discrepencies in the past
but I believe they are the same now.

Whichever you have, the purpose is the same...to convey the state of the
printer.  You can display the values in the objects, use them to determine
state, use them to control style, etc.

Each sample is expressed in JSON format.  If you're not familiar with JSON,
[w3schools](https://w3schools.com) has a good intro at
[What Is JSON](https://www.w3schools.com/whatis/whatis_json.asp).

[[RRF 3.1 DSF|State RRF 3.1 DSF]]

[[RRF 3.1 Standalone|State RRF 3.1 Standalone]]

To get a live copy of your own...
* Standalone: http://<your_duet>/rr_model?flags=d10
* SBC/DSF: http://<your_sbc>/machine/status

Neither will be formatted nicely but you can use one of the many web-based
JSON formatters or run it through `json_pp` on Linux.

Most of the examples in the documentation use the Duet3/DSF state object
because that's what I happen to be running right now.

#### Usage

To use the value of a state object field in your config file, you'd reference it
by enclosing the name in '${}'.  For instance, if you wanted to reference
the "atxPower" field, you'd specify it as follows:
`"${state.state.atxPower}"`

You aren't limited to just using the plain value.  Anything specified between
the `{` and `}` is interpreted as Javascript so let's say you wanted to display
your bed temperature and force it to always have 1 digit after the decimal point.
You could use `"${state.heat.heaters[0].current.toFixed(1)}"`.  Maybe you wanted to
convert a "0" or "1" to "Off" or "On": `"${state.state.atxPower ? 'On' : 'Off'}"`.

