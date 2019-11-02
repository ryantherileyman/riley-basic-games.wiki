Level definitions are embedded within the campaign file definition, inside the "levelList" array.

The following example shows the structure of a level:

    {
      "openingCutscene": {
        /* see the Cutscene Definition page for more information */
      }, // Optional
      "winCutscene": {
        /* see the Cutscene Definition page for more information */
      }, // Optional
      "lossCutscene": {
        /* see the Cutscene Definition page for more information */
      }, // Optional
      "music": "Artifact.ogg", // Optional; want to work on music loops idea further
      "map": "level-1", // Required, this example references the "maps/level-1.json" file
      "snakeStart": {
        "position": { "x": 12, "y": 6 },
        "direction": "down", // Must be one of "up", "down", "left", or "right"
        "length": 3
      }, // Required, all fields required
      "snakeSpeed": 10, // Required, measured in tiles per second
      "snakeHealth": 3, // Required
      "winCondition": {
        "conditionType": "onFoodEaten", // Must be one of "onFoodEaten", "onLengthReached", or "onTimeSurvived"
        "foodType": "Apple", // Only if conditionType is "onFoodEaten"
        "foodCount": 10, // Only if conditionType is "onFoodEaten"
        "snakeLength": 150, // Only if conditionType is "onLengthReached"
        "timePassed": 300, // Only if conditionType is "onTimeSurvived", measured in seconds
      }, // Required, fields required is based on conditionType
      "foodList": [
        {
          "foodType": "Apple",
          "spawnType": "onDespawn", // Must be one of "onDespawn", "onTimer", "onLengthReached", or "onHealthFell"
          "chancePct": 100, // Measured in chance per second
          "maxSpawnCount": 10, // Optional, but if you set this make sure you don't mess it up if it's your win condition!
          "growthRate": 3, // # segments the snake grows when eating this food
          "floorIdRange": { "minId": 0, "maxId": 0 }, // Optional, 0 to infinite is implied
        },
        {
          "foodType": "Carrot",
          "spawnType": "onTimer", // Must be one of "onDespawn", "onTimer", "onLengthReached", or "onHealthFell"
          "timePassed": 5, // only if spawnType is "onTimer"
          "chancePct": 25, // Measured in chance per second
          "growthRate": 1,
          "floorIdRange": { "minId": 1, "maxId": 1 }, // Optional, this example will only spawn on specific floors
        },
        {
          "foodType": "Green Apple",
          "spawnType": "onLengthReached", // Must be one of "onDespawn", "onTimer", "onLengthReached", or "onHealthFell"
          "lengthReached": 80, // only if spawnType is "onLengthReached"
          "chancePct": 5, // Measured in chance per second
          "maxSpawnCount": 2,
          "growthRate": 0
        },
        {
          "foodType": "Chili Pepper",
          "spawnType": "onHealthFell", // Must be one of "onDespawn", "onTimer", "onLengthReached", or "onHealthFell"
          "health": 1, // only if spawnType is "onHealthFell"
          "chancePct": 5, // Measured in chance per second
          "maxSpawnCount": 2,
          "growthRate": 0
        }
      ],
      "dangerList": [
        {
          "dangerType": "Spike",
          "spawnType": "onTimer",
          "timePassed": 30,
          "changePct": 50,
          "floorIdRange": { "minId": 2, "maxId": 2 },
        }
      ],
      "soundFxList": [
        {
          "triggerType": "onTimer", // Must be one of "onTimer", "onFirstFoodSpawn", "onFirstDangerSpawn", "onLengthReached", "onDamaged"
          "sound": "sfx-level-1-timed.wav",
          "timePassed": 30 // Only if "spawnType" is "onTimer"
        }
      ],
    }

See the [Cut-scene Definition](https://github.com/ryantherileyman/riley-basic-games/wiki/The-Garden-of-Eating-%E2%80%93-Cutscene-Definition) page for more information about the cut-scene related properties.