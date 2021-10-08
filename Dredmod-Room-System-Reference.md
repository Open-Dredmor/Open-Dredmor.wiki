## <span class="mw-headline" id="Basic_Syntax">Basic Syntax</span>

All rooms start with an entry that looks something like this:

<div dir="ltr" class="mw-geshi mw-code mw-content-ltr">

<div class="xml source-xml">

<pre class="de1">  <span class="sc3"><span class="re1"><room</span> <span class="re0">width</span>=<span class="st0">"11"</span> <span class="re0">height</span>=<span class="st0">"21"</span> <span class="re0">name</span>=<span class="st0">"My cool room"</span><span class="re2">></span></span></pre>

</div>

</div>

and is closed with a </room> line. In between those entries you'll place an ascii map of the room, your codes for objects and spawns, and any scripts the room runs.

The width and height are defined in number of tiles in-game, which also corresponds to number of characters in the room map for width, and number of rows in the room map for height. The count here includes the first character and first row, which is important to note because the coordinate system in the room map itself doesn't include the first ones and thus starts at 0,0.

Room name is mostly irrelevant, and used only for seeds in branchDB and for debugging purposes. DoD 1.0.8 had several rooms with the same name, but didn't seem to be particularly bothered by it.

### <span class="mw-headline" id="Room_Map">Room Map</span>

<table class="bordered zebra header">

<tbody>

<tr>

<th>Symbol</th>

<th>In-game representation</th>

</tr>

<tr>

<td>#</td>

<td>Wall</td>

</tr>

<tr>

<td>.</td>

<td>Floor</td>

</tr>

<tr>

<td>W</td>

<td>Water</td>

</tr>

<tr>

<td>L</td>

<td>Lava</td>

</tr>

<tr>

<td>I</td>

<td>ice</td>

</tr>

<tr>

<td>G</td>

<td>Goo</td>

</tr>

<tr>

<td>D</td>

<td>Door (Up/Down). (This designates the center of the door.)</td>

</tr>

<tr>

<td>d</td>

<td>Door (Left/Right). (This designates the center of the door.)</td>

</tr>

<tr>

<td>S</td>

<td>Shopkeeper</td>

</tr>

<tr>

<td>s</td>

<td>Shopkeeper block area<sup>1</sup></td>

</tr>

<tr>

<td> !</td>

<td>Destructible wall</td>

</tr>

<tr>

<td>X</td>

<td>Impassable tile</td>

</tr>

<tr>

<td></td>

<td>Empty space outside the room. (Used for non-rectangular rooms.)</td>

</tr>

<tr>

<td>P</td>

<td>Wall, plus random Painting or Tapestry (note: will not always be placed)</td>

</tr>

<tr>

<td>@</td>

<td>Random Blocker (note: will not always be placed)</td>

</tr>

<tr>

<td>^</td>

<td>Random Floor Decoration (note: will not always be placed)</td>

</tr>

<tr>

<td>i</td>

<td>Sales pedestal (to be used only within a store)</td>

</tr>

</tbody>

</table>

<sup>1</sup>this is used like a door & a shop must be built as if it’s a room within the room.

The above symbols are used basically to draw a map of the room, where # symbols are walls, etc, as explained in the chart. A few important twists and turns you should know about:

*   W, L, I and G usually correspond to Water, Lava, Ice and Goo, respectively, but not always. Individual floors can over-ride them. If you use a W in a room, for example, it will show up as Water on the first floor, but as Ice on the frozen level. IIRC, that's set up in branchDB.xml.
*   P, @, and ^ will often lie dormant and not do anything. If "P" is dormant, it will appear (and function) as just a normal wall. The others appear as empty floor when dormant. They are triggered by the random name of the room. In text.xml you can associate .png files with specific words. If those words end up in the name of the room, they will cause the associated image to spawn in that position. So if you're in "the Chapel of Cake" you'll find a cake statue where the "@" is and a framed painting of a cake where the "P" is.
*   X makes an impassable tile that looks like normal dungeon floor. It's mainly used when placing a customblocker that's 2-tiles high and supposed to represent a north-south running object (such as a north-south coffin or sarcophagus). It prevents the player from walking through the second space. It can also be used to make invisible walls, but that's evil and totally happening in Interior Dredmorating 2.0\. You read it here first.
*   S, s, and i are all Brax-related. "S" is where he stands normally. "s" is where he moves to when you pick up an object from a sales pedestal. All the shops in the main game feature the following customengraving with the x and y coordinates set to match the "S" space: <customengraving name="Small Carpet" x="8" y="6" passable="1" png="dungeon/rug_small.spr"/>. Be careful when placing Brax. Ideally there should not be a straight line of "."'s between Brax and the door. Otherwise, you run the risk of a gargoyle (or other wall-based) trap spawning outside the shop and causing the gargoyle head to spawn in line with Brax. If this happens, a random monster stepping on the trap will injure Brax and make him hostile to the player.
*   The x and y coordinates of objects (see below) placed in the room reference the room map. The upper left corner is x="0" y="0". Each point of x value indicates one space further right/east. Each point of y value increments one space further down/south.
*   In addition to the symbols mentioned above, the digits 0 to 9 may be placed on the map. These must be defined later in the room block, and can be used with the at= tag to place objects in lieu of using x= and y=. If you leave them undefined, the game will default to placing walls at the places on the map marked by numbers. If you're testing a room and you find a wall where there isn't supposed to be one, that probably means you failed to define a number or at= entry.
*   Whenever possible, all walls should be two tiles high. If you're going to place one "#" there should be another of the same symbol directly above or below it. This is to keep the dungeon looking uniform and to prevent the player from seeing diagonally through the walls into other rooms. Ideally, the only places where a "#" appears without another directly above or below it is on the two spaces horizontally adjacent to a "D".

### <span class="mw-headline" id="Room_Flags">Room Flags</span>

These are contained within a data section marked <flags/>. Most room flags are boolean data. 0=False, 1=True. In most cases, you need only put the flag if the value is 1\. Any flag not listed for the room defaults to 0.

<table class="bordered zebra header">

<tbody>

<tr>

<th>Flag</th>

<th>Arguments</th>

<th>Description</th>

</tr>

<tr>

<td>special</td>

<td>(boolean, optional)</td>

<td>Set to 1 to prevent the room from spawning more than once per floor.</td>

</tr>

<tr>

<td>nomonsters</td>

<td>(boolean, optional)</td>

<td>Set to 1 to prevent the monsters from being in the room when the door is first opened.</td>

</tr>

<tr>

<td>notraps</td>

<td>(boolean, optional)</td>

<td>Set to 1 to prevent traps from spawning in the room.</td>

</tr>

<tr>

<td>notreasure</td>

<td>(boolean, optional)</td>

<td>Set to 1 to prevent loot from spawning in the room.</td>

</tr>

<tr>

<td>noblockers</td>

<td>(boolean, optional)</td>

<td>Set to 1 to prevent vending machines, uberchests, etc from spawning in the room. Used to make sure narrow passages don't get obstructed.</td>

</tr>

<tr>

<td>minLevel</td>

<td>(integer)</td>

<td>Defines the earliest dungeon floor this room can start appearing on. The floor the player spawns on in a new game is "0", despite common sense making you think that would be floor 1\. In general, all level numbers are 1 less than what you probably expect them to be.</td>

</tr>

<tr>

<td>maxLevel</td>

<td>(integer)</td>

<td>Defines the deepest dungeon level this room can appear in. See notes on minLevel.</td>

</tr>

<tr>

<td>shop</td>

<td>(boolean, optional)</td>

<td>Set to one to make the room a shop. See below.</td>

</tr>

<tr>

<td>zoo</td>

<td>(boolean, optional)</td>

<td>Set to one to make the room a zoo. See below.</td>

</tr>

</tbody>

</table>

A few things you need to know:

*   Nomonsters, notraps, notreasure, and noblockers all sometimes misbehave. They're about 98% effective, but will surprise you from time to time by just getting skipped when the level is generated, and there's nothing you can do about it. Your very clean and spartan room will from time to time be packed to the gills with traps and loot. Learn to live with it.
*   The special="1" flag sometimes misbehaves as well. When it does, it causes the room to spawn twice on a single level. This is rare.
*   Shops have some special rules. You'll need to use an "S", an "s" and multiple "i" entries on the room map, to tell the game where to spawn Brax and his loot. Never put monsters in a room with Brax. It has been demonstrated that putting the <monster> or <horde> command inside a shop will sometimes cause Brax to glitch out, randomly grow hostile, look like another monster, or vanish. It's uncontrollable, and sometimes causes the items and shop pedestals to vanish, as well.
*   Zoos turn the entire rectangular area defined by the map and height and width tags into a giant zoo. Every "." space inside that area will have a high chance of generating a monster. All "." and " " tiles within the map space will be revealed when the player first gains line-of-sight to any of them. Oddly-shaped zoos tend to misbehave. It is strongly recommended that all zoos have a rectangular outer border, otherwise you'll get crazy bugs and ripple effects.
*   Remember, the floor the player starts on in a new game is numbered "0", not "1", but only in rooms.xml. The first floor uses rooms with minLevel="0", but monsters with level="1" and items with quality="1". Go fig.

## <span class="mw-headline" id="Room_Object_Records">Room Object Records</span>

This section details all the nifty objects you can put in a room, from vending machines and treasure to teleport levers and diggle gods.

### <span class="mw-headline" id="clock">clock</span>

Clock creates a an object which displays text in the ticker each turn based on how many turns remain and then stops itself when it reaches 0, which can be checked for in scripts. The animation of the sprite has no bearing on which turn it is.

<table class="bordered zebra header">

<tbody>

<tr>

<th>Tag</th>

<th>Arguments</th>

<th>Description</th>

</tr>

<tr>

<td>at (or both X and Y)</td>

<td>(point, required)</td>

<td>tile X and tile Y where the game object will be created. You may also specify an at location.</td>

</tr>

<tr>

<td>percent</td>

<td>(integer, optional)</td>

<td>percent chance this item will appear in the dungeon (default is 100)</td>

</tr>

<tr>

<td>can_push</td>

<td>(integer, optional)</td>

<td>set to 1 if the player can push this game object around the dungeon, 0 if not.</td>

</tr>

<tr>

<td>id</td>

<td>(string, optional)</td>

<td>string label uniquely identifying this game object within the current room.</td>

</tr>

<tr>

<td>name</td>

<td>(string, optional)</td>

<td>the short name of this object (shown, for example, in tool tips).</td>

</tr>

<tr>

<td>description</td>

<td>(string, optional)</td>

<td>the long description of this object (shown in tool tips).</td>

</tr>

<tr>

<td>passable</td>

<td>(boolean, optional)</td>

<td>set to 1 if the player can walk over this object, 0 if not.</td>

</tr>

<tr>

<td>visblock</td>

<td>(boolean, optional)</td>

<td>set to 1 if this object blocks the player's visibility, 0 if not.</td>

</tr>

<tr>

<td>png (or all of pngSprite, pngFirst, pngNum, pngRate and sometimes pngAnimate)</td>

<td>(sprite, required)</td>

<td>sprite to show for this custom object.</td>

</tr>

<tr>

<td>initial</td>

<td>(integer, required)</td>

<td>the number of ticks on the clock face initially.</td>

</tr>

<tr>

<td>remaining</td>

<td>(integer, optional)</td>

<td>the number of ticks on the clock face remaining (default is same as initial).</td>

</tr>

<tr>

<td>started</td>

<td>(boolean, optional)</td>

<td>set to 1 if the lever should be started and counting down to 0, 0 if not (default is 1 meaning clock is not started).</td>

</tr>

</tbody>

</table>

### <span class="mw-headline" id="customblocker">customblocker</span>

Creates objects that restrict movement and sometimes line of sight.

<table class="bordered zebra header">

<tbody>

<tr>

<th>Tag</th>

<th>Arguments</th>

<th>Description</th>

</tr>

<tr>

<td>at (or both X and Y)</td>

<td>(point, required)</td>

<td>tile X and tile Y where the game object will be created. You may also specify an at location.</td>

</tr>

<tr>

<td>percent</td>

<td>(integer, optional)</td>

<td>percent chance this item will appear in the dungeon (default is 100)</td>

</tr>

<tr>

<td>can_push</td>

<td>(integer, optional)</td>

<td>set to 1 if the player can push this game object around the dungeon, 0 if not.</td>

</tr>

<tr>

<td>id</td>

<td>(string, optional)</td>

<td>string label uniquely identifying this game object within the current room.</td>

</tr>

<tr>

<td>name</td>

<td>(string, optional)</td>

<td>the short name of this object (shown, for example, in tool tips).</td>

</tr>

<tr>

<td>description</td>

<td>(string, optional)</td>

<td>the long description of this object (shown in tool tips).</td>

</tr>

<tr>

<td>passable</td>

<td>(boolean, optional)</td>

<td>set to 1 if the player can walk over this object, 0 if not.</td>

</tr>

<tr>

<td>visblock</td>

<td>(boolean, optional)</td>

<td>set to 1 if this object blocks the player's visibility, 0 if not.</td>

</tr>

<tr>

<td>png (or all of pngSprite, pngFirst, pngNum, pngRate and sometimes pngAnimate)</td>

<td>(sprite, required)</td>

<td>sprite to show for this custom object.</td>

</tr>

</tbody>

</table>

### <span class="mw-headline" id="custombreakable">custombreakable</span>

Creates items that block movement, but can be broken apart by attacking them.

<table class="bordered zebra header">

<tbody>

<tr>

<th>Tag</th>

<th>Arguments</th>

<th>Description</th>

</tr>

<tr>

<td>at (or both X and Y)</td>

<td>(point, required)</td>

<td>tile X and tile Y where the game object will be created. You may also specify an at location.</td>

</tr>

<tr>

<td>percent</td>

<td>(integer, optional)</td>

<td>percent chance this item will appear in the dungeon (default is 100)</td>

</tr>

<tr>

<td>can_push</td>

<td>(integer, optional)</td>

<td>set to 1 if the player can push this game object around the dungeon, 0 if not.</td>

</tr>

<tr>

<td>id</td>

<td>(string, optional)</td>

<td>string label uniquely identifying this game object within the current room.</td>

</tr>

<tr>

<td>name</td>

<td>(string, optional)</td>

<td>the short name of this object (shown, for example, in tool tips).</td>

</tr>

<tr>

<td>description</td>

<td>(string, optional)</td>

<td>the long description of this object (shown in tool tips).</td>

</tr>

<tr>

<td>passable</td>

<td>(boolean, optional)</td>

<td>set to 1 if the player can walk over this object, 0 if not.</td>

</tr>

<tr>

<td>visblock</td>

<td>(boolean, optional)</td>

<td>set to 1 if this object blocks the player's visibility, 0 if not.</td>

</tr>

<tr>

<td>png (or all of pngSprite, pngFirst, pngNum, pngRate and sometimes pngAnimate)</td>

<td>(sprite, required)</td>

<td>sprite to show for this custom object.</td>

</tr>

<tr>

<td>hitsNeededToBreak</td>

<td>(integer, optional)</td>

<td>how many hits are needed to break this custombreakable (default is 1)</td>

</tr>

<tr>

<td>hitsTaken</td>

<td>(integer, optional)</td>

<td>how many hits has this custombreakable already taken (default is 0)</td>

</tr>

<tr>

<td>breaking (or all of breakingSprite, breakingFirst, breakingNum, breakingRate and sometimes breakingAnimate)</td>

<td>(sprite, optional)</td>

<td>sprite to show immediately after this custombreakable has been broken.</td>

</tr>

<tr>

<td>broken (or all of brokenSprite, brokenFirst, brokenNum, brokenRate and sometimes brokenAnimate)</td>

<td>(sprite, required)</td>

<td>sprite to show after this custombreakable has been broken.</td>

</tr>

</tbody>

</table>

### <span class="mw-headline" id="customengraving">customengraving</span>

Used in the main-game to create objects the player cannot interact with. Mostly used for flavor and decoration.

<table class="bordered zebra header">

<tbody>

<tr>

<th>Tag</th>

<th>Arguments</th>

<th>Description</th>

</tr>

<tr>

<td>at (or both X and Y)</td>

<td>(point, required)</td>

<td>tile X and tile Y where the game object will be created. You may also specify an at location.</td>

</tr>

<tr>

<td>percent</td>

<td>(integer, optional)</td>

<td>percent chance this item will appear in the dungeon (default is 100)</td>

</tr>

<tr>

<td>can_push</td>

<td>(integer, optional)</td>

<td>set to 1 if the player can push this game object around the dungeon, 0 if not.</td>

</tr>

<tr>

<td>id</td>

<td>(string, optional)</td>

<td>string label uniquely identifying this game object within the current room.</td>

</tr>

<tr>

<td>name</td>

<td>(string, optional)</td>

<td>the short name of this object (shown, for example, in tool tips).</td>

</tr>

<tr>

<td>description</td>

<td>(string, optional)</td>

<td>the long description of this object (shown in tool tips).</td>

</tr>

<tr>

<td>passable</td>

<td>(boolean, optional)</td>

<td>set to 1 if the player can walk over this object, 0 if not.</td>

</tr>

<tr>

<td>visblock</td>

<td>(boolean, optional)</td>

<td>set to 1 if this object blocks the player's visibility, 0 if not.</td>

</tr>

<tr>

<td>png (or all of pngSprite, pngFirst, pngNum, pngRate and sometimes pngAnimate)</td>

<td>(sprite, required)</td>

<td>sprite to show for this custom object.</td>

</tr>

</tbody>

</table>

As of DoD 1.0.10, the name and description of customengravings never display, not even on mouse-over.

### <span class="mw-headline" id="element">element</span>

<table class="bordered zebra header">

<tbody>

<tr>

<th>Tag</th>

<th>Arguments</th>

<th>Description</th>

</tr>

<tr>

<td>at (or both X and Y)</td>

<td>(point, required)</td>

<td>tile X and tile Y where the game object will be created. You may also specify an at location.</td>

</tr>

<tr>

<td>percent</td>

<td>(integer, optional)</td>

<td>percent chance this item will appear in the dungeon (default is 100)</td>

</tr>

<tr>

<td>can_push</td>

<td>(integer, optional)</td>

<td>set to 1 if the player can push this game object around the dungeon, 0 if not.</td>

</tr>

<tr>

<td>id</td>

<td>(string, optional)</td>

<td>string label uniquely identifying this game object within the current room.</td>

</tr>

<tr>

<td>type</td>

<td>(string, required)</td>

<td>the type of element to be created, currently one of:

*   bookshelf (can set contents to the name of an item as it appears in itemDB.xml, for example contents="Copper Bolt").
*   lever (mostly used to control scripts)
*   lutefiskstatue
*   portal (this spawns a mysterious portal. It will only work if the player has RotDG installed.)
*   anvil (Krong)
*   statue (Inconsequentia)
*   dredmorstatue (XP when broken)
*   evilchest
*   freezer
*   bbq
*   fountain
*   craftvending
*   foodvending
*   boltvending
*   drinkvending
*   throwvending
*   dirt

</td>

</tr>

<tr>

<td>contents</td>

<td>(string, optional)</td>

<td>the name of an item as it appears in itemDB.xml, for example contents="Copper Bolt". Only valid for type="bookshelf".</td>

</tr>

</tbody>

</table>

### <span class="mw-headline" id="horde">horde</span>

Horde creates a small group of monsters of the same type. They are given a random regiment name. One monster is designated the leader and recolored. If the leader dies, this sometimes causes the other monsters to flee (depends on monster AI settings, as well as situation).

<table class="bordered zebra header">

<tbody>

<tr>

<th>Tag</th>

<th>Arguments</th>

<th>Description</th>

</tr>

<tr>

<td>at (or both X and Y)</td>

<td>(point, required)</td>

<td>tile X and tile Y where the game object will be created. You may also specify an at location.</td>

</tr>

<tr>

<td>percent</td>

<td>(integer, optional)</td>

<td>percent chance this item will appear in the dungeon (default is 100)</td>

</tr>

<tr>

<td>id</td>

<td>(string, optional)</td>

<td>string label uniquely identifying this game object within the current room.</td>

</tr>

<tr>

<td>name</td>

<td>(string, optional)</td>

<td>the short name of this object (shown, for example, in tool tips).</td>

</tr>

<tr>

<td>min</td>

<td>(integer, optional)</td>

<td>the minimum number of monsters that will appear in the horde (default taken from minimum horde size in tweakDB.xml).</td>

</tr>

<tr>

<td>additional</td>

<td>(integer, optional)</td>

<td>up to this many additional monsters will appear in the horde (default taken from additional horde size in tweakDB.xml).</td>

</tr>

</tbody>

</table>

Supposedly, min sets the minimum number of monsters in the horde, and additional sets the maximum that could be added to the minimum with the game selecting a random number within the range of min to min+additional. However, tests (using DoD 1.0.9) with min="1" and additional="0" resulted in a horde of 4 or 5, so something's not working as advertised (or additional="0" is bugged, perhaps?)

### <span class="mw-headline" id="lever">lever</span>

<table class="bordered zebra header">

<tbody>

<tr>

<th>Tag</th>

<th>Arguments</th>

<th>Description</th>

</tr>

<tr>

<td>at (or both X and Y)</td>

<td>(point, required)</td>

<td>tile X and tile Y where the game object will be created. You may also specify an at location.</td>

</tr>

<tr>

<td>percent</td>

<td>(integer, optional)</td>

<td>percent chance this item will appear in the dungeon (default is 100)</td>

</tr>

<tr>

<td>can_push</td>

<td>(integer, optional)</td>

<td>set to 1 if the player can push this game object around the dungeon, 0 if not.</td>

</tr>

<tr>

<td>id</td>

<td>(string, optional)</td>

<td>string label uniquely identifying this game object within the current room.</td>

</tr>

<tr>

<td>activated</td>

<td>(boolean, optional)</td>

<td>set to 1 if the lever should be activated, 0 if not (default is 0).</td>

</tr>

</tbody>

</table>

You must define via script what the lever does. This is _not_ how the game makes those levers that open the little treasure rooms.

### <span class="mw-headline" id="loot">loot</span>

<table class="bordered zebra header">

<tbody>

<tr>

<th>Tag</th>

<th>Arguments</th>

<th>Description</th>

</tr>

<tr>

<td>at (or both X and Y)</td>

<td>(point, required)</td>

<td>tile X and tile Y where the game object will be created. You may also specify an at location.</td>

</tr>

<tr>

<td>percent</td>

<td>(integer, optional)</td>

<td>percent chance this item will appear in the dungeon (default is 100)</td>

</tr>

<tr>

<td>can_push</td>

<td>(integer, optional)</td>

<td>set to 1 if the player can push this game object around the dungeon, 0 if not.</td>

</tr>

<tr>

<td>id</td>

<td>(string, optional)</td>

<td>string label uniquely identifying this game object within the current room.</td>

</tr>

<tr>

<td>amount</td>

<td>(integer, optional)</td>

<td>the number of the loot to create.</td>

</tr>

<tr>

<td>[type](/wiki/Item_Types#Loot_Types "Item Types")</td>

<td>(string)</td>

<td>the type of the loot to create. A list of valid types can be found on [Item Types#Loot Types](/wiki/Item_Types#Loot_Types "Item Types").</td>

</tr>

<tr>

<td>subtype</td>

<td>(string, optional)</td>

<td>the name of an item as it appears in itemDB.xml, for example subtype="Copper Ingot".</td>

</tr>

<tr>

<td>artifact</td>

<td>(boolean, optional)</td>

<td>set to 1 if the loot should be an artifact, 0 if not.</td>

</tr>

</tbody>

</table>

Type="potion" and type="wand" are notorious for sometimes disregarding the special="1" tags on the items they call.

### <span class="mw-headline" id="monster">monster</span>

Creates a single monster.

<table class="bordered zebra header">

<tbody>

<tr>

<th>Tag</th>

<th>Arguments</th>

<th>Description</th>

</tr>

<tr>

<td>at (or both X and Y)</td>

<td>(point, required)</td>

<td>tile X and tile Y where the game object will be created. You may also specify an at location.</td>

</tr>

<tr>

<td>percent</td>

<td>(integer, optional)</td>

<td>percent chance this item will appear in the dungeon (default is 100)</td>

</tr>

<tr>

<td>id</td>

<td>(string, optional)</td>

<td>string label uniquely identifying this game object within the current room.</td>

</tr>

<tr>

<td>name</td>

<td>(string, optional)</td>

<td>the monster type to be created, as it appears in monDB.xml. Example: name="Kleptoblobby". If you omit this, a random monster of the appropriate level will be spawned.</td>

</tr>

</tbody>

</table>

### <span class="mw-headline" id="pedestal">pedestal</span>

This creates a book on a stand. When you click on the book, a window pops open to display text. An example would be the "tome of fire and ice" room, or the Emergency Dungeon Warning System in YHTNTEP.

<table class="bordered zebra header">

<tbody>

<tr>

<th>Tag</th>

<th>Arguments</th>

<th>Description</th>

</tr>

<tr>

<td>at (or both X and Y)</td>

<td>(point, required)</td>

<td>tile X and tile Y where the game object will be created. You may also specify an at location.</td>

</tr>

<tr>

<td>percent</td>

<td>(integer, optional)</td>

<td>percent chance this item will appear in the dungeon (default is 100)</td>

</tr>

<tr>

<td>can_push</td>

<td>(integer, optional)</td>

<td>set to 1 if the player can push this game object around the dungeon, 0 if not.</td>

</tr>

<tr>

<td>id</td>

<td>(string, optional)</td>

<td>string label uniquely identifying this game object within the current room.</td>

</tr>

<tr>

<td>name</td>

<td>(string, required)</td>

<td>the name of the pedestal (shown, for example, in tool tips).</td>

</tr>

<tr>

<td>text</td>

<td>(string, required)</td>

<td>the text to be displayed to the player when this pedestal is clicked</td>

</tr>

</tbody>

</table>

### <span class="mw-headline" id="trap">trap</span>

Creates a trap at the specified location.

<table class="bordered zebra header">

<tbody>

<tr>

<th>Tag</th>

<th>Arguments</th>

<th>Description</th>

</tr>

<tr>

<td>at (or both X and Y)</td>

<td>(point, required)</td>

<td>tile X and tile Y where the game object will be created. You may also specify an at location.</td>

</tr>

<tr>

<td>percent</td>

<td>(integer, optional)</td>

<td>percent chance this item will appear in the dungeon (default is 100)</td>

</tr>

<tr>

<td>can_push</td>

<td>(integer, optional)</td>

<td>set to 1 if the player can push this game object around the dungeon, 0 if not.</td>

</tr>

<tr>

<td>id</td>

<td>(string, optional)</td>

<td>string label uniquely identifying this game object within the current room.</td>

</tr>

<tr>

<td>name</td>

<td>(string, optional)</td>

<td>the trap type to be created, as it appears in itemDB.xml. Example: name="Boulder Drop Plate".</td>

</tr>

</tbody>

</table>

If you name a trap that uses a wall-mounted launcher, the at= or x= y= will dictate where the trigger mechanism spawns. The launcher will appear on the first wall or breakable wall in a straight line north of the trigger. Note that if it spawns on a "!" wall it will make it very difficult for the player to access whatever is behind that breakable wall.

## <span class="mw-headline" id="Room_Script_Conditions">Room Script Conditions</span>

### <span class="mw-headline" id="activated">activated</span>

True if the specified lever has activation state equal to activated.

<table class="bordered zebra header">

<tbody>

<tr>

<th>Tag</th>

<th>Arguments</th>

<th>Description</th>

</tr>

<tr>

<td>not</td>

<td>(boolean, optional)</td>

<td>set to 1 to take the boolean not of this condition (default is 0). In this case, the condition would check that the lever is _not_ activated.</td>

</tr>

<tr>

<td>id</td>

<td>(string, required)</td>

<td>A string label uniquely identifying a game object within the current room.</td>

</tr>

<tr>

<td>notfound</td>

<td>(boolean, optional)</td>

<td>what to return if there is no game object with label id. The default is notfound="0".</td>

</tr>

<tr>

<td>activated</td>

<td>(boolean, optional)</td>

<td>the activation state to compare the lever's current activation state to -- 1 for activated, 0 for de-activated.</td>

</tr>

</tbody>

</table>

### <span class="mw-headline" id="activated_changed">activated_changed</span>

True if the specified lever had its activation state changed to activated this game tick.

<table class="bordered zebra header">

<tbody>

<tr>

<th>Tag</th>

<th>Arguments</th>

<th>Description</th>

</tr>

<tr>

<td>not</td>

<td>(boolean, optional)</td>

<td>set to 1 to take the boolean not of this condition (default is 0). In this case, the condition would check that the lever has not changed right now (very niche use).</td>

</tr>

<tr>

<td>id</td>

<td>(string, required)</td>

<td>A string label uniquely identifying a game object within the current room.</td>

</tr>

<tr>

<td>notfound</td>

<td>(boolean, optional)</td>

<td>what to return if there is no game object with label id. The default is notfound="1".</td>

</tr>

<tr>

<td>activated</td>

<td>(integer, optional)</td>

<td>the activation state to compare the lever's new activation state to -- 1 for activated, 0 for de-activated.</td>

</tr>

</tbody>

</table>

### <span class="mw-headline" id="at">at</span>

True if the specified game object has the given tile X and tile Y.

<table class="bordered zebra header">

<tbody>

<tr>

<th>Tag</th>

<th>Arguments</th>

<th>Description</th>

</tr>

<tr>

<td>not</td>

<td>(boolean, optional)</td>

<td>set to 1 to take the boolean not of this condition (default is 0). In this case, the condition would check that the object is not at those coordinates.</td>

</tr>

<tr>

<td>id</td>

<td>(string, required)</td>

<td>A string label uniquely identifying a game object within the current room.</td>

</tr>

<tr>

<td>notfound</td>

<td>(boolean, optional)</td>

<td>what to return if there is no game object with label id. The default is notfound="0".</td>

</tr>

<tr>

<td>at (or both X and Y)</td>

<td>(point, required)</td>

<td>the tile X and tile Y to compare the game object's tile X and tile Y to. You may also specify an at location.</td>

</tr>

</tbody>

</table>

### <span class="mw-headline" id="entered">entered</span>

True if the player entered this room this game tick.

<table class="bordered zebra header">

<tbody>

<tr>

<th>Tag</th>

<th>Arguments</th>

<th>Description</th>

</tr>

<tr>

<td>not</td>

<td>(boolean, optional)</td>

<td>set to 1 to take the boolean not of this condition (default is 0). In this case, the condition would check that the player has not just entered the room - very unlikely you'd want to test this.</td>

</tr>

</tbody>

</table>

### <span class="mw-headline" id="event">event</span>

True if the specified event was triggered by the specified game object this game tick.

<table class="bordered zebra header">

<tbody>

<tr>

<th>Tag</th>

<th>Arguments</th>

<th>Description</th>

</tr>

<tr>

<td>not</td>

<td>(boolean, optional)</td>

<td>set to 1 to take the boolean not of this condition (default is 0). In this case, the condition would check that the event has _not_ been just triggered.</td>

</tr>

<tr>

<td>id</td>

<td>(string, required)</td>

<td>A string label uniquely identifying a game object within the current room.</td>

</tr>

<tr>

<td>notfound</td>

<td>(boolean, optional)</td>

<td>what to return if there is no game object with label id. The default is notfound="0".</td>

</tr>

<tr>

<td>event_type</td>

<td>(string, required)</td>

<td>the triggered event. Currently, hit (for custombreakable game objects), broken (for custombreakable game objects) are supported.</td>

</tr>

</tbody>

</table>

### <span class="mw-headline" id="exited">exited</span>

True if the player exited this room this game tick.

<table class="bordered zebra header">

<tbody>

<tr>

<th>Tag</th>

<th>Arguments</th>

<th>Description</th>

</tr>

<tr>

<td>not</td>

<td>(boolean, optional)</td>

<td>set to 1 to take the boolean not of this condition (default is 0). In this case, the condition would check that the player has not just left the room - very unlikely you'd want to test this.</td>

</tr>

</tbody>

</table>

### <span class="mw-headline" id="isalive">isalive</span>

True if the specified monster is alive.

<table class="bordered zebra header">

<tbody>

<tr>

<th>Tag</th>

<th>Arguments</th>

<th>Description</th>

</tr>

<tr>

<td>not</td>

<td>(boolean, optional)</td>

<td>set to 1 to take the boolean not of this condition (default is 0). For example, <isalive id="monster" not="1" /> is equivalent to <isdead id="monster" />.</td>

</tr>

<tr>

<td>id</td>

<td>(string, required)</td>

<td>A string label uniquely identifying a game object within the current room.</td>

</tr>

<tr>

<td>notfound</td>

<td>(boolean, optional)</td>

<td>what to return if there is no game object with label id. The default is notfound="1".</td>

</tr>

</tbody>

</table>

### <span class="mw-headline" id="isdead">isdead</span>

True if the specified monster is dead.

<table class="bordered zebra header">

<tbody>

<tr>

<th>Tag</th>

<th>Arguments</th>

<th>Description</th>

</tr>

<tr>

<td>not</td>

<td>(boolean, optional)</td>

<td>set to 1 to take the boolean not of this condition (default is 0). For example, <isdead id="monster" not="1" /> is equivalent to <isalive id="monster" />.</td>

</tr>

<tr>

<td>id</td>

<td>(string, required)</td>

<td>A string label uniquely identifying a game object within the current room.</td>

</tr>

<tr>

<td>notfound</td>

<td>(boolean, optional)</td>

<td>what to return if there is no game object with label id. The default is notfound="1".</td>

</tr>

</tbody>

</table>

### <span class="mw-headline" id="started">started</span>

True if the specified clock has started state equal to started.

<table class="bordered zebra header">

<tbody>

<tr>

<th>Tag</th>

<th>Arguments</th>

<th>Description</th>

</tr>

<tr>

<td>not</td>

<td>(boolean, optional)</td>

<td>set to 1 to take the boolean not of this condition (default is 0). For example, <started id="clock" not="1" /> is equivalent to <stopped id="clock" />.</td>

</tr>

<tr>

<td>id</td>

<td>(string, required)</td>

<td>A string label uniquely identifying a game object within the current room.</td>

</tr>

<tr>

<td>notfound</td>

<td>(boolean, optional)</td>

<td>what to return if there is no game object with label id. The default is notfound="0".</td>

</tr>

<tr>

<td>started</td>

<td>(boolean, optional)</td>

<td>the started state to compare the clock's current started state to -- 1 for started (the default), 0 for stopped. For example, <started id="clock" /> checks if clock is started, and <started id="clock" started="0" /> checks if clock has started="0", meaning that it is stopped.</td>

</tr>

</tbody>

</table>

### <span class="mw-headline" id="stopped">stopped</span>

True if the specified clock has stopped state equal to stopped.

<table class="bordered zebra header">

<tbody>

<tr>

<th>Tag</th>

<th>Arguments</th>

<th>Description</th>

</tr>

<tr>

<td>not</td>

<td>(boolean, optional)</td>

<td>set to 1 to take the boolean not of this condition (default is 0). For example, <stopped id="clock" not="1" /> is equivalent to <started id="clock" />.</td>

</tr>

<tr>

<td>id</td>

<td>(string, required)</td>

<td>A string label uniquely identifying a game object within the current room.</td>

</tr>

<tr>

<td>notfound</td>

<td>(boolean, optional)</td>

<td>what to return if there is no game object with label id. The default is notfound="0".</td>

</tr>

<tr>

<td>stopped</td>

<td>(boolean, optional)</td>

<td>the stopped state to compare the clock's current stopped state to -- 1 for stopped (the default), 0 for started. For example, <stopped id="clock" /> checks if clock is stopped, and <stopped id="clock" stopped="0" /> checks if clock has stopped="0", meaning that it is started.</td>

</tr>

</tbody>

</table>

## <span class="mw-headline" id="Room_Script_Actions">Room Script Actions</span>

### <span class="mw-headline" id="create">create</span>

Create a brand new game object at a certain tile.

<table class="bordered zebra header">

<tbody>

<tr>

<th>Tag</th>

<th>Arguments</th>

<th>Description</th>

</tr>

<tr>

<td>create_type</td>

<td>(string, required)</td>

<td>the type of game object to create. This should be a tag valid in a <room></room> block in rooms.xml. All attributes other than create_type are parsed by the specified tag exactly as if they were in a <room></room> block.</td>

</tr>

</tbody>

</table>

### <span class="mw-headline" id="move">move</span>

Move a game object to a new tile of the level.

<table class="bordered zebra header">

<tbody>

<tr>

<th>Tag</th>

<th>Arguments</th>

<th>Description</th>

</tr>

<tr>

<td>id</td>

<td>(string, required)</td>

<td>A string label uniquely identifying a game object within the current room.</td>

</tr>

<tr>

<td>at (or both X and Y)</td>

<td>(point, required)</td>

<td>the tile X and tile Y to move the game object to. You may also specify an at location.</td>

</tr>

</tbody>

</table>

### <span class="mw-headline" id="remove">remove</span>

Remove a game object from the game entirely.

<table class="bordered zebra header">

<tbody>

<tr>

<th>Tag</th>

<th>Arguments</th>

<th>Description</th>

</tr>

<tr>

<td>id</td>

<td>(string, required)</td>

<td>A string label uniquely identifying a game object within the current room.</td>

</tr>

</tbody>

</table>

### <span class="mw-headline" id="set">set</span>

Set a property on an existing game object.

<table class="bordered zebra header">

<tbody>

<tr>

<th>Tag</th>

<th>Arguments</th>

<th>Description</th>

</tr>

<tr>

<td>id</td>

<td>(string, required)</td>

<td>A string label uniquely identifying a game object within the current room.</td>

</tr>

<tr>

<td>set_type</td>

<td>(string, required)</td>

<td>the property to set. Currently, passable (for customblocker game objects) started (for clock game objects) stopped (for clock game objects) are supported.</td>

</tr>

<tr>

<td>value</td>

<td>(integer, required)</td>

<td>the value to set the property to. Currently, all values are either 0 (for false) or 1 (for true).</td>

</tr>

</tbody>

</table>

### <span class="mw-headline" id="spell">spell</span>

Cast a spell.

<table class="bordered zebra header">

<tbody>

<tr>

<th>Tag</th>

<th>Arguments</th>

<th>Description</th>

</tr>

<tr>

<td>casts</td>

<td>(string, required)</td>

<td>the spell name to be cast, as it appears in spellDB.xml. Example: casts="Weak Firebolt".</td>

</tr>

<tr>

<td>sourceat (or both sourceX and sourceY)</td>

<td>(point, optional)</td>

<td>the source position of the spell. If not specified, defaults to player's tile X and tile Y.</td>

</tr>

<tr>

<td>targetat (or both targetX and targetY)</td>

<td>(point, optional)</td>

<td>the target position of the spell. If not specified, defaults to player's tile X and tile Y.</td>

</tr>

</tbody>

</table>

### <span class="mw-headline" id="ticker">ticker</span>

Display text in the ticker.

<table class="bordered zebra header">

<tbody>

<tr>

<th>Tag</th>

<th>Arguments</th>

<th>Description</th>

</tr>

<tr>

<td>text</td>

<td>(string, required)</td>

<td>the text to display in the ticker. (Special thanks to Aquaman for much of this info!)</td>

</tr>

</tbody>

</table>

</div>

