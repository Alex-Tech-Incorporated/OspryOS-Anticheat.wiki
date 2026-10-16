# Anticheat Settings
This part of the Wiki will detail all Data variables within the Loader's Settings ModuleScript.

You can find it under `Loader` > `Config` > `Settings`

# Server-Sided Detections
## `HumanoidChecks`
Toggles the Server's Humanoid State change Detection

> [!IMPORTANT]
> Make sure you have the [Humanoid State Whitelist](https://github.com/Alex-Tech-Incorporated/OspryOS-Anticheat/wiki/Data#whitelistedstates) set up in [Data](https://github.com/Alex-Tech-Incorporated/OspryOS-Anticheat/wiki/Data) before using it

## `MagnitudeChecks`
Toggles the Server's Magnitude change Detection

> [!IMPORTANT]
> Make sure you have the [Humanoid State Whitelist](https://github.com/Alex-Tech-Incorporated/OspryOS-Anticheat/wiki/Data#whitelistedstates) set up in [Data](https://github.com/Alex-Tech-Incorporated/OspryOS-Anticheat/wiki/Data) before using it

# Client-Sided Detections
## `Load_Timeout`
The Time (in seconds) before a Client is counted as "timed-out" while loading

## `Punish_Timeouts`
If enabled, player's will be kicked if there Client times out. If disabled, there will only be a log message sent in the Console and to a Webhook (if enabled).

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

> [!NOTE]
> Dex Detection can cause false positives under certian circumstances, and can be bypassed if an executor has a functioning cloneref.
>
> Please check out our [Data Page for Dex Detection](https://github.com/Alex-Tech-Incorporated/OspryOS-Anticheat/wiki/Detections#dex-detection) for more information

## `AWPDetection`
Toggles the Client's AWP Detection option, targetting Users using the AWP Executor for Roblox

> [!CAUTION]
> AWP is no more, and this Detection has been deprecated. It may be removed in a future update.

# Anticheat Behavior
## `ShowKickReason`
If enabled, Users will be able to see there Kick Reason, this also includes the Kick Message within the Kick Announcement.

**This option can be overwritten using the _G API for Warnings.**

## `AnnounceKicks`
If enabled, all Players in a Server where an Exploiter was kicked will get a Gui showing who was kicked, and why if `ShowKickReason` is enabled.

## `Warnings`
Toggles the Anticheat's ability on giving Warnings for certian Detections.

## `Max_Warns`
The maximum amount of Warnings that a User is allowed to recieve per server.

## `Strict_Tokens`
If enabled, Tokens can only be called once by the Client per session.

## `GetReq_RequireToken`
If enabled, all requests trying to get data from the Server require the Client's Token.

## `API`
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

# Whitelists
## `AdonisWhitelist`
Allows the Anticheat to check `_G.Adonis` of the Adonis Admin System to check if a Player is above a specific Rank.

### `Min_Level`
The Minimum Admin Level required for someone to be ignored by the Anticheat.

## `Players`
A Table of User ID's or Usernames that will be ignored by the Anticheat.

## `Groups`
A Table of Groups and Minimum Ranks within those Groups, who will be ignored by the Anticheat.

# Development
This section is intended for Anticheat Development.

## `LoadLocally`
Loads a local version of the MainModule within `ServerScriptService`

## `DebugMode`
Enables Debug Mode for the Anticheat

> [!CAUTION]
> Debug Mode will disable Client-Sided Protections, enable excessive Debug Prints and disable Users being kicked from the Server.
>
> **USE IN DEVELOPMENT ENVIRONMENTS OR DURING TESTING ONLY**

## `MainModule`
The ID of the MainModule which will be required by the Loader