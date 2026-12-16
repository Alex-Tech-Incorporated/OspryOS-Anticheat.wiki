# Using Webhooks with the Anticheat
This Page of the documentation details on how you can set up webhooks for the Anticheat, and more detail about the information the Webhook provides.

## Setting up HTTP
First of all, check if your Game has HTTP enabled. You can do that by going to Game Settings > Security and enabling "Allow HTTP Requests".

Then, go into your Loader's Settings, scroll down until you see `SendToWebhook` and set it to `true`.
Below that, you can find `Webhook_URL`, this is the URL of the Webhook you wish to send Punishments and Logs to.

> [!NOTE]
> If you are working with multiple people, It is recommended to set up HTTP Secrets, to avoid your Webhook URL being visible in plain text.

## HTTP Secrets
[HTTP Secrets](https://create.roblox.com/docs/reference/engine/datatypes/Secret) allow you to store sensetive HTTP relateds things (like API keys) without exposing their values in plain text. You can access HTTP Secrets by using `HTTPService:GetSecret("Key")`.

HTTP Secrets can be created over the [Creator Dashboard](https://create.roblox.com/) (found under Creations > Game > Configurations > Secrets) for live servers and in Game Settings in Studio under "Security" > "Local Secrets".

> [!WARNING]
> **Secrets created in Roblox Studio are local**, these will not be usable by Live Servers or other Developers.

### Using HTTP Secrets for the Anticheat Webhook
To use HTTP Secrets for the Anticheat's Webhook, set `Use_HTTPSecret` to `true`. Then set `HTTP_Secret_BaseURL` to the URL of the site you want to send the Webhook to (like Discord or a Proxy), and then set `HTTP_SecretKey` to the Name you gave your Secret.

## Understanding the Fields
The Anticheat's Webhook has some fields with useful information. In the description you can find the Player's Username and User ID, as well as the action that was executed (like "Kick", "Warn" or "Ban").

Below the description, you can see the Reason on why the Player was kicked (I.e "Unauthorized Humanoid State"), and a Moderator Message (containing more in-depth information about the action).

Below the Moderator Message you can find the Player's [DeviceTrustLevel](https://create.roblox.com/docs/reference/engine/enums/PlayerDeviceTrustLevel)

> [!IMPORTANT]
> Some platforms do not yet support the `DeviceTrustLevel` API, so you may get Players with the trust level being Pending (0)

### Field format (for non-logging webhooks)
* Title
* Description
  * Player's Username and User ID
  * Action (e.g "kick")
* Reason
  * (e.g "Unauthorized Humanoid State")
* Moderator Message
  * (e.g "Humanoid State has switched from Running (8) to PlatformStanding (14)")
* Device Trust Level
  * Level (e.g "Pending (0)")

### Field format (for logging webhooks)
**Logging Webhooks are internal to the Anticheat, and are different to Detection Log style Webhooks.** When setting a detection to `"Log"`, it will send a Webhook with an identical format of a non-logging style webhook, just without the `Action` being included.

If you want to use Webhook logging for your Anticheat Fork, you can use the code below in any Server-sided module.
```lua
OspryAC.HTTP.SendLog(
   "This is a field!",
   {title = "Field 2", value = "This is a field with a custom title!"}
)
```

> [!NOTE]
> **You can only add up to 24 Fields**, the 25th field is reserved for the Game's Name.