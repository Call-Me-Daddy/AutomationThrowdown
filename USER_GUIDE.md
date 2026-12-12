# User guide

- [Accounts](#accounts)
- [Automate: what the app does](#automate-what-the-app-does)
- [Gems](#gems)
- [Running every day](#running-every-day)
- [Cloud runs (PC off)](#cloud-runs-pc-off)
- [Browsing tabs](#browsing-tabs)
- [Problems and fixes](#problems-and-fixes)
- [Your data and privacy](#your-data-and-privacy)

## Accounts

**Add an account:** on the **Accounts** tab, click **Sign in with Kongregate** and enter your
Kongregate username (or email) and password. If Kongregate asks for a two-step code, the app asks
you for it.

- **Use Facebook or Apple to log in to Kongregate?** Set a Kongregate password once: on the
  Kongregate login page, click **Forgot?** and follow the email. Then sign in here with that
  password.
- **Play on Steam or Epic?** First link the game to a Kongregate account: kongregate.com ▸
  **Account Settings** ▸ **Link with Steam**.

**More than one account?** Click **Add another account** for each one. Every account has its own
settings.

**Picking the account you work with:** every account loads by itself when the app opens (and as
soon as you add one). The **Account** dropdown at the top picks the one every tab shows, the
Automate settings included. An account still loading says *(loading…)*; one that failed says
*(couldn't load)*. **⟳ Refresh** reloads the picked account from the game, for example after you
played in the game itself.

**Account list:**
- **Tick box:** only ticked accounts are included in **Run now** and in daily runs.
- **Rename…:** gives an account a nickname.
- **Copy settings from…:** copies another account's Automate settings to this one.
- **Remove:** takes the account out of the app. Your game account is not affected.

Each row shows the account's last result:
- **ok:** the last run finished.
- **needs_sign_in:** Kongregate wants you to sign in again. Click **Sign in with Kongregate** and
  sign in as that account; its settings stay.
- **stopped_gem_guard:** the run stopped to protect your gems (see [Gems](#gems)).
- **outdated:** the game updated. Download the newest version of the app.

## Automate: what the app does

1. Pick the account in the **Account** dropdown at the top, then open the **Automate** tab.
2. Tick the tasks you want. Some tasks are off until you turn them on (they say *off by
   default*).
3. Click **Run now (all ticked accounts)**. Progress shows in the log down the right side.
   **Stop** ends the run before its next request to the game. **Open log file** opens the full
   log, with times, kept between sessions.

**Top row:**

| Box | Tasks |
|---|---|
| Daily | Daily login bonus · Free Mom's pack · Advent calendar (today's free reward) · Research new combos · Combo mastery research |
| Ads | Mystery box · Ad crates · Ad boost (all 3 ads, about 30 seconds apart; optionally re-watched whenever it runs out) · Research ad speed-ups and collect finished research |
| Rewards & Mail | Claim finished achievements · Quest milestones · Collection milestones · Event milestones · Arena season reward · Claim all mail rewards |

Each account has its own ticks: pick the account at the top to see and change its settings.

- **Research new combos:** researches character + item pairs you own but haven't discovered yet,
  quickest first, in your free research slots. Common ones finish at once, so a run can do many.
- **Combo mastery research:** starts every combo mastery you have enough combo tokens and Mastery
  Stones for. It uses Mastery Stones, never gems.

**Battle row, one box per kind of battle.** The game always battles with your active deck, so the
run makes the chosen deck active for those battles and switches back afterwards. *Active deck*
means no switch.
- **Arena & Adventure:** Adventure and its mission, Arena, and one deck for both. Arena defense is
  the deck you last won with, so this deck also becomes your arena defense. A run plays at most 10
  arena battles; play the rest from the **Arena** tab.
- **Challenges** *(off by default)*: plays every challenge except Melees at your current level until
  its energy is gone, with a deck per challenge. Spend the coins challenges earn in **Challenge rewards** on the
  **Shop & Resources** tab.
- **Melee & Swole** *(off by default)*: the same for Melees (and Swole events), with a deck each.
  Each Melee is its own event, so pick a deck for each new one.
- **Rumble and Siege:** not automated yet. Their deck pickers start working once we have a
  recording of these battles.

**Bottom row:** **Always keep at least this many Nixons** (the app never spends below it) and the
daily time.

The lists fill in once the account has loaded.

## Gems

Gems are the premium currency, and **runs never spend them.** If anything in a run tries to spend
gems, the run stops at once and the account shows **stopped_gem_guard**.

To buy something with gems, use its **Buy** button on the **Shop & Resources** tab: the app tells
you the most it will spend and asks first.

## Running every day

**While the app is open:** tick **Run daily at** and pick a time. Each ticked account runs once a
day after that time.

**While the app is closed:** also tick **Also when the app is closed**. This adds a Windows task
that checks every hour and runs each account once a day, after its time.
- Your PC must be on, and you must be signed in to Windows.
- If the PC was off at the chosen time, the run happens within an hour of turning it on.
- Untick the box to remove the task.

## Cloud runs (PC off)

An account can run on Automation Throwdown's server instead, so it runs even while your PC is off.

**To turn it on:**
1. On the **Accounts** tab, select the account and click **Run location…**.
2. Choose **In the cloud**, read the note, tick **I understand and agree**, and click **OK**.
3. Make sure the account has a time set under **Run daily at** on the Automate tab. The cloud uses
   that time and that account's Automate settings.

The account's row then shows **☁** with its last cloud run, for example
`☁ ran Dec 12 08:05 — ok`. This PC no longer runs that account, so it never runs twice.

**What the server stores:**
- your Kongregate ID and name;
- your game key, encrypted;
- that account's Automate settings;
- the last run's log.

Your **password is never sent**. Only the app's developer can access the server.

**To change a cloud account's settings:** change them in the app as usual. They're sent to the
server automatically. If the server can't be reached, they're sent the next time you open the
app.

**To turn it off:** **Run location…** ▸ **On this PC only**. This also deletes that account's data
from the server.

**Delete my data from the server:** select the account and click this button, then sign in to
Kongregate as that account to prove it's yours. Everything the server holds for that account is
deleted, and the account goes back to running on this PC.

## Browsing tabs

These tabs show the account picked in the **Account** dropdown at the top.

- **Decks:** see each deck's combos in a grid, with real stats from your card levels, combo
  mastery and the current Battleground Effect. You can also make or edit decks, change the hero
  and set the active deck.
- **Shop & Resources:** your items and currencies, and what each one buys. **Shop** lists every pack
  with a **Buy** button, and **Challenge rewards** what your challenge coins buy. Runs buy nothing from either. Open card packs and pull stones several at a time
  (stone pulls keep the card you own fewest of, or tick *Let me choose each card*). Craft or
  upgrade Mythic cards from their fragments.
- **Arena:** your arena opponents. **Deck** picks the deck you fight with: it becomes your active
  deck in the game. Automate runs still switch to the decks set there and back again. Every battle is its own request against the weakest opponent on the
  list at that moment, and the list changes after each battle. **Fight** plays one battle against that
  card's opponent; **Play all** fights until your stamina runs out; **Battles to fight** fights that
  many, using an arena refill (smallest first: +5, then +10, then +20) whenever stamina runs out.
  Tick **Keep fighting the same opponent** to fight the first weakest opponent in every battle
  instead of switching after each one: handy for farming an easy win. After 2 losses in a row it
  moves on to the weakest opponent at that moment.
  **Arena refills** uses refills by hand. Each result line says who you fought, won or lost, rating,
  points, rewards and stamina left. **Stop** ends any of these early.
- **Every button** shows what it's doing in the line at the bottom of the window, then how it ended
  (for example "✔ Bought 2 × Mastery Pack").
- **Mail:** your mail. **Claim All Mail** and **Clean up mail** count up as they go: the game
  takes a while for each message.
- **Mastery:** mastery packs.
- **Combos:** search every combo, filtered by character, item and trait. Card pictures download
  the first time you see them. Click a picture to enlarge it.

## Problems and fixes

| What you see | What to do |
|---|---|
| "Windows protected your PC" | Click **More info**, then **Run anyway**. |
| Sign-in says wrong username or password | Check them on kongregate.com first. Facebook and Apple users need to set a Kongregate password (see [Accounts](#accounts)). |
| An account says **needs_sign_in** | Click **Sign in with Kongregate** and sign in as that account again. |
| An account says **outdated** | The game updated. Download the newest release. |
| "A background run is in progress" | A daily run is going on in the background. Wait a minute and try again. |
| A cloud account shows an error after ☁ | Open the **Accounts** tab again a bit later. If it says "sign in again", sign in as that account. |
| "Cloud runs aren't available" | Update to the newest release. |

## Your data and privacy

- **On your PC:** your accounts, settings and log are in `%APPDATA%\AutomationThrowdown`. The
  file `accounts.json` holds your game keys, so don't share it.
- **Your password:** it goes only to kongregate.com when you sign in, and is never saved.
- **On the server:** only for accounts you've set to run in the cloud, and only what's listed in
  [Cloud runs](#cloud-runs-pc-off).
