Cut-scene definitions are embedded within the campaign file definition, for any of the "openingCutscene", "winCutscene", or "lossCutscene" properties.

The following example shows the structure of a cut-scene:

    {
      "soundTrack": "level-1-opening.wav", // Optional, this example references the "sound/level-1-opening.wav" file
      "visualEventList": [
        {
          "framesSinceLastEvent": 0, // Required, 0 or positive integer; there are 60 frames per second
          "fadeFrames": 30, // Optional, will use alpha blending to visually fade in or out this event
          "eventType": "color", // Required, one of "color", "texture", "showMap", "showSnake", "moveSnake", "hideSnake", "showFood", "hideFood", "showDanger", "hideDanger"
          "color": { "red": 0, "green": 0, "blue": 0 }, // Only if eventType is "color"
          "texture": "level-1-opening.png", // Only if eventType is "texture", this example references the "textures/level-1-opening.png" file
          "map": "level-1-intro", // Only if eventType is "showMap", this example references the file "maps/level-1-intro.json"
          "snakeStart": {
            "position": { "x": 4, "y": 10 },
            "direction": "right"
          }, // Only if eventType is "showSnake"
          "snakeMovement": {
            "direction": "down",
            "grow": false,
          }, // Only if eventType is "moveSnake"
          "showObject": {
            "instanceId": 1,
            "foodType": "Apple", // Only for "showFood"; would be "dangerType" for "showDanger"
            "position": { "x": 15, "y": 10 },
          }, // Only if eventType is "showFood" or "showDanger"
          "hideObject": {
            "instanceId": 1, // This instanceId must have been shown in a prior event
          }, // Only if eventType is "hideFood" or "hideDanger"
        },
      ]
    }
