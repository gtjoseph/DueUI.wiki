This is a sample state object from a Duet3 with RRF 3.1
installation as of 2020-11-23.

```json
{
   "state" : {
      "boards" : [
         {
            "canAddress" : 0,
            "firmwareDate" : "2020-05-15b1",
            "firmwareFileName" : "Duet3Firmware_MB6HC.bin",
            "firmwareName" : "RepRapFirmware for Duet 3 MB6HC",
            "firmwareVersion" : "3.1.0",
            "iapFileNameSBC" : "Duet3_SBCiap_MB6HC.bin",
            "iapFileNameSD" : "Duet3_SDiap_MB6HC.bin",
            "mcuTemp" : {
               "current" : 45.6,
               "max" : 46.7,
               "min" : 30.6
            },
            "name" : "Duet 3 MB6HC",
            "shortName" : "MB6HC",
            "uniqueId" : "08DGM-9T66A-G63SJ-6J9F4-3SD6S-1U03B",
            "v12" : {
               "current" : 12.2,
               "max" : 12.9,
               "min" : 0.2
            },
            "vIn" : {
               "current" : 25.3,
               "max" : 25.9,
               "min" : 0.1
            }
         }
      ],
      "directories" : {
         "system" : "0:/sys/"
      },
      "fans" : [
         {
            "actualValue" : 0,
            "blip" : 0.1,
            "max" : 1,
            "min" : 0.1,
            "name" : "PartCooling",
            "requestedValue" : 0,
            "rpm" : -1,
            "thermostatic" : {
               "heaters" : []
            }
         },
         {
            "actualValue" : 1,
            "blip" : 0.1,
            "max" : 1,
            "min" : 0.1,
            "name" : "HotEnd",
            "requestedValue" : 1,
            "rpm" : -1,
            "thermostatic" : {
               "heaters" : [
                  1
               ],
               "highTemperature" : 45,
               "lowTemperature" : 45
            }
         },
         {
            "actualValue" : 0.38,
            "blip" : 0.1,
            "max" : 1,
            "min" : 0.1,
            "name" : "PSU",
            "requestedValue" : 0.38,
            "rpm" : -1,
            "thermostatic" : {
               "heaters" : []
            }
         },
         null,
         null,
         null,
         null,
         null,
         null,
         null,
         {
            "actualValue" : 1,
            "blip" : 0,
            "max" : 1,
            "min" : 0.1,
            "name" : "Bed LED",
            "requestedValue" : 1,
            "rpm" : -1,
            "thermostatic" : {
               "heaters" : []
            }
         },
         {
            "actualValue" : 1,
            "blip" : 0,
            "max" : 1,
            "min" : 0.1,
            "name" : "Front LED",
            "requestedValue" : 1,
            "rpm" : -1,
            "thermostatic" : {
               "heaters" : []
            }
         }
      ],
      "heat" : {
         "bedHeaters" : [
            0,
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
         "chamberHeaters" : [
            -1,
            -1,
            -1,
            -1
         ],
         "coldExtrudeTemperature" : 160,
         "coldRetractTemperature" : 90,
         "heaters" : [
            {
               "active" : 70,
               "current" : 27,
               "max" : 125,
               "min" : -273.1,
               "monitors" : [
                  {
                     "action" : 0,
                     "condition" : "tooHigh",
                     "limit" : 125
                  },
                  {
                     "condition" : "disabled"
                  },
                  {
                     "condition" : "disabled"
                  }
               ],
               "sensor" : 0,
               "standby" : 55,
               "state" : "off"
            },
            {
               "active" : 210,
               "current" : 210.7,
               "max" : 280,
               "min" : -273.1,
               "monitors" : [
                  {
                     "action" : 0,
                     "condition" : "tooHigh",
                     "limit" : 280
                  },
                  {
                     "condition" : "disabled"
                  },
                  {
                     "condition" : "disabled"
                  }
               ],
               "sensor" : 1,
               "standby" : 160,
               "state" : "active"
            }
         ]
      },
      "inputs" : [
         {
            "axesRelative" : false,
            "compatibility" : "RepRapFirmware",
            "distanceUnit" : "mm",
            "drivesRelative" : true,
            "feedRate" : 50,
            "inMacro" : false,
            "lineNumber" : 97,
            "name" : "HTTP",
            "stackDepth" : 0,
            "state" : "idle",
            "volumetric" : false
         },
         {
            "axesRelative" : false,
            "compatibility" : "Marlin",
            "distanceUnit" : "mm",
            "drivesRelative" : true,
            "feedRate" : 50,
            "inMacro" : false,
            "lineNumber" : 0,
            "name" : "Telnet",
            "stackDepth" : 0,
            "state" : "idle",
            "volumetric" : false
         },
         {
            "axesRelative" : false,
            "compatibility" : "RepRapFirmware",
            "distanceUnit" : "mm",
            "drivesRelative" : false,
            "feedRate" : 150,
            "inMacro" : false,
            "lineNumber" : 250,
            "name" : "File",
            "stackDepth" : 0,
            "state" : "idle",
            "volumetric" : false
         },
         {
            "axesRelative" : false,
            "compatibility" : "Marlin",
            "distanceUnit" : "mm",
            "drivesRelative" : true,
            "feedRate" : 50,
            "inMacro" : false,
            "lineNumber" : 0,
            "name" : "USB",
            "stackDepth" : 0,
            "state" : "idle",
            "volumetric" : false
         },
         {
            "axesRelative" : false,
            "compatibility" : "RepRapFirmware",
            "distanceUnit" : "mm",
            "drivesRelative" : true,
            "feedRate" : 50,
            "inMacro" : false,
            "lineNumber" : 0,
            "name" : "Aux",
            "stackDepth" : 0,
            "state" : "idle",
            "volumetric" : false
         },
         {
            "axesRelative" : false,
            "compatibility" : "RepRapFirmware",
            "distanceUnit" : "mm",
            "drivesRelative" : true,
            "feedRate" : 50,
            "inMacro" : false,
            "lineNumber" : 0,
            "name" : "Trigger",
            "stackDepth" : 0,
            "state" : "idle",
            "volumetric" : false
         },
         {
            "axesRelative" : false,
            "compatibility" : "RepRapFirmware",
            "distanceUnit" : "mm",
            "drivesRelative" : true,
            "feedRate" : 50,
            "inMacro" : false,
            "lineNumber" : 9,
            "name" : "Queue",
            "stackDepth" : 0,
            "state" : "idle",
            "volumetric" : false
         },
         {
            "axesRelative" : false,
            "compatibility" : "RepRapFirmware",
            "distanceUnit" : "mm",
            "drivesRelative" : true,
            "feedRate" : 50,
            "inMacro" : false,
            "lineNumber" : 0,
            "name" : "LCD",
            "stackDepth" : 0,
            "state" : "idle",
            "volumetric" : false
         },
         {
            "axesRelative" : false,
            "compatibility" : "RepRapFirmware",
            "distanceUnit" : "mm",
            "drivesRelative" : true,
            "feedRate" : 50,
            "inMacro" : false,
            "lineNumber" : 0,
            "name" : "SBC",
            "stackDepth" : 0,
            "state" : "idle",
            "volumetric" : false
         },
         {
            "axesRelative" : false,
            "compatibility" : "RepRapFirmware",
            "distanceUnit" : "mm",
            "drivesRelative" : true,
            "feedRate" : 50,
            "inMacro" : false,
            "lineNumber" : 0,
            "name" : "Daemon",
            "stackDepth" : 0,
            "state" : "idle",
            "volumetric" : false
         },
         {
            "axesRelative" : false,
            "compatibility" : "RepRapFirmware",
            "distanceUnit" : "mm",
            "drivesRelative" : true,
            "feedRate" : 50,
            "inMacro" : false,
            "lineNumber" : 0,
            "name" : "Aux2",
            "stackDepth" : 0,
            "state" : "idle",
            "volumetric" : false
         },
         {
            "axesRelative" : false,
            "compatibility" : "RepRapFirmware",
            "distanceUnit" : "mm",
            "drivesRelative" : true,
            "feedRate" : 50,
            "inMacro" : false,
            "lineNumber" : 0,
            "name" : "Autopause",
            "stackDepth" : 0,
            "state" : "idle",
            "volumetric" : false
         }
      ],
      "job" : {
         "build" : {
            "currentObject" : 0,
            "m486Names" : false,
            "m486Numbers" : false,
            "objects" : [
               {
                  "cancelled" : false,
                  "name" : "Process1",
                  "x" : [
                     -17.1,
                     -10.5
                  ],
                  "y" : [
                     -85,
                     -82.8
                  ]
               }
            ]
         },
         "duration" : 115,
         "file" : {
            "filament" : [
               2432.8
            ],
            "fileName" : "/gcodes//EarLoop.gcode",
            "firstLayerHeight" : 0.25,
            "generatedBy" : "Simplify3D(R) Version 4.1.2",
            "height" : 2.05,
            "lastModified" : "2020-05-12T17:20:30",
            "layerHeight" : 0.2,
            "numLayers" : 10,
            "printTime" : 540,
            "size" : 1449321
         },
         "filePosition" : 6575,
         "firstLayerDuration" : 29,
         "lastFileName" : "/gcodes//EarLoop.gcode",
         "layer" : 1,
         "layerTime" : 115,
         "timesLeft" : {
            "file" : 6411
         },
         "warmUpDuration" : 86
      },
      "limits" : {},
      "move" : {
         "axes" : [
            {
               "acceleration" : 3600,
               "babystep" : 0,
               "current" : 1750,
               "drivers" : [
                  "0.0"
               ],
               "homed" : true,
               "jerk" : 1600,
               "letter" : "X",
               "machinePosition" : -10.522,
               "max" : 235,
               "maxProbed" : false,
               "microstepping" : {
                  "interpolated" : true,
                  "value" : 32
               },
               "min" : -235,
               "minProbed" : false,
               "speed" : 16000,
               "stepsPerMm" : 160,
               "userPosition" : -1.802,
               "visible" : true,
               "workplaceOffsets" : [
                  0,
                  0,
                  0,
                  0,
                  0,
                  0,
                  0,
                  0,
                  0
               ]
            },
            {
               "acceleration" : 3600,
               "babystep" : 0,
               "current" : 1750,
               "drivers" : [
                  "0.1"
               ],
               "homed" : true,
               "jerk" : 1600,
               "letter" : "Y",
               "machinePosition" : -82.757,
               "max" : 235,
               "maxProbed" : false,
               "microstepping" : {
                  "interpolated" : true,
                  "value" : 32
               },
               "min" : -235,
               "minProbed" : false,
               "speed" : 16000,
               "stepsPerMm" : 160,
               "userPosition" : -124.117,
               "visible" : true,
               "workplaceOffsets" : [
                  0,
                  0,
                  0,
                  0,
                  0,
                  0,
                  0,
                  0,
                  0
               ]
            },
            {
               "acceleration" : 150,
               "babystep" : 0,
               "current" : 1750,
               "drivers" : [
                  "0.3",
                  "0.4",
                  "0.5"
               ],
               "homed" : true,
               "jerk" : 1000,
               "letter" : "Z",
               "machinePosition" : 5,
               "max" : 420,
               "maxProbed" : false,
               "microstepping" : {
                  "interpolated" : true,
                  "value" : 32
               },
               "min" : 0,
               "minProbed" : false,
               "speed" : 2400,
               "stepsPerMm" : 1600,
               "userPosition" : 0.25,
               "visible" : true,
               "workplaceOffsets" : [
                  0,
                  0,
                  0,
                  0,
                  0,
                  0,
                  0,
                  0,
                  0
               ]
            }
         ],
         "calibration" : {
            "final" : {
               "deviation" : 0,
               "mean" : 0
            },
            "initial" : {
               "deviation" : 0,
               "mean" : 0
            },
            "numFactors" : 0
         },
         "compensation" : {
            "fadeHeight" : null,
            "probeGrid" : {
               "radius" : -1,
               "xMax" : 235,
               "xMin" : -235,
               "xSpacing" : 23.5,
               "yMax" : 235,
               "yMin" : -235,
               "ySpacing" : 23.5
            },
            "skew" : {
               "tanXY" : 0,
               "tanXZ" : 0,
               "tanYZ" : 0
            },
            "type" : "none"
         },
         "currentMove" : {
            "acceleration" : 150,
            "deceleration" : 150,
            "requestedSpeed" : 16.7,
            "topSpeed" : 16.7
         },
         "daa" : {
            "enabled" : false,
            "minimumAcceleration" : 10,
            "period" : 0
         },
         "extruders" : [
            {
               "acceleration" : 6000,
               "current" : 1000,
               "driver" : "0.2",
               "factor" : 1,
               "filament" : "",
               "jerk" : 1600,
               "microstepping" : {
                  "interpolated" : true,
                  "value" : 32
               },
               "nonlinear" : {
                  "a" : 0,
                  "b" : 0,
                  "upperLimit" : 0.2
               },
               "position" : 50,
               "pressureAdvance" : 0,
               "rawPosition" : 0.8,
               "speed" : 6000,
               "stepsPerMm" : 5400
            }
         ],
         "idle" : {
            "factor" : 0.5,
            "timeout" : 5
         },
         "kinematics" : {
            "forwardMatrix" : [
               [
                  0.5,
                  0.5,
                  0
               ],
               [
                  0.5,
                  -0.5,
                  0
               ],
               [
                  0,
                  0,
                  1
               ]
            ],
            "inverseMatrix" : [
               [
                  0.5,
                  0.5,
                  0
               ],
               [
                  0.5,
                  -0.5,
                  0
               ],
               [
                  0,
                  0,
                  1
               ]
            ],
            "name" : "coreXY",
            "tiltCorrection" : {
               "correctionFactor" : 1,
               "lastCorrections" : [
                  0,
                  0,
                  0
               ],
               "maxCorrection" : 5,
               "screwPitch" : 0.5,
               "screwX" : [
                  -260,
                  2,
                  263
               ],
               "screwY" : [
                  -222,
                  260,
                  -222
               ]
            }
         },
         "printingAcceleration" : 3600,
         "speedFactor" : 1,
         "travelAcceleration" : 3600,
         "virtualEPos" : 0.786,
         "workspaceNumber" : 1
      },
      "network" : {
         "hostname" : "duet3",
         "interfaces" : [
            {
               "actualIP" : "192.168.147.203",
               "gateway" : "192.168.147.1",
               "mac" : "be:76:3d:36:53:31",
               "state" : "active",
               "subnet" : "255.255.255.0"
            }
         ],
         "name" : "duet3"
      },
      "scanner" : null,
      "sensors" : {
         "analog" : [
            {
               "lastReading" : 27,
               "name" : "Bed",
               "type" : "thermistor"
            },
            {
               "lastReading" : 210.6,
               "name" : "HotEnd",
               "type" : "thermistor"
            },
            {
               "lastReading" : 27.4,
               "name" : "Bed Check",
               "type" : "thermistor"
            },
            {
               "lastReading" : 24.9,
               "name" : "Ambient",
               "type" : "thermistor"
            }
         ],
         "endstops" : [
            {
               "triggered" : false,
               "type" : "inputPin"
            },
            {
               "triggered" : false,
               "type" : "inputPin"
            },
            {
               "triggered" : false,
               "type" : "zProbeAsEndstop"
            }
         ],
         "filamentMonitors" : [],
         "gpIn" : [],
         "probes" : [
            {
               "calibrationTemperature" : 25,
               "deployedByUser" : false,
               "disablesHeaters" : false,
               "diveHeight" : 5,
               "maxProbeCount" : 4,
               "offsets" : [
                  0,
                  0
               ],
               "recoveryTime" : 1,
               "speed" : 26.7,
               "temperatureCoefficient" : 0,
               "threshold" : 590,
               "tolerance" : 0.025,
               "travelSpeed" : 100,
               "triggerHeight" : -0.1,
               "type" : 1,
               "value" : [
                  548
               ]
            }
         ]
      },
      "seqs" : {
         "boards" : 0,
         "directories" : 0,
         "fans" : 10,
         "heat" : 7,
         "inputs" : 0,
         "job" : 619,
         "move" : 39,
         "network" : 7,
         "reply" : 102,
         "sensors" : 4,
         "spindles" : 0,
         "state" : 10,
         "tools" : 2,
         "volumes" : 186
      },
      "spindles" : [
         {
            "active" : 0,
            "current" : 0
         },
         {
            "active" : 0,
            "current" : 0
         }
      ],
      "state" : {
         "atxPower" : true,
         "currentTool" : 0,
         "displayMessage" : "Begin printing",
         "gpOut" : [],
         "logFile" : "",
         "machineMode" : "FFF",
         "nextTool" : 0,
         "powerFailScript" : "",
         "previousTool" : -1,
         "restorePoints" : [
            {
               "coords" : [
                  0,
                  0,
                  0
               ],
               "extruderPos" : 0,
               "feedRate" : 50,
               "ioBits" : 0,
               "spindleSpeeds" : [
                  0,
                  0
               ],
               "toolNumber" : -1
            },
            {
               "coords" : [
                  0,
                  0,
                  0
               ],
               "extruderPos" : 0,
               "feedRate" : 50,
               "ioBits" : 0,
               "spindleSpeeds" : [
                  0,
                  0
               ],
               "toolNumber" : -1
            },
            {
               "coords" : [
                  0,
                  0,
                  10
               ],
               "extruderPos" : 0,
               "feedRate" : 50,
               "ioBits" : 0,
               "spindleSpeeds" : [
                  0,
                  0
               ],
               "toolNumber" : -1
            },
            {
               "coords" : [
                  0,
                  0,
                  0
               ],
               "extruderPos" : 0,
               "feedRate" : 50,
               "ioBits" : 0,
               "spindleSpeeds" : [
                  0,
                  0
               ],
               "toolNumber" : -1
            },
            {
               "coords" : [
                  0,
                  0,
                  0
               ],
               "extruderPos" : 0,
               "feedRate" : 50,
               "ioBits" : 0,
               "spindleSpeeds" : [
                  0,
                  0
               ],
               "toolNumber" : -1
            },
            {
               "coords" : [
                  0,
                  0,
                  0
               ],
               "extruderPos" : 0,
               "feedRate" : 50,
               "ioBits" : 0,
               "spindleSpeeds" : [
                  0,
                  0
               ],
               "toolNumber" : -1
            }
         ],
         "status" : "processing",
         "upTime" : 103643
      },
      "tools" : [
         {
            "active" : [
               210
            ],
            "axes" : [
               [
                  0
               ],
               [
                  1
               ]
            ],
            "extruders" : [
               0
            ],
            "fans" : [
               0
            ],
            "filamentExtruder" : 0,
            "heaters" : [
               1
            ],
            "mix" : [
               1
            ],
            "name" : "HotEnd",
            "number" : 0,
            "offsets" : [
               0,
               0,
               0
            ],
            "offsetsProbed" : 0,
            "retraction" : {
               "extraRestart" : 0,
               "length" : 2,
               "speed" : 16.7,
               "unretractSpeed" : 16.7,
               "zHop" : 0
            },
            "standby" : [
               160
            ],
            "state" : "active"
         }
      ],
      "volumes" : [
         {
            "capacity" : 15707668480,
            "freeSpace" : 15632392192,
            "mounted" : true,
            "openFiles" : true,
            "speed" : 25000000
         }
      ]
   }
}

```