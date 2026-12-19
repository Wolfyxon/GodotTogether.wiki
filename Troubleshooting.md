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

## Nothing happens when I enable the plugin
Check the console for errors.

If the errors don't tell you what to do, continue reading this page and if it doesn't help, [report a bug](https://github.com/Wolfyxon/GodotTogether/issues/new/choose).

## "...hides a global script class" error
You may have installed the plugin multiple times.

A common mistake is installing the source code where you put 'GodotTogether-main' in your addons folder and then realize it's not supposed to be like that, so you download it again naming it 'GodotTogether', but not deleting the old 'GodotTogether-main'.

Ensure there is only one version of GodotTogether installed and it's named `GodotTogether`, not ~~`GodotTogether-main`~~, ~~`GodotTogether SOMETHING`~~.

## Errors in general when enabling the plugin
**Ensure there is only one version of GodotTogether installed and it's named `GodotTogether`, not ~~`GodotTogether-main`~~, ~~`GodotTogether SOMETHING`~~**.

If you are sure everything is correct, try restarting Godot.

If that doesn't help, [report it here](https://github.com/Wolfyxon/GodotTogether/issues) and make sure to include the full console output.

## Godot crashes when enabling the plugin
This is a very common issue on Windows.
Currently there is no fix available.

Simply try until it eventually works.

## I can't connect

Here's a checklist:
- Do you have internet or local connection? (Trust me, even the smartest people can forget this)
- Is the host properly exposed? [How to host outside your local network](Hosting-outside-your-network)
- Are both of you authorized in the network?
- See if both of you can reach each other by running in your terminals/cmd: `ping ip.address.here`
- Are you connecting to the same port as the server is running on?

## I'm stuck on "Waiting for host's approval"
This means the host hasn't manually approved your connection.
Tell them to do that.

Otherwise this is a bug. Please report it.

## TileMap doesn't sync
Use `TileMapLayer` instead.

The old `TileMap` is deprecated and implementing mode sync for it would create performance hell and would require a lot of effort. It's not worth it for something that's going to be removed.

## "RPC checksum failed" error in the console
You and the host are using different versions of the plugin (likely a release and source code version).
You both need to be using the exact same version.

## My changes don't appear for other users
(First read the section above)
 
This is a bug.
This is not your fault.

You can try restarting the plugin or rejoining.
If the issue persists, report a bug.

## "Connection lost" right after connecting
The host is running a newer (not yet officially released) source code version of the plugin.

New plugin versions reject old versions, but the old ones are unable to interpret the error message and just say "connection lost".

Simply you need to update to the host's version or they have to downgrade to yours.

## I have a problem with something else
Feel free to [Open an issue](https://github.com/Wolfyxon/GodotTogether/issues/new/choose) to submit a question or a bug report.  
If you want immediate support, [join the Discord server](https://discord.com/invite/RztUGCK), but be aware that I may not be online (especially outside 7:00 AM - 11:00 PM UTC).

I'm happy to help you!