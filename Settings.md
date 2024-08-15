# Card farming

1. **Steam credentials:**
   - SGI requires your Steam community credentials for the account you plan to farm cards for in order to see if games in your library have card drop remaining or not. While I would generally advise not sharing sensitive information with strangers on the internet, unfortunately this is currently the only way to track and monitor card drops
     - Read the [Steam credentials](https://github.com/probablyraging/steam-game-idler/wiki/Settings#steam-credentials) section on how to find them

# Achievement unlocker

1. **Random intervals:**
   - SGI will unlock a single achievement at random intervals between `30 minutes` and `2 hours`
   - When the achievement unlocker is running, you will see a countdown timer for when the next achievement will be unlocked

2. **Unlock interval:**
   - This will determine how often SGI will unlock a new achievement *(in minutes)*
   - Disbled when `Random intervals` is `enabled`

# Logs
This will display logs regarding certain features of SGI, such as setting changes, tasks performed during automation, and errors. If you have any issues while using SGI, check these logs as it may display information regarding the issue

# Steam credentials

> [!Warning]
> Do not share these credentials with anyone

> [!Note]
> If you do not plan to use the 'Card Farming' feature you can skip these steps. These credentials may randomly change from time to time, if they do, repeat the steps below
***

1. **Log In to Steam Community Website:**
   - Open your web browser and log in to the official [Steam Community](https://steamcommunity.com/) website with the account you plan to farm trading cards on   
     *(Note: Steam Store cookies do not work for this process)*

2. **Find Your Steam Cookies:**
   - Press `F12` to open Developer Tools
   - Navigate to `Application` _(or `Storage`)_
   - Under `Cookies`, select the Steam Community website
   - Locate the `values` for both `sessionid` and `steamLoginSecure`

3. **Add Credentials to Steam Game Idler:**
   - Open Steam Game Idler and click on the `Settings` icon
   - Paste your credentials in to the appropriate fields and click `Save`

5. **Verify Success:**
   - Once you click `Save` you should see a `Logged in as [Steam username]` message appear. 
     *If you do not get a success message, confirm your credentials and retry the steps*
