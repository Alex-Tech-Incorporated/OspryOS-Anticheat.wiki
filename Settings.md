# Anticheat Settings
This part of the Wiki will detail all Data variables within the Loader's Settings ModuleScript.

You can find it under `Loader` > `Config` > `Settings`

# Server-Sided Detections
## `HumanoidChecks`
Toggles the Server's Humanoid State change Detection

## `MagnitudeChecks`
Toggles the Server's Magnitude change Detection

> [!IMPORTANT]
> Make sure you have the [Humanoid State Whitelist](https://github.com/Alex-Tech-Incorporated/OspryOS-Anticheat/wiki/Data#whitelistedstates) set up in [Data](https://github.com/Alex-Tech-Incorporated/OspryOS-Anticheat/wiki/Data) before using Magnitude or Humanoid Checks to fit your game's needs!

# Client-Sided Detections
## `Load_Timeout`
The Time (in seconds) before a Client is counted as "timed-out" while loading

## `NoclipDetection`
Toggles the Client's Noclip Detection option

> [!NOTE]
> Noclip Detection Supports Raycasting and Aggresive validation options.
>
> Please check out our [Noclip Datasheat](https://github.com/Alex-Tech-Incorporated/OspryOS-Anticheat/wiki/Data#noclip-detection) for more info and setup.

## `BtoolsDetection`
Toggles the Client's Btools Detection option, which attempts to find F3x's Btools within the Backpack or Character

## `GuiDetection`
Toggles the Client's Gui Detection option

> [!CAUTION]
> **THIS CHECK SHOULD ONLY BE USED UNDER THE FOLLOWING CIRCUMSTANCES:**
>
> 1. Your Game has strict Gui Enforcements
> 2. Your Game should **not** generate Gui's at all
>
> Please check out our [Data Page for Gui Detectioon](https://github.com/Alex-Tech-Incorporated/OspryOS-Anticheat/wiki/Data#gui-detection) for more info before using this Detection methood

## `DexDetection`
Toggles the Client's Dex Detection option

> [!IMPORTANT]
> This detection won't work if the Exector has a functioning cloneref!
>
> It can also cause false positives! Check [the Detections page](https://github.com/Alex-Tech-Incorporated/OspryOS-Anticheat/wiki/Detections#dex-detection) for more info.

# Anticheat Behavior

## Reason visibility
### `ShowKickReason`
If enabled, Playerwill be able to see there Kick or Ban Reasons, this also includes the Reason within the Kick Announcement

> [!NOTE]
> **There are two ways how a Reason can still be displayed**
> 
> 1. The Module is inlcuded in the `AlwaysShowReason` table
> 2. The _G API is called with `showReason` set to `true`

### `AlwaysShowReason`
A list of Anticheat Modules where the Kick Reason is always displayed, even if `ShowKickReason` is `false`

### `AnnounceKicks`
If enabled, all Players in a Server where someone was kicked will get an Announcement popup that someone was kicked for Exploiting.

> [!NOTE]
> The Reason will be displayed if `ShowKickReason` is set to `true`

## Warnings
### `Max_Warns`
The maximum amount of Warnings that a User is allowed to recieve per server.

## Ban Settings
Settings for the `"ban"` type for Punishments

### `Ban_Reason`
The Reason displayed to the Player if they are Banned (Default: `"You have been Banned for Exploiting. %s"`)

### `Ban_Duration`
How long the Player should be banned for (in seconds), `0` or `-1` is permanent (Default: `-1`)

### `Exclude_Alts`
Determines if Alternate Accounts should be excluded (so, ignored) if a Player is Banned (Default: `false`)

## Misc
### `Strict_Tokens`
If enabled, Tokens can only be called once by the Client per session.

### `GetReq_RequireToken`
If enabled, all requests trying to get data from the Server require the Client's Token.

### `API`
Allows use of the `_G.OspryAC` API. For more info, [check out our Wiki Page on the _G API](https://github.com/Alex-Tech-Incorporated/OspryOS-Anticheat/wiki/API).

## HTTP Options
### `SendToWebhook`
If enabled, Actions taken by the Anticheat will be sent to a Webhook.

### `Webhook_URL`
The Webhook URL for the `SendToWebhook` option.

### `Use_HTTPSecret`
Allows the use of Roblox's HTTP Secrets instead of pasting in a Webhook URL into the Settings ModuleScript.

### `HTTP_Secret_BaseURL`
The Base URL for Webhooks being sent using HTTP Secrets.

### `HTTP_SecretKey`
The Key for the HTTP Secret.

# Punishments
The `Punishments` table includes a list of Anticheat Modules (by name), so the Anticheat knows what to do if that Module is tripped. `"Unknown"` serves as a fallback incase a Module Name is sent to the function that does not exist.

## Support types
```lua
"warn" -- Gives the Player a Warning
"kick" -- Kicks the Player from the Game
"ban" -- Uses Roblox's BanAsync() function to Ban the Player from the Game
"log" -- Does nothing to the Player, but sends the trip to a Webhook.
```

> [!WARNING]
> I do not recommend using "ban" on **ANY** client checks. As Client checks are far more likely to cause false positives.
>
> You can set up the Ban Duration, Reason and if Alt Accounts should be excluded under `Behavior`.

## Default values
```lua
["HumanoidCheck"] = "Kick",
["MagnitudeCheck"] = "Warn",
		
["Noclip"] = "Kick",
["Btools"] = "Kick",
["Gui"] = "Log",
["Dex"] = "Kick",
		
["Load_Timeout"] = "Log",
["Invalid_Token"] = "Kick",
["Tamper_Attempt"] = "Kick",

["Unknown"] = "Kick",
```

# Whitelists
## `AdonisWhitelist`
Allows the Anticheat to check `_G.Adonis` of the Adonis Admin System to check if a Player is above a specific Rank.

### `Min_Level`
The Minimum Admin Level required for someone to be ignored by the Anticheat.

## `Players`
A Table of User ID's or Usernames that will be ignored by the Anticheat.

### Adding Players
```lua
-- "USERNAME", UserId
{"Player1", 123456}
```

## `Groups`
A Table of Groups and Minimum Ranks within those Groups, who will be ignored by the Anticheat.

### Adding a Group
```lua
-- [GROUP_ID] = MIN_RANK
{[123456] = 255, [78910] = 100}
```

# Development
This section is intended for Anticheat Development.

## `LoadLocally`
Loads a local version of the MainModule within `ServerScriptService` (Default: `false`)

## `DebugMode`
Enables Debug Mode for the Anticheat (Default: `false`)

> [!CAUTION]
> Debug Mode will disable Client-Sided Protections, enable excessive Debug Prints and disable Users being kicked from the Server.
>
> **USE IN DEVELOPMENT ENVIRONMENTS OR DURING TESTING ONLY**

## `MainModule`
The ID of the MainModule which will be required by the Loader