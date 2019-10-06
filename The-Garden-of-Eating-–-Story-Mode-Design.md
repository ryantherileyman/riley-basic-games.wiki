Addition of the story mode for The Garden of Eating is intended to achieve the following goals:
* Ability to load customized levels and assets, within the framework of a simple game.
* Make use of a simple game engine to tell an interactive story.
* Save game state, so that the player can return to the same point in the campaign later.

This page acts as the initial design document.  It will be updated after implementation to indicate which features are included, and which had to be thrown out.

Campaign, map, and level definitions will most likely be stored as JSON files.


## Campaigns
There will be a "campaigns" folder containing a single file "campaign-list.json".  The main menu will parse this file to enumerate the available campaigns.  It must be an array of strings, where each string specifies the name of the sub-folder for that campaign.

Each campaign will be placed in its own sub-folder, within the base "campaigns" folder.  Publishing the file formats will enable players to create their own campaigns.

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
* Barrier grid.  Each number must be a valid barrier ID.  A value of 0 means there is no barrier.


## Levels
Each level defines information about game play and win conditions, and is playable within the context of a larger campaign.

A level consists of:
* Reference to the map.
* Optional opening, closing, and losing cut-scene.
* Optional reference to replacement textures for the snake, food items, and danger objects.  If not set, the defaults will be used.
* Optional reference to replacement sound effects sub-folder.  Each sound effect file that the level designer wants replaced must have the same filename as the default, but placed in this sub-folder within the "sounds" sub-folder of the campaign.
* Music loops.  Initially, this can just be a reference to a music file.  However, support for dynamic music loops is highly desired.
* Starting snake definition:  position, length, speed, growth rate, and maximum health.  Note that in story mode, the snake does not necessarily instantly die if it strikes a barrier.  Instead, it loses a single point of health.  If the level designer wants the snake to die striking a single barrier, they can set the maximum health to 1.
* Win condition:  the player can beat the level one of several ways.  1) By the number times the snake eats a specified food item.  2) By reaching a specified snake length.  3) By surviving for a specified length of time.
* List of food items that will randomly appear on the field.
* List of dangers that will randomly appear on the field.

For objects that appear randomly on the field:
* Reference to the object name.  The available food items and dangers are hard-coded into the game.  The standard red apple, for example, will have a name of "Apple".
* Type of trigger.  1) Re-appear when eaten or otherwise de-spawned.  2) Timed.  3) When the snake hits a certain length.
* Percent chance per second that it will spawn, once it has been triggered.  Specifying 100 here means it always spawns.
* Maximum number of times it will spawn.
* Optional range of floor ID's on top of which it can spawn.  This can be used to control where on the map food items or dangers can spawn.  If not set, objects can randomly appear anywhere based on its type.

Note that the same object can be specified multiple times.  This allows, for example, multiple apples to appear on the field at the same time, if desired.

Note that object characteristics, such as the effect a particular type of food might have on the snake, will be hard-coded into the game.

Danger definitions function slightly different than food definitions:
* Dangers do not support the "onDespawn" spawn type.
* All other spawn types require the "timePassed" property for dangers.
* Dangers despawn automatically, so each danger definition will only allow one danger instance to exist on the playing field at any given time.


## Cut-scenes
A cut-scene will play either before or after a level.

Each cut-scene consists of:
* A single audio track that will play through to completion.  It is up to the level designer to mix the audio together using an external editor (such as Audacity).
* List of timed visual events, to be played out in sequential order.  For each event, specify the type, and the time in seconds since the last event that it should occur.

Each visual event can be one of the following:
* Single color covering the entire screen.
* Single texture covering the entire screen.  The texture is expected to look correct in a 16:9 resolution.
* Display a playing field.  Reference any map.
* Display the snake.  Provide a position and length.
* Move or grow the snake.  Provide the direction to move.
* Hide the snake.
* Display an object.  Provide information about the type of object, and its position on the field.  Also provide an "instance ID" that can be referenced by future visual events (ie. the "move" and "hide" events).
* Move an object.
* Hide an object.

Most visual events can also specify whether to "fade in" and/or "fade out" visually from the last event.  This will use alpha blending over a specified amount of time.

The cut-scene designer is responsible for matching visual cues to the single audio track.  The audio track should therefore contain both the music and sound effects mixed together.


## Prioritizing Features
I will be prioritizing these features as follows:
1. Loading of campaigns, levels, and maps is an absolute requirement.
2. Levels must reference the map, starting snake definition, and the list of food item spawns.  The "eat a certain number of a specified food item" win condition will be the first to be supported.
3. Having at least one type of food item beyond the standard "Apple".
4. Having at least one type of danger.  For example, a "Spike" coming up from beneath the ground.
5. Add cut-scene support.
6. Ability to save / restore the player's place within a campaign.  This can be as simple as indicating the campaign name, and level they reached.
7. Additional food items with effects on the snake.
8. Support the additional win conditions.
9. Support for dynamic music loops.
10. Additional types of dangers.
11. Add replacement texture support.
12. Add replacement sound effect support.


## Notes on Additional Features

Oct 5, 2019
While designing and play-testing some of the levels for the Adam's Revenge campaign, some additional potential features have been identified:
* Display a scoring summary screen after successfully completing a level.  Information is easily accessible on the number and total score of each food type.  This could be displayed in a table format.
* To support story telling, it would be helpful to have the ability to trigger sound effects upon certain events occurring during game-play.  Triggers such as time passed, first food item spawning, first danger spawning, first time snake is damaged, and snake length reached are all possibilities.  This would complement the cut-scenes for story-telling; and also just provide a way to potentially spruce up game-play.  It also shouldn't be hard to implement.
* Another potential food spawn trigger could be "onHealthFell".  Once the snake's health falls at or below this threshold, the food definition would begin spawning.  This would provide an easy way of spawning food types that heal the snake at key points during game-play.
* Level definitions could include a list of map changes.  Each map change definition would specify the trigger, the tile position, and the barrier ID to set that tile to.  This is a lower priority feature, but it could make for interesting game-play moments!
