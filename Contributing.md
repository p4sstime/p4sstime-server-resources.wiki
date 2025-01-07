To work on this plugin, here are the steps:

### Setting up a TF2 server

First, you must set up a TF2 server in order to test the plugin. This can be hosted on your local computer through `sv_lan 1`.

1. Setting up the server:

   - Guide for Windows: https://wiki.teamfortress.com/wiki/Windows_dedicated_server
   - Guide for Linux: https://wiki.teamfortress.com/wiki/Linux_dedicated_server

2. Installing MetaMod:Source and SourceMod on the server (follow the "dedicated server" instructions): https://wiki.alliedmods.net/Installing_SourceMod_(simple)

### Working on the plugin

1. Clone the contents of the repository to the `[server]/tf/addons/sourcemod` folder. The plugin source code can be found under `scripting/`.

#### Linux

2.  The compile shell script in `scripting/compile.sh` (`p4sstime-scripts/compile.sh` on `next`) will compile all .sp files listed in `scripting/` to `plugins/`. With SourceMod, there should come an executable named `spcomp`, which will compile the plugin for you.

    - _Note: If you open this repository using VSCode, there is a "compile all plugins" task that will run this script for you._
    - Here's expected output:

    ```
     $ ./scripting/compile.sh

    	Compiling p4sstime.sp ...
    	SourcePawn Compiler 1.11.0.6964
    	Copyright (c) 1997-2006 ITB CompuPhase
    	Copyright (c) 2004-2021 AlliedModders LLC

    	p4sstime/spawnball.sp(1) : warning 242: function "Command_PasstimeSpawnBall" should return an explicit value
    	Code size: 57796 bytes
    	Data size: 21468 bytes
    	Stack/heap size: 18516 bytes
    	Total requirements: 97780 bytes

    	1 Warning.
    ```

    I've fixed the warning above, but it's left in as an example.

#### Windows

It's compiled like a normal SourceMod plugin with includes on Windows. See official documentation [here](https://wiki.alliedmods.net/Compiling_SourceMod_Plugins).

You need to download [Sourcemod](https://www.sourcemod.net/downloads.php?branch=stable) itself. Inside `addons/sourcemod/scripting` is `spcomp64.exe`. Drag the `p4sstime.sp` file onto the .exe. You should get a similar output message like the one above.

---

From there on you should be set to modify the .sp files, compile the plugin, and run your SourceMod server. To hot-reload the plugin with new changes, run `sm plugins reload p4sstime` serverside (or `rcon sm plugins reload p4sstime` through rcon), and see your changes!

If you use VS Code, blake++ recommends you use [SourcePawn Studio](https://github.com/Sarrus1/sourcepawn-studio), an extension that makes working in SourcePawn a lot easier and adds a lot of QoL features. You can also set it up to where you can compile within VS Code itself.

Note: this plugin has a _really_ strict `.gitignore`. If you add a new file outside of the `scripting/p4sstime/` folder, chances are it may not be picked up. Remember to include your new file in the `.gitignore`.