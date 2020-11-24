This is a sample state object from a Duet3 / DuetSoftwareFramework
installation as of 2020-11-23.

```
{
   "state" : {
      "boards" : [
         {
            "bootloaderFileName" : null,
            "canAddress" : 0,
            "firmwareDate" : "2020-05-15b1",
            "firmwareFileName" : "Duet3Firmware_MB6HC.bin",
            "firmwareName" : "RepRapFirmware for Duet 3 MB6HC",
            "firmwareVersion" : "3.1.0",
            "iapFileNameSBC" : "Duet3_SBCiap_MB6HC.bin",
            "iapFileNameSD" : "Duet3_SDiap_MB6HC.bin",
            "maxHeaters" : 32,
            "maxMotors" : 6,
            "mcuTemp" : {
               "current" : 36.6,
               "max" : 34.5,
               "min" : 34.1
            },
            "name" : "Duet 3 MB6HC",
            "shortName" : "MB6HC",
            "state" : "unknown",
            "supports12864" : false,
            "uniqueId" : "08DGM-9T66A-G63SJ-6J9F4-3SD6S-1U03B",
            "v12" : {
               "current" : 12.2,
               "max" : 12.2,
               "min" : 12.2
            },
            "vIn" : {
               "current" : 25.3,
               "max" : 25.5,
               "min" : 25.4
            }
         }
      ],
      "directories" : {
         "filaments" : "0:/filaments/",
         "firmware" : "0:/sys/",
         "gCodes" : "0:/gcodes/",
         "macros" : "0:/macros/",
         "menu" : "0:/menu/",
         "scans" : "0:/scans/",
         "system" : "0:/sys/",
         "web" : "0:/www/"
      },
      "fans" : [
         {
            "actualValue" : 0,
            "blip" : 0.1,
            "frequency" : 0,
            "max" : 1,
            "min" : 0.1,
            "name" : "PartCooling",
            "requestedValue" : 0,
            "rpm" : -1,
            "thermostatic" : {
               "heaters" : [],
               "highTemperature" : null,
               "lowTemperature" : null
            }
         },
         {
            "actualValue" : 1,
            "blip" : 0.1,
            "frequency" : 0,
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
            "frequency" : 0,
            "max" : 1,
            "min" : 0.1,
            "name" : "PSU",
            "requestedValue" : 0.38,
            "rpm" : -1,
            "thermostatic" : {
               "heaters" : [],
               "highTemperature" : null,
               "lowTemperature" : null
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
            "frequency" : 0,
            "max" : 1,
            "min" : 0.1,
            "name" : "Bed LED",
            "requestedValue" : 1,
            "rpm" : -1,
            "thermostatic" : {
               "heaters" : [],
               "highTemperature" : null,
               "lowTemperature" : null
            }
         },
         {
            "actualValue" : 1,
            "blip" : 0,
            "frequency" : 0,
            "max" : 1,
            "min" : 0.1,
            "name" : "Front LED",
            "requestedValue" : 1,
            "rpm" : -1,
            "thermostatic" : {
               "heaters" : [],
               "highTemperature" : null,
               "lowTemperature" : null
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
               "current" : 22.9,
               "max" : 125,
               "min" : -273.1,
               "model" : {
                  "deadTime" : 2.8,
                  "enabled" : true,
                  "gain" : 96.1,
                  "inverted" : false,
                  "maxPwm" : 1,
                  "pid" : {
                     "d" : 0.5,
                     "i" : 0,
                     "overridden" : false,
                     "p" : 0.2,
                     "used" : true
                  },
                  "standardVoltage" : 0,
                  "timeConstant" : 89.3
               },
               "monitors" : [
                  {
                     "action" : 0,
                     "condition" : "tooHigh",
                     "limit" : 125
                  },
                  {
                     "action" : null,
                     "condition" : "disabled",
                     "limit" : null
                  },
                  {
                     "action" : null,
                     "condition" : "disabled",
                     "limit" : null
                  }
               ],
               "name" : null,
               "sensor" : 0,
               "standby" : 55,
               "state" : "off"
            },
            {
               "active" : 210,
               "current" : 210.3,
               "max" : 280,
               "min" : -273.1,
               "model" : {
                  "deadTime" : 4.1,
                  "enabled" : true,
                  "gain" : 812.8,
                  "inverted" : false,
                  "maxPwm" : 1,
                  "pid" : {
                     "d" : 0.2,
                     "i" : 0,
                     "overridden" : false,
                     "p" : 0.1,
                     "used" : true
                  },
                  "standardVoltage" : 25.4,
                  "timeConstant" : 306.6
               },
               "monitors" : [
                  {
                     "action" : 0,
                     "condition" : "tooHigh",
                     "limit" : 280
                  },
                  {
                     "action" : null,
                     "condition" : "disabled",
                     "limit" : null
                  },
                  {
                     "action" : null,
                     "condition" : "disabled",
                     "limit" : null
                  }
               ],
               "name" : null,
               "sensor" : 1,
               "standby" : 160,
               "state" : "active"
            }
         ]
      },
      "httpEndpoints" : [],
      "inputs" : [
         {
            "axesRelative" : false,
            "compatibility" : "RepRapFirmware",
            "distanceUnit" : "mm",
            "drivesRelative" : false,
            "feedRate" : 50,
            "inMacro" : false,
            "lineNumber" : 0,
            "name" : "HTTP",
            "stackDepth" : 0,
            "state" : "idle",
            "volumetric" : false
         },
         {
            "axesRelative" : false,
            "compatibility" : "Marlin",
            "distanceUnit" : "mm",
            "drivesRelative" : false,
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
            "lineNumber" : 818,
            "name" : "File",
            "stackDepth" : 0,
            "state" : "executing",
            "volumetric" : false
         },
         {
            "axesRelative" : false,
            "compatibility" : "Marlin",
            "distanceUnit" : "mm",
            "drivesRelative" : false,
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
            "drivesRelative" : false,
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
            "compatibility" : "Default",
            "distanceUnit" : "mm",
            "drivesRelative" : true,
            "feedRate" : 50,
            "inMacro" : true,
            "lineNumber" : 0,
            "name" : "Trigger",
            "stackDepth" : 1,
            "state" : "idle",
            "volumetric" : false
         },
         {
            "axesRelative" : false,
            "compatibility" : "RepRapFirmware",
            "distanceUnit" : "mm",
            "drivesRelative" : false,
            "feedRate" : 50,
            "inMacro" : false,
            "lineNumber" : 16,
            "name" : "Queue",
            "stackDepth" : 0,
            "state" : "idle",
            "volumetric" : false
         },
         {
            "axesRelative" : false,
            "compatibility" : "RepRapFirmware",
            "distanceUnit" : "mm",
            "drivesRelative" : false,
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
            "drivesRelative" : false,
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
            "drivesRelative" : false,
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
            "drivesRelative" : false,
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
            "drivesRelative" : false,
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
                     9.2,
                     96
                  ],
                  "y" : [
                     10.8,
                     67.5
                  ]
               }
            ]
         },
         "duration" : 128,
         "file" : {
            "filament" : [
               1217.1
            ],
            "fileName" : "0:/gcodes//EarLoop.gcode",
            "firstLayerHeight" : 0.25,
            "generatedBy" : "Simplify3D(R) Version 4.1.2",
            "height" : 2.05,
            "lastModified" : "2020-05-13T21:50:42",
            "layerHeight" : 0.2,
            "numLayers" : 10,
            "printTime" : 240,
            "simulatedTime" : null,
            "size" : 677465
         },
         "filePosition" : 21462,
         "firstLayerDuration" : 37,
         "lastDuration" : null,
         "lastFileAborted" : false,
         "lastFileCancelled" : false,
         "lastFileName" : "0:/gcodes//EarLoop.gcode",
         "lastFileSimulated" : false,
         "layer" : 1,
         "layerTime" : 128,
         "layers" : [],
         "timesLeft" : {
            "filament" : 1206,
            "file" : 1122,
            "layer" : null
         },
         "warmUpDuration" : 91
      },
      "limits" : {
         "axes" : 10,
         "axesPlusExtruders" : 20,
         "bedHeaters" : 12,
         "boards" : 21,
         "chamberHeaters" : 4,
         "drivers" : 26,
         "driversPerAxis" : 5,
         "extruders" : 16,
         "extrudersPerTool" : 8,
         "fans" : 16,
         "gpInPorts" : 16,
         "gpOutPorts" : 32,
         "heaters" : 32,
         "heatersPerTool" : 8,
         "monitorsPerHeater" : 3,
         "restorePoints" : 6,
         "sensors" : 56,
         "spindles" : 2,
         "tools" : 50,
         "trackedObjects" : 30,
         "triggers" : 32,
         "volumes" : 1,
         "workplaces" : 9,
         "zProbeProgramBytes" : 8,
         "zProbes" : 4
      },
      "messages" : [],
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
               "machinePosition" : 19.794,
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
               "userPosition" : 27.246,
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
               "machinePosition" : 16.673,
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
               "userPosition" : 12.308,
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
               "machinePosition" : 0.25,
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
            "file" : null,
            "meshDeviation" : null,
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
            "acceleration" : 2564.8,
            "deceleration" : 2564.8,
            "laserPwm" : null,
            "requestedSpeed" : 150,
            "topSpeed" : 118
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
               "position" : 85.5,
               "pressureAdvance" : 0,
               "rawPosition" : 36,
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
         "virtualEPos" : 5.4425,
         "workspaceNumber" : 1
      },
      "network" : {
         "hostname" : "duet3j",
         "interfaces" : [
            {
               "activeProtocols" : [],
               "actualIP" : "192.168.147.59",
               "configuredIP" : "192.168.147.59",
               "firmwareVersion" : null,
               "gateway" : "192.168.147.1",
               "mac" : "00:04:4B:E6:A0:ED",
               "numReconnects" : null,
               "signal" : null,
               "speed" : null,
               "subnet" : "255.255.255.0",
               "type" : "lan"
            },
            {
               "activeProtocols" : [],
               "actualIP" : "172.18.0.50",
               "configuredIP" : "172.18.0.50",
               "firmwareVersion" : null,
               "gateway" : null,
               "mac" : "BE:42:8D:2F:B1:CD",
               "numReconnects" : null,
               "signal" : null,
               "speed" : null,
               "subnet" : "255.255.0.0",
               "type" : "lan"
            }
         ],
         "name" : "duet3j"
      },
      "scanner" : {
         "progress" : 0,
         "status" : "D"
      },
      "sensors" : {
         "analog" : [
            {
               "lastReading" : 22.9,
               "name" : "Bed",
               "type" : "thermistor"
            },
            {
               "lastReading" : 210.3,
               "name" : "HotEnd",
               "type" : "thermistor"
            },
            {
               "lastReading" : 23.3,
               "name" : "Bed Check",
               "type" : "thermistor"
            },
            {
               "lastReading" : 22.6,
               "name" : "Ambient",
               "type" : "thermistor"
            }
         ],
         "endstops" : [
            {
               "probeNumber" : null,
               "triggered" : false,
               "type" : "inputPin"
            },
            {
               "probeNumber" : null,
               "triggered" : false,
               "type" : "inputPin"
            },
            {
               "probeNumber" : null,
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
                  542
               ]
            }
         ]
      },
      "spindles" : [
         {
            "active" : 0,
            "current" : 0,
            "frequency" : 0,
            "max" : 10000,
            "min" : 0,
            "tool" : -1
         },
         {
            "active" : 0,
            "current" : 0,
            "frequency" : 0,
            "max" : 10000,
            "min" : 0,
            "tool" : -1
         }
      ],
      "state" : {
         "atxPower" : true,
         "beep" : null,
         "currentTool" : 0,
         "displayMessage" : "Begin printing",
         "dsfVersion" : "3.1.1",
         "gpOut" : [],
         "laserPwm" : null,
         "logFile" : "",
         "machineMode" : "FFF",
         "messageBox" : null,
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
               "laserPwm" : null,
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
               "laserPwm" : null,
               "spindleSpeeds" : [
                  0,
                  0
               ],
               "toolNumber" : -1
            },
            {
               "coords" : [
                  -235,
                  -235,
                  5
               ],
               "extruderPos" : 0,
               "feedRate" : 50,
               "ioBits" : 0,
               "laserPwm" : null,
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
               "laserPwm" : null,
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
               "laserPwm" : null,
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
               "laserPwm" : null,
               "spindleSpeeds" : [
                  0,
                  0
               ],
               "toolNumber" : -1
            }
         ],
         "status" : "processing",
         "time" : null,
         "upTime" : 352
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
      "userSessions" : [
         {
            "accessLevel" : "readWrite",
            "id" : 1,
            "origin" : "console",
            "originId" : 8631,
            "sessionType" : "local"
         },
         {
            "accessLevel" : "readWrite",
            "id" : 2,
            "origin" : "::ffff:192.168.147.245",
            "originId" : 47088,
            "sessionType" : "http"
         },
         {
            "accessLevel" : "readWrite",
            "id" : 3,
            "origin" : "::ffff:192.168.147.245",
            "originId" : 47094,
            "sessionType" : "http"
         }
      ],
      "userVariables" : [],
      "volumes" : [
         {
            "capacity" : 224057622528,
            "freeSpace" : 205563469824,
            "mounted" : true,
            "name" : null,
            "openFiles" : null,
            "path" : "/",
            "speed" : null
         },
         {
            "capacity" : 62577782784,
            "freeSpace" : 59116347392,
            "mounted" : true,
            "name" : null,
            "openFiles" : null,
            "path" : "/boot",
            "speed" : null
         }
      ]
   },
   "success" : true
}

```
