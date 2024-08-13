# Card farming

1. **Steam credentials:**
   - SGI requires your Steam community credentials for the account you plan to farm cards for in order to see if games in your library have card drop remaining or not. While I would generally advise not sharing sensitive information with strangers on the internet, unfortunately this is currently the only way to track and monitor card drops
     - Read the [Steam credentials](https://github.com/probablyraging/steam-game-idler/wiki/Steam-credentials) section on how to find them

2. **Fastmode:**
   - Fastmode allows SGI to perform checks faster than normal, resulting in cards being farmed in a more timely manner. These checks involve making HTTP calls to the Steam website in order to see how many card drops are remaining for the current game being idled.
     - May result in higher bandwidth and system resource usage

3. **All games:**
   - SGI will attempt to farm cards for all games in your library, if the game has card drops available

4. **Already played games:**
   - SGI will only farm cards for games that you have already played. Meaning the game must have more than 1 minute of playtime to be considered

5. **Favorited games:**
   - SGI will only farm cards for games that you have add to your favorites in SGI

6. **Idle multiple games at one:**
   - SGI will idle up to 5 games consecutively in order to farm cards faster
     - May result in higher bandwidth and system resource usage

# Achievement unlocker

1. **Specific game:**
   - Unlock achievement for a single game only. Supply a game ID for the game you want to unlock achievements for
     - You can find a game's ID by visiting the Store page for that game, looking at the URL in the stop of your browser or the Steam desktop app
     - For example, the URL for Counter-Strike 2 is `https://store.steampowered.com/app/730/CounterStrike_2/` and the game's ID is `730`
     - If you enable this option you must provide a game ID or the feature will not work

2. **All games:**
   - SGI will attempt to unlock achievements for all games in your library, if the game has achievements available

3. **Already played games:**
   - SGI will only unlock achievements for games that you have already played. The game must have more than 1 minute of playtime to be considered

4. **Favorited games:**
   - SGI will only unlock achievements for games that you have added to your favorites in SGI

5. **Order: Earn percentage _(legit looking)_**
   - SGI will unlocked achievements in order from highest earn percentage, to lowest
   - The earn percentage is based on Steam's actual achievement data and can be viewed by looking at a game's achievements on Steam
   - For example, this is the achievements page for Apex Legends, `https://steamcommunity.com/stats/1172470/achievements/`, and the achievement named 'Jumpmaster' is the most earned achievement with a 48% earn percentage, so SGI would try to unlock this achievement first

6. **Order: Random:**
   - SGI will unlock achievements in any random order

7. **Unlock interval:**
   - This will determine how often SGI will unlock a new achievement *(in minutes)*

# Steam credentials

> [!Warning]
> Do not share these credentials with anyone

> [!Note]
> If you do not plan to use the 'Card Farming' feature in Steam Game Idler, you can skip these steps

## Steps
1. **Log In to Steam Community Website:**
   - Open your web browser and log in to the official [Steam Community](https://steamcommunity.com/) website with the account you plan to farm trading cards on.  
     *(Note: Steam Store cookies do not work for this process)*

2. **Find Your Steam Cookies:**
   - Press `F12` to open Developer Tools.
   - Navigate to `Application` _(or `Storage`)_.
   - Under `Cookies`, select the Steam Community website.
   - Locate the cookie **values** for `sessionid` and `steamLoginSecure`.

![image](https://github.com/user-attachments/assets/2a444f70-4fda-4597-9101-4836cd15f120)
![image](https://github.com/user-attachments/assets/885564eb-6c12-476d-beea-e9c6203e05f8)

3. **Add Credentials to Steam Game Idler:**
   - Open Steam Game Idler and click on the `Settings` icon.
   - Paste your credentials in to the appropriate fields and click `Save`.

![image](https://github.com/user-attachments/assets/dd34c7e7-14b8-4a9b-ac73-95d89d37c6fc)

5. **Verify Success:**
   - Once you click `Save` you should see a `Logged in as [Steam username]` message appear.  
     *If you do not get a success message, confirm your credentials and retry the steps*
