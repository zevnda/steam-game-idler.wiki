## General

1. **Stealth idle windows:**
   - Allows users to idle games with no external idle window appearing on the desktop/taskbar
   - When active, if manually idling one or more games, you will have to manually end the idler process `(SteamUtility.exe)` for each game from Window's task manager. This task is done automatically during `card farming` and `achievement unlocker` tasks
   - If you manually idle multiple games at once, you can tell which process belongs to which game by clicking the drop down next to the process in Window's task manager <sub>_[[image](https://i.imgur.com/YHf5PSv.png)]_</sub>

2. **Anti-away status:**
   - Prevents your Steam status from automatically switching to `away` while SGI is running

3. **Free game notifications:**
   - Receive native Windows notifications when free Steam games are available to add to your account

4. **Delete locally stored data on logout:**
   - Delete local data such as `steam credentials`, `favorites`, `card farming`, and `achievement unlocker` lists, when logging out of SGI using the `logout` button

5. **Run at startup:**
   - SGI will be added to your startup programs and will run when Windows starts

6. **Minimize to tray:**
   - Allows users to hide SGI while it continues to work in the background by minimizing it to the system tray
   - Exit SGI completely by right-clicking the icon in the system tray and clicking exit

7. **Steam web API key:**
   - Allows users to supply their own Steam web API key for fetching user summary and game data
   - Useful if users want to keep their Steam profile and game details set to private, but still use SGI as normal
     - This works only when using an API key that is attached to the account you are logged in to SGI as
     - Some feature still wont work if your profile or game details are private, such as;
       - Displaying recently played games
       - Displaying lock/unlock state of achievements
   - API keys are free for all users with a Steam account, you can [get your API key here](https://steamcommunity.com/dev/apikey)

## Card farming

1. **Card farming list:**
   - When active, only games you manually add to the `card farming list` will be farmed

2. **All games with drops:**
   - All games in your library with 1 or more card drops remaining will be farmed

3. **Steam credentials:**
   - SGI requires your Steam community credentials for the account you plan to farm cards on in order to see if games in your library have card drops remaining or not
     - Read the [Steam credentials](https://github.com/zevnda/steam-game-idler/wiki/Steam-credentials) section on how to find them

## Achievement unlocker

1. **Between the hours of:**
   - Choose a time range for when SGI should unlock achievements. The `achievement unlocker` feature will continue to run, but SGI will not unlock achievements outside of that time range. SGI will automatically continue again once inside the selected time range

2. **Idle games while active:**
   - While the `achievement unlocker` is running, the current game will be idled for the duration of time it takes to unlock all the available achievements, or until it is manually stopped. By default games are not idled when unlocking achievements

3. **Skip hidden achievements:**
   - Achievements that are listed as `hidden` by the game developer will be skipped

4. **Unlock interval:**
   - This will determine how often SGI will unlock a new achievement *(in minutes)*. 
   - Each time a new achievement is unlocked, SGI will randomly select a time interval between the two values you set. For example, if you set the slider to `between 60 and 180 minutes`, SGI will start a random countdown timer that lasts between 1 and 3 hours. When the timer reaches `0`, an achievement will be unlocked and a new random countdown timer will begin

## Logs
This will display logs regarding certain features of SGI, such as changes to settings, tasks performed during automation, and errors. If you have any issues while using SGI, check these logs as it may display information regarding the issue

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

1. **Log In to the Steam Community Website:**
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