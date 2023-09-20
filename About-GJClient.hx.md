# Implementation
When you're about to implement the `GJClient.hx` in your game/FNF Mod, you need to make sure about some stuff.
- You must set a static variable to act as an instance of `GJClient` in a class to be run globally. (By example: The `Main` class of your game/FNF Mod)
- You must set the `game` variable of the `GJClient` with the respective credentials, using a separated class that's gonna be private. (not shown to public at all)

## Example (if downloaded from GitHub)
1. Go to the latest version package page and download the `source code.zip` file.
2. Once downloaded, move the `gamejolt` folder to the `src` folder of your game/FNF Mod.

## Example (if downloaded using Haxelib)
1. Open the Command Prompt and type `haxelib install HaxeGJClient`.
2. Once the process is done, go to the `project.xml` file of your game/FNF Mod and type
```xml
<haxelib name="HaxeGJClient" if="desktop" />
```