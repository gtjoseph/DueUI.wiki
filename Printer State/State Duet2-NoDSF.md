This is a sample state object from a Duet2 without the DuetSoftwareFramework
as of 2019-10-20.

```json
"state": {
   "axes" : 3,
   "axisNames" : "XYZ",
   "coldExtrudeTemp" : 160,
   "coldRetractTemp" : 90,
   "compensation" : "None",
   "controllableFans" : 25,
   "coords" : {
      "axesHomed" : [
         0,
         0,
         0
      ],
      "extr" : [
         0
      ],
      "machine" : [
         0,
         0,
         0
      ],
      "wpl" : 1,
      "xyz" : [
         0,
         0,
         0
      ]
   },
   "currentLayer" : 0,
   "currentLayerTime" : 0,
   "currentTool" : -1,
   "endstops" : 2,
   "extrRaw" : [
      0
   ],
   "filePosition" : 0,
   "firmwareName" : "RepRapFirmware for Duet 2 WiFi/Ethernet",
   "firstLayerDuration" : 0,
   "firstLayerHeight" : 0,
   "fractionPrinted" : 0,
   "geometry" : "coreXY",
   "mcutemp" : {
      "cur" : 27.6,
      "max" : 33.5,
      "min" : 22.9
   },
   "mode" : "FFF",
   "mountedVolumes" : 1,
   "name" : "duet0",
   "params" : {
      "atxPower" : 0,
      "babystep" : 0,
      "extrFactors" : [
         100
      ],
      "fanNames" : [
         "PartCooling",
         "HotEnd",
         "",
         "Bed LED",
         "Main LED",
         "",
         "",
         "",
         "",
         "",
         "",
         ""
      ],
      "fanPercent" : [
         0,
         100,
         0,
         0,
         0,
         -100,
         -100,
         -100,
         -100,
         -100,
         -100,
         -100
      ],
      "speedFactor" : 100
   },
   "printDuration" : 0,
   "probe" : {
      "height" : 0,
      "threshold" : 500,
      "type" : 5
   },
   "sensors" : {
      "fanRPM" : [
         -1,
         -1,
         -1,
         -1,
         -1,
         -1,
         -1,
         -1,
         -1,
         -1,
         -1,
         -1
      ],
      "probeValue" : 0
   },
   "seq" : 93,
   "speeds" : {
      "requested" : 0,
      "top" : 0
   },
   "status" : "O",
   "tempLimit" : 290,
   "temps" : {
      "bed" : {
         "active" : 0,
         "current" : -273.1,
         "heater" : 0,
         "standby" : 0,
         "state" : 0
      },
      "current" : [
         -273.1,
         -273.1,
         19.6,
         -273.1,
         -273.1,
         -273.1,
         -273.1,
         -273.1,
         -273.1,
         -273.1
      ],
      "extra" : [
         {
            "name" : "*Bed",
            "temp" : -273.1
         },
         {
            "name" : "*HotEnd",
            "temp" : 19.6
         },
         {
            "name" : "*Ambient",
            "temp" : 84.6
         }
      ],
      "names" : [
         "Bed",
         "",
         "HotEnd",
         "",
         "",
         "",
         "",
         "",
         "",
         ""
      ],
      "state" : [
         0,
         0,
         0,
         0,
         0,
         0,
         0,
         0,
         0,
         0
      ],
      "tools" : {
         "active" : [
            [
               -273.1
            ]
         ],
         "standby" : [
            [
               160
            ]
         ]
      }
   },
   "time" : 436770,
   "timesLeft" : {
      "filament" : 0,
      "file" : 0,
      "layer" : 0
   },
   "tools" : [
      {
         "axisMap" : [
            [
               0
            ],
            [
               1
            ]
         ],
         "drives" : [
            0
         ],
         "fans" : 1,
         "filament" : "PLA",
         "heaters" : [
            2
         ],
         "name" : "HE1",
         "number" : 0,
         "offsets" : [
            0,
            0,
            0
         ]
      }
   ],
   "totalAxes" : 3,
   "vin" : {
      "cur" : 1.8,
      "max" : 1.8,
      "min" : 1.6
   },
   "volumes" : 2,
   "warmUpDuration" : 0
}
```
