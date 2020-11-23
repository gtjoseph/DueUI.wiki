This is a sample state object from a Duet3 / DuetSoftwareFramework
installation as of 2020-01-19.

```
{
   "result" : {
      "channels" : {
         "autoPause" : {
            "compatibility" : 1,
            "feedrate" : 50.000004,
            "lineNumber" : 0,
            "relativeExtrusion" : true,
            "relativePositioning" : false,
            "stackDepth" : 1,
            "usingInches" : false,
            "volumetricExtrusion" : false
         },
         "aux" : {
            "compatibility" : 1,
            "feedrate" : 50.000004,
            "lineNumber" : 0,
            "relativeExtrusion" : true,
            "relativePositioning" : false,
            "stackDepth" : 1,
            "usingInches" : false,
            "volumetricExtrusion" : false
         },
         "codeQueue" : {
            "compatibility" : 1,
            "feedrate" : 50.000004,
            "lineNumber" : 0,
            "relativeExtrusion" : true,
            "relativePositioning" : false,
            "stackDepth" : 1,
            "usingInches" : false,
            "volumetricExtrusion" : false
         },
         "daemon" : {
            "compatibility" : 1,
            "feedrate" : 50.000004,
            "lineNumber" : 0,
            "relativeExtrusion" : false,
            "relativePositioning" : false,
            "stackDepth" : 1,
            "usingInches" : false,
            "volumetricExtrusion" : false
         },
         "file" : {
            "compatibility" : 1,
            "feedrate" : 50.000004,
            "lineNumber" : 0,
            "relativeExtrusion" : true,
            "relativePositioning" : false,
            "stackDepth" : 1,
            "usingInches" : false,
            "volumetricExtrusion" : false
         },
         "http" : {
            "compatibility" : 1,
            "feedrate" : 50.000004,
            "lineNumber" : 0,
            "relativeExtrusion" : true,
            "relativePositioning" : false,
            "stackDepth" : 1,
            "usingInches" : false,
            "volumetricExtrusion" : false
         },
         "lcd" : {
            "compatibility" : 1,
            "feedrate" : 50.000004,
            "lineNumber" : 0,
            "relativeExtrusion" : true,
            "relativePositioning" : false,
            "stackDepth" : 1,
            "usingInches" : false,
            "volumetricExtrusion" : false
         },
         "spi" : {
            "compatibility" : 1,
            "feedrate" : 50.000004,
            "lineNumber" : 0,
            "relativeExtrusion" : true,
            "relativePositioning" : false,
            "stackDepth" : 1,
            "usingInches" : false,
            "volumetricExtrusion" : false
         },
         "telnet" : {
            "compatibility" : 2,
            "feedrate" : 50.000004,
            "lineNumber" : 0,
            "relativeExtrusion" : true,
            "relativePositioning" : false,
            "stackDepth" : 1,
            "usingInches" : false,
            "volumetricExtrusion" : false
         },
         "usb" : {
            "compatibility" : 2,
            "feedrate" : 50.000004,
            "lineNumber" : 0,
            "relativeExtrusion" : true,
            "relativePositioning" : false,
            "stackDepth" : 1,
            "usingInches" : false,
            "volumetricExtrusion" : false
         }
      },
      "directories" : {
         "filaments" : "0:/filaments",
         "gCodes" : "0:/gcodes",
         "macros" : "0:/macros",
         "menu" : "0:/menu",
         "system" : "0:/sys",
         "www" : "0:/www"
      },
      "electronics" : {
         "expansionBoards" : [],
         "firmware" : {
            "date" : "2020-01-17b3",
            "name" : "RepRapFirmware for Duet 3 MB6HC v0.6 or 1.0",
            "version" : "3.01-beta1+1"
         },
         "mcuTemp" : {
            "current" : 35.7,
            "max" : 35.9,
            "min" : 33.1
         },
         "name" : "Duet 3 MB6HC",
         "processorID" : null,
         "revision" : "0.6",
         "shortName" : "MB6HC",
         "type" : "duet3",
         "vIn" : {
            "current" : 25.3,
            "max" : 25.5,
            "min" : 25.2
         },
         "version" : "1.2.3.1"
      },
      "fans" : [
         {
            "blip" : 0.1,
            "frequency" : null,
            "inverted" : false,
            "max" : 1,
            "min" : 0,
            "name" : "PartCooling",
            "pin" : null,
            "rpm" : null,
            "thermostatic" : {
               "control" : false,
               "heaters" : [],
               "temperature" : null
            },
            "value" : 0
         },
         {
            "blip" : 0.1,
            "frequency" : null,
            "inverted" : false,
            "max" : 1,
            "min" : 0,
            "name" : "HotEnd",
            "pin" : null,
            "rpm" : null,
            "thermostatic" : {
               "control" : true,
               "heaters" : [],
               "temperature" : null
            },
            "value" : 1
         },
         {
            "blip" : 0.1,
            "frequency" : null,
            "inverted" : false,
            "max" : 1,
            "min" : 0,
            "name" : "Bed LED",
            "pin" : null,
            "rpm" : null,
            "thermostatic" : {
               "control" : false,
               "heaters" : [],
               "temperature" : null
            },
            "value" : 0
         },
         {
            "blip" : 0.1,
            "frequency" : null,
            "inverted" : false,
            "max" : 1,
            "min" : 0,
            "name" : "Front LED",
            "pin" : null,
            "rpm" : null,
            "thermostatic" : {
               "control" : false,
               "heaters" : [],
               "temperature" : null
            },
            "value" : 0
         }
      ],
      "heat" : {
         "beds" : [
            {
               "active" : [
                  70
               ],
               "heaters" : [
                  0
               ],
               "name" : null,
               "standby" : [
                  55
               ]
            }
         ],
         "chambers" : [],
         "coldExtrudeTemperature" : 160,
         "coldRetractTemperature" : 90,
         "extra" : [
            {
               "current" : 22.6,
               "name" : "*Bed",
               "sensor" : null,
               "state" : null
            },
            {
               "current" : 22.4,
               "name" : "*HotEnd",
               "sensor" : null,
               "state" : null
            },
            {
               "current" : 22.4,
               "name" : "*Bed Check",
               "sensor" : null,
               "state" : null
            },
            {
               "current" : 21.8,
               "name" : "*Ambient",
               "sensor" : null,
               "state" : null
            }
         ],
         "heaters" : [
            {
               "current" : 22.6,
               "max" : 290,
               "model" : {
                  "customPID" : false,
                  "d" : 0,
                  "deadTime" : null,
                  "gain" : null,
                  "i" : 0,
                  "maxPwm" : null,
                  "p" : 0,
                  "standardVoltage" : null,
                  "timeConstant" : null,
                  "usePID" : true
               },
               "name" : "Bed",
               "sensor" : 0,
               "state" : 0
            },
            {
               "current" : 22.4,
               "max" : 290,
               "model" : {
                  "customPID" : false,
                  "d" : 0,
                  "deadTime" : null,
                  "gain" : null,
                  "i" : 0,
                  "maxPwm" : null,
                  "p" : 0,
                  "standardVoltage" : null,
                  "timeConstant" : null,
                  "usePID" : true
               },
               "name" : "HotEnd",
               "sensor" : 1,
               "state" : 0
            }
         ]
      },
      "httpEndpoints" : [
         {
            "endpointType" : "GET",
            "namespace" : "custom-http-endpoint",
            "path" : "demo",
            "unixSocket" : "/var/run/dsf/custom-http-endpoint/demo-GET.sock"
         }
      ],
      "job" : {
         "duration" : null,
         "extrudedRaw" : [],
         "file" : {
            "filament" : [],
            "fileName" : null,
            "firstLayerHeight" : 0,
            "generatedBy" : "",
            "height" : 0,
            "lastModified" : null,
            "layerHeight" : 0,
            "numLayers" : null,
            "printTime" : 0,
            "simulatedTime" : 0,
            "size" : 0
         },
         "filePosition" : null,
         "lastFileAborted" : false,
         "lastFileCancelled" : false,
         "lastFileName" : null,
         "lastFileSimulated" : false,
         "layer" : null,
         "layerTime" : null,
         "layers" : [],
         "timesLeft" : {
            "filament" : null,
            "file" : null,
            "layer" : null
         },
         "warmUpDuration" : null
      },
      "lasers" : [],
      "messageBox" : {
         "axisControls" : [],
         "message" : null,
         "mode" : null,
         "seq" : 0,
         "title" : null
      },
      "messages" : [],
      "move" : {
         "axes" : [
            {
               "drives" : [
                  0
               ],
               "homed" : true,
               "letter" : "X",
               "machinePosition" : 250,
               "max" : 460,
               "maxEndstop" : 0,
               "maxProbed" : false,
               "min" : 0,
               "minEndstop" : 0,
               "minProbed" : false,
               "visible" : true
            },
            {
               "drives" : [
                  1
               ],
               "homed" : true,
               "letter" : "Y",
               "machinePosition" : 100,
               "max" : 450,
               "maxEndstop" : 1,
               "maxProbed" : false,
               "min" : 0,
               "minEndstop" : 1,
               "minProbed" : false,
               "visible" : true
            },
            {
               "drives" : [
                  2
               ],
               "homed" : true,
               "letter" : "Z",
               "machinePosition" : 5,
               "max" : 465,
               "maxEndstop" : 2,
               "maxProbed" : false,
               "min" : 0,
               "minEndstop" : 2,
               "minProbed" : false,
               "visible" : true
            }
         ],
         "babystepZ" : 0,
         "compensation" : "Mesh",
         "currentMove" : {
            "requestedSpeed" : 0,
            "topSpeed" : 0
         },
         "currentWorkplace" : 0,
         "drives" : [
            {
               "acceleration" : 3600,
               "current" : 1750,
               "maxSpeed" : 266.67,
               "microstepping" : {
                  "interpolated" : true,
                  "value" : 16
               },
               "minSpeed" : 10,
               "position" : 250
            },
            {
               "acceleration" : 3600,
               "current" : 1750,
               "maxSpeed" : 266.67,
               "microstepping" : {
                  "interpolated" : true,
                  "value" : 16
               },
               "minSpeed" : 10,
               "position" : 100
            },
            {
               "acceleration" : 150,
               "current" : 1750,
               "maxSpeed" : 20,
               "microstepping" : {
                  "interpolated" : true,
                  "value" : 16
               },
               "minSpeed" : 10,
               "position" : 5
            },
            {
               "acceleration" : 500,
               "current" : 0,
               "maxSpeed" : 100,
               "microstepping" : {
                  "interpolated" : true,
                  "value" : 16
               },
               "minSpeed" : 15,
               "position" : 0
            },
            {
               "acceleration" : 500,
               "current" : 0,
               "maxSpeed" : 100,
               "microstepping" : {
                  "interpolated" : true,
                  "value" : 16
               },
               "minSpeed" : 15,
               "position" : null
            },
            {
               "acceleration" : 500,
               "current" : 0,
               "maxSpeed" : 100,
               "microstepping" : {
                  "interpolated" : true,
                  "value" : 16
               },
               "minSpeed" : 15,
               "position" : null
            },
            {
               "acceleration" : 500,
               "current" : 0,
               "maxSpeed" : 100,
               "microstepping" : {
                  "interpolated" : true,
                  "value" : 16
               },
               "minSpeed" : 15,
               "position" : null
            },
            {
               "acceleration" : 500,
               "current" : 0,
               "maxSpeed" : 100,
               "microstepping" : {
                  "interpolated" : true,
                  "value" : 16
               },
               "minSpeed" : 15,
               "position" : null
            },
            {
               "acceleration" : 500,
               "current" : 0,
               "maxSpeed" : 100,
               "microstepping" : {
                  "interpolated" : true,
                  "value" : 16
               },
               "minSpeed" : 15,
               "position" : null
            },
            {
               "acceleration" : 500,
               "current" : 0,
               "maxSpeed" : 100,
               "microstepping" : {
                  "interpolated" : true,
                  "value" : 16
               },
               "minSpeed" : 15,
               "position" : null
            },
            {
               "acceleration" : 250,
               "current" : 0,
               "maxSpeed" : 20,
               "microstepping" : {
                  "interpolated" : true,
                  "value" : 16
               },
               "minSpeed" : 2,
               "position" : null
            },
            {
               "acceleration" : 250,
               "current" : 0,
               "maxSpeed" : 20,
               "microstepping" : {
                  "interpolated" : true,
                  "value" : 16
               },
               "minSpeed" : 2,
               "position" : null
            },
            {
               "acceleration" : 250,
               "current" : 0,
               "maxSpeed" : 20,
               "microstepping" : {
                  "interpolated" : true,
                  "value" : 16
               },
               "minSpeed" : 2,
               "position" : null
            },
            {
               "acceleration" : 250,
               "current" : 0,
               "maxSpeed" : 20,
               "microstepping" : {
                  "interpolated" : true,
                  "value" : 16
               },
               "minSpeed" : 2,
               "position" : null
            },
            {
               "acceleration" : 250,
               "current" : 0,
               "maxSpeed" : 20,
               "microstepping" : {
                  "interpolated" : true,
                  "value" : 16
               },
               "minSpeed" : 2,
               "position" : null
            },
            {
               "acceleration" : 250,
               "current" : 0,
               "maxSpeed" : 20,
               "microstepping" : {
                  "interpolated" : true,
                  "value" : 16
               },
               "minSpeed" : 2,
               "position" : null
            },
            {
               "acceleration" : 250,
               "current" : 0,
               "maxSpeed" : 20,
               "microstepping" : {
                  "interpolated" : true,
                  "value" : 16
               },
               "minSpeed" : 2,
               "position" : null
            },
            {
               "acceleration" : 250,
               "current" : 0,
               "maxSpeed" : 20,
               "microstepping" : {
                  "interpolated" : true,
                  "value" : 16
               },
               "minSpeed" : 2,
               "position" : null
            },
            {
               "acceleration" : 250,
               "current" : 0,
               "maxSpeed" : 20,
               "microstepping" : {
                  "interpolated" : true,
                  "value" : 16
               },
               "minSpeed" : 2,
               "position" : null
            },
            {
               "acceleration" : 6000,
               "current" : 1500,
               "maxSpeed" : 100,
               "microstepping" : {
                  "interpolated" : true,
                  "value" : 16
               },
               "minSpeed" : 10,
               "position" : null
            }
         ],
         "extruders" : [
            {
               "drives" : [
                  3
               ],
               "factor" : 1,
               "nonlinear" : {
                  "a" : 0,
                  "b" : 0,
                  "temperature" : 0,
                  "upperLimit" : 0.2
               }
            }
         ],
         "geometry" : {
            "anchors" : [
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
            "angleCorrections" : [
               0,
               0,
               0
            ],
            "diagonals" : [
               0,
               0,
               0
            ],
            "endstopAdjustments" : [
               0,
               0,
               0
            ],
            "homedHeight" : 0,
            "printRadius" : 0,
            "radius" : 0,
            "tilt" : [
               0,
               0
            ],
            "type" : "unknown"
         },
         "heightmapFile" : null,
         "idle" : {
            "factor" : 0.5,
            "timeout" : 5
         },
         "probeGrid" : {
            "radius" : 0,
            "spacing" : 0,
            "xMax" : 0,
            "xMin" : 0,
            "xSpacing" : 0,
            "yMax" : 0,
            "yMin" : 0,
            "ySpacing" : 0
         },
         "speedFactor" : 1,
         "workplaceCoordinates" : []
      },
      "network" : {
         "hostname" : "duet",
         "interfaces" : [
            {
               "activeProtocols" : [],
               "actualIP" : "192.168.147.59",
               "configuredIP" : "192.168.147.59",
               "firmwareVersion" : null,
               "gateway" : "192.168.147.1",
               "macAddress" : "00044BE620D2",
               "numReconnects" : null,
               "signal" : null,
               "speed" : null,
               "subnet" : "255.255.255.0",
               "type" : "lan"
            }
         ],
         "name" : "duet3j",
         "password" : "reprap"
      },
      "scanner" : {
         "progress" : 0,
         "status" : "D"
      },
      "sensors" : {
         "endstops" : [
            {
               "action" : 0,
               "probe" : null,
               "triggered" : false,
               "type" : 0
            },
            {
               "action" : 0,
               "probe" : null,
               "triggered" : false,
               "type" : 0
            },
            {
               "action" : 0,
               "probe" : null,
               "triggered" : false,
               "type" : 0
            },
            {
               "action" : 0,
               "probe" : null,
               "triggered" : false,
               "type" : 0
            },
            {
               "action" : 0,
               "probe" : null,
               "triggered" : false,
               "type" : 0
            },
            {
               "action" : 0,
               "probe" : null,
               "triggered" : false,
               "type" : 0
            },
            {
               "action" : 0,
               "probe" : null,
               "triggered" : false,
               "type" : 0
            },
            {
               "action" : 0,
               "probe" : null,
               "triggered" : false,
               "type" : 0
            },
            {
               "action" : 0,
               "probe" : null,
               "triggered" : false,
               "type" : 0
            },
            {
               "action" : 0,
               "probe" : null,
               "triggered" : false,
               "type" : 0
            },
            {
               "action" : 0,
               "probe" : null,
               "triggered" : false,
               "type" : 0
            },
            {
               "action" : 0,
               "probe" : null,
               "triggered" : false,
               "type" : 0
            },
            {
               "action" : 0,
               "probe" : null,
               "triggered" : false,
               "type" : 0
            },
            {
               "action" : 0,
               "probe" : null,
               "triggered" : false,
               "type" : 0
            },
            {
               "action" : 0,
               "probe" : null,
               "triggered" : false,
               "type" : 0
            },
            {
               "action" : 0,
               "probe" : null,
               "triggered" : false,
               "type" : 0
            },
            {
               "action" : 0,
               "probe" : null,
               "triggered" : false,
               "type" : 0
            },
            {
               "action" : 0,
               "probe" : null,
               "triggered" : false,
               "type" : 0
            },
            {
               "action" : 0,
               "probe" : null,
               "triggered" : false,
               "type" : 0
            },
            {
               "action" : 0,
               "probe" : null,
               "triggered" : false,
               "type" : 0
            }
         ],
         "probes" : [
            {
               "disablesBed" : false,
               "diveHeight" : 0,
               "filtered" : true,
               "inverted" : false,
               "maxProbeCount" : 1,
               "offsets" : [
                  0,
                  0
               ],
               "persistent" : false,
               "recoveryTime" : 0,
               "secondaryValues" : [],
               "speed" : 2,
               "threshold" : 560,
               "tolerance" : 0.03,
               "travelSpeed" : 100,
               "triggerHeight" : 0,
               "type" : 1,
               "value" : 544
            }
         ]
      },
      "spindles" : [],
      "state" : {
         "atxPower" : true,
         "beep" : {
            "duration" : 0,
            "frequency" : 0
         },
         "currentTool" : -1,
         "displayMessage" : "",
         "logFile" : null,
         "mode" : "FFF",
         "status" : "idle"
      },
      "storages" : [
         {
            "capacity" : 256055967744,
            "free" : 220967571456,
            "mounted" : true,
            "openFiles" : null,
            "path" : "/",
            "speed" : null
         },
         {
            "capacity" : 955097088,
            "free" : 410333184,
            "mounted" : true,
            "openFiles" : null,
            "path" : "/mnt/mmcblk0p1",
            "speed" : null
         },
         {
            "capacity" : 955097088,
            "free" : 410333184,
            "mounted" : true,
            "openFiles" : null,
            "path" : "/boot",
            "speed" : null
         }
      ],
      "tools" : [
         {
            "active" : [
               225
            ],
            "axes" : [],
            "extruders" : [
               0
            ],
            "fans" : [
               0
            ],
            "filament" : null,
            "filamentExtruder" : 0,
            "heaters" : [
               1
            ],
            "mix" : [],
            "name" : "HotEnd",
            "number" : 0,
            "offsets" : [
               0,
               0,
               0
            ],
            "offsetsProbed" : 0,
            "spindle" : -1,
            "standby" : [
               160
            ]
         }
      ],
      "userSessions" : [],
      "userVariables" : []
   },
   "success" : true
}

```
