## Account picker
When you first launch SGI you will be greeted by the `account selection` screen.

To proceed, make sure you have the Steam desktop app installed and you are signed in to at least 1 Steam account. You will see a list of available Steam accounts to choose from. Choose an account to proceed to the `dashboard`.

If you are signed in to multiple accounts on Steam, they will appear in the list.

## Manual game idler
The `manual game idler` allows you to idle 1 or more games manually. When manually idling games, a small external _(`idle window`)_ will appear showing the game's banner image. When you see this window it means that SGI is currently idling that game and will continue to idle it until you manually close the window.

1. From the `dashboard` click on the `games list` button _(game controller icon)_ in the `sidebar`
2. Hover over the `game card` of the game you wish to idle, and click on the `start idling` button _(play icon)_

## Achievement manager
The `achievement manager` allows you to manually unlock and lock individual achievements as well as modify achievement statistics.

1. From the `dashboard` click on the `games list` button _(game controller icon)_ in the `sidebar`
2. Hover over the `game card` of the game you wish to view the achievements for, and click on the `achievement manager` button _(award icon)_. This will take you to the `achievement manager` screen
3. From the `achievement manager` screen you will see a list of achievements if any are available for that game
4. Click on the `unlock` or `lock` button next to the achievement to unlock/lock individual achievements. Or click on the `unlock all` or `lock all` button at the top of the achievements list to unlock/lock all achievements for that game
6. Use the `search bar` at the top of the `achievement manager` screen to search for an achievement by its title

## Card farming
Automatic `card farming` simulates playing games to earn trading cards that can be used to craft badges or can be sold on the Steam marketplace for real money. Read the [Steam Trading Card FAQ](https://steamcommunity.com/tradingcards/faq) for more information.

You have 2 options to choose from when it comes to how you farm cards. You can choose which option you would prefer from the `settings > card farming` screen, [read more here](https://github.com/zevnda/steam-game-idler/wiki/Settings#card-farming).

Whichever option you choose, you will need to provide your [Steam credentials](https://github.com/zevnda/steam-game-idler/wiki/Steam-credentials) on the `settings > card farming` screen.

If you chose the `card farming list` option, follow these steps:
1. From the `dashboard` click on the `games list` button _(game controller icon)_ in the `sidebar`
2. Hover over the `game card` of the game you wish to farm cards for, and click on the `⋮` button _(3 vertical dots icon)_
3. Click on the `add to card farming` option
4. Click on the `card farming` button at the top of the `games list` to start

If you chose the `all games with drops` option, follow these steps:
1. From the `dashboard` click on the `games list` button _(game controller icon)_ in the `sidebar`
2. Click on the `card farming` button at the top of the `games list` to start

You can add as many games to your `card farming` list as you like, though SGI can only farm cards for a maximum of 32 games simultaneously as Steam imposes this limit. Once a game has 0 card drops remaining it will be removed from the list and another game will start being farmed if there is one available.

You can view the games that are currently in your `card farming list` by selecting `card farming` from the `drop-down sort menu` at the top of the `games list`.

While `card farming` is active, you may notice `idle windows` starting and stopping occasionally. This is because SGI uses the following method to farm cards as fast as possible.

```
Start idling each game for 5 minutes
Stop idling each games for 1 minute
Start idling each game for 15 seconds (this is where the first set of cards should drop)
Stop idling each games for 1 minute
Start idling each game for 30 minutes
Stop idling each games for 1 minute
Start idling each game for 15 seconds (this is where the next set of cards should drop)
Stop idling each game
-- REPEAT --
```
<sub>_There is a three-hour wait before the first card drop for newer accounts, and accounts that have refunded a game recently_ <br>
_Some games drop a card every half hour, but some only drop after 60, 90 or 120 minutes_</sub>

## Achievement unlocker
Automatic `achievement unlocker` will unlock your game's achievements in a way that looks like they were achieved from real gameplay. It is recommended to configure your settings in `settings > achievement unlocker` beforehand.

1. From the `dashboard` click on the `games list` button _(game controller icon)_ in the `sidebar`
2. Hover over the `game card` of the game you wish to unlock achievements for, and click on the `⋮` button _(3 vertical dots icon)_
3. Click on the `add to achievement unlocker` option to add the game to your `achievement unlocker list`
4. Click on the `achievement unlocker` button at the top of the `games list` to start

You can add as many games to your `achievement unlocker` list as you like, but to remain looking legitimate, SGI will only unlock achievements for 1 game at a time. Once SGI finishes unlocking all available achievements for a game, it will move on to the next, until no games are remaining.

If you wish to do so, you can run multiple instances of SGI to unlock achievements for multiple games simultaneously. You will need to pick which games to unlock achievements for for each instance.

You can view the games that are currently in your `achievement unlocker list` by selecting `achievement unlocker` from the `drop-down sort menu` at the top of the `games list`.

## Auto game idle
Games added to the `auto idle` list will be automatically idled when SGI is launched

1. From the `dashboard` click on the `games list` button _(game controller icon)_ in the `sidebar`
2. Hover over the `game card` of the game you wish to auto idle, click on the `⋮` _(3 vertical dots icon)_ button
3. The next time SGI launches, these games will be automatically idled

This makes for a hassle-free playtime boosting experience when paired with the `run at startup` option in `settings > general`.

You can only add a maximum of 32 games to the `auto idle` list, as this is the limit Steam imposes to simultaneously running games.