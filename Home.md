# Template with detailed explanation
```
{
  "MainLevelLayout": 0,
  "Definitions": [
    { // definition of the first sensor group (sensor group index 0)

      "SensorGroup": [ 
        { // definition of a sensor
          "Position": { 
            "x": 0,
            // NOTE: by setting radius to different value, the "Se@#$urity Sc3AN" text may be 
            // covered underground. This can be adjusted by modifying the 'y' properly.
            "y": 0, 
            "z": 0
          },
          "Radius": 5.0 // radius of this sensor; the sensor's visual will be resized accordingly

          // 2 types of sensors are implemented:
          // -> "BASIC": vanilla sensor
          // -> "MOVABLE": moving sensor (like a T-scan)
          // default value: "BASIC"
          "SensorType": "BASIC", 
        
          // This field is only used when SensorType == "MOVABLE"
          // Movement speed multiplier to the movable sensor,
          // would be applied if set to a positive value.
          "MovingSpeedMulti": -1.0,

          // This field is only used when SensorType == "MOVABLE"
          // Configure the traveling path of the moving sensor (or T-sensor, if you are more used to 'T-scan').
          // The "Position" field above is used as the first point (or in other words, starting point) 
          // of the movable sensor. 
          // After traveling through all the positions, the sensor would either instantly TP back to the starting point,
          // or travel back to the starting point in a straight line.
          // You are ought to make "Position" and "MovingPosition" constitute a close path.
          "MovingPosition": [
            {
              "x": -6.6715,
              "y": -4.9249,
              "z": 64.0852  
            },
            { // and more positions .... 

            }
          ]
        }
      ],

      // Events to execute when a player enters any of the sensor in the sensor group.
      "EventsOnTrigger": [
        {
          "Type": 400, // disable all sensor in a sensor group
          "Count": 0,  // sensor group index
          "Delay": 0.0,
          "Enabled": false // disable
        },
        {
          "Type": 3,
          "SoundID": 1479064690
        },
        {
          "Type": 4,
          "Delay": 4.5
        },
        {
          "Type": 5,
          "Delay": 4.0,
          "SoundID": 3206896761
        },
        {
          "Type": 400, // enable all sensor in a sensor group
          "Delay": 4.5, 
          "Count": 0, // sensor group index
          "Enabled": true // enable
        }
      ]
    },

    { // the second sensor group (sensor group index 1)
       //...
    },

    { // the third sensor group (sensor group index 2)
       //...
    }

    // etc...
  ]
}
```

# Predefined warden event:
```
{
  "Type": 400, // toggle sensor group state
  "Count": 0,  // sensor group index
  "Delay": 0.0,
  "Enabled": false // false (disable) / true (enable)
}
```