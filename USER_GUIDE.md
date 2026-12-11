# User guide

- [Accounts](#accounts)
- [Actions: what the app does](#actions-what-the-app-does)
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

**Account list:**
- **Tick box:** only ticked accounts are included in **Run now** and in daily runs.
- **Rename…:** gives an account a nickname.
- **Copy settings from…:** copies another account's Actions settings to this one.
- **Remove:** takes the account out of the app. Your game account is not affected.

Each row shows the account's last result:
- **ok:** the last run finished.
- **needs_sign_in:** Kongregate wants you to sign in again. Click **Sign in with Kongregate** and
  sign in as that account; its settings stay.
- **stopped_gem_guard:** the run stopped to protect your gems (see [Gems](#gems)).
- **outdated:** the game updated. Download the newest version of the app.

## Actions: what the app does

1. Pick an account at the top of the **Actions** tab.
2. Tick the tasks you want. Some tasks are off until you turn them on (they say *off by
   default*).
3. Click **Run now (all ticked accounts)**. Progress shows in the log at the bottom.

| Group | Tasks |
|---|---|
| Daily | Daily login bonus · Free Mom's pack · Advent calendar (today's free reward) |
| Ads | Mystery box · Ad crates · Research ad speed-ups and collect |
| Shop | Buy chosen shop items |
| Rewards | Claim finished achievements · Collection milestones · Event milestones · Arena season reward |
| Items | Use chosen items *(off by default)* · Buy chosen challenge rewards *(off by default)* |
| Battles | Adventure · Arena · Challenges *(off by default)*, all auto-battled |
| Mastery | Combo mastery research · Buy daily mastery packs with Mastery Stones *(off by default)* |
| Mail | Claim all mail rewards |

**Settings on the same tab:**
- **Always keep at least this many Nixons:** the app never spends below this amount.
- **Adventure mission:** which mission to auto-battle.
- **Arena opponent refreshes:** how many times to look for a new arena opponent.
- **Mastery packs per day:** how many packs to buy with Mastery Stones.
- **Shop items to buy, Items to use and Challenge rewards to buy:** click **Load this account to
  choose** first, then tick the items you want.

## Gems

Gems are the premium currency, and **the app never spends them unless you allow it.**

- Gem spending is off by default. If anything tries to spend gems, the run stops at once and the
  account shows **stopped_gem_guard**.
- To allow it, tick **Allow spending gems** and set **Max gems per run**. The run stops if it
  would go over that number.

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
3. Make sure the account has a time set under **Run daily at** on the Actions tab. The cloud uses
   that time and that account's Actions settings.

The account's row then shows **☁** with its last cloud run, for example
`☁ ran Dec 12 08:05 — ok`. This PC no longer runs that account, so it never runs twice.

**What the server stores:**
- your Kongregate ID and name;
- your game key, encrypted;
- that account's Actions settings;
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

Click **Load selected account** at the top to fill these tabs.

- **Decks:** see each deck's combos in a grid, with real stats from your card levels, combo
  mastery and the current Battleground Effect. You can also make or edit decks, change the hero
  and set the active deck.
- **Resources:** your items and currencies.
- **Arena:** arena information.
- **Mail:** your mail.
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
