Addition of the story mode for The Garden of Eating is intended to achieve the following goals:
* Ability to load customized levels and assets, within the framework of a simple game.
* Make use of a simple game engine to tell an interactive story.
* Save game state, so that the player can return to the same point in game play later.

This page acts as the initial design document.  It will be updated after implementation to indicate which features are included, and which had to be thrown out.


## Campaigns
Each campaign will be placed in its own sub-folder, within the base "campaigns" folder.  Publishing the file formats will enable players to create their own campaigns.  To play a campaign, the main menu will simply enumerate the sub-folders available and present the choices in the UI.  The most likely file format will be JSON.

Within the campaign's sub-folder, there can be the following files:
* "campaign.json" - Defines the entire campaign, with named references to various assets.  The campaign will consist of the name to appear in the menu, and a list of sequential level definitions.
* "maps" - Sub-folder containing map definitions.
* "music" - Sub-folder containing music files.
* "sounds" - Sub-folder containing sound effect files.
* "textures" - Sub-folder containing texture files.


## Maps
Each map defines a single playing field in the game.  Maps are referenced by a level definition in a campaign.  There are also plans to allow them to be referenced by cut-scene definitions.  Keeping maps separate in this manner should provide the flexibility for them to be used for a variety of purposes.

Each map consists of:
* Width and height.  All playing fields must be rectangular in shape.
* List of available floors.  Each floor has an ID number, and an associated texture.  The ID numbers must be unique, and must be 0 or a positive integer.  The expectation is that the floor with an ID of 0 is the most common floor.  The rendering engine will draw it only once, repeated over the entire playing field.  Other floors are really just sprites that are rendered on top of it, and that do not act as a barrier.
* List of available barriers.  Each barrier has an ID number, and an associated texture.  The ID numbers must be unique, and must be a positive integer.
* Floor grid, with "height" rows and "width" entries per row.  This is just a nested array of numbers, starting at the top left.  Each number must be a valid floor ID.
* Barrier grid.  Each number must be a valid barrier ID.
