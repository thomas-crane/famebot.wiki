# How the software works.
This page is an overview of each of the components which make up this software. Refer to the [project overview](https://github.com/thomas-crane/famebot/wiki/Project-overview#project-structure) for info on where each of the components are.
## `Plugin.cs`
`Plugin.cs` is the main file of the bot and is the class which implements KRelay's `IPlugin` interface. It contains all of the packet hook methods as well as the code to move the bot and perform several other useful features.
#### `#region WINAPI ... #endregion`
These are methods which are platform invoked from the Windows API.
+ `GetForegroundWindow()` is used to bind the bot to the client.
+ `SendMessage(...)` is used for keyboard input simulation as well as some GUI functionality.
+ `GetWindowRect(...)` and `ScreenToClient(...)` are used in the press play feature to help locate the part of the screen to click on.
#### `public void Initialize(Proxy proxy){ ... }`
This is called when the plugin is initialized by KRelay. It is used for several things.
+ Instantiating lists.
+ GUI and config.
+ Attempt to auto bind with client.
+ `proxy.HookCommand(...)` declarations. These are the commands you can use in game.
+ `proxy.HookPacket(...)` declarations. These are the packets which the bot intercepts in order to operate.
+ Adds event handler subscriptions for client connection/disconnections, GUI events and message events.
#### `private void ReceiveCommand(Client client, string cmd, string[] args){ ... }`
This is where the in game commands are declared.
+ `"bind"` calls `GetForegroundWindow()` to get the window handle (`hWnd`) of the flash player.
+ `"start"` starts the bot.
+ `"gui"` opens the gui.
#### `private void Stop(){ ... }`
This stops the bot and clears all lists used by the bot.
#### `private void Start(){ ... }`
This starts the bot. It checks if the current map is the nexus and if auto connect is enabled. If that is the case the bot will attempt to connect to the fullest realm. Otherwise it will just activate the bot.