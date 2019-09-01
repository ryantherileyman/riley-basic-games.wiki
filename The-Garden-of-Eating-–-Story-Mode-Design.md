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
