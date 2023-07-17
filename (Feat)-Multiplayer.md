This page documents the **(Feat) Multiplayer** mod.

# Introduction

This mod adds (some level of) multiplayer support to *The Planet Crafter*. 

Currently, this means the ability to play a world (new or existing save) by two or more players (host, clients).

# Installation

- Install [BepInEx](https://planet-crafter.fandom.com/wiki/Modding#Using_Mods).
- :arrow_down_small: Download the `akarnokd-FeatMultiplayer.zip` for both the host and client.
  - From NexusMods: https://www.nexusmods.com/planetcrafter/mods/29
  - From releases: https://github.com/akarnokd/ThePlanetCrafterMods/releases/latest
- Extract the zip into the `BepInEx\plugins` directory. 
  - Please keep the folder inside the zip so you'll end up with `BepInEx\plugins\akarnokd - (Feat) Multiplayer`
- Ask the host for its IP address.
  - If running on the same network (both computers behind NAT or a router), have the host start the game, then on the right side, read off the IP address (without the port) on the main screen.
- On the client, open `akarnokd.theplanetcraftermods.featmultiplayer.cfg`, find `[Client]`, and set `HostAddress` to the host's IP address. Example:

  ```
  [Client]

  ## The IP address where the Host can be located from the client.
  # Setting type: String
  # Default value: 
  HostAddress = 192.168.0.100
  ```

# ⚠️ Warnings

:warning: The mod is under active development. Things may not work, things may get weird, things may get out of sync.

:warning: Currently the mod doesn't support encrypted connections between the host and the client.

:warning: Play with someone you trust. Not everything is validated yet and most client messages are accepted at face value.

:warning: Backup your save!

:warning: Patches the vanilla game all over the place so this mod and other mods may break each other.

# Troubleshooting

The game and this mod creates log files in the game's save directory:

`%USERPROFILE%\AppData\LocalLow\MijuGames\Planet Crafter`

- `Player.log` *(both sides)*
- `Player_Client_[name].log` *(client side only)*
- `Player_Host.log` *(host side only)*

When reporting issues, please post these logs and if possible, post the save of the *Host* `Survival-x.json` as well.

# Configuration

The configuration file is in `BepInEx\config\akarnokd.theplanetcraftermods.featmultiplayer.cfg`

# Keyboard shortcuts

The following shortcuts work only when the player is not in an UI window. Some keys also require holding the *Accessibility Key* (default CTRL, vanilla settings):

| Shortcut | Description |
|---|---|
|<kbd>G</kbd>| Show Emote wheel. |
|<kbd>H</kbd>| Toggle showing the location info of other players in an overlay. |
|<kbd>CTRL+I</kbd> | Spawn chests with all sorts of items on the host. |
|<kbd>CTRL+P</kbd> | Trigger all kinds of meteor events on the host (one after the other). |
|<kbd>CTRL+H</kbd> | Toggle health/food/water drain (both sides). |

# Features

### 👍 These should work

- Host a co-op world by using one of the (existing or new) saves.
- Join a co-op world (up to 25 players, limited to 8 by default).
- The host world remembers the backpack and equipment of the client.
- See each other on the screen as Astronaut Avatar.
- See each other move around.
- Emote to each other.
- Change coloring of the host and client avatars via config.
- Sync up basic Terraformation status; i.e., grass, water shows for both players.
- Place buildings and items, such as machines, containers, furniture, etc.
- Place doors/windows on buildings
- Crafting
- Mine resources
- Grab items dropped to the ground
- Add and remove items to/from player-built containers
- Items dropped animate on the client side
- Doors open for the other player
- Unlock blueprint microchips; both players receive unlocks
- Set text on containers, labels
- Set colors on beacons
- Interacting with pre-placed chests (blue/golden)
- Terraformation speed
- UPnP port mapping
- Launching rockets by both parties
- See meteor shower and impacts on both sides
- Accessing machine inventories
- Asteroid resources syncing
- Grabbing vegetables or algae
- Seeing the same trees grow
- Sync of day-night cycle
- Sync environmental effects (storms, rains, etc)
- Equipping and unequipping equipment (client)
- Deconstructing on the client
- Game mode sync (chill, standard, intense, etc)
- Dying and death chests (standard only)
- Story elements (messages)
- See each other's flashlights
- Terrain greening upon joining the host
- Shredding items
- Recycling items
- DNA Manipulator
- Picking up larvae

### ⚠️ These may not work properly

- Story events (should trigger meteor events, but never got that far in testing).
- Spawning of special larvae
- The new machines of 0.5.005 (I can't even name them, sorry).

### ⛔ These don't work properly or at all (but I know about them)

- No jetpack effects
- Asteroid rocks not in sync or not visible
- Sky backdrop sync (moons can look out of phase)

:eyes: See also: [known issues](https://github.com/akarnokd/ThePlanetCrafterMods/issues/9).

# Mod compatibility

Depending on what other mods do to the game, some of them may or may not work properly, at all, or even break this mod.
See the sections below for working, non-working and unknown mods.

:information_source: All sorts of mods can be found here:
- https://planet-crafter.fandom.com/wiki/Modding#Current_Mods
- https://www.nexusmods.com/planetcrafter/mods/

## Compatible mods

Legend:
- 🌵 works, but some action needs to be taken
- 🆗 works, can be on either or both host and client
- 👻 ~~g~~host only

|Mod name|Author|Version|Link|Status|
|---|---|---|---|---|
| [(Cheat) Asteroid Landing Position Override](https://github.com/akarnokd/ThePlanetCrafterMods#cheat-asteroid-landing-position-override) | 😊 | latest | [File](https://github.com/akarnokd/ThePlanetCrafterMods/releases/latest) | 🆗 <sup>1</sup> |
| [(Cheat) Auto Consume](https://github.com/akarnokd/ThePlanetCrafterMods#cheat-auto-consume-oxygen-water-food) | 😊 | latest | [File](https://github.com/akarnokd/ThePlanetCrafterMods/releases/latest) | 🆗 |
| [(Cheat) Auto Launch Rockets](https://github.com/akarnokd/ThePlanetCrafterMods#cheat-auto-launch-rockets) | 😊 | latest | [File](https://github.com/akarnokd/ThePlanetCrafterMods/releases/latest) | 🆗 <sup>1</sup> |
| [(Cheat) Auto Sequence DNA](https://github.com/akarnokd/ThePlanetCrafterMods#cheat-auto-sequence-dna) | 😊 | latest | [File](https://github.com/akarnokd/ThePlanetCrafterMods/releases/latest) | 🆗 <sup>1</sup> |
| [(Cheat) Inventory Stacking](https://github.com/akarnokd/ThePlanetCrafterMods#cheat-inventory-stacking) | 😊 | latest | [File](https://github.com/akarnokd/ThePlanetCrafterMods/releases/latest) | 🌵 <sup>2</sup> |
| [(Cheat) Highlight Nearby Resources](https://github.com/akarnokd/ThePlanetCrafterMods#cheat-highlight-nearby-resources) | 😊 | latest | [File](https://github.com/akarnokd/ThePlanetCrafterMods/releases/latest) | 🆗 |
| [(Cheat) Teleport To Nearest Minable](https://github.com/akarnokd/ThePlanetCrafterMods#cheat-teleport-to-nearest-minable) | 😊 | latest | [File](https://github.com/akarnokd/ThePlanetCrafterMods/releases/latest) | 🌵 <sup>1</sup> |
| [(Fix) International Loading](https://github.com/akarnokd/ThePlanetCrafterMods#fix-international-loading) | 😊 | latest |[File](https://github.com/akarnokd/ThePlanetCrafterMods/releases/latest) | 🆗 |
| [(Feat) Command Console](https://github.com/akarnokd/ThePlanetCrafterMods#feat-command-console) | 😊 | latest |[File](https://github.com/akarnokd/ThePlanetCrafterMods/releases/latest) | 🌵 <sup>3</sup> |
| [(Feat) Space Cows](https://github.com/akarnokd/ThePlanetCrafterMods#feat-space-cows) | 😊 | latest |[File](https://github.com/akarnokd/ThePlanetCrafterMods/releases/latest) | 🌵 <sup>2</sup> |
| [(Misc) Plugin Update Checker](https://github.com/akarnokd/ThePlanetCrafterMods/wiki/(Misc)-Plugin-Update-Checker) | 😊 | latest | [File](https://github.com/akarnokd/ThePlanetCrafterMods/releases/latest) | 🆗 |
| [(Save) Automatic Save](https://github.com/akarnokd/ThePlanetCrafterMods#save-auto-save) | 😊 | latest | [File](https://github.com/akarnokd/ThePlanetCrafterMods/releases/latest) |🌵 <sup>1</sup> |
| [(UI) Continue](https://github.com/akarnokd/ThePlanetCrafterMods#ui-continue) | 😊 | latest | [File](https://github.com/akarnokd/ThePlanetCrafterMods/releases/latest) | 🆗 |
| [(UI) Custom Inventory Sort All](https://github.com/akarnokd/ThePlanetCrafterMods#ui-customize-inventory-sort-order) | 😊 | latest | [File](https://github.com/akarnokd/ThePlanetCrafterMods/releases/latest) | 🌵 <sup>2</sup> |
| [(UI) Hungarian Translation](https://github.com/akarnokd/ThePlanetCrafterMods#ui-hungarian-translation) | 😊 | latest | [File](https://github.com/akarnokd/ThePlanetCrafterMods/releases/latest) | 🆗 |
| [(UI) Italian Translation](https://github.com/akarnokd/ThePlanetCrafterMods#ui-italian-translation) | 😊 | latest | [File](https://github.com/akarnokd/ThePlanetCrafterMods/releases/latest) | 🆗 |
| [(UI) Menu Shortcut Keys](https://github.com/akarnokd/ThePlanetCrafterMods#ui-menu-shortcut-keys) | 😊 | latest | [File](https://github.com/akarnokd/ThePlanetCrafterMods/releases/latest) | 🆗 |
| [(UI) Overview Panel](https://github.com/akarnokd/ThePlanetCrafterMods#ui-overview-panel) | 😊 | latest | [File](https://github.com/akarnokd/ThePlanetCrafterMods/releases/latest) | 🆗 |
| [(UI) Show Consumable Counts](https://github.com/akarnokd/ThePlanetCrafterMods#ui-show-consumable-counts) | 😊 | latest | [File](https://github.com/akarnokd/ThePlanetCrafterMods/releases/latest) | 🆗 |
| [(UI) Show MultiTool Mode](https://github.com/akarnokd/ThePlanetCrafterMods#ui-show-multitool-mode) | 😊 | latest | [File](https://github.com/akarnokd/ThePlanetCrafterMods/releases/latest) | 🆗 |
| [(UI) Show Player Inventory Counts](https://github.com/akarnokd/ThePlanetCrafterMods#ui-player-inventory-counts) | 😊 | latest | [File](https://github.com/akarnokd/ThePlanetCrafterMods/releases/latest) | 🆗 |
| [(UI) Show Rocket Counts](https://github.com/akarnokd/ThePlanetCrafterMods#ui-show-rocket-counts) | 😊 | latest | [File](https://github.com/akarnokd/ThePlanetCrafterMods/releases/latest) | 🆗 |
| [(UI) Sort Saves](https://github.com/akarnokd/ThePlanetCrafterMods#ui-sort-saves) | 😊 | latest | [File](https://github.com/akarnokd/ThePlanetCrafterMods/releases/latest) | 🆗 |
| Asteroid Tweaks | Lathrey | 2.1.0 | [Lathrey-AsteroidTweaks.dll](https://github.com/TysonCodes/PlanetCrafterPlugins/releases/tag/v2.1.0) | 🌵 <sup>2</sup> |
| Auto Move | Lathrey | 2.5.0 | [Lathrey-AutoMove.dll](https://github.com/TysonCodes/PlanetCrafterPlugins/releases/tag/v2.5.0) | 🆗 |
| Disable Build Constraints | Lathrey | 2.5.0 | [Lathrey-DisableBuildConstraints.dll](https://github.com/TysonCodes/PlanetCrafterPlugins/releases/tag/v2.5.0) | 🆗 |
| Improve Performance | Lathrey | 2.5.0 | [Lathrey-ImprovePerformance.dll](https://github.com/TysonCodes/PlanetCrafterPlugins/releases/tag/v2.5.0) | 🆗 |
| Toggle Fog | Lathrey | 2.5.0 | [Lathrey-ToggleFog.dll](https://github.com/TysonCodes/PlanetCrafterPlugins/releases/tag/v2.5.0) | 🆗 |
| Better Jetpack | aedenthorn | 0.1.1 | [Nexus](https://www.nexusmods.com/planetcrafter/mods/5/) | 🆗 |
| Custom Flashlight | aedenthorn | 0.2.0 | [Nexus](https://www.nexusmods.com/planetcrafter/mods/7) | 🌵 <sup>2</sup> |
| Drill Sound | aedenthorn | 0.1.0 | [Nexus](https://www.nexusmods.com/planetcrafter/mods/6) | 🆗 |
| Remote Storage Access | aedenthron | 0.2.1 | [Nexus](https://www.nexusmods.com/planetcrafter/mods/13/) | 🆗 |
| Quick Rotate | aedenthorn | 0.1.0 | [Nexus](https://www.nexusmods.com/planetcrafter/mods/15) | 🆗 |
| Quick Store | aedenthron | 0.3.6 | [Nexus](https://www.nexusmods.com/planetcrafter/mods/10/) | 🆗 |
| Show Next Unlockables | aedenthron | 0.1.0 | [Nexus](https://www.nexusmods.com/planetcrafter/mods/18) | 🆗 |
| Fix Shallow Water | CarlKenner | 0.0.1 | [Link](https://github.com/CarlKenner/planetcrafter-mods/releases/latest) | 🆗 |
| Fix Units | CarlKenner | 0.0.1 | [Link](https://github.com/CarlKenner/planetcrafter-mods/releases/latest) | 🆗 |
| Discord Presence | Ludeo | 1.0.0 | [Discord.Presence.zip](https://github.com/Ludeo/PlanetCrafterMods/releases/tag/v2) | 🆗 |
| Terraformation Details Overlay | Ludeo | 1.0.0 | [Terraformation.Details.Overlay.zip](https://github.com/Ludeo/PlanetCrafterMods/releases/tag/v2) | 🆗 |
| Craft The Planet! | doublestop | 0.0.2 | [CraftThePlanet-0.0.2.zip](https://github.com/doublestop/planetcrafter-mods/releases/tag/All_Mods_v5) | 🆗 |
| Compass Always Visible | doublestop | 0.0.1 | [CompassAlwaysVisible-0.0.1.zip](https://github.com/doublestop/planetcrafter-mods/releases/tag/All_Mods_v5) | 🆗 |
| Custom Progress Speed | MikePdog | 1.0.1.1 | [mikeypdog-CustomProgressSpeed.zip](https://github.com/MikeyPdog/ThePlanetCrafterMods/releases/latest) | 🌵 <sup>2</sup> |
| No Fall Damage | cisox | 1.0.0.0 | [Nexus](https://www.nexusmods.com/planetcrafter/mods/68) | 🆗 |
| Toggle Beacons | cisox | 1.0.0.0 | [Nexus](https://www.nexusmods.com/planetcrafter/mods/70) | 🆗 |

- <sup>1</sup> Detects the multiplayer mod and disables itself on the client in multiplayer games.
- <sup>2</sup> Install on both the host and the client. Ensure their configs match on all sides.
- <sup>3</sup> Spawning items doesn't last on the client because the host will delete such objects.

## Incompatible mods

Legend:
- 🌵 doesn't work on its own but there might be a workaround
- ⛔ doesn't work at all and can't be fixed from this end

|Mod name|Author|Version|Link|Status|
|---|---|---|---|---|
| OreExtractorTweaks | Lathrey | <= 2.1.0 | [Lathrey-OreExtractorTweaks.dll](https://github.com/TysonCodes/PlanetCrafterPlugins/releases/tag/v2.1.0) | 🌵 <sup>1</sup> |
| Day Night Cycle Tweaks | Lathrey | <= 2.1.0 | [Lathrey-DayNightCycleTweaks.dll](https://github.com/TysonCodes/PlanetCrafterPlugins/releases/tag/v2.1.0) | ⛔ <sup>2</sup> |
| Creative Mode | skrwoor | <= 0.0.0.3 | [Nexus](https://www.nexusmods.com/planetcrafter/mods/2) | 🌵 <sup>3</sup> |
| Mobile Crafter | skrwoor | <= 0.0.0.1 | [Nexus](https://www.nexusmods.com/planetcrafter/mods/3) | ⛔ <sup>4</sup> |
| Auto Mine | aedenthorn | <= 0.2.2 | [Nexus](https://www.nexusmods.com/planetcrafter/mods/20) | ⛔ <sup>5</sup> |
| Better Meteorites | aedenthorn | <= 0.1.1 | [Nexus](https://www.nexusmods.com/planetcrafter/mods/4) | ⛔ <sup>6</sup> |
| Craft from Containers | aedenthorn | <= 0.3.2 | [Nexus](https://www.nexusmods.com/planetcrafter/mods/9) | ⛔ <sup>7</sup> |
| Spawn Objects | aedenthron | <= 0.3.0 | [Nexus](https://www.nexusmods.com/planetcrafter/mods/12) | ⛔ <sup>8</sup> |
| Storage Customization | aedenthorn | <= 0.3.2 | [Nexus](https://www.nexusmods.com/planetcrafter/mods/8) | ⛔ <sup>9</sup> |
| Shortcuts | doublestop | 0.0.5 | [Shortcuts-0.0.5.zip](https://github.com/doublestop/planetcrafter-mods/releases/tag/All_Mods_v5) | 🌵 <sup>10</sup> |
| Always Deconstruct | cisox | 1.0.0.3 | [Nexus](https://www.nexusmods.com/planetcrafter/mods/66) | ⛔ <sup>11</sup> |
| Keep items on death | cisox | 1.0.0.0 | [Nexus](https://www.nexusmods.com/planetcrafter/mods/67) | ⛔ <sup>11</sup> |
| Set respawn point | cisox | 1.0.0.0 | [Nexus](https://www.nexusmods.com/planetcrafter/mods/69) | ⛔ <sup>11</sup> |
 

- <sup>1</sup> May work when the **(Cheat) Machine Remote Deposit** mod of mine is also installed.
- <sup>2</sup> Runs with its own state and bypasses the vanilla day-night cycle. 
- <sup>3</sup> Dying on the client may not work properly, free crafting might not work.
- <sup>4</sup> Conflicting overrides (`TryToCraftInWorld`, `AddItemInEquipment`, `RemoveItemFromEquipment`).
- <sup>5</sup> Creates objects on the client (`CheckForNearbyMinables`).
- <sup>6</sup> Very likely conflicting overrides (`Asteroid_CreateImpact_Patch`).
- <sup>7</sup> Conflicting overrides; the host has to deduce materials.
- <sup>8</sup> Creates objects on the client (`WorldObjectsHandler.CreateXXX` use).
- <sup>9</sup> Modifies inventory size on the client, patches equipment change callbacks (not used on client).
- <sup>10</sup> Quickload borks the gamestate and network state on both host or client.
- <sup>11</sup> Conflicting overrides.

## Unknown

Anything not listed in the previous two sections not yet tested with this mod.

|Mod name|Author|Version|Link|Status|
|---|---|---|---|---|
| [*](https://github.com/akarnokd/ThePlanetCrafterMods#mods) | 😊 | latest | [File](https://github.com/akarnokd/ThePlanetCrafterMods/releases/latest) | ⚠️ not tried them yet |

# Future plans

I haven't decided about these yet.

- Ingame chat.
- Expose message sending and receiving via API to mods.

# FAQ

### Can more than one client join?

Yes.

### Will the mod support more than one client?

It does as of version 0.2.0.0

### Why does the other player look like that?

We don't have a full player model and I couldn't get anything other than these flat-images to work.

### UPnP says `error`

There could be a problem reaching your nearby router or NAT device, it doesn't support UPnP, or you are not behind NAT/router.
If your router does support UPnP, you may need to manually add port mapping in the device's setup.

# API

The mod specifies a public API that can be used for 
- detecting the current mode (singleplayer or multiplayer),
- creating and processing custom messages,
- sending standard objects as messages,
- retrieving client backpack and equipment inventories.

They are defined as delegate fields on the `FeatMultiplayer.Plugin` class to avoid paying the cost of reflective method calls for softly-depending mods.

Also the delegates use standard types only so that other mods don't have to depend on the binary/dll of the multiplayer mod for custom types.

## Accessing the API

First of all, a third party mod should define a (soft) dependency on this mod via the `BepInDepencency` annotation:


### Via a helper class

[FeatMultiplayerApi.cs](https://github.com/akarnokd/ThePlanetCrafterMods/blob/main/FeatMultiplayer/FeatMultiplayerApi.cs)

I recommend taking the class by source and using it in your project so it doesn't need a hard dependency on the multiplayer mod's dll.

```cs
FeatMultiplayerApi mApi = FeatMultiplayerApi.Create();

if (mApi.IsAvailable()) {
    Logger.LogInfo("Multiplayer mod found!");

    Logger.LogInfo("Current state: " + mApi.GetState());
}
```

### Manually

```cs
using BepInEx;

[BepInDependency(modFeatMultiplayerGuid, BepInDependency.DependencyFlags.SoftDependency)]
class SomePlugin : BaseUnityPlugin {

    const string modFeatMultiplayerGuid 
         = "akarnokd.theplanetcraftermods.featmultiplayer";

}
```
*(I recommend using a `const string` for this as we'll need the mod's Guid next.)*

Next, in preferably the `Awake` method, locate the the multiplayer mod's plugin object, and read off the fields starting with `api`.

```cs
using BepInEx.Bootstrap;

private void Awake() 
{

    if (Chainloader.PluginInfos.TryGetValue(
            modFeatMultiplayerGuid, out BepInEx.PluginInfo pi)) 
    {

        Func<string> apiGetMultiplayerMode = GetApi(pi, "apiGetMultiplayerMode");

        Func<string, int> apiCountByGroupId = GetApi(pi, "apiCountByGroupId");

        Action<Func<int, string, ConcurrentQueue<object>, bool>> apiAddMessageParser
              = GetApi(pi, "apiAddMessageParser");

        Action<Func<object, bool>> apiAddMessageReceiver
              = GetApi(pi, "apiAddMessageReceiver");

        Action<int, object> apiSend = GetApi(pi, "apiSend");

        Action<int> apiSignal = GetApi(pi, "apiSignal");

        Action<int, WorldObject> apiSendWorldObject = GetApi(pi, "apiSendWorldObject");

        Action<object, Action<object>> apiSuppressInventoryChangeWhile
              = GetApi(pi, "apiSuppressInventoryChangeWhile");

        Func<int, Inventory> apiGetClientBackpack
              = GetApi(pi, "apiGetClientBackpack");

        Func<int, Inventory> apiGetClientEquipment
              = GetApi(pi, "apiGetClientEquipment");
    }   

    // For convenience
    static T GetApi<T>(BepInEx.PluginInfo pi, string name) 
    {
        return (T)AccessTools.Field(pi.Instance.GetType(), name).GetValue(null);
    }
}
```

Of course, put the values into a (static) field inside your plugin.

## API details

### apiGetMultiplayerMode

Returns the current mode in string format: `MainMenu`, `SinglePlayer`, `CoopHost` or `CoopClient`.

Usage suggestion: call it in patched methods to check if multiplayer-specific behavior is necessary.

```cs
switch (apiGetMultiplayerMode()) 
{
    case "CoopHost": 
    {
        // Custom host behavior
        break;
    }
    case "CoopClient":
    {
        // Custom client behavior
        break;
    }
}
```

### apiCountByGroupId

Returns the count of existing `WorldObject` under a specific group identifier string.

This is more effective than counting them via `WorldObjectsHandler.GetAllWorldObjects()` as
the multiplayer mod already tracks these counts.

```cs
int biomassRockets = apiCountByGroupId("RocketBiomass1");
```

### apiAddMessageParser

Registers a `Func` object that will be called when a non-standard message is parsed for a client on the **background thread**.

This function will receive the client identifier, the raw message string and a queue to talk to the UI thread. The function
should return `true` if it successfully identified and parsed the message so no other parsers need to be tried.

🚫 Multi-client is currently not supported so the clientId parameter is ignored.

```cs
// register the method
apiAddMessageParser(ParseMyMessage);

// the custom object parsed
class MyMessage {
    int clientId;
    string content;
}

// the parser
static bool ParseMyMessage(int clientId, string str, ConcurrentQueue<object> queue) {
    if (str.StartsWith("MyMessage=")) 
    {
        queue.Enqueue(new MyMessage() 
        {
            clientId = clientId,
            content = str.Substring(10)
        });
        return true;
    }
    return false;
}
```

### apiAddMessageReceiver

Registers a `Func` that will receive the non-standard parsed message object and perform the necessary actions on the **UI thread**.

This function will receive the parsed message object and should return `true` if it successfully processed the message.

```cs
// register the method
apiAddMessageReceiver(ReceiveMyMessage);

// the receiver
static bool ReceiveMyMessage(object obj)
{
    if (obj is MyMessage myMessage) {
        MijuTools.Managers.GetManager<BaseHudHandler>()
            .DisplayCursorText("", 3f, myMessage.content);
        return true;
    }
    return false;
}
```

### apiSend

Queues up an object to be sent to a particular or all clients. 

The object should implement `ToString` in a way that can be identified by a parser on the other side.

:warning: The only requirement is that the string returned by `ToString` does not accidentally 
contain the newline `\n` character as it is used to identify the boundaries of messages.

:information_source: In `CoopClient` mode, the `clientId` parameter should be zero, indicating the target is
the host. In `CoopHost` mode, a `clientId` of zero means broadcast to all clients; non-zero targets a specific
client.

🚫 Multi-client is currently not supported so the clientId parameter is ignored.

:information_source: The string conversion will happen on the **background thread**.

:information_source: The message is only queued and may not be sent immediately. Use the `apiSignal` to
send it out over the network immediately.

:information_source: To send a `WorldObject`, use `apiSendWorldObject`.

```cs

int clientId = 0; // all clients or to the host.
apiSend(clientId, new MyMessageToSend() { content = "Hello world!" });

class MyMessageToSend {
    string content;
    public override string ToString()
    {
        return "MyMessage=" + content + "\n";
    }
}
```

You can also create the string upfront and send it directly:

```cs
apiSend(0, "MyMessage=Hello World!\n");
```

### apiSignal

Signals the network stack to send out any queued-up messages immediately.

Usually this should be called right after an `apiSend` call.

🚫 Multi-client is currently not supported so the clientId parameter is ignored.

```cs
apiSend(0, "MyMessage=Hello World!\n");

apiSignal(0);
```

### apiSendWorldObject

Sends a `WorldObject` out immediately to the target client.

🚫 Multi-client is currently not supported so the clientId parameter is ignored.

:information_source: there is no need to call `apiSignal` after this method.

```cs
using SpaceCraft;

Group group = GroupsHandler.GetGroupViaId("Iron");
WorldObject wo = WorldObjectsHandler.CreateNewWorldObject(group, 0);

apiSendWorldObject(wo);
```

### apiSuppressInventoryChangeWhile

Allows performing an action and not send out the related inventory change messages.

It takes an object and an action, which will receive the former object when executing.

```cs
Inventory inventory = InventoriesHandler.GetInventoryById(1);
apiSuppressInventoryChangeWhile(inventory, AddToInventory);

static void AddToInventory(object inv) 
{
    var inventory = inv as Inventory;

    Group group = GroupsHandler.GetGroupViaId("Iron");
    WorldObject wo = WorldObjectsHandler.CreateNewWorldObject(group, 0);
    apiSendWorldObject(wo);

    inventory.AddItem(wo);
}
```

### apiGetClientBackpack

On the host, it returns the given client's shadow backpack inventory, or `null` if not present.

Use it to put items into the client's inventory.

🚫 Multi-client is currently not supported so the clientId parameter is ignored.

```cs
Inventory inv = apiGetClientBackpack(1);
if (inv != null) 
{
    apiSuppressInventoryChangeWhile(inventory, AddToInventory);
}
```

### apiGetClientEquipment

On the host, it returns the given client's shadow equipment inventory, or `null` if not present.

Use it to put equipment into the client's equipment slots.

🚫 Multi-client is currently not supported so the clientId parameter is ignored.

```cs
Inventory inv = apiGetClientEquipment(1);
if (inv != null) 
{
    Group group = GroupsHandler.GetGroupViaId("Backpack1");
    WorldObject wo = WorldObjectsHandler.CreateNewWorldObject(group, 0);
    apiSendWorldObject(wo);

    inv.AddItem(wo);
}
```

### apiSendInventory

Host only. Sends the entire inventory object to the client, including its size and content.

:information_source: The inventory gets automatically created on the client if it didn't exist.

🚫 Multi-client is currently not supported so the clientId parameter is ignored.

:information_source: The message is only queued and may not be sent immediately. Use the `apiSignal` to
send it out over the network immediately.

```cs
Inventory inv = apiGetClientEquipment(1);

inv.GetInsideWorldObjects().Clear();
inv.SetSize(6);

apiSendInventory(1, inv);
apiSignal(1);
```