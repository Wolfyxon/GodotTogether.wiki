Frequently asked questions.

Also see [[Troubleshooting]].

## Can I use the plugin in a commercial project?
**Yes!**
You can **freely create** paid closed source **commercial projects**.

The GPL license applies **only to the plugin itself**.  
Your projects are **your property** and you have **full rights** over them.

Just make sure to add `addons/GodotTogether` to your exclude list for each export so the plugin's code doesn't end up in your export game, where it's useless anyway, but I won't sue you if you don't.

## Does it work on Windows/Linux/MacOS?
Yes, the plugin should work on any operating system.

It's written in pure GDScript and doesn't rely on compiled binaries or OS-specific features.

## How do I install it?
See [installation guide in README](https://github.com/Wolfyxon/GodotTogether?tab=readme-ov-file#installation).

## How do I use it with someone outside of my network?
See the [hosting outside your network](Hosting-outside-your-network) guide.

## Does it work with other plugins?
It should, but it depends what the other plugins are doing.

GodotTogether will have issues if another plugin:
- Uses the Godot's multiplayer API in the editor
- Manipulates the Godot's interface in a similar way

But if you for example use some plugin that places nodes or modifies them in any way, GodotTogether will still detect these changes and sync them like if you would manually do them.

## Can I still use git alongside the plugin?
Yes.

GodotTogether has nothing to do with git, so you can freely use them together without any conflicts.

## What's the possibility of my project getting corrupted?
Low, even if Godot freezes or crashes. 
Personally it has never happened to me and nobody ever reported it.

However you should still obviously make frequent backups.

If the plugin itself doesn't corrupt your project, people who you collaborate with may mess something up if they don't like you or want to troll you.

## Does it support Godot 3?
No.

The plugin is only supported and developed on the latest version of Godot 4.

## I found a bug / I have a question
Feel free to [open an issue](https://github.com/Wolfyxon/GodotTogether/issues/new/choose) if you found a bug or have a question.
