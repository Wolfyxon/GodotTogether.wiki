# Common issues and how to resolve them
Also see the [frequently asked questions](FAQ).

## The plugin doesn't appear in the plugins tab
Ensure the unpacked plugin folder is placed in the `addons` folder.

The file structure **must** look like this:
```
YourProject
|_ addons
  |_ GodotTogether
    |_ plugin.cfg

|_ project.godot
```
Exact names are important!
 
## Godot freezes/crashes when reloading a scene
This is a very annoying bug that the solution for is still unknown.

It seems to most commonly happen when you reload a scene, while having nodes selected.  
This is the Godot bug report: https://github.com/godotengine/godot/issues/114710

Remember to unselect all nodes before reloading scenes, and hope for the best. 

## Godot crashes when starting the plugin
This is a known issue on Windows. Its cause is unknown.

Simply try again.

## My node changes don't appear for other users 
This is a bug that keeps getting fixed and reappearing.
This is not your fault.

You can try restarting the plugin or rejoining.

## Errors when enabling the plugin
If you see errors in the console and the plugin doesn't work (or only works partially), try restarting Godot.

If the issue persists, [report it here](https://github.com/Wolfyxon/GodotTogether/issues) and include all the errors.

## I have a problem with something else
[Open an issue](https://github.com/Wolfyxon/GodotTogether/issues/new/choose) to submit a question or a bug report.