Map files can be stored in JSON format.  Each map file is located in the "maps" sub-folder of a campaign's main folder.  It is referenced in the campaign by its base filename.  The ".json" file extension is implied.

The following example shows the structure of a map file:

    {
      "width": 25, // Required
      "height": 12, // Required
      "floorList": [
        { "id": 0, "filename": "grass-main.png" },
        { "id": 1, "filename": "grass-alternate.png" }
      ], // Required
      "barrierList": [
        { "id": 0, "filename": "shrub.png" }
      ], // Required
      "floorGrid": [
        [ 0, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0 ],
        /* etc... 12 rows worth ... */
      ],
      "barrierGrid": [
        [ 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1 ],
        /* etc... 12 rows worth ... */
      ]
    }
