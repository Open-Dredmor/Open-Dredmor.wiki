This is all in reference to Godot 3.2. Maybe this post hasn't been updated since a shiny new version of the app fixed all of these problems.

Half of the reason I created Open Dredmor was to learn Godot. It was sufficiently mature to pique my interest and I was itching for a reason to try it.

Thus far I have been pleased with the philosophy and implementation of the project. However, there are some stumbling blocks I encountered while developing Open Dredmor. Additionally, I am sure that there are some bad habits that I brought with me from past experiences, which lead to some parts of Open Dredmor not exactly following the Godot design plan. I figured marking these down as I come across them might benefit both Open Dredmor and Godot in the future.

## Loading external resources

From documentation I found, this was straightforward in Godot 2.0. However, I started experimenting after 3.0 reached maturity. Right out of the gate, I was finding mixed responses to how external resources should be loaded in engine. Godot expects all assets to be imported into the project and managed via the editor GUI. That is all well and good, except that I had the bright idea of building a game from existing assets in an arbitrary location on disk.

## Scenes are required to load new scripts

I appreciate the design goal of leveraging object oriented programming from the ground up in Godot. However, I want to drive as much as possible through code. This leads to a little mental overhead in that when all I want to do is load a new game state, an entire scene is required. Maybe there is a lighter way to do it, but Godot plays best when units of work are bundled into scenes.

## GUI Management

Godot GUI tools are powerful, but were clearly designed by someone who is a programmer first and a UI/UX designer second. Sometimes when you want to tweak a parameter on a GUI node it requires setting a property. Other times it requires calling an inherited method, other times you wind up setting style overrides. Everything else in godot is properties and methods and they tend to make sense. In stark contrast is the GUI system, which feels like it is on its sixth iteration by its twelfth developer. This whole system could use a burn to the ground rewrite and unify the interfaces. 

If that wasn't bad enough, the documentation is awful. Note that I only refer to the GUI docs. For the most part, Godot has wonderful documentation that is short and to the point. You can learn everything, including the language it uses, in a day. The best documention is a single page on skinning GUIs, and that doesn't cover even a tiny fraction of what is needed in practice. I am not too proud to admit that it took me three days to properly center autowrapping text in a label.

## Sprite animation system

This feels like a fleshed out mechanism from the Editor GUI, but restrictive from code. Here is a sample of documentation I combed through trying to ingest Pro Motion SPR files.

https://docs.godotengine.org/en/stable/classes/class_file.html#class-file-method-get-64
https://docs.godotengine.org/en/stable/classes/class_spriteframes.html#class-spriteframes
https://github.com/godotengine/godot/issues/18269
https://github.com/godotengine/godot-proposals/issues/475
https://godotengine.org/qa/7980/having-trouble-creating-keyframe-animations-in-code
https://godotengine.org/qa/36203/programmatically-add-a-frame-based-animationv			

At the end of the day, I couldn't get the delay between frames in an animation to change. It was more straightforward to roll a custom animation class for Open Dredmor. I would be happy to replace this in the future with a native solution that supports the same features.

## Debugging

The biggest problem I have with the debugger is that often a local I want to view doesn't show up at all. I have no clue what causes this to happen, but it happens almost every time I'm looking for a value in the debugger.