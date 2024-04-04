### Downloading the Project

First things first, you'll need the project downloaded so it's ready for use. There are two ways you could go about this - the preferred method is [git](https://git-scm.com/downloads), which lets you make backups of changes to your own projects in case you make changes that end up breaking things, or you could download the project from GitHub as a .zip file. Learning git itself is highly recommended and isn't too hard, but for simplicity's sake, go ahead and click `Download ZIP` via the `Code` button on the main page of the repository here:

![image](https://github.com/Topodic/CompassOSC/assets/43795565/7603623e-28b0-4148-89bb-afc5b50c7a79)

This guide is written with the intent of creating a module for use with the [Customizable Player Models](https://modrinth.com/plugin/custom-player-models) Minecraft mod and its corresponding [OSC Compatibility](https://modrinth.com/mod/cpmoscc) addon, and thus uses appropriate examples. Make sure you've gone to `Edit > Tools > OSC Settings` in the CPM editor, and make sure `OSC Enabled` is ticked, `Port` is set to 9000, and `Address` is set to `localhost:9001` or `127.0.0.1:9001`. You may change these if you'd like, but these default values will be expected for the sake of this guide.

---

### Getting Godot

Next, you'll need to download the latest v4.x release of the [Godot Engine](https://godotengine.org/download/). It's a standalone executable so there's no lengthy setup or anything. Once you have it downloaded, run the executable and you should see something like this:

![image](https://github.com/Topodic/CompassOSC/assets/43795565/9b6c1ee0-ed7f-4ab0-a316-406129536e07)

Select `Import` and navigate to where you saved the .zip file in `Project Path`. Create a new folder in a place you'd like to store the project and point `Project Installation Path` there.

![image](https://github.com/Topodic/CompassOSC/assets/43795565/b883a806-ff55-48c9-8161-66392ad8565b)

(Your paths might look different from mine depending on OS.)

Now select `Import & Edit`, and the full editor should show up with the project now open and ready to go.

![image](https://github.com/Topodic/CompassOSC/assets/43795565/1b3dab26-9f7e-49e3-b2a7-5c0874bd1576)

---

### Creating a New Module

In the bottom left corner you'll find the filesystem docker, showing the project's structure. First off, right-click on the root `res://` folder and under `Create New`, select `Folder...` and call it `modules`.

![image](https://github.com/Topodic/CompassOSC/assets/43795565/ff17948b-be6c-4400-bb8a-c348b7326314)

![image](https://github.com/Topodic/CompassOSC/assets/43795565/d8d37fdf-b2e9-42a7-9b9b-8ba1b5ab80c7)

Then, right-click this new folder and again under `Create New`, select `Scene...`, which will open a dialog like this:

![image](https://github.com/Topodic/CompassOSC/assets/43795565/b7b6c19c-9303-443a-b6d7-526fbd1ae77d)

Click the button to the right of the option labelled `Node` to open a list of classes that the node can be. This is a big list, but you're only after one here. Type `CPMOSCModule` and select it if it's not already selected, then click `Pick` at the bottom.

![image](https://github.com/Topodic/CompassOSC/assets/43795565/53bb120e-b3d0-4a62-85e1-6595401f2f15)

![image](https://github.com/Topodic/CompassOSC/assets/43795565/95ba2f55-a3b8-40e8-b8a0-198679015dfc)

The `Create New Scene` dialog should now look something like this:

![image](https://github.com/Topodic/CompassOSC/assets/43795565/6e855d37-b8c3-449b-b0dd-1fdd0b179c2d)

Type in a name for your module in the `Scene Name` field. For the sake of this guide I will use `MyNewModule`, but call it whatever you'd like, and then click `OK`.

![image](https://github.com/Topodic/CompassOSC/assets/43795565/86995ee0-985c-4eaf-a74e-ae9e76e6c7a7)

The editor should now open to your new scene, where the root is `MyNewModule`. Select it in the scene tree docker at the top left, and take a look at the inspector docker on the right. You should see fields that allow you to fill out information about your module, so go ahead and do that. For the sake of this guide, anything will do. If you hover over each field, you'll get a description of what that field is for.

![image](https://github.com/Topodic/CompassOSC/assets/43795565/f2df83ab-8d4c-42c8-b7a8-c156e52a8e4e)

![image](https://github.com/Topodic/CompassOSC/assets/43795565/b8eeae3d-584c-4c57-8375-c10837693a56)

Save the scene, and click the `Run Project` button in the top right or press `F5` to run the main program and open the `Loaded Modules` tab to ensure your module is loaded.

![image](https://github.com/Topodic/CompassOSC/assets/43795565/2c2453b1-d1be-45c4-9ff9-b154fc938f69)

Looking good!

---

### Extension

This new module doesn't do anything just yet, so let's fix that. Navigate back to the `MyNewModule` scene if you aren't there. In order to start giving this module its own behavior, you'll need to extend the `CPMOSCModule.gd` script. To do this, right click the root `MyNewModule` node, and select `Extend Script...`. Click on the `Template` dropdown and select `CPMOSCModule: New Module`, and name your script whatever you'd like, but it's recommended to keep it the same as your root node. Then, select `Create`, and the script editor should open in the main view with a basic script ready for use.

![image](https://github.com/Topodic/CompassOSC/assets/43795565/8874eefe-e35c-4f56-9e0d-fd011f8cf235)

![image](https://github.com/Topodic/CompassOSC/assets/43795565/e7c3d7d3-7d3f-43b7-9e49-15d171e11f82)

As you can see, a function called `on_message_received` is already present. When your module is loaded, this function will be called every time CompassOSC receives a message via OSC, and is where you will put most of your logic for a basic module. Modules also have access to a function called `send_message`, which allows you to send a message via OSC in turn. They also have access to all of Godot's own functions for the `Node` class, but for the purposes of this guide, you won't be using those.

---

### Message Exchange

You now have access to a lot of data from CPM that you can operate on and respond to. The `address` parameter is the address of the message from CPM, all of which are prefixed by `/cpm/`, and then followed by some identifier, like `wearingLegs`, `moveAmountX`, or `offhand/count`. The `arguments` parameter is an array of data sent to that address, examples for the previous addresses could be `[true]`, `[0.2100302]`, or `[24, 64]`, respectively.

For this module, let's say that we want to detect and report back to the game whether or not the player is under the effects of a certain potion, a fairly common thing you might want to do that isn't normally possible with CPM. Thankfully, CPM does indeed send this information through OSC under the message "/cpm/potion", so you'll add a check for that first, using an `if` statement:

```gdscript
func on_message_received(address, arguments):
    if address == "/cpm/potion":
        pass
```

Optionally, you may find it helpful to use the included `Logging` utility or Godot's native `print` function to write the arguments of the message to the console, like so:

```gdscript
func on_message_received(address, arguments):
    if address == "/cpm/potion":
        Logging.write(str(arguments), Logging.MessageLevel.DEBUG)
```
This will help you get an idea of what sorts of things are sent to each address, or you can check the list I've compiled [here](https://topodic.neocities.org/mods/cpm_osc_message_list) on my website for most if not all messages CPM sends and examples of arguments it sends to each address.

This address in particular receives a list of potion effects the player is currently under, along with strength, remaining duration, and particle toggle. Example:
`["minecraft:invisibility", 0, 3422, false, "minecraft:water_breathing", 0, 9546, false, "minecraft:jump_boost", 0, 3477, false]`

We don't need to worry about the extra values, just the potion effect IDs. To keep things simple, let's just check each index to see if it has the potion effect ID we're looking for. In particular, let's check if the player is under the effect of a Potion of Weakness:

```gdscript
func on_message_received(address, arguments):
    if address == "/cpm/potion":
        Logging.write(str(arguments), Logging.MessageLevel.DEBUG)
        for value in arguments:
            if !(value is String): # Skip this if it's not an ID.
                continue # Skips remaining code and goes to the next value in arguments.
            if value == "minecraft:weakness":
                Logging.write("Player is weak!")
```

Load a Minecraft world and drink a Potion of Weakness. Then, run the CompassOSC project (`F5` in Godot) and something like this should appear in your console:

![image](https://github.com/Topodic/CompassOSC/assets/43795565/1135c632-e89f-49f6-a93c-84dc07716594)

(`DEBUG` level messages are disabled by default, so enable them in the `Settings` tab if you'd like.)

All that's left now is to send a message back to CPM so it knows what to do. Let's keep track of if we've found the appropriate potion, like so:

```gdscript
func on_message_received(address, arguments):
    if address == "/cpm/potion":
        Logging.write(str(arguments), Logging.MessageLevel.DEBUG)
        var player_has_weakness = false
        for value in arguments:
            if !(value is String): # Skip this if it's not an ID.
                continue # Skips remaining code and goes to the next value in arguments.
            if value == "minecraft:weakness":
                Logging.write("Player is weak!")
                player_has_weaknesss = true
```

We can then send a message back to CPM via OSC using `send_message`. We could send it only if the player is affected, but let's always send it so it also sends `false` when the player *isn't* affected, and thus can turn off any animations it might enable when active:

```gdscript
func on_message_received(address, arguments):
    if address == "/cpm/potion":
        Logging.write(str(arguments), Logging.MessageLevel.DEBUG)
        var player_has_weakness = false
        for value in arguments:
            if !(value is String): # Skip this if it's not an ID.
                continue # Skips remaining code and goes to the next value in arguments.
            if value == "minecraft:weakness":
                Logging.write("Player is weak!")
                player_has_weakness = true
        send_message("weakness", player_has_weakness) # Will send to "/mynewmodule/weakness".
```

Run the project with a Minecraft world loaded, and under settings, enable logging for Outgoing to see if the messages are being sent via the console:

![image](https://github.com/Topodic/CompassOSC/assets/43795565/8e10e3d0-23a0-4b1e-8d75-6361f4ec9160)

With that, the module itself is now functional, and all that's left is to set up the appropriate animation(s) in CPM.

---

### Animation

Now that CPM is receiving messages, we can set up an animation that activates and deactivates accordingly. For simplicity's sake, we'll just make it so the player throws up their arms when affected by weakness. In the CPM editor, open the OSC Animation Wizard under `Edit > Tools > OSC Animation Wizard`.

![image](https://github.com/Topodic/CompassOSC/assets/43795565/c7f146cb-a62c-475f-9573-1e1356e236f8)

![image](https://github.com/Topodic/CompassOSC/assets/43795565/2162f668-946c-4073-a1e5-f078429d66e9)

`OSC Path` should be set to a message sent by the module. In this case, it will be `/mynewmodule/weakness`. The rest of the settings are irrelevant for this example, so it should just look like this:

![image](https://github.com/Topodic/CompassOSC/assets/43795565/00a43da0-9238-4a94-af27-b3467968adfa)

Hit `Create New`, and ensure that it is a `New Toggle Layer` with `Command Activated Animation` active, then press `Ok`. Navigate to the `Animations` tab and select the new animation. With how our message is structured, this animation will continuously loop while the player is affected by weakness, and disabled when they aren't. Adjust the model however you'd like - any number of frames and duration will do. Save your model and test it in-game. (Don't forget to run CompassOSC in Godot!)

[weakness.webm](https://github.com/Topodic/CompassOSC/assets/43795565/273ce1dc-053c-492b-b447-e154c4b67383)

---

### Exporting

With the module complete, all that's left is to export it for use in the standalone client. This is highly recommended for actual usage, as standalone builds use far less memory than the entire Godot editor. Before starting the export, you should put your module's `.tscn` file and its `.gd` script into their own folder under `modules`, like so:

![image](https://github.com/Topodic/CompassOSC/assets/43795565/8911fc5e-cb4a-4a5e-81cb-bcfc91d2e28d)

A tool is provided to make exporting as simple as possible - in the filesystem dock, expand the `core` folder if it's not already, and double-click `ModuleExporter.tscn` to open the module exporter scene, and press `F6` to run it. It should look like this:

![image](https://github.com/Topodic/CompassOSC/assets/43795565/3e527546-2456-4f1e-a5b3-007e0a867a2e)

Follow the instructions to select your module's folder and where you wish for the resulting `.pck` file to be saved - this `.pck` file is what you'll use and/or distribute for the standalone client. When you've verified the paths are correct, click `Export` and wait until the process is complete (currently, this is indicated by whether or not the `...` buttons can be pressed).

![image](https://github.com/Topodic/CompassOSC/assets/43795565/cf2bfb7b-c20f-4b73-a3d3-b75e8d188dd5)

With that, you've successfully created your first module. To use it in the standalone version of CompassOSC, drop the resulting `.pck` file into a `modules` folder next to the main CompassOSC executable, creating the folder if it doesn't already exist, and run CompassOSC to ensure that the module is loaded. (I recommend running it with a command line so you have access to logging output.)

![image](https://github.com/Topodic/CompassOSC/assets/43795565/b95b69d9-fb89-4bf1-bbdf-6a916ef9fde4)

![image](https://github.com/Topodic/CompassOSC/assets/43795565/46fb5da0-d093-49c4-a62a-cf9df8cd5ace)