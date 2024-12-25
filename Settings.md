## General

1. **Stealth idle windows:**
   - Allows users to idle games with no external idle window appearing on the desktop/taskbar
   - When active, if manually idling one or more games, you will have to manually end the idler process `(SteamUtility.exe)` for each game from Windows task manager. This task is done automatically during `card farming` and `achievement unlocker` tasks
   - If you manually idle multiple games at once, you can tell which process belongs to which game by clicking the drop down next to the process in Windows task manager <sub>_[[image](https://i.imgur.com/YHf5PSv.png)]_</sub>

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
     - Some features still won't work if your profile or game details are private, such as;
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
   - While the `achievement unlocker` is running, the current game will be idled for the duration of time it takes to unlock all the available achievements, or until it is manually stopped. By default, games are not idled when unlocking achievements

3. **Skip hidden achievements:**
   - Achievements that are listed as `hidden` by the game developer will be skipped

4. **Unlock interval:**
   - This will determine how often SGI will unlock a new achievement *(in minutes)*. 
   - Each time a new achievement is unlocked, SGI will randomly select a time interval between the two values you set. For example, if you set the slider to `between 60 and 180 minutes`, SGI will start a random countdown timer that lasts between 1 and 3 hours. When the timer reaches `0`, an achievement will be unlocked and a new random countdown timer will begin

## Logs
This will display logs regarding certain features of SGI, such as changes to settings, tasks performed during automation, and errors. If you have any issues while using SGI, check these logs as they may display information regarding the issue

## Game settings
Game specific settings can be found by hovering over a `game card` in the `games list` and clicking the `⋮` _(3 vertical dots)_ button to show the `game card menu`, then clicking `game settings`

1. **Max idle time (minutes):**
   - Set the maximum amount of time (in minutes) this game should be idled for. SGI will stop idling this game when the time limit is reached
     - This only affects games that are idled by `manual idle` or `auto idle`, and does not affect games idled by `card farming` or `achievement unlocker`

2. **Max card drops:** 
   - Set the maximum amount of card drops you want `card farming` to farm for this game before it stops
     - There are no set times or guarantees on card drop intervals, so even though SGI will try to stay within this limit as best as it can, it may not always be perfect

3. **Max achievement unlocks:**
   - Set the maximum amount of achievements you want `achievement unlocker` to unlock for you. SGI will stop unlocking achievements for this game and remove it from the `achievement unlocker` list when the limit is reached