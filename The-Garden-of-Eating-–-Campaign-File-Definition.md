Campaign files can be stored in JSON format.  The "campaign.json" file is required to exist in the campaign's main folder.

The following example shows the structure of a campaign file:

    {
      "menuLabel": "Adam's Revenge", // Required
      "menuDescription": "Adam is determined to exact his revenge for tricking Eve into eating that apple!", // Optional
      "levelList": [
        { /* see the Level File Definition page for more information */ },
        /* etc... one entry per level */
      ]
    }

See the [Level Definition](https://github.com/ryantherileyman/riley-basic-games/wiki/The-Garden-of-Eating---Level-Definition) page for more information