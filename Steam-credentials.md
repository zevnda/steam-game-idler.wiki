# Steam credentials

> [!Important]
> Do not share these credentials with anyone
>
> You must get your cookies from https://steamcommunity.com/ and not https://store.steam.com/
>
> Steam accounts with [Family View](https://store.steampowered.com/parental/) _(parental restrictions)_ enabled will also have a `steamParental` cookie that needs to be saved in SGI's settings
>
> In some cases, Steam accounts might have a `steamMachineAuth` cookie that needs to be saved in SGI's settings

> [!Tip]
> You can skip these steps if you do not plan to use the `card farming` feature
>
> These credentials may occasionally become invalid for a few reasons, such as when you sign out of your Steam account. If they do, repeat the steps below

***

1. **Log In to Steam Community Website:**
   - Open your web browser and log in to the official [Steam Community](https://steamcommunity.com/) website with the account you plan to farm trading cards on

2. **Find Your Steam Cookies:** <sub>_[[image](https://i.imgur.com/rwQIV1x.png)]_</sub>
   - Press `F12` to open Developer Tools
   - Navigate to `Application` _(or `Storage`)_
   - Under `Cookies`, select the Steam Community website
   - Locate the `values` for both `sessionid` and `steamLoginSecure`
   - If you have either a `steamParental` and/or `steamMachineAuth` cookie, you will need these `values` as well

3. **Add Credentials to SGI:** <sub>_[[image](https://i.imgur.com/QB3oJIn.png)]_</sub>
   - Open SGI and go to `settings > card farming`
   - Paste your credentials in to the appropriate fields and click `Save`

5. **Verify Success:**
   - Once you click `Save` you should see a `Logged in as [Steam username]` message appear
   - If you do not get a success message, confirm your credentials and retry the steps