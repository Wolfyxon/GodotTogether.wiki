# Common issues and how to resolve them
Also see the [frequently asked questions](FAQ).

## The plugin doesn't appear in the plugins tab
Ensure the unpacked plugin folder is placed in the `addons` folder.

The file structure must look like this:
```
YourProject
|_ addons
  |_ GodotTogether
    |_ plugin.cfg

|_ project.godot
```
 
## Godot freezes/crashes when reloading a scene
This is a very annoying bug that the solution for is still unknown.

There isn't much you can do.

## My node changes don't appear for other users 
This is a bug that keeps getting fixed and reappearing.
This is not your fault.

You can try restarting the plugin or rejoining.


## A bunch of errors when opening Godot with the plugin
You may see:
```
  ERROR: scene/resources/resource_format_text.cpp:282 - Parse Error: Busy. [Resource file res://addons/GodotTogether/src/scenes/GUI/chat/chat.tscn:33]
  ERROR: Failed loading resource: res://addons/GodotTogether/src/scenes/GUI/chat/chat.tscn. Make sure resources have been imported by opening the project in the editor at least once.
  ERROR: scene/resources/resource_format_text.cpp:282 - Parse Error: Busy. [Resource file res://addons/GodotTogether/src/scenes/GUI/chat/chat.tscn:33]
  ERROR: Failed loading resource: res://addons/GodotTogether/src/scenes/GUI/chat/chat.tscn. Make sure resources have been imported by opening the project in the editor at least once.
  ERROR: scene/resources/resource_format_text.cpp:282 - Parse Error: Busy. [Resource file res://addons/GodotTogether/src/scenes/GUI/chat/chat.tscn:33]
  ERROR: Failed loading resource: res://addons/GodotTogether/src/scenes/GUI/chat/chat.tscn. Make sure resources have been imported by opening the project in the editor at least once.
```
Don't worry, it's just Godot being weird. The plugin should still work.

## I have a problem with something else
[Open an issue](https://github.com/Wolfyxon/GodotTogether/issues/new/choose) to submit a question or a bug report.