# Server Detections
This part of the Wiki details all Server-sided Detections in detail.

## Magnitude Detection
Magnitude Detection compares previous position values from the `HumanoidRootPart` and checks if they are above a certian threshold within a specific amount of time, which can be set in [Data](), if this threshold is exceeded, the Player will be warned (Or kicked if `Warnings` is disabled).

> [!IMPORTANT]
> Make sure you have `WhitelistedStates` set up! As Magnitude Detection checks for abnormal Humanoid States before kicking a Player, **this will be toggleable in the future**

## Humanoid Detection
**Humanoid Detection checks if the new Humanoid State has changed to anything not Whitelisted or PlatformStanding**, and then kicks the Player. You can configure the Whitelist in [Data]().

> [!IMPORTANT]
> The `WhitelistedStates` Table only accepts number values, please check out Roblox's [Humanoid State Types](https://create.roblox.com/docs/en-us/reference/engine/enums/HumanoidStateType)

> [!TIP]
> **`PlatformStanding`, aka State `14` is blocked by default**, as `PlatformStanding` is used allot for flight exploits.
> You can disable it by setting `CheckPlatformStanding` to `false` in Data.

# Client Detections
This part of the Wiki details all Client-sided Detections in detail.

## Btools Detection
Btools Detection attempts to find F3x's Btools in the Player's Backpack and Character

> [!WARNING]
> This Detection tends to break a lot, we are currently working to fix it

## Gui Detection
**Gui Detection compares Gui's within the Player's PlayerGui with Gui's within StarterGui or checks for specific Gui Names**, if a Gui is not in StarterGui or not named exactly the same as on the whitelist in [Data](), the Player will be warned (Or kicked if `Warnings` is disabled).

> [!WARNING]
> GuiDetection is **NOT RECOMMENDED** to be used **UNDER ANY CIRCUMSTANCES**. This can cause al lot of false positives, and allot of innocent Players to be kicked or warned.
> **Only use if your Game has strict Gui enforcements!**

## Noclip Detection
Noclip Detection is highly customizable, please check out [Data]() for Noclip Settings, and always test properly so the Raycasting settings match your game!
> [!IMPORTANT]
> As of right now, this part only covers the `AggressiveMode` of the Anti-Noclip.



### Aggressive Mode
**`AggressiveMode` as the name implies, is a lot more aggressive then regular Raycasting checks, it checks if the `HumanoidRootPart` has `CanColide` enabled.** If it is disabled, the Player will be kicked.

> [!TIP]
> Raycasting checks do not get disabled if `AggressiveMode` is enabled

### Precision Mode

This setting is a value set between 0-3 that controls how precise the validation is for noclips. Usually this value is set to the default of 2.

> [!WARNING]
> Setting the value outside of the range may lead to unexpected behavior!

### Max Allocated Violations

This setting is self explanatory. It controls how many violations a player can allocate before they are kicked.

### Allocations Per Cycle Count

This setting is self explanatory. It controls how many times a cycle will run for and when it resets the violations of the player.

### Ignore Water For Casting

This setting internally controls if raycasts account for water terrain, its recommended to not change this setting unless needed.

### Noclip Evaluation Vector

This controls the direction/length the raycast takes from the HumanoidRootPart 

> [!TIP]
> A raycast is the anticheat drawing a "arrow" from the HumanoidRootPart with a specified length/direction. The default creates a arrow within the player's body and with a super short distance. If this arrow hits something like a wall, we know for sure the player is inside something they shouldnt be in.

> [!WARNING]
> Do not change this value if you don't know what your doing as it may lead to false-positive behavior!


## Dex Detection
Dex Detection targets the basic Dex Explorer Script, and kicks a Player if they are caught. Special thanks to [@devomebtnac](https://www.roblox.com/users/177766193/profile) for the Dex Detection methood, check out the Anticheat's Credits in its [README](https://github.com/Alex-Tech-Incorporated/OspryOS-Anticheat/blob/main/README.md) file.

> [!IMPORTANT]
> This Detection won't work on any executors with a functioning cloneref
> *(If they are running a version with cloneref)*

> [!WARNING]
> This can cause false positives if you're Client Gets and Stores random objects in `game.Chat` OR Gets and Stores all of `game:GetDescendants()`

## AWP Injection Detection
Targets the AWP Executor and tries to check if it was injected into the Client, by targeting getfenv timing flaws. If there is a timing flaw, it will be added to the `violations` counter. And yes, AWP can literally be detected by a localscript.

### Detection Ratio
This was taken directly from [@devomebtnac](https://www.roblox.com/users/177766193/profile) DevForum post, please check out the Anticheat's Credits in its [README](https://github.com/Alex-Tech-Incorporated/OspryOS-Anticheat/blob/main/README.md) file, **the Ratio will be shared in the Moderator Message**
```luau
-- ratio stats:
-- avg 12.5, avg range 11.5-13.5, 98% ~17.5
-- awp averages about 31, so the difference is more than enough

-- we use a ratio so that slow pcs arent punished for being slow,
-- instead comparing execution time between a base test and getfenv
```

> [!IMPORTANT]
> AWP Injection Detection requires at least 8 violations to kick the Player

> [!TIP]
> AWP Injection Detection is disabled in the Studio environment