# Delver Domains: patch notes

Only what changed since the build before. How to install and report is in the [playtest guide](PlaytestGuide.md); how to play is in
the [new player guide](NewPlayerGuide.md).

## 0.0.5 (Saturday 19 December 2026, during the first playtest)

**Everyone starts over, with a new world,** and you need this build to connect. We're sorry about that. Gathering was levelling people far
too fast, and a lot has changed because of your reports. Thank you for them.

**Levels and money**
- **Fights give twice the experience.** Gathering and crafting give your character very little: a few minutes used to be worth several
  levels. They still train the trade itself as fast as before.
- **You start with 300 gold instead of 1,300.** That's enough to hire a couple more people, or to gear up the ones you have.
- **Starting gear is fuller:** Warriors have a shield, and everyone brings a potion.
- **The General Store sells simple healing and mana potions** in place of Blood Tonics, Mana Shards and antidotes. They restore less, and the better ones are yours to craft or find.
- **Every facility costs materials now,** mostly stone, with some wood and a little metal, besides gold.
- **Choosing a facility to build shows what it does,** what it can make, what it costs and how long it takes. While it's being built, you see the time left.

**Gathering**
- **Every character has a slot for a gathering tool,** so a pick no longer takes the place of a weapon.
- **Monsters can find you while you gather,** about once every two minutes.
- **There are four small things to gather close to the dungeon's entrance:** Loose Ore, Undergrowth, an Old Burrow and a Faint Leyline. They give less than the full-sized ones further in.
- **You come into the dungeon on the island in the middle of the first room,** not in its corner.
- **Copper and tin veins give much less stone,** so your pack no longer fills up with it.
- An empty resource goes dark, and its tooltip counts down while you gather. The leyline's sound is lower and softer.

**Crafting and storage**
- **Crafting also uses what's in your party's pack** while the party is in town.
- **Sort puts things where they belong:** equipment in the Armory, light materials in the Storage Room and heavy ones in the Resource Depot, if you have them.
- Searching for a recipe also finds it by its materials.
- **The Workbench has a Storage button.** Anything that seemed to have gone missing is in there. Benches no longer appear in the General Store's sell list.
- The crafting window shows how many of each material you have, marks what you can make now in green, and stops at the number you can afford.
- You can assign and unassign a crafter in the crafting window. Recipes are in a sensible order, and pointing at what a recipe makes shows its details.
- Charcoal takes 1 Branch, or 1 Log makes 4. One Bark makes 2 Tannin. Charcoal and Tannin sell for less, and Bark for a little more.

**Walking, the camera and the map**
- **Up is always up the screen,** however you've turned the camera.
- **The camera can't leave the room any more,** and `C` brings it back to your party.
- **You don't walk straight back out of the dungeon any more.** After you go in or out or take stairs, let go of the key once before you walk on.
- Parties arriving in the dungeon keep a little distance from each other.
- **Walk Here** on the map takes your party to any room you've explored on this floor. **Return to town** takes you to the way out, from the first floor.
- The party stands still for a moment after a fight. Walking to a spot takes fewer turns.
- The **Enter Dungeon** button is gone. Walk into the great gate instead.
- Fixed: thin lines across the map.

**Fights**
- **There's a new kind of goblin.** Goblins in small groups no longer lose their nerve and run, and they come in larger groups further in.
- **Damage and healing show as numbers** over whoever they land on.
- An arrow marks whose turn it is, and the target list shows full health beside current health.
- One character speaks at a time.
- **Fixed: conditions you set in Tactics weren't saved.** They also read more plainly now.

**Chat**
- **`Enter` starts a chat line and sends it,** and then the keys walk your party again. `Escape` leaves the chat.
- **The chat stays where you put it.** A fight no longer moves it, shrinks it or switches it to the combat log. It starts at the bottom right.
- **Chat shows your Guild Master's first name.** Point at it for the full name and the guild. No two Guild Masters can have the same full name.
- **Fixed: a chat channel went silent after its 200th message.** New messages were dropped instead of the oldest ones.

**Town**
- Pointing at a party shows its Guild Master's name and its guild. If you'd rather see the guild first, there's a switch under **Options, Look**. We'd like to know which you prefer.
- **Choose a colour for your Guild Master's clothes** when you make them. Everyone sees it in town.
- A few of the townspeople have names and something to say. Click one to talk.
- You can pet the animals. Click one when your party is near.

**Items and windows**
- **Brass and stone is the interface's new starting look.** The other two are still under **Options, Look**.
- **Shift-click** moves an item between the pack and the Vault. **Move all to vault** empties the pack.
- **You can destroy an item:** right-click it. It asks first, and the item is gone for good.
- **Characters can carry much less:** 1 weight for each point of STR instead of 5. Over that, the number turns amber, and above twice as
  much they can't take anything more. Heavy armor and weapons are for the strong now.
- Weapons say what damage they do, and every item says what it sells for.
- Clicking anywhere in a window brings it to the front, and scrolling over a window no longer zooms the camera.
- If you give an action a key that's already in use, the two swap.
- Clicking the ground while a shop or a hall window is open doesn't walk your party away.
- Fixed: an item you moved to a place it can't go stayed grey for a second.

**Guild and shops**
- **You can rename and dismiss your adventurers** in the Guild window while the party is in town. Their gear goes to your storage.
- The Party window shows how far each character is from the next level.
- If you can't hire someone, the Tavern says why under the button.
- The stores no longer sell crafted accessories, so there's a reason to make them.
- When you make a character, the personality's best effects come first.
- The icons of the Acolyte Robe and the Neophyte Vestments were swapped. They're right now.
- The game has its own icon.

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
