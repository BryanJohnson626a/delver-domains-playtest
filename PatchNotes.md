# Delver Domains: patch notes

Only what changed since the build before. How to install and report is in the [playtest guide](PlaytestGuide.md); how to play is in
the [new player guide](NewPlayerGuide.md).

## 0.0.4 (Friday 18 December 2026)

**Your progress from 0.0.3 is gone,** and you need this build to connect.

**A new look**
- **The town and the dungeon are drawn anew,** in pixel art with torchlight and shadows. Adventurers, monsters and townsfolk are 3D figures.
- **The town has new streets.** The way into the dungeon is the great gate in the middle.
- Parties walk through each other in town, so nobody can block a shop door.
- Fixed: the second party to enter the General Store or Tavern by its button could get stuck behind the counter.
- **The interface has two new styles,** Clean glass and Brass and stone, under **Options, Look**. `F4` opens sliders for light, lines and colours.
- **Graphics quality** is new under **Options, Video**. Automatic starts on Medium with a separate graphics
  card and on Low without one, and goes down a level if the first minute runs slowly. Please tell us your graphics card and how smoothly it ran.

**Sound**
- **The game has sound:** music, effects, the sounds of places, and voices. Each has its own volume under **Options, Audio**.
- Your adventurers call out in fights, and shopkeepers react to what you do.

**Starting weapons**
- **Training Sword:** Mocking Blow instead of Sweep. It may make an enemy go berserk and attack whoever stands in front of it.
- **Rough Spear:** Heartseeker instead of Piercing Thrust. It does very heavy damage to one enemy, once per fight.
- **Apprentice Staff:** Static Grip and Flame Burst instead of Ice Lance and Glacier. The first shocks one enemy, and the second burns a small group.

**Fights**
- Fixed: when two parties fought in the same part of a dungeon, one party's kill could scare off the other's goblins and leave that party stuck
  in a fight with no enemies.
- A bow or crossbow can't be used together with a shield any more. Arrows and bolts still go in the off hand.
- A summon that's gone no longer stays in the turn order, and living ones say whose summon they are. The combat log says when a summon
  joins or leaves the fight.
- A pinned character now says "Pinned, can't move" when you point at them.
- **When your party is defeated, the game now says so,** and what it cost you.
- Fixed: after your first trip back to town, fights lost their attack animations and sounds until you restarted the game.
- Several actions had descriptions that didn't match what they do, such as Ice Bolt, Fire Bolt, Lightning Bolt and Enfeeble. They do now.

**Dungeon**
- The Zombie rooms on floor 1 are easier for new parties, and two of the hardest Ogre fights on floor 4 are rarer.
- Fixed: parties that logged out beside the way out could shut everyone else in.

**Screens**
- A new guild gets a short hint on how to walk, talk and where to go first.
- **Crafting:** picking a recipe also picks the crafter when there's only one, and the list says how to free someone who is busy.
- Buttons you can't use in crafting, shops, skills and fights now say why.
- **There's a new fight screen.** You can go back to the old one under **Options, Look**.
- Every window fits the screen with the UI scale at 150%. Before, you couldn't finish making a character at that size.
- If another player loses connection in the middle of a fight, the rest of the room now waits two minutes for them, not ten.
- If your fight starts while another party is fighting nearby, the game tells you that you're waiting for their round to end.

## 0.0.3 (Thursday 17 December 2026)

**Your progress from 0.0.2 is gone,** and you need this build to connect.

**Fights**
- **How much it takes to land a status now depends on the target.** Goblins, Goblin Slingers, Tiny Zombies and Tiny Slugs take half as
  much as other monsters. The Ogre and the Necromancer take twice as much, and the Demon boss takes the most by far.
- The Necromancer and the Demon boss no longer have extra Resist on top.
- The Ogre and the Necromancer are now marked **Elite** when you point at them.

## 0.0.2 (Thursday 17 December 2026)

**Your progress from 0.0.1 is gone,** and you need this build to connect.

**Healing and mana**
- **Blood Tonics** restore health and **Mana Shards** restore mana. Both are sold at the General Store, can be crafted, and drop from some
  monsters.
- The **Cast** button in the Party window is now **Cast / Use**. Between fights, it also lets a character use the items they carry.
- Mana now comes back by itself outside fights: slowly in the dungeon (about 17 minutes from empty to full), quickly in town (under 2
  minutes).

**Shops and items**
- The General Store no longer sells items that do nothing.
- Hex, Shot, Burn Shot, Heavy Shot, Ether and the old healing potions are gone.
- The Copper Sword, Tome and Feather Fan fit in either hand.
- Fixed: the second time you opened a shop, its Confirm button could be off the bottom of the screen.
- You can keep the Party window open beside a shop, to look at.

**Fights**
- **Statuses now build up** instead of landing on a single roll. Each spell or attack that inflicts one fills a bar, and every full bar is one turn of
  the status. A cast that doesn't land the status still brings it closer. Tough monsters take more work, the Necromancer and the Demon boss most of all.

**Dungeon**
- Rooms now look like whoever lives there: orcs, undead or slimes. Treasure, boss and stair rooms have their own looks.
- Floor 5 is harder after its first third, with an ogre area to find.

**Crafting and gathering**
- The **Craftable** filter now works. It shows what this bench and its crafters can make. The new **Have materials** filter shows what you
  have the materials and gold for.
- Gathering shows a bar for each step and what you gained. It stops by itself when your pack is full, and tells you why.

**Screens**
- **Auto Battle** has a switch in the top bar, and you can use it in the middle of a fight.
- The Tactics window explains each of its columns.
- Menus start at 75% size. You can change this under **Options, Video**.
- Small text is easier to read: letters and numbers no longer lose their edges at 75% size.

## 0.0.1 (Thursday 17 December 2026)

The first playtest build.
