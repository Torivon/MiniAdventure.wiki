# Story Creation and Debugging

## Multiple Files

I have found it helpful, when making larger stories, to split them into multiple files. As described on the [Story Files](Story-Files) page, you can include extra files in your main story file. A story primarily consists of a bunch of lists of objects. Each external file should have identically named lists, with extra objects that you want included. At processing time, these lists are then grouped together, so all locations in all files end up in a single list, all battlers end up in a list together, and so on. 

You can break a story however you like, but I like to have locations, events, and dialog separated out based on locality. You can break a story into something like chapters, and then all locations, events, and dialog for a chapter would go into their own file. Similarly, battlers can be grouped together either based where they will be encountered, or thematically. You could even put each battler in its own file along with its events and skills. 

The big thing you have to be aware of when doing this is that because all of the lists are going to be joined, ids in a category must be unique. If you have two locations with the same name coming from two files, the preprocessor will complain at compile time. 

## Debugging Stories

### Debug Game State Variable

One feature in the engine designed to make debugging stories easier is the debug game state variable. This variable defaults to false. By default, this is simply "debug", so if you create an event with "debug" as one of its positive prerequisites, that will not trigger during normal operation of the game.

To change this behavior, you go into MiniAdventure.h, and change the line `#define PUBLISH 1` to `#define PUBLISH 0`. This will cause the "debug" game state variable to be set to true, allowing the debug events to trigger. In addition, if you like, you can change the name of the debug game state variable to something else in the story definition.

There are many ways to take advantage of this feature.

* You can make a special debug room, with an initial event that requires "debug" to be true. This room can then be connected to various locations in your story allowing easy access to later sections for testing. When you go to publish, though, the room will be inaccessible.
* You can also make special events to easily give the player key items, or take them away. These events could be included in the debug room, or simply placed in a reasonable location in the story. Again, when PUBLISH is 1, the events will be invisible to the players.