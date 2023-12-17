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