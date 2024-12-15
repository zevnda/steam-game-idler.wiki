### General

<details>
<summary><b>Is SGI safe to use?</b></summary>

> As of right now, yes. But Valve may change their opinion on card farmers and achievement unlockers at any time. If SGI was to ever become unsafe to use I would update the repo's README to notify users.
</details>

<details>
<summary><b>Do I need to make my Steam profile and game details public for SGI to work?</b></summary>

> Yes. For some features to function correctly SGI requires your Steam profile and game details to be set to public in your [privacy settings](https://steamcommunity.com/id/undefined/edit/settings).
</details>

<details>
<summary><b>What is the "Do you want to allow public/private networks to access this app" message when I first launched SGI?</b></summary>

> SGI needs to handle multiple inbound/outbound HTTP requests to fetch data from Steam and so on. For SGI to function correctly you will need to accept this prompt.

> If you declined the prompt already, you will need to add SGI as an allowed app in Windows Defender Firewall:
> 1. Open the Windows Control Panel
> 2. Go to System and Security > Windows Defender Firewall
> 3. Click on "Allow an app or feature through Windows Defender Firewall"
> 4. Click "Change settings" then "Add another app..." and then "Browse"
> 5. Navigate to the install directory of the app you want to add, select it, and click "Open"
> 6. Check the boxes for "Private" and/or "Public" networks as needed
> 7. Click "OK" to save the changes
</details>

### Idling Games

<details>
<summary><b>Can I idle in-game items?</b></summary>

> No. SGI cannot idle in-game items as it doesn't run an instance of the game. A feature like this could also be seen as exploiting in most game's ToS.
</details>

<details>
<summary><b>How many games can I idle simultaneously?</b></summary>

> You can idle a max of 32 games simultaneously. This is the same limit used when farming cards.
</details>

### Card Farming

<details>
<summary><b>Why am I not getting any card drops?</b></summary>

> - New accounts, accounts with recently refunded games, or accounts with [other restrictions](https://help.steampowered.com/en/faqs/view/71D3-35C2-AD96-AA3A) might experience a delay of up to 3 hours before receiving their first card drop, or even no card drops at all.
> - You must be connected to the internet and signed in to the Steam desktop app.
> - Free-to-play (F2P) games typically require in-game purchases to drop cards.
> - You need to own the game on your account. It can't be a family-shared game.
> - Games must not be [marked as private](https://help.steampowered.com/en/faqs/view/1150-C06F-4D62-4966).
> - Paid games earned from promotions typically won't drop cards.
</details>

<details>
<summary><b>How long does it take for cards to drop?</b></summary>

> Card drop timers can be different for every game. They are set by the developer and can vary from 15 minutes to 1 hour.
</details>

<details>
<summary><b>How do I know if my games have card drops remaining?</b></summary>

> 1. Go to our Steam profile
> 2. Click on 'Badges'
> 3. Scroll down, or press `CTRL + F` to search for the game's title
> 4. In the top-right of the game card you will see either `X card drops remaining` or `no card drops remaining`
</details>

### Achievement Unlocker

<details>
<summary><b>Why can't I unlock achievements for a specific game?</b></summary>

> While SGI can unlock most achievements for most games, not all achievements can be unlocked by SGI. Some achievements are tied to in-game statistics, and simply unlocking the achievement through SGI might not work. In most cases, you can manually edit the achievement's statistics in the `statistics` tab.
</details>