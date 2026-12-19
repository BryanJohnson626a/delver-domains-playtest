# Delver Domains: playtest guide

Thank you for testing Delver Domains, a multiplayer dungeon crawler where you run a guild of adventurers. This page covers setting up,
what to expect from an early build, and how to tell us what you think. **New to the game? The
[how to play guide](NewPlayerGuide.md) is a tutorial,** with a map of the first floor.

## Set up

1. **Download** the newest build: [the download page](https://github.com/BryanJohnson626a/delver-domains-playtest/releases/latest). It's about 120 MB. Take the file
   ending in `-windows.zip`, or see *On Linux* below.
2. **Unzip** it anywhere you like, and keep the files together.
3. **Run** `DelverDomain.exe`. Windows may warn you about an unknown program, because the game isn't signed yet. Choose **More info**, then
   **Run anyway**.
4. Press **Play** when the title screen has connected.

**On Linux:** download the file ending in `-linux.tar.gz` instead, unpack it and run
`DelverDomain.x86_64`. It needs a 64-bit PC with Vulkan graphics.

There's no login and no password. The game makes you an account the first time it connects.

**If the text is too small,** raise **UI scale** under **Options, Video**. It starts at 75%; 100% is easier to read in a small window.

**If the game runs slowly or looks plain,** change **Graphics quality** under **Options, Video**. It starts on Automatic: Medium with a separate
graphics card, Low without. If the first minute is slow, it goes down one level and tells you. If you pick a level yourself, the game keeps it.

**Please tell us your graphics card and how smoothly it ran,** even if it was fine. The weakest PC we've tried is a 2016
laptop, where it was playable on Low.

**It has sound.** Music, effects, voices and the rest each have their own volume under **Options, Audio**.

**To update,** download the new build and unzip it into a new folder. Your account carries over. If the game says your version is too old, this
is what it's asking for.

**If it can't connect,** check your internet first. It keeps trying by itself. If it still fails after a few minutes, we may be restarting the
server, so check **#start-here**.

## Before you start

- **Progress is wiped between builds.** Everyone starts again from nothing, so don't get too attached to a guild.
- **Your account is a file on your PC.** To move to another PC, use **Options, Account, Export** there first, then **Import** on the
  title screen of the new one. Keep that file private: anyone who has it can play as you.
- **Everyone shares one world.** You may meet other testers' parties in the dungeon.
- **If you lose connection in a fight,** your party waits about two minutes, then goes back to town at no cost.

## What's in this build

- The first part of one dungeon, the **Sunken Hold**, with its boss at the end
- One quest: defeat that boss
- Four jobs: Warrior, Rogue, Mage and Priest, up to level 10
- Hiring, gathering, crafting, building and trading in one home town

**Not here yet:** deeper parts of the dungeon, other species, more advanced jobs, and the world outside. There's one town and one
dungeon, and you can't leave them yet.

**Expect rough edges.** Numbers, prices and the dungeon's layout will all change. The new look and the sound are brand new, and portraits and some
pictures are placeholders.

## What we'd like to know

Anything helps. These questions matter most:

1. **Where did you get stuck or confused?** What did you think would happen?
2. **Did the fights feel fair?** Which were too easy, too hard or dull?
3. **How long did your party take to reach level 3?** Did that feel too slow, about right or too fast?
4. **Did you want to keep going?** If you stopped, what made you stop?
5. **Did crafting and gathering feel worth doing?**
6. **How did it look, sound and run?** Was anything hard to see or read, or too loud? What graphics card do you have, and was it smooth?

Being confused is useful feedback. Please say so instead of working it out quietly.

## How to report something

On our Discord, post bugs in **#bug-reports** and thoughts or opinions in **#feedback**. For a bug, please include:

- what you did, what you expected, and what happened instead
- a screenshot, if you can
- your guild's name, and the time with your time zone
- the version number from the corner of the title screen

**If the game crashed or froze,** please also send the file `godot.log`. Paste `%APPDATA%\Godot\app_userdata\DelverDomain\logs` into the
address bar of a File Explorer window to find it. Copy it before you start the game again, because each start begins a new one.
On Linux it's in `~/.local/share/godot/app_userdata/DelverDomain/logs`.

**If your party is stuck,** for example another party blocks a doorway, post in **#bug-reports** and we'll move it.

## Known issues

**Fights**
- **An unfinished fight holds up everyone else fighting in the same room.** Please finish it or use **Flee** before you quit or step away. If
  you have to leave one running, turn on **Auto Battle**.
- **If you're stuck on "Others are fighting here",** nothing you press will free you. Post your guild's name, the floor and the
  room in **#bug-reports**, and we'll clear it. If the other player closed their game, it clears by itself after about two minutes.
- Pinning Shot's "Pinned" only stops a target moving in its formation, and few enemies try to.
- Punishing Stance doesn't answer glancing blows. With the Parry skill too, a parried glance uses up the round's reaction, so it won't strike back that round.
- The log can show a fight from another guild in the same area. After reconnecting, it also repeats the end of your last fight.

**Gathering and crafting**
- **Gathering gives far too much experience** compared with fighting. A few minutes can take a character to level 3.
- **Something you made may stay in the Workbench without showing there.** If it seems to be missing, open the General Store's sell list and look
  under the Workbench. Please tell us which recipe it was.
- The map shows every resource with the same green diamond. The [how to play guide](NewPlayerGuide.md#where-to-find-resources) has a map that tells them apart.
- An empty resource looks the same as a full one, and the amount in its tooltip doesn't count down while you gather.
- You can't throw items away in the dungeon.
- The number to craft goes up to 99 even when you don't have the materials.
- Crafting only uses what's in your hall, not what's in your party's pack.

**Windows and controls**
- **If clicking to walk stops working in town,** go into the dungeon and back. Please tell us what you had open.
- An item you move to a place it can't go turns grey for about a second, then comes back.
- Scrolling over a window can zoom the camera.
- Clicking inside a window doesn't bring it to the front. Click its title instead.
- The movement keys don't turn with the camera.
- Don't hold the movement key while you enter the dungeon: you can walk straight back out.

**Elsewhere**
- On an older or built-in graphics card the game may run slowly. Set **Graphics quality** to **Low** under **Options, Video**.
- Guild Master backgrounds list some perks marked **(WIP)**. Those don't do anything yet.
- Two call-outs in a fight can overlap for a moment.
- When you come home from the dungeon, the fountain's statue hides part of your party until you move.
- When a party gathers, everyone may speak at once and the bubbles overlap.
- The party of a player who is offline shows as "Monster" instead of its jobs.
- With the `Esc` menu open, the arrow keys also walk your party.
- Some rooms in the dungeon have shortcuts that will be removed.
- Every portrait is human, whatever you pick.
- Numbers are sometimes rounded differently in two places, so a heal can show one point more or less than you got.
