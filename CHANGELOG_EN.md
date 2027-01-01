# Changelog — Crash Doctor

Change history, by version.

> 🇷🇺 Russian version: [`CHANGELOG.md`](CHANGELOG.md)

---

## 2027-01-01 — Our own bugs on 1.5.7, a live mod check, seven new crash guards

Everything done since the 2026-11-12 release (version v2.3.1.6). Works on Bannerlord 1.2 / 1.3.15 / 1.4.x / 1.5.x.

**Fixes.**

- **Our bug: the Mods tab painted mods made for the new game version red.** The compatibility database inside Crash Doctor was built before Bannerlord 1.5.7 and knows older releases of mods. Its verdict on an old release was applied to every other release of the same mod, so the RBM and Magnum Opus builds made for 1.5.7 were marked "not for 1.5.7", and the details could suggest installing an older version. A database verdict now counts only for the very same file on the very same game version. In every other case the card says plainly that this version of the mod has not been checked on this game version yet, and a version is suggested only when it is newer than the installed one.

- **A check against the game itself instead of the database.** For every enabled mod Crash Doctor finds all the game methods and fields its code calls and compares them with the running game. Everything found gives a green "calls found" mark; anything absent gives a yellow one with the list. Until now only types were checked this way. This check outranks the database. It does not see calls made by name or changes in how the game behaves, and the card says so.

- **Our bug on Bannerlord 1.5.7: towns got no smithing orders, and the journal showed hundreds of "prevented crashes".** In 1.5.7 the game changed the spot the smithing-order guard watches and, with it, fixed the crash the guard was written for. On that version our guard took every order for a broken one: it skipped the order and recorded "prevented a daily-tick crash… smithing order" with the data `hero=null settlement=null`. There were no crashes and no save is damaged. Now on 1.5.7 and later the guard is not installed at all and shows "not needed", and orders are created as usual; on earlier game versions it works as before. The records of those false alarms in the Prevented journal can be cleared with the button on that tab.

- **A save would not load because of an item with no category, even with the guard for such items on.** While a campaign starts, the game goes through every item and groups them by category; on an item with no category (left by a removed or broken item mod, or created by a mod in code) it crashed with an ArgumentNullException, and the save crashed on every load — while an older save still loaded. The item-without-category guard repaired such items one step after that point. It now repairs them right before it: the item gets the game's default category and the save loads. Only the items the game would crash on at that point are repaired; the rest of the guard works as before, and nothing is written into the save. The item ids go to `crashdoctor.log` (`[CD ItemNoCategory]` lines) and the Prevented tab — they tell which item mod is missing. The crash has its own card in the analysis (a player report on 1.4.8).

- **Our own bug: a crash during character creation was counted as prevented.** When the next character creation screen cannot be opened, the game crashes on the following frame, yet the journal said "prevented a crash, the game continues". Such a case is no longer counted, and its real cause goes in full to `crashdoctor.log` and `report.txt`. The crash itself is not fixed by this.

**New features.**

- **A "Hide messages about prevented crashes" switch** on the Settings tab, off by default. It removes the on-screen lines about prevented crashes and skipped errors. The protections work as before, and everything is still written to the Prevented tab and `crashdoctor.log`.

- **A plain explanation of the Harmony error `Parameter "…" not found in method …`.** This is how Harmony refuses the patch of a mod built for another game version. The card, `report.txt` and the log now name the game method, the arguments it really has and, when it is clear, the argument's new name. If the mod catches the error itself and only loses a feature, the explanation goes to the log.

- **`report.txt` shows which mods can cancel the game's code.** The patch list of each method in the stack marks prefixes that can stop the game's method from running, and methods whose code two or more mods rewrite.

- **A warning about the Safe Mode of the Patchwarden mod.** That mode swallows errors in campaign methods that several mods change: the rest of the method does not run, and some Crash Doctor protections and the report do not see the error. When it is on, Crash Doctor says so in the main menu, on the Mods tab and in the report.

**New crash guards.**

- **A crash on entering a village, town or castle on foot because of an empty entry among your companions.** The game keeps a list of characters who walk with you. The tutorial quests look for your brother in the village and add him without checking that he was found; the list then gets an empty entry, and the game crashes while placing everyone in the scene. The "Settlement entry crash guard (empty companion entry)" fix removes only empty entries; real companions are placed as usual and nothing is written to the save. The missing character may not appear beside you. Reported by a player who had turned the brother into a child with a mod.

- **Realm of Thrones crash at the start of a story siege.** King's Landing, Winterfell, Harrenhal and the Wall are each besieged by a certain lord. If his party was destroyed shortly before, the mod crashes every game hour, and a save made in that window crashes too (player report on 1.5.7). The siege now waits until the lord has a party again. If he is dead, his clan is destroyed or a week has passed, the event is closed the way the mod closes it itself.

- **A crash while every battle loads, when one mod adds a reinforcement team and another changes the battle AI.** The game adds up the strength of every team once per battle. If a mod adds a team later and another mod asks how strong it is, the game finds no value and crashes with KeyNotFoundException (a player's report on 1.5.7: Reinforcement System together with Eastern Europe 1259). Crash Doctor now answers zero for such a team and the game carries on. The AI does not count that team's soldiers when it compares the sides. Reports now recognise this crash too.

- **The game closed when the campaign map opened because it could not save a shader.** The game compiles missing shaders as it runs and writes them to `C:\ProgramData\Mount and Blade II Bannerlord\Shaders`. If Windows or an antivirus refuses the write, the engine does not check for it and closes at once (code `0xC0000409`), most often with a mod that has its own map. At startup Crash Doctor now creates the folder if it is missing and tries to write to it. If the write is refused, the main menu shows a warning with the steps to take. The diagnosis tab recognises this crash too. After our shader cache cleanup the empty folder now stays in place; it used to be deleted along with the files.

- **World-map crash after moving a save to Bannerlord 1.5.x: a hero in a party whose own party link is empty.** Every few in-game hours the game gives riding or athletics experience to the heroes of a moving party. Since 1.5.1 it works that out from the speed of the party the hero itself says it belongs to, and crashes if that link is empty even though the hero is listed in a party. The link is stored in the save, so such a save worked on older game versions and crashes after the move to 1.5.x — with or without mods (a player report on 1.5.7). Now Crash Doctor skips that one experience step for such a hero and the game goes on. The hero, the party and the save are not changed. The hero and who lists it (the player's party roster, or the party the hero leads) are written to `crashdoctor.log` once (`[CD TravelSkill]` lines). The crash has its own card in the analysis. On game versions before 1.5.1 the crash does not exist — the guard shows "not needed" there.

- **Battle crash when the AI general sends archers to high ground and the formation has no "shoot from the cliff" order.** When the AI holds a defensive line next to a hill or cliff and switches to the attack, it gives its archers the game's order to shoot from there. The game hands that order to every formation when a battle starts, but a mod that replaces the battle AI with its own can leave it out — The Old Realms does: its AI lists every other game order but this one. The game then crashes in the middle of the battle with "Behavior weight could not be set", and only on maps with such high ground. Now, right before the order is needed, Crash Doctor gives it to those archers exactly the way the game itself does, and the battle goes on. Formations that already have the order are not touched; nothing is written into the save — orders live only inside the battle. The formation and the battle AI that left the order out are written to `crashdoctor.log` once (`[CD ShootFromCliff]` lines). The guard is installed only inside a battle. The crash has its own card in the analysis. Bannerlord 1.2 has no such order and no such crash — the guard shows "not needed" there.

- **World-map crash every in-game day caused by a dead hero that a mod set back to life.** When a hero dies, the game deletes its character development, skills, traits and perks. If a mod later marks such a hero as alive again without restoring any of that, once a day the game tries to develop the hero's character and crashes on the empty data. The hero's state is stored in the save, so the save crashes on every load (a player report on 1.3.15 with The Old Realms). Now Crash Doctor skips the daily development for such a hero and puts the dead hero back in the Dead state: right after a save loads, or on the next frame if it happens during play. Only the hero's state changes: no death message, no second funeral, no inheritance, and nothing is handed to other mods. A hero the mod has already put into a party, a prison, a governor post or at the head of a clan is not touched, only skipped. Each such hero is written once to `crashdoctor.log` (`[CD RevivedHero]` lines). The crash has its own card in the analysis.

---

## 2026-11-12 — Our own battle crash, security, eight new crash guards

Everything done since the 2026-10-02 release (version v2.3.0.1). Works on Bannerlord 1.2 / 1.3.15 / 1.4.x / 1.5.x.

**Our own bug — first.**

- **On some setups Crash Doctor itself broke every battle until the game was restarted.** The "Siege-deploy crash guard" was installed right after a save loaded, on the campaign map. Preparing it made the game's battle-order type run its initialization, which reads the battle clock — there is no battle on the map, the initialization failed, and .NET remembered that failure for the rest of the session. From then on every battle closed the game while the armies were being set up; auto-resolve still worked. Saves were not damaged. The guard is now installed only inside a battle, and until the first battle the Crash Fixes tab shows "Applies when a battle starts". Every build checks the game files of all branches for any other guarded type that needs a running battle. If a guard still finds a type already broken, `crashdoctor.log` reports it as an error with the cause, not as a warning.

**Security.**

- Unblocking mod DLLs with administrator rights passed the mods' folder paths into a PowerShell command in a way that let a specially named folder inside a mod become part of the command. Paths are now passed encoded and cannot become a command.
- The page-file rollback restored the registry with administrator rights from a file in the user's folder without checking what it contained. The file is now accepted only if it touches the single memory-settings key, and a verified copy is imported.
- Links opened from Crash Doctor are limited to web addresses.
- The mod compatibility database is read only from Crash Doctor itself. A `ModuleData\knowledge\knowledge.bin` file next to the mod used to replace the built-in database with no authenticity check, which could plant false verdicts about mods and links. The database is updated together with Crash Doctor.

**New crash guards.**

- **World-map crash when an item with no category reaches a town.** Every item the game reads from its files gets a category: if the file names none, the loader assigns one itself. An item with no category is an empty object. It is an item id that no file defines any more: a weapon or armour mod was removed, updated or failed to load, while a lord's gear or the save still refers to that id. About fifteen places in the game read the category without a check: market prices, town food stock, daily consumption, caravans. The player's crash came when a lord sold such an item to a town through LordsGear and, once LordsGear was removed, when RealisticPrisoner moved a captured hero's gear into a town. Removing the mods that merely move the item does not help. The guard repairs the item itself instead of every place that reads it. It gives the item the category the game itself would pick, which for an empty item is the ordinary "unassigned" one. If the item has no name either, its id becomes its name. This runs once after a campaign starts or loads, and again for any such item the moment it enters a town or party inventory. Nothing is written to the save, so a save that carries such items is repaired on every load. The item ids go to `crashdoctor.log` and the Prevented tab: they tell you which item mod is missing.
- **World-map crash when a mod moves a dead hero into a settlement.** The game treats a dead hero as merely "not active" and brings it back to life during such a move; the character-development step then reads skill data the death already erased, and the whole campaign tick crashes. A mod that keeps its own list of heroes without checking whether they are alive does this: for the player it was LT Education moving its travelling vendors once a week, one of whom had died, so the crash came back every week. The guard skips only that move: the hero stays dead and where it was; everything else runs the game's own code unchanged. Nothing is written to the save. The notification names the mod that sent the hero, and the hero's name goes to `crashdoctor.log` and the Prevented tab. On Bannerlord 1.2 and 1.3 the game does not revive dead heroes this way, and the guard reads "not needed" there.
- **Battle crash when a save carries empty copies of ordinary troops.** When you start or load another campaign without restarting the game, some mod can leave a troop from the previous campaign in parties (for the reporting player: caravans, lords' parties and garrisons). It looks normal during play, but once saved it loads back with no skills, and the game crashes the moment one is spawned: as a reinforcement, or when troops board ships in a naval battle. The game's own troop with the same id is fine; only the copy in the save is broken. Right after loading, Crash Doctor finds these copies in party and settlement rosters, in ongoing battles and in recruit slots and replaces them with the real troop, keeping the number of men, the wounded and the experience; two entries of the same troop are merged into one. A copy is touched only when the real troop exists and is intact. The repaired troops go into your next save, which is then clean. How many troops were replaced, and which, is in `crashdoctor.log` (`[CD TroopCopyRepair]` lines) and on the Prevented tab. New copies no longer get into parties during play either: the moment a mod adds a troop from a previous campaign to a party, Crash Doctor puts the real troop there instead, with the same number of men, wounded and experience, and writes to `crashdoctor.log` which mod did it (`[CD ForeignTroop]` lines). The first mod named this way is LoreHardcore: it adds trolls to Aserai lords' parties and, after a second load without a restart, used the troll from the previous campaign. The crash now gets its own verdict instead of the generic "code-level crash".
- **World-map crash when the game looks for a route to a point outside the walkable part of the map.** The engine does not check whether the point lies on walkable ground, and in that case it reads past its own map data: the game closes with no error message, no .NET exception and no stack. This happens when a settlement gate or port stands off the walkable ground, for example a settlement added or moved by a mod, and the 1.4 land/sea map makes it more common. Such a request now gets the same answer the game gives for any unreachable target: "no route". A party heading for that point may stand still, but the game stays open. Normal routes are calculated as before. Each such point is reported once per session, with its coordinates in `crashdoctor.log`. Crash diagnosis has a dedicated card for this fault on 1.4.8, and the report export now shows the build stamp of the game module that faulted.
- **World-map crash when a hero has a weapon in the banner slot.** A hero's fifth equipment slot is the banner slot. Once a day the game checks the banner of every hero outside the player's clan and, with a 10% chance, reads the item in that slot as a banner without checking what it is. If a mod that equips heroes put a weapon there, the whole daily campaign tick crashes, and since the weapon is stored in the save it keeps crashing, even with mods disabled. The daily banner check is now skipped for such a hero: for an item that is not a banner the game has nothing else to do there. The item is not removed or changed. The guard writes the hero, the clan and the item to `crashdoctor.log` once (`[CD BannerSlot]` lines), so you can see who carries the weapon. Heroes with a real banner or an empty slot are checked as before. The crash now has its own card in the diagnosis.
- **Crash on opening the clan screen when a workshop's type has no id.** The clan's income list draws each workshop's icon by the id of its type and hands that id to the interface. If a mod created or replaced a workshop type without an id, the interface gets an empty name and the game crashes every time you open the clan screen. Now that icon simply stays blank; the workshop, its income and everything else are unchanged, and the clan screen opens. The guard writes the workshop, its town, owner and type to `crashdoctor.log` once (`[CD WorkshopTypeId]` lines), so you can see which type lost its id. Workshops with normal types look as before. The crash now has its own card in the diagnosis.
- **Crash loading a save when a patrol party belongs to a village.** The game gives patrol parties only to towns and works out a patrol's size from its town's guard house. A mod that lets villages keep patrols leaves such a patrol in the save; load the save without that mod and the game looks for the village's town buildings, finds none and crashes while building the world map - the save does not open at all, even with an almost vanilla module list. For a patrol whose home is not a town the size is now worked out the way the game itself does for a town without a guard house (zero), and the game disbands that patrol on its own at the next daily tick. Patrols of real towns are not touched and the guard writes nothing into the save; the patrol and its village are written to `crashdoctor.log` once (`[CD PatrolHome]` lines). The crash has its own card in the diagnosis, which recognises it also when the error arrives wrapped in `TargetInvocationException`, as it does while the map is built.
- **Crash on returning to the map after a battle: the game asks for the ground height on a scene with no ground loaded.** In its other ground queries the engine checks whether the scene has terrain, but not in the "height and slope" one: it reads through the missing terrain and the game closes without an error message, every time at the same spot. The game's own naval map code waits for the terrain before asking; the party tracks on the map and mods that place things on the map do not. Such a query now gets "flat ground" (what the engine itself returns for a plain height query without terrain), and `crashdoctor.log` records once which code asked and which mod is behind it (`[CD SceneTerrain]` lines). Scenes with terrain answer as before, nothing is written into the save. The crash has its own card in the diagnosis on every game version from 1.3.15 to 1.5.6; before, it showed as an unknown signature or as a "graphics card / shaders" problem.
- **The caravan-spawn crash guard now also covers a merchant who is not in any settlement.** The game checks whether the merchant's settlement has a port right inside the caravan-template choice and crashes when there is no settlement. The guard only caught errors in the main body of that method and missed this one, so on some days the player saw "prevented" and on others the game still closed. The log now records which step failed and where the merchant was.

**Recognition.**

- **A War Sails crash while moving a ship on the map is no longer blamed on Faster Ships when you don't have it.** The "remove Faster Ships" card fired on every such crash. It now shows only when Faster Ships is in the module list or its file appears in the game log; otherwise a new card explains that the DLC moved a ship model the engine had already removed (in the reported case, ships of a naval blockade), that NavalDLC must not be deleted, and how to find the mod that buys, sells or destroys ships on the map.
- **The "Bannerlord's own integrity check failed" card no longer appears on a modded game.** The game sets that flag for any setup with even one unofficial mod loaded, so on a modded game the card said nothing, and when the crash itself was not recognised it was left as the only "diagnosis". It now shows only on an unmodded game, where the flag really means a game file was replaced or is the wrong version.
- **Every battle crashing while the armies are set up, because the battle-order type broke earlier in the session,** has its own card. It explains that the save is intact, that a restart clears it, and what to do: update Crash Doctor or, if it still happens on the new version, send `crashdoctor.log` — the first line naming that type shows which mod touched it outside a battle.
- **A battle crash when a weapon leaves a fighter's hand while a sound plays on it** now has its own card. The game closes with no error message and no stack: in its battle sound update the engine checks the weapon in hand once, then reads it again a few instructions later without checking. If the weapon is gone by then (removed by a mod that changes what fighters hold during battle: torches, banners carried in hand, dismounting, weapon switching), the game crashes. This code is the same in every game version from 1.3.15 to 1.5.6, and the card recognises the crash on each of them. Crash Doctor cannot intercept it, because it happens in the engine's machine code. The card explains how to find the mod: disable such mods one at a time and replay the same battle; a battle that keeps crashing can be passed with auto-resolve.

---

## 2026-10-02 — Six new crash guards, our own bugs fixed, renamed mods on the Mods tab, Linux/Proton

Everything done since the 2026-09-15 release. Works on Bannerlord 1.2 / 1.3.15 / 1.4.x.

**Our own bug — first.**

- **On some setups Crash Doctor itself crashed the game whenever a party's roster changed.** The mod ships two builds of itself — one for Bannerlord 1.2 and one for 1.3 and later — and picks the right one at startup. Both had the same internal name, and if the 1.2 build was already in memory, the game handed that one back instead of the one requested. For a player on 1.3.15 the 1.2 build ran: our roster guard called a method that exists only in 1.2, and the game crashed with "method not found" every time troops were added to a party. The two builds now have different names, and the loader checks it got exactly the one it asked for — on a mismatch it does not start the mod at all and says so in `crashdoctor.log`. Every build now also checks both builds against the method lists of all supported game versions: a reference to anything the game lacks stops the build.
- **`report.txt` was not written when the game runs on the .NET Core runtime.** One line of the report (memory size) was read in a way that runtime does not have, and the failure took the whole file with it — only the crash counter was left. Memory size is now read straight from Windows, and every optional block of the report is isolated: a failing block prints one line and the file is still written.
- **The "Save repair (destroyed parties back on the map)" guard never worked once, and on every reload reported a repair that did not happen.** It checked the parties before the load had placed them, so it always saw the *previous* load's parties: the first load in a game session passed silently, and on every later one the whole previous campaign was declared "destroyed parties" (1760 of them for one player), a "removed leftover parties…" notice appeared, and the previous campaign's parties stayed in memory until the game closed. Saves were not damaged — the guard did nothing to those parties. It now walks the map's position grid once, right after the load, and takes off only what no list holds; on a healthy save it finds nothing and stays quiet.
- **The culture substituted for troops with none came from the first campaign of the game session.** In the second and later campaigns Crash Doctor handed the game a culture object from a campaign that no longer existed. The culture is now checked against the current campaign every time.

**Six new guards.** Each has its own switch and plain-language explanation on the Crash Fixes tab; each writes what it caught to `crashdoctor.log` and to the Prevented tab.

- **Campaign-map crash 20–30 seconds after every load: a clan with no leader at its daily tick.** Once a day the game evaluates every clan's finances through its leader — wage limits, income, expenses — and reads that leader without a check. No path in the base game leaves a clan leaderless: a minor faction's leader is assigned once, when the campaign is created. So the clan appeared in a running campaign — a mod created it in code without a leader, or it is a clan from a mod's files attached to an old save where its leader never existed. The guard repairs the way a new campaign would: it makes the clan's first living lord its leader, and the daily tick runs entirely on the game's own code. A clan with no lord at all skips its tick for the day. The clan's id is in the log and on the Prevented tab — it is the one thing that names the offending mod. One client had this crash 26 times in two days.
- **Siege deployment crash: a mod asked a still-empty formation where its nearest enemy is.** When the AI splits its troops into several formations, the game creates each new formation empty and copies orders into it before moving a single soldier in. A formation that has never held a soldier has no position. The game itself never asks such a formation anything; a mod that hooks formation orders did — and the game's own query read the unset position in native code and faulted with a memory access violation that nothing can catch. For the client it happened on every siege deployment, four out of four. The guard answers "no enemy" for a formation that has never held a soldier without evaluating the query — the only answer the game could ever give for it — and names the mod that asked. The moment the formation receives its first soldier the query works as usual. On Bannerlord 1.2 this crash does not exist, and the guard honestly reads "not needed" there.
- **Crash on opening a settlement menu: the menu asks for places the settlement does not have.** Town, castle and village menus build a list of the places inside them (streets, arena, houses) by name, and the game adds a place the settlement lacks as an empty entry — then reads every entry without a check. The game itself never opens a menu for the wrong kind of settlement, but a mod can: SOTOR returns to the town menu after an apprentice duel even inside a castle, which has no arena or houses. The guard drops the empty entries right after the list is built, so the menu opens with the places that exist; a complete list is left untouched and nothing is written to the save.
- **Crash in a town or village: a townsperson missing from the place they walk in.** Every place in a settlement keeps a list of the people in it; before a townsperson decides to walk through a door to another place, the game looks them up in that list and uses the entry without a check. When the entry had been moved or removed while the person was still walking (mods that rearrange settlement characters do this — for example ones that put wanderers in the town centre), the game crashed a few seconds later. The guard tells such a townsperson not to change place and, if a door was already picked, drops it the way the game does when a place is full; everyone else follows the game's own code, and nothing is written to the save.
- **TOR battle crash on killing a unit whose troop has no culture.** TOR's career perks check whether the unit you killed is Chaos, a Beastman or a Cultist by reading the troop's culture with no check; a troop whose culture never loaded (usually from an add-on mod) crashed the battle at the moment of the kill. We already had a culture fallback, but TOR reads a different property that bypasses it. The guard answers "no" for such a troop, so the perk simply gives no bonus; the troop id goes to the log and the Prevented tab.
- **New-campaign crash: a character borrows an equipment set that does not exist, and the character list stops.** The game merges the character files of all mods into one list and reads it in a single pass. A character may borrow an equipment set by id, and the game uses what it finds with no check — an id no mod defines throws. The game swallows that silently and the pass ends there: every character after the broken one — the game's own troops and the player's character — stays empty, and the new campaign crashes because the player has no hero. The guard skips only the set that does not exist: that character loses one borrowed set, and the rest of the list loads. The character and the missing id go to the log, to the Prevented tab and to the `report.txt` written at crash time.

**An existing guard, extended.**

- **Daily-tick crash at the same in-game hour after every load: a party that belongs to no one, and the Naval DLC.** The «Map AI survives a party that belongs to no one» guard covered only the party AI. But once a day the Naval DLC checks every party for ship repair and asks for its faction first — and the militia of a settlement with no owner clan crashed the game there too. The save became unplayable: the game spreads parties over the hours of the day, and the crash came exactly when the broken party's turn arrived. That party now skips its ship repair for the day and the game carries on. The error is swallowed only when that same party's faction really cannot be read; any other error in the check goes through as before. Which party and which settlement — in `crashdoctor.log` (`[CD OwnerlessFief]` lines) and on the Prevented tab.

**Compatibility.**

- **With Tales from the Age of Men, Crash Doctor thought Harmony was off and every live protection sat idle.** TAOM ships Harmony itself and puts its own "Bannerlord.Harmony" entry in the launcher, while Crash Doctor looked for the real Harmony module's file, did not find it and asked the player to "enable Harmony in the launcher". Such an entry now counts as the Harmony module when it is ticked in the launcher, TAOM's own files are loaded and Harmony is really in the game. A real Harmony module that failed to load (blocked by Windows, for instance) is still reported as exactly that. Which module provided Harmony is written to `crashdoctor.log`.

**Recognition.**

- **Battle crash from a soldier's formation slot pointing outside the formation.** Every soldier remembers his slot as a file and a rank, and the formation keeps its soldiers in a grid of exactly that size; the game writes a soldier at the slot he remembers without checking it still exists. The stale slot is left by whatever rearranged the formations; it stays silent while the grid's memory has slack, then it is "index outside the bounds of the array" the second a reinforcement wave arrives or when Begin Battle is pressed. This used to leave as "not recognised". No guard yet — one frame is not enough to write one honestly; the verdict says which mods to look at and what to send.
- **The "this stack cannot name the mod" verdict is no longer given for the enemy-query crash:** the mod that asked is right there in the stack, and the verdict names it.
- **A new-campaign crash with no player hero** has its own verdict: its stack used to land on the "the save did not finish loading" card, although no save is involved at all. The verdict explains that one mod's file stopped the character list and says where to look.
- **Where the "empty" troops in a save come from — found.** They are troop objects from the *previous* campaign of the same game session: load a second save without restarting, and some mod can hand the new campaign a troop from the old one. It looks fine while you play, loads back empty once saved, and the game crashes when such a troop goes into battle. The advice — restart the game before loading a different save — is now in the notice too.
- **Troop census after every load (log only).** Right after a load Crash Doctor checks party member and prisoner rosters, settlements, notables' volunteers, troop upgrade targets, party templates, cultures and ongoing battles, and writes to `crashdoctor.log` where it finds troops the game does not hold under that id. A one-line total goes into `report.txt`. Nothing is changed.
- **New watch "troops from another campaign entering a party" (log only, own switch on the Crash Fixes tab).** When such a troop is added to a party, `crashdoctor.log` records which code did it, so the responsible mod can be named. Cost: one lookup per new entry in a party roster; the log is capped at a few dozen entries per session, and the time the watch took is written to the log after a load and on quitting.
- **"Empty" troops: a broken mod file or the save itself — now told apart.** Everything said about broken troops (the in-game notice, `report.txt`, the file sweep) assumed some mod's file did not finish loading and sent the player looking for that mod — even when the game's own troops were intact and the empty copies were held by the loaded save. For each such troop Crash Doctor now checks what the game holds under the same id: empty itself (a file is to blame), intact while a party holds an empty copy (the save is to blame), or not registered at all (the mod was removed). When the save is to blame, the notice says to load an earlier save and to restart the game before loading a different save, and the file sweep names no mod. Each troop in `crashdoctor.log` now carries an `origin=…` mark.

**Mods tab and report.**

- **The dependency check no longer asks you to subscribe to a mod you already have under its new name.** When a mod changes its id and an add-on still names the old one (example: the Europe 1700 sound add-on requires `EoE1700`, while Empires of Europe 1700 has long been `Europe1700`), the check said "needs X, not installed → subscribe". The compatibility database now knows renamed mods: if the mod is enabled under its new name, there is no complaint; if it is installed but off, it says "X is now called Y, enable Y". Only firmly confirmed renames are used.
- **The dependency check no longer says "enable a game module" based on a different file of the mod.** The database keeps a requirement on a game module (War Sails, for instance) as one line per mod, and one mod can ship different files — with War Sails and without. Such requirements now come only from the mod's page; what the installed file requires, the check already reads from that file itself.
- **New check: characters that borrow equipment sets no mod defines.** Names the mod, the character and the set id before a campaign is ever started; the same finding goes into `report.txt`. Only enabled mods are judged, and only the character files a mod actually loads; a set defined only in a switched-off mod is reported as exactly that.
- **The broken-troop check no longer blames the wrong mod.** It used to name mods with outdated equipment flags even when our guard had already dropped those flags and they broke nothing; for one client that sent the search away from the real culprit. Such flags are now logged as neutralised, and the new equipment-set check goes first. The check's verdict now also appears in `report.txt`.
- **Where to get the report is now said where people look for it.** The "code crash last session" notice and the "no engine logs" and "unrecognized crash" cards now say: close the game's own crash window without sending it to TaleWorlds (sending deletes the crash files), and take the report from Crash Doctor → Crash diagnosis → Export. Players sent the crash "so the files get generated" and lost it, and looked for `report.txt` in the game's crash folder, where it never is.

**Tune-Up on Linux.**

- **Under Linux/Proton the Windows-specific checks are no longer offered.** Bannerlord has no Linux client of its own; it runs through Proton (Wine), and there the pagefile, TDR delay, Game DVR, fullscreen optimisations, GPU preference, driver versions and Microsoft redistributables belong to the Wine prefix, not to the computer: those checks said nothing about the system, and their changes improved nothing. The mod now recognises Wine; 19 such checks read "not available on Linux/Proton" and are never applied. Checks that work on the game's own files (shader cache, engine settings, dump and temp cleanup, mod dependencies, memory size) work as before. Under Wine, `report.txt` gains a `Runtime` line with the Wine version.

**Save cleaning.**

- **New checkbox: "Also remove glitched parties".** It sits on the save analysis screen (`Ctrl+Alt+D` in a campaign) above the buttons and is off by default: you tick it for the clean you are about to run. A glitched party is one with broken internal links that crashes the map AI: it points to another party, stands on the map without its own component, or has no commander, no clan leader and no faction ruler. Such a party can never be the player's: the player's own party and any party with a hero of the player's clan are never touched; garrisons and lord parties of a kingdom without a ruler are not removed either. A backup is saved before cleaning, as before. Every removed party is written to `crashdoctor.log` with the reason, and the total goes into the cleaning report.

**Fixes from a full review of the mod.**

- **Tune-Up no longer deletes shader files that ship with the game and with mods.** The "Graphics settings changed" (M2.2) and "Engine config" (M3.3) cards cleared not only the generated cache in ProgramData but also the `.sack` files in mod folders. Nothing restores those short of downloading the mod again. The "Shader cache" card (M2.1) lost that deletion on 2026-09-06, but the other two cards kept their own copy of the same code. All three now clear only the generated cache, and the build gate watches all three. The manual "if the game won't start" instructions (README, `docs/Recovery_If_Game_Wont_Start_*`) also told you to delete those files — fixed.
- **The main verdict no longer depends on how the game was launched.** When both a specific rule and the generic "a mod's code threw" matched a crash, a game running on .NET Core (`Launcher.Native.exe`) showed the generic card instead of the specific one — with advice that fixes nothing. Card order is now the same everywhere: the generic card always comes last among equals.
- **Crashes in other TOR culture checks, and in the NAudio sound library outside TOR, no longer end up with no diagnosis at all.** The exclusion in the generic rule was wider than the specific rule, so such a crash got no card.
- **The daily "rebel clan not registered" error shows first.** The generic "a mod's code threw" card always covered it before.
- **A .NET crash the game survived is no longer labelled "no logs, no need to send".** That record carries a full stack.
- **Unknown memory size no longer counts as low memory.** A `crash_tags.txt` without a memory line raised the "less than 8 GB RAM" warning.
- **The Mods tab notices an edit to `SubModule.xml` alone.** The old finding used to stay until a mod update or the Rescan button.
- **The API-version-mismatch card no longer names the game itself as the mod.**
- **The "Crash dumps" card (M1.4) goes away after cleaning.** It also counted the three newest folders the cleanup keeps on purpose, and came straight back.
- **The "Shader cache" card (M2.1) no longer comes back after cleaning** because of crashes written before it.
- **Moving TEMP (M2.7, M2.9) no longer offers to "close the game now":** it needs a Windows sign-out, as its own message says.
- **Tune-Up texts no longer promise the Recycle Bin where files are deleted permanently** (M1.5, M2.1, M2.2, M2.6, M3.3).
- **Tune-Up errors show in French,** and an exception in a card that opens a browser or a Windows window now gives an error message and a history row instead of only a log line. The "Memory" card (M1.2) no longer reports "page opened" when it could not open it.
- **Cards unavailable under Linux/Proton no longer show the "admin / reboot / rollback" badges.**
- **Thirteen guard messages are now translated into French** — in the toast and in the Prevented tab. The "empty formation" guard no longer claims a mod asked the question: who asked is not checked.
- **Save analysis screen:** the "Also remove glitched parties" checkbox no longer shows over the Prevented journal; after a clean or a mod wipe the window says plainly that the running game was changed too — don't keep playing or saving it. For Ironman: exit to the menu without saving and load your save.
- **The official `FastMode` module can no longer be wiped from a save,** like the other game modules.
- **A broken external compatibility-database file no longer switches off the built-in one.**
- **Eighteen guards no longer count other code's errors as prevented crashes.** Each counts only the exception type it was written for: `NullReferenceException` for sixteen, `ArgumentOutOfRangeException` for the battle-end guard, a missing library for the TOR sound guard. Any other exception is still absorbed with the same safe result, but only logged with its type — no toast, no journal row, no counter. Those come from another mod's code breaking the method, and belong in that mod's bug report.
- **Crashes prevented under War Sails code and under the mission-tick root are now counted.** A guard calls a crash prevented only when no mod above it could catch the error itself. The official War Sails DLC (NavalDLC) and the engine's interop layer (`ManagedCallbacks`) were read as mods, so the repair happened but no toast and no journal row followed. Everything TaleWorlds ships now counts as game code: assemblies from the game folder and modules the game itself marks as official. The next DLC is recognised the same way, with no list to edit.
- **In the exported `report.txt` and the crash bundle, the Windows user name and computer name become `<user>` and `<PC>`, and the profile folder becomes `%USERPROFILE%`.** Those files get posted in public chats. The binary dump is left as is.
- **The fallback save-cleaning path is gone.** It ran when Harmony is installed but cannot patch this game version, and it removed every empty party, including empty garrisons and parties holding only prisoners. In that situation the "Clean save" button now says plainly that cleaning is unavailable and that a Harmony build matching your game is needed, and touches nothing.
- **`crashdoctor.log` no longer goes silent for the rest of the session after one failed write,** and the Prevented journal is written to disk at the moment of a crash, not once a minute.

## 2026-09-15 — Nine new crash guards, our own 1.2 wage bug fixed, crash-dump verdicts, an enhanced stack of our own

Everything done since the 2026-08-29 release, shipped as one (version v2.1.0.0). Works on Bannerlord 1.2 / 1.3.15 / 1.4.x.

**Our own bug first.**

- **On Bannerlord 1.2.10 the mod itself broke the wage calculation, and reported the damage as 94,332 "prevented crashes".** To patch a method Harmony first prepares it, and this type carries a static initializer that reads the game's texts. We patched at the main menu, before those texts existed: the initializer threw, .NET cached the failure for good, and the wage model was dead until the game was restarted — every party's wage read zero while our own guard caught the fallout on every call and wrote each one down as a rescue. Stock 1.2.10 with only Harmony and this mod; vanilla alone was fine. No guard is now installed on a type with a static initializer until a game session exists, and that is not a rule but the single door every patch in the mod goes through; a dedicated test derives the hazardous types from the assemblies of every game branch and fails on any bypass. A failure .NET has cached is now reported **once** per session and in different words — not "prevented a crash", but what is broken and until when; the whole chain of inner exceptions goes to the log, without which the first such report could not be diagnosed at all.
- **The encounter-menu guard no longer loops.** One client log held 3,223 identical firings in 116 seconds, each counted as a prevented crash: the guard saw a broken encounter, backed out of the menu, the game re-entered it at once, the guard fired again. Repeats are now detected, the useless exit is not retried, and the player is told once, honestly: this encounter cannot be recovered, load an earlier save.
- **Two guards (battle AI flanking, party healing) claim a prevented crash only for their own exception.** A foreign type — a method broken by another mod's transpiler, a looping initialization failure — is still swallowed, because zero flanking weight or zero healing for one tick is safe and a dead tick is not, but it is logged with its type and **not** counted as a rescue.

**Nine new crash guards.** Each is on the Crash Fixes tab with its own switch and a plain-language explanation; each writes what it caught to `crashdoctor.log` and the Prevented tab.

- **A day-change crash from an item whose category belongs to a previous campaign.** Once a day the game sells goods out of every town's market: it builds a demand table with one row per registered category and looks each item's category up without checking the row exists. Every item the game itself loaded has a registered category, so the row can be missing for exactly one kind of item — one a mod kept from a **previous campaign in the same game session** and put back into a town, because loading a save rebuilds every category from scratch. The guard gives those items zero demand before the game reads the table — they are not traded that day, the rest of the market works as usual, nothing is written to the save. The town and the item are named in the log; that is the only lead to the mod responsible. The advice that closes the whole class: restart the game before loading a save.
- **A crash on the first reinforcement wave (a team with no deployment plan).** The game builds one plan per team at the start of a battle and never revisits that list, but looks the plans up live on every wave — so a team a mod adds after the start has no plan and the game dies on it every tick until you quit. The guard builds the missing plan the way the game itself would, and reinforcements keep coming. All 19 places where the game reads plans are covered through one point.
- **A battle crash while drawing the banner icon over a soldier.** The game probes its banner-material cache with one texture and stores under another, so a batch of troops sharing a banner — a siege deployment, say — can try to store the same one twice and kill the tick. The guard drops that one icon; everything else is as in the game.
- **A crash when a merchant sends out a caravan.** A regression in the game itself that arrived with the naval update (from 1.4.7; 1.2 has no such code): picking a caravan template, the game reads the merchant's culture, his settlement, the template it picked and the town it picked without checking any of the four. Any gap crashes the daily tick, and it comes back a minute after every load because the same merchant returns every day. The guard skips one caravan for one day; the game itself randomly skips the spawn on about a quarter of days, so a skipped day changes nothing else.
- **A map crash every tick from a party that cannot say whose it is.** The party AI scans every neighbour and reads its faction without checking the answer exists. The usual source is a settlement with no owner clan: on loading a save the game deliberately ignores the owner written in the settlement files, expecting it from the save, so a settlement added to the game **after** that save was made stays ownerless for ever — militia included. The guard lets that one party skip one AI tick and writes which party and which settlement it is to the log. It does **not** assign an owner: that would change who holds a town mid-campaign, with the wars that follow.
- **A map crash seconds after every load: an execution with no executioner on record (Bannerlord 1.5+).** The 1.5 blood-feud system reads the executioner's clan without checking one was recorded, and the "executed, executioner unknown" mark is left by a mod that executes heroes without naming who did it: while the hero's own party stands in a battle the game only sets the mark, and the daily tick does the killing — about five seconds after a load. The guard skips the blood-feud bookkeeping for that one death (there is nobody to attribute it to) and lets the death complete as usual; a healthy execution runs vanilla unchanged. On 1.2–1.4 the code does not exist and the guard honestly reads "not needed here".
- **A childbirth crash on a parent with no face data — the second reader of the same empty field.** The earlier guard handed a value to the first reader and left the object broken, so the crash moved two lines down; rolling the save back did not help because the pregnancy is in the save and comes to term the same day. The new guard **repairs**: it gives the newborn, the parent and their shared template a real face range borrowed from the other parent or the culture's troops, and when the parent has no culture either it fills the newborn's in, because the next step of name generation would die without it anyway. A healthy birth runs the game's code unchanged.
- **A crash at siege start from a roster that counts men it does not hold.** A leaderless party (garrison, militia) has a cached headcount that says there are men while the entry list is empty; the game trusts the count, asks the empty list for its first troop and throws. No path in the game itself leaves a roster like that — a mod editing rosters around the API does. The guard recomputes the count from the real entries, exactly as a save load does, and the game continues; nothing is written to the save, these are cached values.
- **A crash from a banner texture landing on armour that is already dead.** When troops are dressed, the game renders each banner-bearing armour piece's banner in the background and applies the finished texture later; nothing cancels a pending render when the battle ends, and the game's own check cannot tell a live mesh from one destroyed with its agent. If the texture lands after the battle has been torn down, the first native call on the dead mesh is a memory access violation nobody can catch, and the game closes; a third-party mod that patches the same code and touches the mesh one line earlier is where it surfaces, not the cause. The guard skips applying a texture when there is no battle any more, and when it lands **mid-battle** on armour a mod already replaced at spawn, it catches the resulting error and drops the texture. The access-violation form cannot be caught by anyone — the verdict says so and asks when exactly the game died. Once per session the owners of the patches on troop dressing go to the log — a lead, not a sentence.

**The crash report.**

- **An enhanced stack of our own.** For every frame `report.txt` now carries the offset inside the method, the nearest call at that offset and the owners of every Harmony patch on that method. That is what tells two identical throws in one method apart, and the client no longer has to install a third-party crash reporter and catch the crash a second time. Collected at crash time; a report regenerated in another session does not show the section — it cannot be made up.
- **A native crash is now read from the dump.** `dump.dmp` is parsed before the mod purges it, the faulting address is turned into "library + offset", and the verdict follows whose library it is: the graphics driver, an injected overlay (Steam / Discord / RTSS / Nahimic / capture software), the FMOD sound engine, or a mod's own native DLL — the one case where the mod is named from the faulting instruction itself, not from a stack candidate. This also uncovered why it never worked before: the mod deleted every `*.dmp` at game start and on each opening of the tab — before anything read them. That is why client crash folders never contained a dump.
- **A crash folder is matched to the mod's own record in any time zone.** The engine names the dump folder in UTC and the mod read that name as local time, so outside UTC+0 the record with the stack, written seconds before the dump, never fell inside the three-minute window and the folder went out with "Diagnoses: 0" while the record sat next to it.
- **The module list in a dump names folders, not ids.** A folder whose name differs from the mod id ("Realistic Combat Mod" → `RCM`, 13 of 104 on one client) became a second "module", and the compatibility database was asked about names that do not exist. The id is now read from the folder's `SubModule.xml`.
- **`report.txt` written at crash time lists the mod pairs their authors declared incompatible** (both enabled first). The section used to exist only in the exported bundle, and clients send `report.txt`.
- **The first-chance exception log is capped per signature, not globally.** One noisy signature ate the 200-line session budget in seconds, and the one exception that mattered — the last before the crash — went unrecorded; three reports in one day. Now five lines per (type + throw site), the throw site taken from the live stack, and a summary of what was suppressed printed before `FATAL`.
- **Troops whose data never loaded now name the mod.** The substitution tally goes into `report.txt`, and past a threshold the mod sweeps the module files and names the culprit itself instead of waiting for someone to open the Mods tab. New diagnoses for the daily-tick crash on such a party and for the native fault in the map camera (a broken map scene is almost always the map mod itself or terrain files built for another game build — nobody can catch that one).

**The Mods tab.**

- **The scan runs in the background, with progress and a cache.** Mod analysis used to run as one synchronous call on the tab click and froze the game for its whole duration (a player's complaint on the public 2.0.3.7). The heavy passes now run on a background thread with a stage and a per-module counter, a repeat scan over unchanged files costs 4 ms instead of ~400, and the mods' language files (94% of all XML) are no longer parsed at all. A cancelled scan is never cached: a partial answer would mean "no problems" about mods nobody looked at.
- **A mod's manifest is read the way the game reads it.** Three things, each of which had cost a working feature: `<DLLName>` is an attribute, and the mod read the node text and **returned nothing for any mod**, so the file-hash check against the compatibility database had never run once; a manifest in a local code page loads fine in the game while the mod threw and silently said "no dependencies"; and there is a third block of declared incompatibilities that the engine itself reads, which the mod only took from the database. Plus a new check: a manifest the engine throws on (no `<Name>`/`<Id>`/`<Version>`, a version not in the `v1.2.3` form, a dependency without its `Id`) is a mod that appears in no list at all, and no other check can see it by construction; this one starts from the folders.
- **A module listed twice in the load order is a red row before launch.** One repeated line in the launcher's list kills the game before the main menu on every launch (Bannerlord.Harmony checks its own place in the list in a way that does not tolerate a duplicate), and it is neither a broken mod nor a conflict. A crash rule plus a detector reading the raw list the engine folds away in its own APIs.
- **Load-order hints are facts only, no ranking.** Two cases: the mod's author recorded a wish and the order contradicts it, and a translation sits above the mod it translates (the mod's XML wins, the translation is silently dead). On a real 38-module list: 0 findings, against 30 of 38 from a rank-based sorter. Also a "this mod needs a disabled game module" check and a refreshed compatibility database.
- **The game is no longer accused of losing its own DLLs.** The scanner read every `<DLLName>` without seeing the sub-modules' platform tags and blamed the game itself for missing PlayStation and Game Pass libraries. The engine's own rule is now replicated. The mod card's items are translated into six languages, and the tab's strings are rebuilt on a language switch.

**Fixes, tune-up, interface.**

- **The shader-cache button no longer deletes shipped files.** Only the generated cache in ProgramData; a `.sack` inside the game or a mod cannot be recovered. And the shader-cache diagnosis advice, which told players to delete those files from every mod, is rewritten in six languages — it was the text that broke people.
- **A deferred fix has its own status.** A fix waiting for a game session showed as "Not needed here", its row went dead, and after "disable all / enable all" in the main menu the player saw one active fix and seventy "not needed" with no way to tick them back. The fixes themselves were not lost — the status lied. Now "Deferred until a game starts".
- **The "save was made with a different mod set" check installs at the main menu.** The dialog it silences is raised before the game is entered, and with BLSE bug #144 our version number, which grows with every build, turned that dialog into an infinite loading screen on Continue.
- **Crash Fixes tab: row separators gone, rows size to their content**, so every description renders at one font size; the tune-up buttons stay hidden until the scan ends.
- **Save Analysis and the tune-up details window scroll for real.** Gauntlet answers overflow of a bounded text box by shrinking the font, not by wrapping: the prevented-crash journal rendered at about five pixels, and a long module description ended at the bottom edge.
- **The Prevented journal folds to one row per (guard, mod)** with a count; storage stays complete. Journal rows follow the interface language (all six are stored). A quiet support line under the counter; the donate window has a Boosty button for the Russian interface. The What's-new window after an update appears as soon as the main menu is built, not after a second and a half of waiting.
- **Eight French strings were unreachable** (the key differed by an invisible line break), six — including the titles of the two newest guards — had no French at all; a test now keeps the table complete instead of an eye. The texts of every fix moved into one data file in six languages.

---

## 2026-08-29 — Mod compatibility database, a sixth language, a rebuilt report, a UI that stops freezing, and six new crash guards

Everything done since the 2026-08-19 release, shipped as one (version v2.0.3.7). Works on Bannerlord 1.2 / 1.3.15 / 1.4.x..

- **Save-load crashes now name the module the save is missing.** A save made with a mod that was later removed can fail to be read — and the crash surfaces nowhere near where it happened. The loader gives up, the campaign object is torn down, and the loading screen keeps ticking until the next frame reaches for a game that no longer exists. What you get is a NullReferenceException three frames deep in vanilla code with no mod in it anywhere; the original error, the one that would say what could not be read, is already gone. The old verdict for that stack was honest and useless: "a mod's code threw", on a stack that contains no mod. The mod now keeps what the game itself worked out when you picked the save — which modules the save lists that are not installed or not ticked right now — and turns it into a verdict that names them and explains why the save will not load without them. The list goes into `report.txt` as well. A mod is only named when the game actually reported it missing: with no data, or no differences, you get the second verdict instead — the mechanism and where to look, with no guessing. None of this needed a new hook into the game: it is data the game computes on its own, and the mod was already looking at it.
- **New guard: a day-change crash when a lord has nowhere to raise his party.** Once a day the game picks the place a lord will muster his party from. It looks for a settlement of his faction, then for the faction's ancestral home, and if both come up empty it takes the first settlement on the map of that lord's culture — without ever checking that one exists. Sometimes none of the three fits: his faction holds nothing that is free right now; it has no ancestral home, because that field is only filled when a faction comes from the game's own files, and a clan or kingdom a mod created during the campaign leaves it empty; and no settlement on the map carries his culture, either because the cultures of settlements were rewritten or because the lord has no culture at all. The daily tick then dies every time, and the campaign cannot get past that day. This is a hole in the game itself, not a mod bug: on Bannerlord 1.2 the same piece of code fell back to a random settlement, 1.3 dropped that fallback, and the newest beta still ships without it. The new **"Day-change crash guard (lord with nowhere to raise a party)"** fix on the Crash Fixes tab (on by default) musters the lord at the nearest sensible place — a settlement of his faction, failing that of his clan's culture, failing that any town — and the day completes. The starting-troops step is deliberately left alone, so mods that control a lord's troops keep working exactly as before. Nothing is written to the save. The lord, his clan and his culture go to the Prevented journal and to the log — which is what shows whose mod created a faction with no homeland. Such a report is now also diagnosed properly, with a ready explanation instead of a generic verdict.
- **New guard: a new campaign no longer dies because a faction mod points at a character that does not exist.** A faction file lists, by id, the characters the game builds its lords from. When no installed file defines one of those ids — a typo, a file missing from the mod, another mod replacing the character list — the game does not report it: it quietly creates an EMPTY character under that id and uses it anyway. Building the lord reads that character's appearance data on the very first line and crashes, so a new campaign cannot be created at all: the game never reaches the map, not on the first try and not on the tenth. The same file later breaks the daily spawn of minor-faction heroes too. The new «New-campaign crash guard (minor faction with a missing character)» on the Crash Fixes tab (on by default) skips only the broken entry: that faction gets one lord fewer, its other lords are created as usual, and the campaign starts. If a character is missing nothing but appearance data, the guard fills it in and the lord appears after all. The faction and the missing id go to the Prevented journal and to the log, which is what identifies the mod. The Mods tab now looks for such references **up front**, in the files, so a broken faction shows up before the campaign refuses to be created. That crash also gets a proper explanation now instead of the generic verdict.
- **New guard: a campaign no longer stops loading because a mod ships an equipment file written for an older game version.** The game merges the equipment files of every installed mod into one list and reads it in a single pass. An entry may carry flags, and the game turns a flag's name into a value with no check whatsoever. Bannerlord 1.4.5 renamed that set of flags and deleted thirteen of the sixteen, so any mod whose equipment file was written for 1.3 or older now carries names the game no longer knows — and setting the flag to «false» does not help, because the name is read before the value. The first such name ends the pass, and the game swallows the error without a word: everything below it in the list — including the game's own default sets — is never loaded, and the campaign then dies looking for one of them. One obsolete word in one mod's file stops the equipment of every other mod from loading, and no mod appears anywhere in the crash stack. The new «Campaign-load crash guard (equipment file written for an older game version)» on the Crash Fixes tab (on by default) drops only the flags the running game cannot use: the entry keeps its equipment and its remaining flags, the pass continues, and the campaign loads. The dropped flags go to the Prevented journal and the log. The Mods tab looks for such files **up front**, in the files themselves, and names the mod along with the flags and rosters — which the crash itself cannot do. That crash is now also diagnosed with a ready explanation instead of a generic verdict.
- **The leave-kingdom guard no longer reports a crash that was never going to happen.** It checked only that the kingdom being left was empty, and never checked what was actually happening. The game leaves that handler on its very first line unless the action is "leave" or "leave with rebellion" — and for a clan that was independent and is **joining** a kingdom, there is no previous kingdom by definition. So every AI clan joining a kingdom produced a "prevented a crash" message for a crash that could not occur: in that situation the game does nothing and dies nowhere. Nothing in the campaign was harmed by it, but the prevented-crash count was wrong and the message sent players hunting a mod bug that did not exist. The guard now tests exactly what the game tests and fires only on a real departure from a kingdom that is already gone — that crash is real and is still caught. Found by a tester whose save did not crash at all with Crash Doctor switched off.
- **A second guard stopped reporting a crash that was never going to happen.** When the game removes a troop that is no longer in the roster it was looked up in, it hands the core an index of −1, and vanilla really does trip over that: the very first line dereferences `data[-1]`. But a throw is not a crash — it only becomes one if nothing above it catches. The guard skipped that roster change and announced a prevented crash without ever recording **who called it**. The same tester's log shows another mod throwing this exact exception type a hundred times in a row while the game carries on. The guard now captures the calling frame: if the caller is base-game code, nothing above it catches and the campaign tick really would have died, so the claim stands; if the caller is a mod, or cannot be identified, the change is still skipped but no crash is claimed and the caller goes to the log. Skipping is harmless either way — what changed is that the mod stopped asserting what it could not prove. Found by a tester, not by the tests.
- **The mod now knows which build of another mod your game needs.** It ships a compatibility reference: which build of each mod was made for which Bannerlord branch, what to install instead of a mismatched one, and the page to get it from. No network — the data is read from inside the mod. The **Mods** tab marks mods whose own code was checked against your exact game build with a green "checked" tick, and mods that were not built for it in red, with the version you need and a button that opens the file's page in your browser. `[OK]` used to mean both "we checked and it's fine" and "we have never heard of this mod" — those are two different answers now. The check also covers **disabled** mods, because warning someone before they switch one on is the only way to catch this class of problem in time.
- **The crash card tells you what is wrong with your setup.** A button lists the enabled mods that are not built for your game version, with the versions you want. The wording is deliberately careful: this is not a claim that any of them caused the crash — naming a culprit needs the top stack frame — but it answers "is this setup even supposed to work".
- **Blaming the wrong mod got harder.** A per-file verdict counts only when the reference attributes that exact file to the mod whose folder it sits in, so a mod that bundled someone else's library can no longer hang its verdict on a neighbour. Multi-version libraries (Harmony, ButterLib, MCM, UIExtenderEx, BLSE) and the game's own modules are never judged. When the installed version already equals the recommended one, nothing is said about versions — no more "update to what you already have". Weak evidence never earns the word "broken", only "possibly".
- **`report.txt` rebuilt.** The setup verdict is in the first ten lines, ahead of anything long: how many enabled mods are not for this game build, which pairs of mods their own authors declared incompatible, and which mods physically cannot load. Added: the Crash Doctor version, the game version and branch, the managed exception with its type, message, throw site and stack, and the list of active guards — a guard that fires removes a frame from the stack, and without that list the trace reads wrong. The module list is no longer cut off at twelve; a modded setup runs dozens, and the one that mattered was usually past the cut.
- **An "our other mods" window** on the Settings tab, with buttons to each product's store page. When the game runs from Steam the Workshop button leads — one click to subscribe instead of unpacking an archive by hand; off Steam, Nexus leads. Nothing is installed from the window; everything opens in your own browser.
- **The System Tune-Up tab no longer freezes the interface.** Disk, registry and process checks moved to a background thread, and the screen shows which check is running and how long it has been going. One heavy check — walking a multi-gigabyte temp folder — used to freeze the window for seconds and made the mod look hung.
- **The Prevented tab appears only when the journal has something in it.** On a healthy setup no guard ever fires, and the tab was a button with nothing behind it.
- **`Esc` closes the window that is open, not the whole tool.** Backing out of any card used to throw you out of Crash Doctor entirely. On a destructive confirmation, `Esc` means cancel.
- **New diagnosis: a crash while counting troop wages, when a soldier has no culture.** Working out one soldier's pay, TOR reads that soldier's culture to decide whether the Bretonnian knight or Eonir elite bonus applies, and reads it without checking for an empty value — a soldier whose culture is missing crashes the game right on that line. Wages are asked for both by the hourly AI pass (how much an AI clan leader may spend on recruits) and by the daily clan-finance pass, so the crash comes back within minutes of every load. The guard against it already shipped — now the report is also diagnosed properly: the verdict names the actual cause (the soldier has no culture), separates it from the similar crash inside the vanilla wage calculation, and says plainly that re-saving will not remove that soldier — mod-made troops are allowed to have no culture, and the cleanup deliberately leaves them alone.
- **The mod now speaks French.** A sixth language on the same footing as the others: the interface, all 148 diagnosis rules with their explanations and fix steps, the 66 crash fixes, the 30 system tune-up modules, and the What's New window. Where a string has no translation you get English — never a blank.
- **New guard: a battle crash when something touches an object lying on the ground.** To play the sound such an object makes, the game reads its weapon data and takes the weapon class off it without checking the data is there. It may not be: the engine's own accessor plainly returns nothing for an item with no weapon usages at all, and every item that is not a weapon is in exactly that state. The first physical contact kills the battle. It shows up most in sieges, often in every single one, simply because that is where the most objects end up on the ground and get struck; vanilla items all carry weapon data, so the source is a mod-added droppable or scene object without it — armour, a banner, a decorative prop. The new **"Dropped-object crash guard (item with no weapon data)"** fix on the Crash Fixes tab (on by default) skips the sound for that one object and lets the collision proceed. Both sounds are covered, struck and rolling: the game picks the rolling one whenever a contact persists and never reaches the other, so fixing one would have moved the crash a line down. Nothing else is touched and nothing is written to your save — those routines only play sound. The item's id, name and type go to the log and to the Prevented tab, which is what names the mod. Worth knowing separately: this crash used to leave no trace at all, because it is thrown in a callback the engine calls straight from physics, bypassing the game tick — the capture never saw it and the crashes folder stayed empty. Such a report is now also diagnosed properly, and the verdict explains that silence.
- **The malformed-troop guard now names every broken troop in the report, not just the first one of the session.** It used to write a single line per run, about whichever troop it happened to see first — a log that could not answer the one question it exists for: which troops are broken, in which settlement, and which field they are missing. Every distinct troop type now goes to the log and to the Prevented journal, and therefore into `report.txt`: id, name, culture, tier, level, occupation, and which field came back empty — culture, upgrade list or battle equipment. The list is capped at two dozen distinct troops per field, and hitting the cap is logged too, so "twenty-four and more" never reads as "twenty-four in total". The culture shown is the real stored one, not the value the guard substituted.
- **New guard: a crash at the start of a battle caused by a troop with no face data.** Building the face of a soldier it is about to place on the field, the game reads that troop's face range — hair, beard and tattoo tags plus the minimum and maximum body shape — and dereferences it without a single check. A troop that has none kills the spawn and with it the whole battle; it shows up most clearly on a siege assault you lead in person and disappears if you send your troops instead, because delegating never creates the battle scene. The cause is never the XML: a troop read from the game's files always has a range, because if the file supplies none the loader creates it. So such a troop was built in code by a mod, bypassing the loader, and auditing face nodes in files is a dead end. The new **"Troop-spawn crash guard (troop with no face data)"** fix on the Crash Fixes tab (on by default) does not substitute a result — it **repairs the troop**: it hands over the ordinary face range of the troop's own culture and lets the game carry on, so the fix happens once per troop instead of once per spawn and also holds for everything else that reads the same data. If no donor exists, a default build is used and the battle still starts. Nothing reaches your save: troop definitions are not stored there. The troop's id and culture go to the log and to the Prevented tab — that is what identifies the mod, which the stack trace alone cannot. Such a report is now also diagnosed properly, with a ready explanation instead of a generic verdict.
- **New diagnosis: a battle crash coming out of the engine's native code.** "Attempted to read or write protected memory" during a battle is not a mod's code failing — it is a fault in the engine's native side, which the .NET stack cannot see into: the trace holds the battle-tick chain and not one frame of any mod. Such a report used to get the generic "a mod's code threw" verdict, which sent players hunting a bug inside a stack that has no mod in it. The verdict now explains why this stack cannot name a culprit and hands over what does work: the game's own crash dump, whose native stack does name the faulting module; halving the mod list instead of removing mods one at a time; closing the programs that inject themselves into the game (RivaTuner, the Discord and GeForce Experience overlays, OBS) — the System tune-up tab shows which are running; and verifying game files along with resetting any overclock. The old 1.2.10/1.2.11 engine-regression advice no longer lands on this stack either.
- **The factionless-battle guard now repairs a reloaded save too.** A party destroyed in the middle of a battle stays in that battle: the game never detaches it, and every map tick ends in a crash. The guard for that already existed, but it did nothing once the broken battle had been saved and loaded again. On load, the game rebuilds the "party ↔ its component" link only for parties that are still in its own list — and a destroyed one has been struck off it. The link stays empty, and reading the party throws before the guard can make sense of anything: it saw an exception where it expected an answer, treated that as a bug of its own, and handed the tick back to the game — watching the crash happen. The missing link is now restored — exactly the value the game itself would have written — and only then is the battle ended. That order matters: the same piece of game code is read during the teardown as well, and had it thrown halfway through, the remaining parties would have been locked forever in a battle that no longer exists. If the party is still unreadable after the repair, the battle is frozen rather than torn down halfway, and the mod says plainly that a save made before it started is needed.
- **New guard: destroyed parties that a save brings back onto the map.** When the game destroys a party it takes it off the map's position grid — the grid everything "nearby" is looked up through. But the load callback that puts parties back onto that grid runs for every party the save can reach, checking neither whether it is alive nor whether it is still listed at all. Meanwhile the "party ↔ its component" link is rebuilt only for the parties the game still considers to exist. The result is a leftover party that no list knows about yet every position lookup can find — and the first piece of code that looks at that spot kills the campaign. The party AI reads the faction of whatever it finds nearby without checking that it is alive (its own neighbouring loop does check). The new fix "Save repair (destroyed parties back on the map)" takes such leftovers off the grid at load, exactly as the game itself does when it destroys a party, and restores the lost link. Live parties are untouched: a leftover is identified by being absent from the game's own party list, not by an "inactive" flag — the player's own party is inactive while the player is a prisoner. Bandit and looter parties are the ones that crash this way; for the others that question is answered from their own field and never reaches the missing link. Such a crash is now also diagnosed properly: instead of a generic "a mod's code threw" you get the mechanism and one clear next step.
- **Discord alongside Telegram** everywhere the mod asks you to send a crash: `discord.gg/ZDJZFxQeMV`.

---

## 2026-08-19 — Five new crash guards, a shader-cache diagnosis, and sharper verdicts

Everything done since the 2026-08-11 publication, in one release (version v1.9.1.4). Works on Bannerlord 1.2 / 1.3.15 / 1.4.x.

- **New guard: a battle-end crash when the party being removed has no clan.** The last thing the game does with a lord's or bandit's party on its way out of the world is take it off its clan's roll of war parties. It calls that on the clan without ever checking there is one: the clan is read live off the party, so a party that has already lost it brings down the whole campaign tick right there. The game does not produce a party in that state on its own — it cannot even be created without a clan. It gets there when a mod destroys or disbands a party that was **already** removed: the first removal clears the clan and empties the roster, and the game's only objection to the repeat is a debug assert it does not act on, so the party is removed a second time. The other route is a mod clearing the party's clan by hand; the engine does not notify the clan on such an assignment, so the clan is left holding a stale reference. The setting is almost always the same: a mod's own battle-end handler, because the game dispatches that event before it destroys the wiped-out parties itself — so a mod disbanding a defeated party there is racing the engine's cleanup. The new "Party-removal crash guard (party with no clan)" fix on the Crash Fixes tab (on by default) skips the impossible call and takes the party off any clan roll that still lists it — otherwise a destroyed party would keep counting towards its clan's strength and its kingdom's army bookkeeping. Healthy parties never enter that branch. Nothing is written to the save: both lists live in memory only and are rebuilt on load. The party itself goes into the Prevented journal. Such a report is now also diagnosed properly, with a ready explanation instead of the generic verdict.
- **New guard: a deployment-screen crash caused by a banner with no effect.** At the very moment the game asks which formation you will lead, it builds the commander's tooltip and reads the effect of that formation's banner — without ever checking the effect is there. And it may not be: the banner item's data names an effect that no installed module defines — a typo in the id, an effect from a module that was removed, or an item file made for a different game version. The game looks that effect up and simply returns nothing for an id it doesn't know, and nothing checks the result. The banner is otherwise completely normal — it sits in the inventory and troops carry it — so this crash is its only symptom, and it repeats in every battle where the banner is carried: the fight never starts. The new "Deployment-screen crash guard (banner with broken data)" fix on the Crash Fixes tab (on by default) shows the commander's tooltip without the banner section — the deployment screen opens and the battle proceeds. The banner's own id goes into the Prevented journal and the log, so you can see which mod it came from and take it up with that mod's author rather than whichever mod happened to be in the stack. Nothing is written to the save.
- **New guard: a crash when a battle ends while one of its sides has lost its leading party.** The party that led that side was destroyed or removed while the battle was still running — usually by an army, reinforcement or diplomacy mod. Closing a battle reads that leading party in half a dozen places in a row and never checks whether it is still there: the AI's reaction to the outcome, siege completion, hero deaths. The engine knows about the state — it null-checks the very same field in the battle tick and when printing a battle's name — it simply does not check it on the way out. That is why such a save dies over and over: two independent routes reach the crash, and the first needs no mods at all (the battle tick sees the missing leader, declares the battle over, and dies closing it), while the second fires whenever something moves the last party off a side. The new "Battle-end crash guard (side with no leading party)" fix on the Crash Fixes tab (on by default) applies the game's own rule: the first party still standing on that side takes over as leader — exactly what the engine does when a leader leaves a battle normally. That one repair covers every one of those places at once instead of a single line. If the side has no parties left at all, only the AI's reaction to the battle is skipped and the battle still closes correctly. Healthy battles enter neither branch. The party that took over is recorded in the Prevented journal, and the log shows which side had lost its leader.
- **New guard: a world-map crash every few seconds caused by a garrison that lost its settlement.** Four times a game day the game works out how fast every party heals. In that calculation every settlement access is null-checked — except the two in the garrison branch, where the settlement is read straight off the party. A garrison with no settlement kills the whole campaign tick right there, and since the tick repeats, the save crashed again within seconds of every load. A garrison ends up settlement-less in two ways: it was orphaned (its town or castle was lost during the campaign, or a module-set change dropped it), or it is temporarily out on a sally-out from a besieged settlement. The game itself only removes orphaned garrisons while loading saves made before version 1.3.15, so in a current save such a party stays forever. The new "Crash guard: party healing (garrison with no settlement)" fix on the Crash Fixes tab (on by default) makes that one party skip healing for that one tick: the tick completes, every other party heals as usual, and nothing is written to the save. An orphaned garrison is then removed on session launch — after a re-save the campaign is clean for good. The party is recorded in the Prevented journal, and the log says whether it was orphaned or merely out on a sally. Such a report is now recognised properly too, with a ready explanation instead of a generic verdict.
- **Orphan-garrison cleanup no longer touches a garrison that is out on a sally-out.** A garrison is legitimately "settlement-less" while it is outside its walls — on a sally-out or in a battle. The session-launch cleanup did not make that distinction and could destroy a real garrison in the middle of a siege. It now removes only a settlement-less garrison that is idle, i.e. in no battle and no siege; the rest are merely noted in the log.
- **New guard: the save dies about a second after every load because of a battle whose leading party has no faction.** Every tick the game asks an ongoing battle whether its two sides are at war. It checks that each side still has a leading party, but not that the party still belongs to any faction — and then calls straight into that missing faction. A party ends up factionless when it is destroyed while still standing in that battle: the engine clears its clan and its leader but leaves the battle pointing at it. That battle is stored in the save, so the game crashes again about a second after every load, and there is no way to reach it from inside the game — it belongs to AI parties. The new "Battle crash guard (factionless leading party)" fix on the Crash Fixes tab (on by default) ends that battle instead of crashing: both sides walk away and the save is usable again. Normal battles are untouched. Both parties involved are recorded in the Prevented journal.
- **The save-LOAD crash guard for clan strength now works on Bannerlord 1.2 as well.** That part of the engine is named differently on 1.2, so the guard silently never installed there even though the crash is identical: the game walks the clan's parties, hits a troop with broken data and aborts the whole save load. On 1.2 the save now opens exactly as it does on 1.3 and 1.4.
- **Two false "crash prevented" messages removed.** One guard could raise a toast on Bannerlord 1.2 for a crash that cannot happen on that version at all, and another declared a factionless-ship-data problem even where the game would have coped perfectly well. Both ended the same way: the player went off to uninstall a mod that had done nothing wrong. Both now fire only on the real cause.
- **The Prevented counter is no longer inflated by a single stuck battle.** In the rare case where a battle cannot be ended immediately (a player encounter is in progress), the guard fired again on every frame and one single event could run the "crashes prevented" counter into the thousands. Such a battle is now counted once.
- **New diagnosis: shaders compile but are never saved.** The engine says it in as many words in its own log — "Could not write shader cache file" — and then carries on, so from the outside it looks like "the shader build finished and the next launch starts over": long freezes, hundreds of missing-shader lines, and a launcher that keeps offering to build shaders. The cause is neither a corrupt cache nor the driver: the folder `C:\ProgramData\Mount and Blade II Bannerlord\Shaders\CoreShaders\D3D11` is missing or not writable. The diagnosis says exactly what to check.
- **One crash, one verdict.** A campaign-map crash from a broken battle could produce two cards with contradictory advice — "keep the fix on, the save is repaired" next to "this save cannot be repaired, load an older one". That stack is now claimed by the one rule that matches what actually happened.
- **Traditional Chinese (繁體中文) in the administrator-rights texts.** The hint on the Tune-Up tab and the apply/rollback refusals for the pagefile, the TDR delay and Game DVR were shown in Simplified Chinese instead of Traditional.
- **The Saves tab no longer comes up empty because of one unreadable subfolder.** If "Game Saves" contained a folder Windows would not let the mod read, the whole walk aborted and the list of saves was empty with no explanation. Such a folder is now simply skipped.
- **Minor.** In the Russian texts the party screen is now called «Отряд», the word the game itself uses, instead of «Партия».

---

## 2026-08-11 — A journal of prevented crashes, a "does this mod work at all" check, eight new guards, and a reworked donation window

Everything done since the 2026-07-28 publish, in one release (version v1.9.0.2). Works on Bannerlord 1.2 / 1.3.15 / 1.4.x.

- **New guard: crash on the day change when a child is born.** To pick the newborn's build the game takes the body-shape range off the template and reads it on the very first line, with no check at all — and that template is the father's or mother's own character. A character only gets that range when it is read from files; a character a mod creates directly in code has none. One such parent is enough for every delivery they are part of to bring down the whole daily hero tick, and pregnancies keep coming due — so the save crashes again and again around the same in-game days. The new "Childbirth crash guard (character with no body-shape data)" fix on the Crash Fixes tab (on by default) substitutes the engine's own default build — the exact midpoint of the range the game would have drawn from. Only weight and build are ever read from that value, so the difference is impossible to notice. The Prevented journal records the character that has no data, which is what points at the mod responsible.

- **New guard: a daily error about a rebel clan the game never registered.** The game keeps its own rebel clans in a separate list and puts a clan there only when it starts the rebellion itself. But two places in the daily tick reach into that list for any clan merely flagged as a rebel — with no check at all. The flag is stored on the clan while the list belongs to the game mechanic, and the two are saved separately. So a clan created and flagged by another mod (or left behind after that mod was removed — the reported case is Warlord's claimant clans) is flagged but missing from the list, and the read fails **every day, once per such clan**, and never repairs itself. With BLSE installed it is not even a crash but a "continue?" prompt every in-game day. The new "Daily rebellion-tick guard (rebel clan the game never registered)" fix on the Crash Fixes tab (on by default) skips such a clan in the rebellion tick, and the daily prompts stop. The clan itself stays in the save and keeps working; nothing is written to the save. The Prevented journal records its name, so you can see which mod left it. We deliberately did not register such a clan with the game: it would then be renamed after 30 days and start losing its heroes after 90 — disposing of another mod's clan is not our call.

- **Guard against a crash right after a battle, while prisoners are shared out.** The game removes a prisoner from a roster like this: it looks the troop up in that roster and passes the position it found onwards. If the troop is no longer there the lookup returns −1, and the very next line reads position −1 with no check at all — an instant crash exactly as the battle is being settled. The miss happens because the prisoner loop walks the live list while the removal deletes by the position of the first match rather than the loop's own position: if the same troop type appears twice in the roster, the list shifts underneath the loop. Duplicate roster entries are routine in builds with troop-editing mods. The existing "Troop-roster crash guard" now covers this case too: that one roster change is skipped, the battle finishes and the campaign continues. Nothing is written to the save. The card on the Crash Fixes tab has been renamed — it now covers two different crashes at the same point.

- **A crash report no longer calls the game's own code a third-party mod.** When a game method is patched through Harmony it appears differently in the stack and its owner cannot be determined from the type. Such a frame used to be recorded as "third-party mod", and if it happened to be the topmost one, the report named it as the culprit. It got as far as telling a player "some third-party mod is at fault" about vanilla code that Crash Doctor patches itself. The owner is now worked out from the method name instead, and the internal suffix Harmony appends is dropped for display. The rule is unchanged: when the owner cannot be established the report names nobody — that is more honest than naming one at random.

- **New guard: crash on the day change when a town raises a rebellion.** Building the rebel clan, the game reads the settlement's culture on the very first line and takes the rebel-hero templates out of it — without a single check. If the town's culture did not resolve, or carries no such templates at all, the whole daily settlement tick goes down. That happens with incomplete culture mods, and especially with ones built for a different era of the game. Rebellion is rolled for every eligible town every day, so the save then crashed on every attempt to pass that day. The new "Town rebellion crash guard (culture without rebel-hero templates)" fix on the Crash Fixes tab (on by default) cancels the rebellion for that one town: it keeps its owner, garrison and militia, and the game rolls for a rebellion there again the next day. Nothing at all is written to the save. The Prevented journal records the town and its culture id — that id is the mod whose data is incomplete. Such a report is now diagnosed properly too, with a ready explanation instead of a generic verdict.

- **The "What's new" window no longer appears over the first-launch brightness setup.** The check for "is something covering the menu screen right now" was written, declared working, and never ran once. It read a UI layer's draw order from a property called `LocalOrder`, which the game does not have: in the shipped assemblies that is only a constructor argument, never exposed, and the layer's base class names the field differently. The check hit that every time, answered "nothing is on top", and let the window through onto the calibration screen. Layers are now identified by name and by their real draw order, and any failure to read them is treated as "something is on top, wait" rather than "the way is clear". Separately: the first-launch setup is now waited out for as long as it takes — the one-minute safety timer used to release the window over the brightness slider anyway if you lingered on the setup.

- **The "What's new" window no longer beats the menu to the screen.** Every startup-notice delay was counted in frames rather than seconds: "a second and a half of quiet" actually meant 90 rendered frames. The Bannerlord main menu has no frame cap — the scene is simple and the graphics card renders hundreds of frames a second — so on a fast machine that "second and a half" became a sixth of one, and the window appeared over a menu that had not finished fading in. It is all measured against real time now and behaves the same at 30 frames per second and at 600. A dropped frame is handled separately: if the game stalls for a moment (a load, an alt-tab), that one long frame does not count as all of the elapsed time — otherwise a single hitch would satisfy "the menu has been sitting quietly" on its own.

- **Mod settings and markers are no longer lost when Documents lives in OneDrive.** Windows redirects the Documents folder into OneDrive by default, where it works through the "files on demand" mechanism. The game starts before OneDrive has attached, and at that moment the folder's contents are simply invisible to the mod: settings read as absent, and the "never show news again" tick and the "this version has been shown" marker were not saved — every launch looked like a first launch and the news window came back again and again. When Documents is redirected into OneDrive, mod state now lives in the local application folder, which is never synced and is always readable at startup. Everything already there — settings, the undo history together with its rollback files, the Prevented journal — is moved across once, automatically, and the old folder is left untouched. If your Documents folder is on your own drive, nothing changes and no migration happens.

- **Donations reworked: one page, five languages, two forms.** Card payment used to be a single link shown only to players whose game was in Russian. It is now one payment page in two forms: a **normal web page** (works without Telegram, pay by card) and **the same page inside Telegram**. The page is picked for your game's language — Russian, English, Turkish, Simplified and Traditional Chinese — and any other language opens the international one. The address is shown in the window in full, so you can see where you are going before you go there, and one button copies it — the button reads "Copied" for a couple of seconds so the click doesn't look like it did nothing. The page opens **in your own browser only**, never in an embedded one: without an address bar you cannot check where you are paying, and card confirmation and Telegram sign-in hop to other sites that break inside a foreign embedded browser. Donating still unlocks nothing and never nags: one button in the corner of the mod window, with no pop-up reminders, timers or animation.

- **The Tune-Up tab now speaks Traditional Chinese.** The card text has been translated for a long time, but the lines that appear as you go — what was found, what was done, what went wrong — knew only four languages, so a 繁體中文 player read them in Simplified. Silently: the substitution just happened, with nothing in the log and nothing on screen. All of them are translated now — 30 modules, including the step-by-step instructions after a fix is applied (reboot, build the shader cache, sign out of Windows) and the rollback messages. The wording uses Taiwanese terms rather than a character-by-character transcode: 檔案, 資料夾, 記憶體, 磁碟, 顯示卡, 快取, 分頁檔, 登錄, 資源回收筒, 工作管理員, 套用.

- **The Prevented journal got more detailed in seven more guards.** Guards that catch a crash deep inside the engine (siege deployment, selling prisoners, the retreat cheer, entering the encounter menu, using an item, Naval DLC ships, TOR mount effects) used to write a journal row with no game data — they simply had nothing to pass. They now recognise the party, hero, troop, settlement or item among the call's own data, by the type of the object rather than by a parameter name. That distinction matters: parameter names change between game builds, and a guard bound to a name would silently fail to install on another version.

- **New guard: crash while a battle hands out loot.** When a battle is resolved on the map, the game works out which of the winners gets which items. Walking the winning parties, it explicitly allows a party that has no mobile party of its own — that is a settlement's own party, which is what fights when a village repels a raid or a town repels an assault. Two lines later it reads that missing party anyway, with no check, for both the winner and the defeated side. The crash lands in the middle of settling the battle and kills the whole flow of time; and because the unfinished battle is already stored in the save, the game loads fine and then crashes a moment after you start moving. The new "Battle loot crash guard (settlement among the winners)" fix on the Crash Fixes tab (on by default) shares the loot out by each winner's contribution to the battle instead: the battle finishes and the campaign keeps running. The only thing lost is the Roguery loot bonus, and only for that one battle. Applies to Bannerlord 1.4 and newer, where this loot code was introduced. It does not depend on any specific mod: the mod whose loot model shows up in the crash report only forwards the call to the game's own code and is not at fault. Such a report is now diagnosed properly too — with a ready explanation instead of a generic verdict.

- **New "Prevented" tab — a journal of the crashes that were stopped.** Until now the only sign that Crash Doctor had swallowed a crash was a toast that vanished after a few seconds. All of it is now recorded: how many crashes have been prevented in total, what exactly was prevented, which mod was named, and **on which game data** — for example "troop=ee1259_norse_levy (Norse Levy) culture=null" or "party=lord_1_1 (Derthert's warband)". One row per distinct problem, with a repeat counter, the real-world and in-game date, and the technical details (exception type and the method it came from). The journal is cumulative: it survives restarts and lives in `Documents\Mount and Blade II Bannerlord\CrashDoctor\state\` rather than in the mod folder, so mod updates don't wipe it. "Copy report" puts the whole journal on the clipboard, ready to hand to the author of the offending mod; "Clear journal" wipes it (with a confirmation). Two ways in: the "Prevented" tab in the mod's main window, and — without leaving your campaign — **Ctrl+Alt+D** in-game.

- **The "crash prevented" messages now show what the game actually tripped over.** All 50 crash guards pass the specific game object into the toast and the journal: the troop and its culture, the party, hero, clan, settlement, army, battle, formation, sound, or save-metadata key. The object id alone shows which mod the data came from (`ee1259_…`, `tor_…`), which is usually enough to identify the culprit without opening `crashdoctor.log`. The toast stays a single line: long data is truncated there and kept in full in the journal. The Ctrl+Alt+D hint is shown only for the first three toasts of a session, so it doesn't get in the way.

- **The "crash prevented" message now names the mod.** When Crash Doctor swallows a crash, the in-game toast adds "Possibly caused by mod: <name and version>" — in the same language as the rest of the text (EN / RU / 简体中文 / 繁體中文 / Türkçe), falling back to English where there is no translation. Previously you had to open `crashdoctor.log` to find out whose code threw. The name comes from the stack frame where the crash actually happened and from that mod's `SubModule.xml`, so it is the name your launcher shows. "Possibly" is deliberate: a mod can also throw on broken data another mod left behind. When the crash happened in the game's own code, the line is omitted entirely — a mod further down the call path is not named, because it may have simply forwarded the call and be blameless. Applies to the 26 crash fixes that catch an exception; guards that prevent a crash before it happens have no exception to attribute and show no such line.

- **"Don't show news again" option.** The "What's new" window now has a checkbox: tick it and close the window, and the news window will never pop up again — not on this version or future ones. Without the tick, everything works as before: the news shows once per new version.

- **Correct diagnosis for the game's native finalizer crash (AccessViolation).** An `AccessViolationException` in `TaleWorlds.DotNet.NativeObject.Finalize()` — the garbage collector touching a native engine object the engine had already destroyed. The stack is a single frame, so such a report never reached the dedicated rule and fell through to the generic "a mod's code threw" verdict, which is wrong: no mod code is involved. It is now recognised properly, with an explanation of why no patch can catch it (a corrupted-state exception on the finalizer thread) and a dedicated branch about The Old Realms' "Build Shader Cache" menu option: it is not a quiet background pre-load but a custom battle that loads every unique troop and NPC of the mod at once (up to 1999 characters) — hence the peak in native allocations. The advice matches: the shader cache is incremental, so the run can be repeated and picks up where it stopped; before re-running, close background apps, don't Alt+Tab, and check the page file and free space for `%TEMP%`.

- **Crash when an AI clan leaves a kingdom that no longer exists.** A crash (`NullReferenceException` in `CharacterRelationCampaignBehavior.OnClanChangedKingdom` ← `ChangeKingdomAction.ApplyInternal` ← `LeaveKingdomAsClanBarterable.Apply` ← `DiplomaticBartersBehavior.DailyTickClan`) on the campaign daily tick, while an AI clan is leaving a kingdom. The game applies a relation penalty towards every clan of the kingdom being left, and reads that kingdom's clan list with no null-check. There may be no kingdom at all: the leave decision is checked for one clan but applied to the clan its leader belongs to — and a mod that moves heroes between clans makes those two different, the second one having no kingdom. The base game itself allows for this case (a few lines earlier in the same action it writes `oldKingdom ?? clan`) — only the relation step forgot the check, so the whole daily tick dies. The new "Leave-kingdom crash guard (the old kingdom is gone)" fix on the Crash Fixes tab (on by default) skips the relation penalty in that case — there is no kingdom to lose relation with — and the game continues; in a healthy game the penalty is applied exactly as before. Does not change your save. Does not depend on any specific mod.

- **New guard: crash on the day change while adding up party wages.** Once per in-game day the game works out what every kingdom and clan owes its parties and garrisons. On that pass it walks each party's roster troop by troop and reads four things without checking them: a troop's culture, the troop itself, the owner of the settlement a garrison sits in (that owner is the owning clan's leader, which a clan that lost its leader but kept its fiefs no longer has), and the clan of a party's leader. One empty value is enough to crash the game, and the save gets stuck on that day: every attempt to pass it crashes again. This guard previously covered only TOR's version of that model, so setups without TOR got nothing — it now sits on the game's own model and works on any setup. The wage for that one problem party counts as zero for that day (with no unpaid-wage morale penalty either), everything else is unchanged, and the game continues. The log records exactly what it tripped over — the specific troop, party or settlement.

- **The "What's new" window no longer pops up over the first-launch graphics setup.** On a very first launch the game runs its brightness and exposure calibration — and it does so not as a separate screen but as a layer drawn over the main menu, which from the outside is indistinguishable from "the player is sitting idle in the menu". The mod's news window could therefore appear before the player had even seen the menu, right on top of the brightness slider. Any such layer now counts as the menu being busy: the news and the other startup notices wait for the setup to finish and appear once the menu is settled.

- **New guard: crash on the day change while creating a smithing order.** Once per in-game day towns refresh their smithing orders and pick a random resident to place one in their name. The game checks whether that resident is actually in a town, writes a note to the debug log saying they are not — and then reads that town anyway on the very next line. One hero the town still lists as present while the hero is nowhere (routine if some mod moves heroes between towns and parties) is enough to crash the game on the day change. Such an order is now simply skipped, the freed slot is filled the next day, and the log and the Prevented tab record the exact hero and town — enough to see whose mod it is.

- **New guard: crash when a battle ends with a hero killed in it.** As a battle finishes, the game walks a party's roster looking for heroes marked as killed and removes each one it finds — while walking and shortening the same list. The number of entries is taken once, before the walk starts, and every removed hero disappears from that list, so a later read runs off the end. One killed hero is enough as long as they were not the last in the roster. In an ordinary game this is rare, because lords usually fall unconscious rather than die — but on setups where heroes truly die in battle the crash becomes a regular event. Crash Doctor now catches the failed pass and re-runs the game's own routine: on the retry it completes, so the battle result — losses, destruction of a wiped-out party, prisoners — is applied in full.

- **The crash report now ships with the mod's log.** The crash folder holds a new `crashdoctor_at_crash.log` next to `report.txt` — a slice of `crashdoctor.log` as of the moment of the crash. One stack often covers several different causes, and it is the log that tells them apart: the stack names only the method, while the log names the specific troop, party or settlement the game broke on. Both files now sit together and get sent in one go, without a second round-trip.

- **Repair for a broken Windows TEMP path.** If your Windows `TMP`/`TEMP` variables point at a drive that no longer exists (a common case: a temporary volume created as `A:` and later renamed to `D:`, while `TMP`/`TEMP` kept the old letter), nothing can be written to `%TEMP%` — shader builds finish "with errors", and installers and other apps fail. The System tune-up tab now has a card that detects this and, in one click, repoints `TMP`/`TEMP` back to the Windows default `%USERPROFILE%\AppData\Local\Temp` (you then sign out of Windows and back in for it to take effect). It changes only your own user, needs no admin rights, and is reversible. As a bonus, the `%TEMP%` relocation card no longer shows a false "check failed" error when the TEMP drive is gone, and Crash Doctor now recognises the "drive not found" crash signature and gives a clear tip.

- **A "is this mod working at all" check, done on files rather than on a crash.** A mod can be installed, ticked in the launcher and still do nothing: the game couldn't find its DLL and skipped the whole module, or it is missing a library (ButterLib, MCM, UIExtenderEx, Harmony, BLSE) that isn't installed — or is installed but left un-ticked. From the outside that looks like "the mod does nothing", or like a crash an hour into a session for no visible reason. Crash Doctor now checks every enabled mod against the files: every DLL its `SubModule.xml` declares must exist, and every library those DLLs reference must be installed and switched on. The Mods tab marks such mods and says exactly what is missing: "ROT-Core.dll needs 'Bannerlord.ButterLib' — not installed (comes with ButterLib)". A library that is installed but merely un-ticked is called out as such, because that is a one-checkbox fix. Only file metadata is read: no mod code runs and no file is locked. The result is written to `crashdoctor.log` on every launch and into the `report.txt` of any crash as a separate block. Libraries belonging to ordinary gameplay mods are flagged more softly — .NET loads them only when that code path runs, so an optional integration works fine without them.

- **A diagnosis for "a mod could not load a library it needs".** When a report contains a "Could not load file or assembly" exception, Crash Doctor now explains that this is a setup problem rather than a mod bug or a hardware fault, and that the assembly name in the message IS the answer (`Bannerlord.ButterLib` → install ButterLib, `MCMv5` → MCM, and so on), plus a reminder to check the module is not merely installed but also ticked in the launcher. It also states what NOT to do: reinstall the game or rebuild shaders.

- **New guard: day-change crash while the game auto-upgrades an AI party's troops (divide by zero).** Once a game day the base game upgrades AI parties' veteran troops on its own. Before it does, it works out how many soldiers fit the party's wage budget and divides by the wage difference between the upgraded troop and the current one — without checking that difference isn't zero. And it is zero whenever the higher-tier troop is paid the same: mercenaries are paid exactly like the next regular tier, and every tier above the sixth (added by troop mods) is paid a flat rate. It only fires for parties that have already overrun their payment limit, which is why the crash looks random and hits one save but not another. This is a bug in the game itself, not in a mod and not in your save. The new "Troop auto-upgrade crash guard (wage budget divide-by-zero)" fix on the Crash Fixes tab (on by default) makes that one AI party skip its auto-upgrade for the day, and the game continues. Your own party never goes through this code, and your save is not modified. Only the division by zero is caught — any other failure in that spot stays visible. The crash is now also recognised in report analysis: Crash Doctor explains the cause and states outright that you don't need to remove mods or rebuild shaders.

---

## 2026-07-28 — New crash guards, resilient cleanup, and diagnoses for new crashes

Everything done since the 2026-07-25 release, in one release (version v1.8.4.4). Works on Bannerlord 1.2 / 1.3.15 / 1.4.x.

- **Recognition of a naval-battle crash caused by the 'Warlord' mod.** Crash Doctor now recognises a crash (`ArgumentNullException` in the name-marker HUD, `MissionNameMarkerVM.Tick`) that happens in a **naval battle on leaving the wheel (F) or switching captain (F5)**. The culprit is the **Warlord mod's (v1.1.6.1)** patch on battle name-markers, which inserts a broken marker; the base game and the Naval DLC are not at fault. The verdict names the mod and advises updating or removing it. Deliberately no guard — it is the mod's own bug, not vanilla.

- **Recognition of a crash when loading a save from inside an active campaign (map-screen teardown).** Crash Doctor now recognises the `AccessViolation` crash in `MapScreen.OnFinalize` that happens when a save is loaded **over a running campaign** and the game tears down the live map screen (party visuals, map scene, banner caches). This is native memory corruption that cannot be caught (swallowing it risks corrupting your save), so instead of "unknown signature" you get a clear verdict: load saves from the main menu rather than in-game, and if it repeats, look for the culprit among banner/map-visual mods. It is not the loading itself, and restarting does not help.

- **Crash while a dying clan is being destroyed (a party with no internal link).** A crash (`NullReferenceException` in `PartyComponent.ChangePartyLeader` ← `KillCharacterAction.MakeDead` ← `DestroyClanAction.ApplyInternal` ← `FactionDiscontinuationCampaignBehavior.DailyTickClan`) on the daily map tick, when the game liquidates a dying clan and tries to hand the dead leader's party to a new leader. The game reads the party's internal back-reference to itself (`MobileParty`) with no null-check — and on a party that ended up detached during the clan's liquidation that reference is empty, so the whole campaign tick crashes the instant the clan is removed. That state is left by total conversions (a confirmed case being Europe 1100). A new fix, "Clan-destruction crash guard (party with no leader link)" on the Crash Fixes tab (on by default), skips the leader change on such a party — the clan is removed and the game continues. Does not change your save. Does not depend on any specific mod.

- **Recognition of a native port crash (Naval DLC).** Crash Doctor now recognises a native (access-violation) crash when entering the port menu while the Naval DLC builds ship visuals, giving a clear verdict instead of "unknown signature". This is an engine-level crash that cannot be caught by a patch; the verdict advises what to do (re-save after a game update, enter via the town menu or a different port, temporarily disable visual mods, verify game files in Steam).

- **Crash after an auto-resolved battle against beastmen (Ungors) and other bandit factions with no "naval" data.** A crash (`NullReferenceException` in the `Clan.HasNavalNavigationCapability` getter ← `BanditSpawnCampaignBehavior.IsLooterFaction` ← `MobilePartyDestroyed`) the moment a bandit party is destroyed at the end of a battle. The game checks whether a faction "can sail" by reading `DefaultPartyTemplate.ShipHulls` — but The Old Realms' beastmen (and similar modded bandits) have no party template with ship data, so that read crashes and takes down the whole campaign tick. This is a base-game bug triggered by mod data, not shaders/driver/TOR. A new fix, "Naval-capability crash guard (faction with no ship data)" on the Crash Fixes tab (on by default), answers "cannot sail" for such a faction — the game continues. Does not change your save. Does not depend on any specific mod.

- **Crash when a siege is won by a faction that has no leader.** A crash (`NullReferenceException` in `ChangeOwnerOfSettlementAction.ApplyInternal` ← `KingdomManager.SiegeCompleted`) the moment a siege is finalized and the captured town/castle is handed to its new owner. The game gives the settlement to the winning faction's leader — but if that faction has no leader (its ruler was executed or died with no heir yet the kingdom still exists and was besieging), for a fortification it runs `settlement.Town.OwnerClan = newOwner.Clan` with no null-check, and the whole campaign tick crashes the instant the siege resolves. That state is left by execution/death/rebellion mods (on the affected list: PlayerExecuteEdit, Dramalord, Bannerlord.Diplomacy). A new fix, "Siege crash guard (leaderless winning faction)" on the Crash Fixes tab (on by default), hands the settlement to the hero who actually captured it — the game continues. Does not change your save. Does not depend on any specific mod.

- **`%TEMP%` cleanup (and other cache cleanups) aborted with an "Access denied" error over a single protected folder.** The "Clear old files from %TEMP%" module on the tune-up tab failed with an access error whenever `%TEMP%` contained a folder locked down by Windows permissions — for example `msdtadmin`, left behind by the Windows troubleshooter run as administrator. When that happened it deleted nothing at all, even with hundreds of stale files sitting right next to it. This was not the mod lacking rights: the folder walk was all-or-nothing and tripped on the first unreadable subfolder. Cleanup now simply skips folders it can't read and clears everything else. The same fix applies to every cleanup module — shader cache, GPU-driver cache, old crash dumps, engine temp files: one unreadable subfolder no longer aborts the whole operation.

---

## 2026-07-25 — New crash guards and an FDS ShaderCache crash diagnosis

Everything done since the 2026-07-22 release, in one release (version v1.8.3.7). Works on Bannerlord 1.2 / 1.3.15 / 1.4.x.

- **Crash when deploying for battle, recruiting, or opening the Party screen with custom troops.** A crash (`NullReferenceException` in `AgentOriginUtilities.GetDefaultTroopTraits`) when the game reads a troop's weapon slots to set its AI combat traits (thrown / spear / shield / heavy armor). The vanilla code assumes every weapon slot holds a weapon and reads it with no check — so a **non-weapon item in a weapon slot** (armor, a horse, a broken item) crashes it. Custom-troop mods (e.g. My Little Warband) can place any item in any slot with their editor, and it's baked into the save — disabling the mod doesn't help. The same read also crashes the Party screen and the mod's own unit editor. The new "Troop-deploy crash guard (bad item in a weapon slot)" fix on the Crash Fixes tab (on by default) skips that slot: the troop gets default traits and the battle / recruiting / screen continues. The offending troop is written to `crashdoctor.log`. Note: a missing item ID would NOT crash (an empty slot is just skipped) — it takes a resolved non-weapon item in a weapon slot.

- **Load crash caused by the "shader cache" mod FDS_ShaderCache.** FDS_ShaderCache (Nexus) is not a passive cache: its code hooks the game's XML loader and, during its shader-rebuild pass, permanently blacklists any XML that errors even once (`fds_xml_blacklist.txt`), then feeds an empty document in its place. The objects that XML registers silently vanish, and other mods (a confirmed case being The Old Realms) crash on load with a `NullReferenceException`. The skip only runs during the shader rebuild, so a normal game restart usually loads fine. Crash Doctor now recognises this crash and gives a clear verdict, and a new module on the System tune-up tab finds an installed FDS_ShaderCache with a non-empty blacklist and clears it with one click so the needed XMLs load again. Removing the mod outright is the safer fix — it drops game data by design.

- **Crash loading a save made at the "at the gate" town menu.** A crash (`NullReferenceException` in `EncounterGameMenuBehavior.game_menu_town_outside_on_init`) when a save was made at the "at the gate, entry denied" settlement menu but the encounter state didn't restore on load: the game reads the name of a non-existent settlement and **the whole save won't open**. It's the same root as the already-fixed encounter-menu crash, on a sibling menu. The existing "save-load crash guard (broken encounter)" fix now covers **both** menus: with no restored encounter, the player is returned to the map and the save opens. Healthy loads run as normal.

- **Crash placing troops at the start of a battle on some scenes.** A crash (`NullReferenceException` in `MBMath.IntersectRayWithPolygon`) during the deploy phase, when the game projects a spawning troop's position back inside its team's deployment zone. The vanilla geometry helper walks the boundary polygon with no null-check, and the polygon comes back empty on a scene whose deployment-frame origin sits outside its own zones — the whole battle tick dies before it starts. Intermittent and scene-geometry dependent, not tied to any enemy faction. The new "Battle-deploy crash guard (incomplete deployment zone)" fix on the Crash Fixes tab (on by default) returns "no intersection" instead of crashing: the troop deploys near where it started and the battle begins.

---

## 2026-07-22 — Mod-vs-game-version compatibility check, new crash guards, an honest culprit verdict, and a "What's new" popup

Everything done since the 2026-07-01 release, in one release (version v1.8.3.1). Works on Bannerlord 1.2 / 1.3.15 / 1.4.x. What follows is a single list — not ten separate versions, but everything that went into this one release, grouped by area.

Version:

- **Version is v1.8.3.1.** The last public release was 1.7.5.7 (2026-07-01). The mod version moves with every build and is visible in the Bannerlord launcher and the Crash Doctor window.

New crash guards:

- **A crash while an auto-resolved battle hands out loot (and beyond).** A crash (`NullReferenceException` in `SkillHelper.AddSkillBonusForParty`) at the moment the game applies a party's role skill bonus. That one spot feeds battle loot, party speed, spotting distance, healing, party size limit and trade. To decide whose skill applies, the game falls back — for a party with **no leader** — to the first troop in the roster and reads its skills without checking whether the data is there at all. A troop with broken skill data — typically from a troop-overhaul mod, or left behind when a custom-troop mod was removed — crashes that read and takes the whole campaign tick with it, most visibly while an auto-resolved battle is handing out loot. The new "Party skill-bonus crash guard (broken troop data)" fix on the Crash Fixes tab (on by default) skips that one bonus: the number is computed without it and the tick completes. The offending party and troop are written to `crashdoctor.log`, which points at the mod they came from. **Important:** the mod whose model shows up in the crash report (in the reported case, the naval DLC's battle-reward model) is usually **not at fault** — it only calls the game's own code, and the crash happens in that vanilla code one frame above. The diagnosis now says so outright, so it doesn't send you down the wrong path.

- **A world-map crash while the game hands out quests.** A crash (`NullReferenceException` in the quest-offer checks, `*IssueBehavior.OnCheckForIssue` → `ConditionsHold`) during the settlement daily tick. Once a day every settlement asks each quest type whether it fits one of its notables, and those vanilla checks read hero, settlement and notable data without checking for emptiness. In the confirmed case the game reads the notable's settlement on one line and only checks it for null **one line later**; it also assumes the notable is in a town (it may be in a village or castle) and that every notable has a character. A notable with no settlement, one standing somewhere the check never expected, or a malformed notable left by another mod is enough to take the whole campaign tick down. The player isn't doing anything at the time: the typical report is "I was just standing on the world map". The new "Quest-offer crash guard (world map)" fix on the Crash Fixes tab (on by default) skips that one quest offer while every other notable and settlement carries on — the tick completes. Nothing is lost: the quest can be offered again later. The guard is installed on **all** vanilla quest types at once (~33 of them), not just the one from the report — those checks are written in the same style, so patching one would only move the crash to the next.

- **A save that stopped loading because of a hero with no name.** A crash (`NullReferenceException` in `NameGenerator.InitializeNameCodeAndCountDictionary`) as the campaign starts up: to build its name cache the game walks **every** hero — living and dead — and reads each one's name without a single check. One nameless hero is enough to make the whole save stop opening — permanently, at any point. Such a hero can be left behind by any mod that spawns heroes (companions, clans, retinues, romance, events), and it's especially likely when a mod is added mid-campaign. Two things make it nasty: dead heroes are walked too, so **removing the culprit mod does not fix the save** (its dead heroes stay in the save file), and the save loaded fine right up until the first nameless hero appeared — so the break looks unrelated to whatever was installed earlier. The new "Save-load crash guard (hero with no name)" fix on the Crash Fixes tab (on by default) skips the nameless heroes and loads everyone else, so the save opens. The only cost is that the name cache misses those heroes, making a future generated name slightly likelier to repeat. On top of that, every such hero is written to `crashdoctor.log` along with its ids — which usually shows **which mod** created it.

- **A world-map crash while "just standing there doing nothing".** A crash (`NullReferenceException` in `CharacterObject.GetSkillValue`) on the quarter-daily party tick, while the game computes healing and reads the party's morale to do so. When a party has **no leader hero**, the game stands in the **first troop of its roster** wherever a leader's skill is needed — morale, healing rate, surgeon and trade bonuses — and reads that troop's skills without checking whether it has any data at all. A troop with broken skill data (a troop-overhaul unit, or one left behind by a mod removed mid-campaign) kills the whole campaign tick, and since the same party is ticked again the crash returns a few seconds after every load. The new "Crash guard: party with no leader, broken troop (morale, healing)" fix on the Crash Fixes tab (on by default) reports that there is no stand-in leader: the party simply gets no leader-skill bonus and the tick completes — exactly what the game itself does for a party with an empty roster. The troop and its party are written to `crashdoctor.log`, which identifies the source mod. Same root as the save-load crash in `Clan.UpdateCurrentStrength`, but on the runtime path, which nothing guarded. **Note:** the mods visible in the stack (Naval DLC's morale model, Fourberie's healing model) are not at fault — they only call the base-game method that throws, and the diagnosis now says so outright.

- **A crash-to-desktop when exiting to the menu or closing the game.** A crash (`NullReferenceException` in `ImageIdentifierTextureProvider.ReleaseCache`) at the moment the game closes a session — exiting to the main menu, loading another save, quitting. As the session is torn down the engine destroys its icon-rendering cache, but the leftover item and character icons are cleaned up afterwards by .NET's garbage collector, which still reaches for that destroyed cache with no null-check. That cleanup runs on its own thread, where nothing above it can catch the error: the game dies instantly, and the report holds a two-line stack with no mod in it — so the crash looks causeless and flaky (same setup, sometimes a crash, sometimes a clean exit, depending on whether the collector happened to run in that window). The more icons the session showed — large inventories, encyclopedia browsing, item-adding mods — the likelier it gets. The new "Crash guard: exiting to menu / closing the game (item icons)" fix on the Crash Fixes tab (on by default) skips the cleanup once the cache is gone. Nothing is lost — there is nothing left to release at that point — and saves are untouched: nothing is being written by then.

- **A world-map crash the moment a siege starts.** A crash (`NullReferenceException` in `Army.FindBestGatheringSettlementAndMoveTheLeader`) on the map tick when a siege begins at the very fortification an army is gathering at. The game tries to move the rally point and scans the kingdom's fortifications, accepting only ones that are not under siege, carry no battle, are not the besieged settlement and sit far enough away. When nothing qualifies — routine for a small or war-squeezed kingdom — it falls back to "nearest reachable fortification", and that search can return nothing either. The game never checks: the next line reads the gate position off a fortification that isn't there and kills the whole campaign tick. The new "Army crash guard (rally point after a siege)" fix on the Crash Fixes tab (on by default) swallows the crash and **restores the army's previous rally point** — which matters more than the catch itself: the game wipes the army's target one line before it throws, so merely swallowing the error would buy a fresh crash an in-game hour later, from somewhere else. The army keeps gathering where it was and its AI re-thinks on the next tick. A second unguarded case in the same method — an army left with no kingdom — is covered too. Mods that accelerate wars and sieges (Bannerlord.Diplomacy, time-speed mods) raise the odds sharply, but the missing check is the game's own.

Interface:

- **Mod-vs-game-version compatibility check (Mods tab).** When you open the Mods tab, every active mod is checked against the Bannerlord build you're running: its libraries are read and checked for references to game types that don't exist in this version. If it references any, it was built for a different Bannerlord version and will most likely crash — it's flagged red "Incompatible with this game build", and the detail lists exactly which types are missing. This is an early warning, before the crash happens in a battle or on load. Only the mod code that is **actually loaded** for the current version is checked, so mods that ship a separate build per game version in one folder (and load the matching one) aren't falsely flagged. Multi-version framework libraries (Harmony, ButterLib, MCM, UIExtenderEx, BLSE) are excluded — they deliberately carry code for several versions and switch at runtime.

- **On the Mods tab a problem mod is now visible by its name.** The mod's state used to live only in the badges on the far right of a wide row, so finding the bad ones meant reading every line. The **mod name** is now coloured by its worst issue, in the same colours as the badges: green — enabled and clean, red — incompatible with this game build (likely crash), yellow — Harmony conflict or load-order violation, orange — missing dependency, grey — disabled (or disabled but still referenced by the save). The list can be read at a glance down the left column. A Harmony conflict is now yellow, not red: several mods on one method often coexist fine, whereas a reference to a missing game type crashes for sure — so red is reserved for real incompatibility.

- **"What's new" popup after a mod update.** Once per version, at the main menu, with a "Telegram channel" and a "Close" button. The popup is our own, with a real scrollbar: the game's native dialog is shorter on Bannerlord 1.2 and doesn't scroll at all, so a long change list overflowed its frame — over the title above and under the buttons below. Text of any length now scrolls and reads in full on every game version; close with the button or Esc. The text lives in `ModuleData/whatsnew/<lang>.txt` in all five languages. The popup waits until the main menu has actually rendered and never appears while any other question dialog is on screen — including the game's own "the mod list changed, continue?" dialog, which shows up right after an update (two of those stacked capture input and look like a freeze). The "this version was already shown" marker is written the moment it is shown and lives in `Documents\Mount and Blade II Bannerlord\CrashDoctor\state\`, so it doesn't come back after an Alt+F4 and survives a Workshop update of the mod.

- **Popups only appear in a settled main menu — never once the player has pressed Continue.** The dangerous window is the load path: the player clicks Continue, the game raises its own "the module list changed, continue?" dialog (which happens on exactly the first launch after a mod update — the same moment the what's-new popup is due), the player confirms, and campaign loading begins. For those first frames there is still no campaign and the menu screen is still technically on top, so the old "are we at the menu" check was enough for a popup to land on a player who had already left the menu. The menu must now stay settled for a second and a half: any question dialog on screen, a load that has started, or leaving the menu resets the count. Cancel the load and the menu settles again, and the queue resumes.

- **The mod's popups no longer pile on top of each other.** The startup dialogs (last-session crash, Harmony turned off, DLL unblock, what's new) are now queued: one is shown, the next waits until the player closes it. Each dialog used to merely check "is another dialog up right now" — and two that became due in the same frame both saw "clear", so the second one covered the first: input was captured and never released, and the game looked frozen. The order is fixed: things you have to act on first (crash, Harmony, unblock), the changelog last.

- **A save that got stuck on the day a kingdom changed ruler.** A crash (`NullReferenceException` in `EquipmentHelper.AssignHeroEquipmentFromEquipment`) at the moment the game dresses the new ruler in a royal equipment set. The set is looked up by the hero's culture, and both the culture and the template flags have to match **exactly**. If nothing matches, the lookup silently returns nothing and the game's very next line crashes on it. Bandit and minor-faction cultures have no ruler set at all; modded cultures often have none either, or carry one extra flag — which is enough. The nasty part is that it happens on the **daily tick** while a succession is being decided: the tick dies before the vote resolves, the next day replays it, and the save simply never gets past that day. The new "Crash guard: new ruler gets no equipment set" fix on the Crash fixes tab (on by default) skips the hand-out: the lord keeps the gear they are wearing, the day completes and the succession resolves. The loss is purely cosmetic. The hero and their culture are written to `crashdoctor.log`, which identifies the culture — and the mod — with no ruler set. Civil-war, bandit-kingdom and promote-to-lord mods make it far likelier, but the missing null-check is the game's own.

- **A Naval DLC crash when an AI clan buys a ship.** A crash (`NullReferenceException` in `ShipTradeCampaignBehavior.OnShipOwnerChanged`) on the daily clan tick. Every day the mod lets AI clans buy ships in ports, and after the sale it pays the selling town's governor a perk bonus. To do that it reads the settlement the governor is standing in **right now** — even though it found that governor through the town it already had in hand. A governor who is travelling, in an army or a prisoner is in no settlement, and that read kills the whole campaign tick. This one really is the mod's bug: its own method crashes, the sale is already committed by the game by then, and it shows up on near-vanilla setups with nothing else to blame. The new "Ship-sale crash guard (Naval DLC)" fix on the Crash fixes tab (on by default) swallows it: the ship purchase stands, only the governor's bonus is skipped. Shown only when Naval DLC is installed.

New diagnostic rules:

- **`naval.ship_owner_changed_nre`** — recognises the Naval DLC crash when an AI clan buys a ship, states outright that it is the mod's bug rather than a conflict, and that disabling other mods will not help.
- **`campaign.assign_hero_equipment_nre`** — recognises the crash when a kingdom changes ruler (`AssignHeroEquipmentFromEquipment`), explains why the save gets stuck on one day, and points at how to find the culture with no equipment set from the log.
- **`campaign.skill_bonus_party_nre`** — recognises the `SkillHelper.AddSkillBonusForParty` crash (broken troop data while applying a skill bonus) and warns outright that the mod whose model appears in the stack is most likely not the culprit.
- **`campaign.issue_check_nre`** — recognises the world-map crash while quests are being offered (`*IssueBehavior.OnCheckForIssue`) and explains that it was caught by a guard rather than calling for a shader rebuild.
- **`campaign.name_generator_init_nre`** — recognises the `NameGenerator.InitializeNameCodeAndCountDictionary` crash (a save that won't load because of a hero with no name), explains why removing the mod doesn't help, and points at how to identify the culprit from the log.
- **`naval.storyline_hero_missing_nre`** — recognises the crash that stops EVERY new game from loading when Naval DLC creates its storyline heroes and one of the characters is missing from the game data. Explains that Naval DLC is only the first mod to trip over data another mod removed (one that loads after it and replaces `NPCCharacters`/`SPCultures` wholesale, or rewrites them with an XSLT patch) and gives the order to hunt the culprit: verify files on Steam → move Naval DLC to the end of the load order → bisect culture, character and large content mods. Deliberately no guard patch: everything that could be skipped there also builds Naval DLC's corsair banner, without which any sea battle against pirates would crash.
- **`campaign.morale_leader_skill_nre`** — recognises the world-map crash caused by a broken troop in a leaderless party (`GetMoraleEffectsFromSkill` → `CharacterObject.GetSkillValue`), explains why it repeats every few seconds, and clears the mods that appear in the stack only as model overrides.
- **`ui.thumbnail_release_cache_nre`** — recognises the crash-to-desktop while a session is being closed (`ImageIdentifierTextureProvider.ReleaseCache` on the finalizer thread), explains why no mod appears in the stack and why the crash is flaky, and states outright that rebuilding shaders, changing drivers or dropping mods will not help.
- **`campaign.army_gathering_settlement_nre`** — recognises the `Army.FindBestGatheringSettlementAndMoveTheLeader` crash (a siege started at the fortification an army was gathering at), explains why no suitable fallback fortification may exist, and states that the save is fine and that rebuilding shaders or changing drivers has nothing to do with it.
- **`mod.api_version_mismatch`** — covers the whole "mod built for a different game build" family: `MissingMethodException`, `MissingFieldException`, `MissingMemberException`, `TypeLoadException`. The card used to say "read the next stack frames" and stop there. Crash Doctor now derives the full verdict from the exception itself: **which mod** called, **what exactly** was missing (full method signature / type name), **who was supposed to provide it** — the game or another mod (that decides what you update), **which game build** is running and **which build the mod targets** (read from its `SubModule.xml`). Nothing is hardcoded for any particular mod, so the next crash of this kind is explained the same way with no changes. The same block now also goes into `report.txt`. It states plainly that no in-game guard can patch this: .NET resolves the call when it compiles the calling method, so the crash happens before the mod's own code runs a single line.

Fixes:

- **On Bannerlord 1.3.15 the Crash Fixes tab listed everything backwards.** Section headers sat below their own fixes and the groups ran in reverse. The cause was an engine difference between game versions: the mod sets the list's stacking direction right after the window loads, but on 1.3.15 the widget tree doesn't exist yet at that moment, so the instruction never landed and the list kept the opposite order. The direction is now applied once the window is really up, and the order is identical on 1.2, 1.3 and 1.4.

- **On Bannerlord 1.3.15 the "Stack & evidence" window showed one wall of text with boxes instead of line breaks.** The game's stock dialog on that version does not honour line breaks in a long body and draws the newline characters as missing glyphs. Stack and evidence moved into the mod's own scrollable card — proper line breaks, wider, full method signatures. "Open report folder" is not lost: it is a permanent button in the Crashes tab's bottom bar.

- **Started through a third-party launcher, the mod resolved its own folder wrongly — and lost the crashes folder.** The mod asked the game for its path, and early during startup the game answers with a relative one; that path was resolved against the process working directory and pointed into a different tree. The crashes-folder redirect then led nowhere: the list never refreshed, the delete button reported "0 files removed", and the game had nowhere to write new crash reports. The mod now derives its folder from its own file, which works under any launcher; a redirect whose target is missing repairs itself on the next launch, and an unreadable crashes folder is no longer skipped silently — it is written to `crashdoctor.log`.

- **On Bannerlord 1.2, System tab cards showed question marks instead of arrows and bullets.** The 1.2 game font can't draw `→`, `•` or an em dash, so the mod swaps them for ASCII — but the swap only covered text built through the shared translation path. A card's summary line, its Details text, notes and post-Apply messages are assigned directly and slipped past it, producing "what's wrong ? what to do". The swap now sits on the way out of all four. Nothing changes on 1.3+, where the font draws them properly.

- **The dependency check no longer reports Steam Workshop mods as "not installed".** The dependency audit (System tab, mod-check card) looked for the Workshop folder **relative to its own location**: "Crash Doctor sits in the Workshop, so the other mods must be next to it". That only holds if Crash Doctor itself is a Steam subscription and the game was started from the stock launcher. For everyone else — the mod unpacked into `Modules\` from Nexus/GitHub, mods arranged by a third-party launcher, game and Workshop on different drives — the Workshop was never scanned, and **every** subscribed mod was declared missing: "TOR_Core needs …, not installed → subscribe", while the subscription was right there and the game ran fine. On a working TOR setup that produced 11 "critical" problems out of thin air. The mod list now comes **from the game itself** — it knows what is loaded and where from, whichever launcher was used, whichever drive, folder or link. If the game hands back no list (it happens on 1.4.x), every possible location is scanned instead: the game's `Modules\` plus the Workshop tree in **all** Steam libraries, not just one.

- **The same mod is no longer reported as "installed twice".** Third-party launchers put a link to the Workshop folder into `Modules\`, not a copy. That used to read as two installations, with the advice "remove the extra copy" — i.e. delete a working mod. A link and its target are now recognised as one mod, and the message only appears when there really are two different folders with **different versions**; it then says which one the game loads instead of telling you to delete anything.

- **Every dependency problem was printed twice.** Mods commonly list their dependencies in the manifest twice: once as a requirement, once to pin the load order. Both entries counted as separate dependencies, so the problem list doubled exactly. Entries for the same mod are now merged.

- **An optional dependency is no longer reported as critical.** The "this dependency is optional" flag was only read in one of the manifest's two places, so a mod that politely marked a dependency optional still got a critical problem.

- **The false "mod is outdated, update it" is gone.** The required version of a dependency in manifests is almost always the **game** version it was built for ("built for 1.3.15"), not the dependency's own version. It was compared against the mod's version number, so a mod on its own numbering (1.0.4, say) was declared outdated. Such entries are now recognised and skipped; a genuine mod-version requirement is still checked.

- **The dependency check no longer complains about disabled mods.** The dependency audit (System tab, mod-check card) read **every mod sitting on disk** — including the ones you've unticked in the launcher. So it raised complaints about a mod that isn't even loaded (e.g. "RBM needs …" while RBM is switched off). It now checks **enabled** mods only: a disabled mod can't break anything, and its dependencies are nobody's business. The message got sharper too: when an enabled mod needs another mod that is **installed but disabled**, it used to say "not installed → go install it"; it now says "installed but DISABLED → enable it in the launcher". Incompatibilities are likewise matched among enabled mods only — two mods that never load together can't conflict. If the enabled-mod list can't be determined (older game versions without the API), everything is audited as before — staying silent about problems is worse than showing a few extra.

- **The "Hide Crash Doctor itself from the save's modlist warning" fix lost its checkbox — it's always on.** This fix doesn't change how the game behaves: it only removes **Crash Doctor itself** from the "modules changed" dialog, which the game raises purely because the mod's version number moves with every update. There's no reason to turn it off — the mod stores nothing in your save, so its version can't affect loading, and every other mod in that dialog is still checked as usual. The checkbox only offered a way to give yourself back a pointless warning, so it's gone.

- **The Crash Fixes tab no longer lists everything back to front.** Section names ("Battle & missions", "Campaign map", "Saving & loading", "Interface", "The Old Realms") were drawn **below** their own fixes instead of above them — a header read as a caption for the group before it. There turned out to be two causes. First, the row separator line was drawn on header rows too, so it landed between a section name and that section's own first fix and visually glued the header to the group above. The separator is now drawn on normal rows only, a divider sits above the header, and the label itself sits on a tinted strip — the boundary between sections is unambiguous. Second, the attempt to fix that by switching the list layout **reversed the entire list**, which made headers genuinely land after their own fixes. The engine's own enum names are to blame: `VerticalBottomToTop` actually stacks items top-down (normal reading order) while `VerticalTopToBottom` stacks them bottom-up. The list is back on the correct layout: the section header on top, its fixes underneath.

- **Three other lists were also drawn bottom-up.** The same reversed layout was found in three places nobody had noticed: the numbered fix steps on the Crash Diagnosis tab ran last-to-first (step 1 ended up at the bottom), the cards on the System Setup tab were in reverse order, and in the "checking…" box the progress bar sat above its own text. All restored to the natural order.

- **The Doctor no longer blames innocent mods for other people's crashes.** The crash report carried a "Culprit: <mod>" line, and it was picked the wrong way: it took the first third-party mod found **anywhere in the call stack** rather than the place the error actually came from. As a result, any mod that overrides a game model and forwards the call into the game was automatically declared guilty whenever the game's own code then crashed. In practice players were sending those reports to mod authors as bugs in their mod — when the mod had merely called the game, and vanilla threw one frame above. On top of that, Harmony's internal wrapper was also mistaken for a third-party mod, which is where the cryptic "Culprit: ?" in reports came from. Instead of a verdict, the report now states a fact: **"Thrown in: <module>"** — always the top stack frame, i.e. where the exception really came from; if that is the game's own code, it says so. Mods found along the call path are listed separately as **"Mods in call path"** — as context, not as a verdict, with an explanation. Reports already collected are re-derived when read, so old entries stop lying too. The "Malformed-troop crash guard" fix cures a whole cascade of crashes: a troop whose culture, upgrade list or equipment is filled in correctly but reads back as nothing in game — after which every system crashes in its own place (wages, food, auto-upgrade, training, garrison XP, auto-resolved battles). That problem comes from **any** mod that adds or edits troops, but the fix was mistakenly tied to TOR — simply because the bug was first seen on TOR's trolls. As a result, anyone without TOR installed had it silently skipped and shown as "not needed here" while they very much needed it: players on non-TOR setups were hitting this exact crash. The tie is now gone — the fix applies on any setup and has moved out of the "The Old Realms (TOR)" section into "Campaign map". The fallback culture it substitutes is a vanilla one, so it works without TOR too. As before, the fix only reads data and never writes to your save, and you can turn it off on the Crash Fixes tab.

- **Two fixes on the Crash Fixes tab sat in the wrong section.** "Prevent the crash-to-desktop when the session tears down" was filed under "Campaign map" although it belongs to the interface, and "Hide Crash Doctor itself from the save's modlist warning" was there too although it's about saving & loading. Both moved to the correct sections, so you can now find a fix by the group it belongs to instead of scanning the whole list. This never affected the fixes themselves — only where they were shown.
- **On Bannerlord 1.2 with a newer Harmony, the fix toggles looked live but did nothing.** If a 1.2.x game has the Harmony module version 2.4 or newer enabled, the live guards cannot run on that combination (a known limitation — they crash the game there). The Doctor still drew the fix rows as normal, clickable entries and let you "enable" them, while clicking achieved nothing. Those rows are now honestly shown as inactive, with an explanation. Reminder: on 1.2 the live guards do work with the older "v1.0.0 – v1.2.12" Harmony module — the tab links to it.

Under the hood (no in-game effect):

- The mod version shown in the launcher can no longer drift from the actual build: the automatic version stamping was disabled on the release path and silently never ran — it now happens where releases are actually built.
- Removed dead code and a retired build script that could delete your crash history when run.
- Added automated checks that stop fixes from drifting between sections again.

---

## 2026-07-01 — Mod version visible in the launcher, the mod no longer "scares" the game with updates + 2 new crash guards (siege/battle session-teardown, leaving a location)

Everything done since the last GitHub release (2026-06-27), as one update. Works on Bannerlord 1.2 / 1.3.15 / 1.4.x.

Version & compatibility:

- **The mod version moves with every build again and is visible in the launcher.** The displayed version used to be frozen at 1.7.0.0, so you couldn't tell from the launcher which build you had. Now the build number moves on every update (currently 1.7.5.7) and shows both in the launcher and in the Doctor's window title.
- **Crash Doctor no longer appears in the game's "modules changed / version mismatch" load prompt.** Because the version now changes, loading an older save would make the game dutifully check Crash Doctor's version and complain. The new "Hide Crash Doctor's own version from the save-modlist warning" fix (Crash Fixes tab, on by default) removes Crash Doctor's own entries from that prompt — both on a version change and when the mod is added/removed mid-campaign. This is completely safe: Crash Doctor stores nothing in your save, so a version change can never affect loading. Every OTHER mod is still checked normally.

New crash guards:

- **Leaving a town/village/castle location.** A crash while the scene finalizes (NullReferenceException in `MissionLocationLogic.OnRemoveBehavior`): when you leave a settlement location the game pops the mission state, and the very first line of the teardown loops over `LocationComplex.Current.GetListOfLocations()` with no null check. If the location encounter has already been torn down by then (a race during the screen change), `LocationComplex.Current` is null and the whole tick meant to return you to the map crashes. The new "Leave-settlement crash guard (location teardown)" fix on the Crash Fixes tab (on by default) leaves vanilla behaviour unchanged in the normal case; in the broken case it removes the location logic's listeners and skips the (empty) cleanup so the mission finalizes and you land on the map. This is SandBox engine fragility, not a specific mod's bug.
- **Session teardown after a siege/battle (crash-to-desktop).** A crash (`NullReferenceException` in `ScreenManager.CleanScreens`) while the game tears the whole session down: `MBGameManager.EndGame` → `GameStateManager.CleanStates` → `CleanScreens`. Seen after a successful assault on a besieger camp where the siege breaks ("besiegers -0") and the game is forced back to the main menu — while the screen stack is cleaned an already-destroyed screen is dereferenced, and instead of a soft exit to the menu the game crashes to desktop. The new "Session-teardown crash-to-desktop guard (return to menu)" fix on the Crash Fixes tab (on by default) swallows that teardown error: you land on the main menu (your last save is intact, just load it) instead of the desktop, and get a dialog explaining what happened. This is a **symptom** guard — the primary fault is the broken siege event, which isn't in this crash; if the game keeps force-exiting at the same siege, send the report from the Crash-diagnosis tab.

Fixes:

- **Integrated-GPU detection on Ryzen 6000/7000/8000/AI laptops.** Modern AMD integrated GPUs are named by model number — "AMD Radeon(TM) 610M", "Radeon 680M", "Radeon 780M", "Radeon 8050S" — and contain none of the legacy markers ("Radeon Graphics", "Vega", "UHD Graphics"). The Doctor therefore classified such an iGPU as neither integrated nor discrete, so the hybrid-graphics check (the "game renders on the iGPU while the discrete card sits idle" fix) was silently skipped on a whole class of machines, and the low-VRAM false-positive suppression that keys off the integrated flag never engaged on those laptops. GPU classification now lives in one shared module with a strict precedence: discrete name → integrated name / AMD-APU model pattern → VRAM fallback (dedicated < 1 GB ⇒ integrated, catching the 610M's ~483 MB regardless of name). A discrete card whose DxDiag VRAM reading is under-reported still classifies as discrete (name wins over the VRAM fallback). Discrete Intel Arc recognition ("Arc(TM) A770") was fixed in passing.
- **The Saves tab no longer turns saves yellow without a real modlist difference.** Save-health advisories — large size (bloat), late-game (day 700+), Iron Man mode — used to colour the card yellow with the text "Modlist differs from the save" even though the mod set was identical and the game itself never warns. It was most visible on a fresh `_Cleaned` save and on any large/Iron Man/late-game save. Now the card is coloured **only by a real mod-set difference** (a mod added/removed) and a **genuine Bannerlord version mismatch**; health advisories stay neutral notes and don't change the colour. The status text now honestly says **why** a card is yellow (modlist / game version / unreadable header), and the "a mod's version changed" line shows only on saves already flagged for a real reason (no more phantom "this mod changed" on a healthy save from a stale `LauncherData.xml`).

New diagnostic rules:

- **`mission.location_logic_remove_nre`** — recognises the `MissionLocationLogic.OnRemoveBehavior` crash (an NRE when leaving a location) and explains it was caught by the guard, not something a shader rebuild would fix.
- **`ui.cleanscreens_teardown_nre`** — recognises the `ScreenManager.CleanScreens` crash (NRE during session teardown after a siege/battle) and explains that the guard caught it and your save is intact, rather than calling for a shader rebuild.

---

## 2026-06-27 — Cumulative release since 2026-06-25: three new guards, a fix for the frozen dialog after a mod update, a more accurate save scan/tab, a clearer interface + RBM incompatibility detection

Everything done since the 2026-06-25 Steam release, as one update. The in-game mod version stays 1.7.0.0 — updating raises no questions from the game about your saves.

New crash guards:

- **Captivity end — out-of-sync state.** A campaign-map crash (NullReferenceException in `PlayerCaptivity.EndCaptivityInternal`): the game ends the player's captivity but the captivity state is out of sync — the captor party is already gone. Fires most often when the party holding you prisoner loses an auto-resolved battle, or with an enlistment/captivity mod (e.g. Enlistment) that moves you between parties without going through the normal capture path. The new "Captivity-end crash guard (player release)" fix on the Crash Fixes tab (on by default) skips the redundant release (re-activating your party if needed so you're never frozen on the map) and the game continues. Does not depend on any specific mod.
- **Naval DLC — upgrading a clanless lord's ship.** A daily campaign-map crash (NullReferenceException in `ShipUpgradeCampaignBehavior.GetChanceToUpgradeShipForLord`): the third-party Naval DLC mod auto-upgrades AI ships and computes an upgrade chance from the party leader's clan without checking the leader has a clan. A party led by a clanless hero (TOR special/summoned lords or other mods) crashed the whole daily tick. The new "Ship-upgrade crash guard (Naval DLC)" fix on the Crash Fixes tab (on by default) skips that party's upgrade and the game continues. Only active with Naval DLC installed. This is a Naval DLC bug, not the Doctor itself.
- **Save load — broken hero perks.** A save that wouldn't open (NullReferenceException in `Hero.ClearChangedPerks` during `Hero.AfterLoad`): on load the game cleans each living hero's perks and reads the perk container with no null-check. A save holding an alive hero whose perk data is null — left by a hero/clan/perk mod (perk overhauls, or clan/hero-spawning mods) — crashed the whole load so the save wouldn't open. The new "Save-load crash guard (hero perks)" fix on the Crash Fixes tab (on by default) skips that hero's perk cleanup, the rest of the load runs and the save opens. Does not depend on any specific mod.

Fixes:

- **Freeze / dialog won't close / visual artifacts after a mod update.** When a mod had updated, the game showed its own "module versions changed — continue?" inquiry on the Continue/Load path, and Crash Doctor could pop one of its startup notices on top of it. Bannerlord allows only one such confirmation dialog at a time — stacking left an orphaned UI layer: the game froze, the dialog wouldn't close, and artifacts appeared. Crash Doctor now never shows its notice over an already-open dialog — it waits until the screen is free. This clears the blocker that made it risky to ship mod updates. Works on Bannerlord 1.2 / 1.3 / 1.4.
- **The save scan no longer flags ordinary bandit raids as "broken logs".** `VillageStateChangedLogEntry` entries from looter/bandit raids (which have no leader hero) were wrongly treated as corrupted — so the scan kept showing them after every clean and it looked like cleaning didn't work. An entry is now treated as broken only when the village itself (`Village`) is actually gone — which is the real cause of the Encyclopedia/rumor/conversation crashes; ordinary raids are left alone and the scan stays clean.
- **The Saves tab no longer shows false "modlist mismatch" warnings.** A save read yellow because a mod's version number changed (Steam auto-updates mods) even though the mod set was identical and the game itself doesn't warn — and a fresh `_Cleaned` save still read yellow because the check compared against a stale `LauncherData.xml`. Version drift now **never colours the card yellow** (a save you can load with your current mods is compatible by definition) — it's just a neutral note. Only a genuine **added/removed mod** turns the card yellow — exactly what the game itself warns about. The 'e'-prefixed version format (e1.x), which used to cause a false mismatch, is now handled too.

Clearer interface:

- **Greyed, un-enableable fixes no longer confuse.** On the Crash Fixes tab, fixes you can't turn on (their mod isn't installed, or the fix doesn't apply to your game version) are now **hidden** instead of sitting greyed and non-clickable with no explanation. The "Active: X of Y" counter only counts visible fixes. (The "Harmony not enabled" case is still explained by its own banner.)
- **Mod details now scroll.** On the Mods tab, clicking a mod opened a details popup (e.g. its Harmony-conflict list), but long text was clipped at the bottom. Details now show in a panel with a **scrollbar** — you can read the whole thing and the full list of affected methods.

New diagnostic rule:

- **A mod incompatible with your game version at startup (RBM as the observed case).** A crash before the main menu when a mod can't apply its Harmony patches because the target method doesn't exist on your game version ("Undefined target method"). Observed: RBM 4.3.0.0 on Bannerlord 1.3.15 patches `CreateProcessedItemHolstersXMLForNative`, which 1.3.15 doesn't have (the mod is built for a different game version). This crash is now recognized automatically and points at the root — a mod-version mismatch — telling you to install the mod build that matches your game version, not blame shaders/drivers.

- **The mod version stays 1.7.0.0** — updating raises no questions from the game about your saves.

---

## 2026-06-25 — Three new crash guards + a clearer interface

Everything since the previous Steam release, as one list. The in-game mod version stays 1.7.0.0 — updating raises no questions from the game about your saves.

New crash guards (all on by default, universal — they fire at an engine choke point and don't depend on any specific mod):

- **AI auto-resolve — skill XP.** A world-map crash (NullReferenceException at `DefaultSkillLevelingManager.OnPartySkillExercised`) when the game grants party skill XP and the party is broken/leaderless (a settlement/garrison party, or one left by a removed mod). Most often during background AI-vs-AI auto-resolved battles. That one grant is skipped and the game continues.
- **Renown to a clanless party.** A world-map crash (NullReferenceException at `GainRenownAction.ApplyInternal`) when renown is awarded to a party led by a clanless hero (a bandit or mod-spawned hero, a leaderless party, a clanless lord left by a removed mod). That one grant is skipped.
- **Save load — clan strength.** A save that wouldn't open (NullReferenceException at `Clan.UpdateCurrentStrength` during loading) because a leaderless party's first troop had broken skill data (large-overhaul troops such as ROT, or troops left by a removed mod). That clan's strength refresh is skipped; the save loads and the strength recalculates as you play.
- **Plus new diagnostic rules** — these crashes are now recognized automatically and point at the root in the report, not at shaders or drivers.

Clearer interface:

- **Mods tab** — listed in your launcher's order (load order), not a reshuffle. Problem mods are highlighted but no longer reshuffle the list.
- **Crash Fixes tab** — grouped into sections (Battle & missions, Campaign map, Saving & loading, Interface, The Old Realms); the TOR section is hidden entirely when The Old Realms isn't installed; the "Active: X of Y" counter is honest; the section header sits above its group. Also fixed a TOR fix that used to sit "unavailable" in the main list.
- **Mod-dependency audit** (System Tune-up tab) — rewritten in plain language: each finding is one short "what's wrong -> what to do" line.
- **The mod version stays 1.7.0.0** — updating raises no questions from the game about your saves.

---
## 2026-06-23 — New guards: a crash after capturing a town from companion training (TOR), and a universal "negative troop count" roster crash

- **New guard: a campaign-map crash after a town is captured, when The Old Realms ends a companion's training.** The game crashed (NullReferenceException in `SkillTrainerBehavior.LeaveTraining`) right after a settlement was taken by siege or rebellion. When a settlement changes owner, The Old Realms ends the "skill training" for every companion who was training there — and looks that hero up in your clan. If the companion is no longer in your clan by then (died, was captured, or was dismissed) yet the training record was still kept for him, the lookup came back empty, and trying to end training for a hero who no longer exists crashed the whole campaign. Worse, that stale record was never cleared, so every later siege or rebellion of the same town crashed the game again. The new "Companion-training crash guard (siege, missing hero)" fix on the Crash Fixes tab (on by default) catches this: ending training for the missing hero is simply skipped and the game continues. This is a bug in The Old Realms, not the Doctor itself; the guard is only active with TOR installed.
- **New guard (universal): a crash when something tries to remove more troops from a party than it has.** The game crashed (MBUnderFlowException) whenever some code asked a party's troop roster to remove more soldiers than were actually there — the troop count went below zero, which the engine refuses. This is a generic engine choke point: any mod that feeds a bad (negative) troop count hits it. The first observed case was The Old Realms' "free" Wood Elf (Asrai) dryad recruitment, where the dryad count was computed as "party size limit minus current troops" and went negative. Rather than patch each such mod one by one, the new "Troop-roster underflow crash guard (negative troop count)" fix on the Crash Fixes tab (on by default) catches it in the engine itself: the count is floored at empty (the troops are simply emptied, never negative), the operation completes and the game continues. Healthy parties are untouched. Does not depend on any specific mod.
- **Plus new diagnostic rules** — both of these crashes are now recognized automatically and point at the root (the training companion left your clan, or a negative troop count in the roster) in the report, not at shaders or drivers.
- **The mod version stays 1.7.0.0** — updating raises no questions from the game about your saves.

---

## 2026-06-19 — New guards: a crash while deploying troops for a siege, and an army crash from a leaderless party

- **New guard: a campaign-map crash from an army member party with no leader.** The game crashed (NullReferenceException in `DefaultDiplomacyModel.GetHeroesForEffectiveRelation`) on the hourly map tick while an army priced its member parties for a cohesion boost: the relation calc reads each party's leader hero, but one party had no leader at all — so the calc dereferenced the missing hero. This broken state comes from mods that spawn autonomous, hero-less map parties the AI later absorbs into armies (in this modlist: the RealmsForgotten suite / RFMonsters). The new "Army cohesion crash guard (leaderless party)" fix on the Crash Fixes tab (on by default) catches this: the leaderless party simply contributes no influence cost and the army keeps running. This is a third-party mod bug, not The Old Realms and not the Doctor itself.
- **New guard: a crash when you press "Deploy" in a siege.** The game crashed (NullReferenceException in `MovementOrder.IsApplicable`) the moment you press "Deploy" for an assault and the game auto-places your formations through the battle AI — before you even enter the fight. The cause is in the game itself: during deployment the AI re-checks each formation's movement order and reads its target (a siege machine, an enemy formation or a soldier) without checking that the target still exists. If a formation is still holding an order pointing at a target that has since gone (a destroyed machine, an emptied formation, a soldier removed between battle phases), the whole mission tick crashed and the assault never started. The new "Siege-deploy crash guard (stale formation order)" fix on the Crash Fixes tab (on by default) catches this: the stale order is simply dropped, the formation falls back to a default position, deployment finishes and the assault continues. Large mod lists that churn formations and reinforcements make this crash more likely. This is fragility in the game engine, not a bug in The Old Realms.
- **Plus new diagnostic rules** — both of these crashes are now recognized automatically and point at the root (a stale formation order during siege deployment, or a leaderless party in an army) in the report, not at shaders or drivers.
- **Scrollbars on the Crash Diagnosis tab.** Long crash explanations and the fix-step list no longer clip off the bottom: when there's more text than fits on screen, a scrollbar appears on the side so you can read the whole recommendation.
- **The mod version stays 1.7.0.0** — the update raises no questions from the game about your saves.

---

## 2026-06-16 — New guards: a world-map auto-resolve crash (from a removed custom-troop mod), and a save crash from a mod conflict

- **New guard: a world-map crash while auto-resolving AI battles, caused by a removed custom-troop mod.** If you installed a mod that adds its own troops (for example Special Troops Plus or FireArchers) and later removed it, the troops AI lords had recruited stay in your save as "dangling" entries (the game no longer knows what that soldier is). The engine constantly auto-resolves AI skirmishes across the map, and such a troop crashed the whole calculation (NullReferenceException) — that's the "every few minutes on the world map" tick crash. The new "Auto-resolve battle crash guard (broken troop)" fix on the Crash Fixes tab (on by default) skips that one strike and the battle resolves normally. Root fix: keep "Fix broken troops on save load" on, load the save and **re-save** — that scrubs the removed mod's leftovers from every party for good.
- **New guard: a save crash caused by a mod conflict.** The game crashed (ArgumentException "An item with the same key has already been added") right as it wrote a save, when one of your installed mods appended a key to the save's bookkeeping data that was already there. That broke every save — auto, quick and manual (for one player, only in Campaign; sandbox saves went through). The new "Save crash guard (duplicate mod metadata key)" fix on the Crash Fixes tab (on by default) drops the duplicate entry just before the save is written — the save completes and the rest of the save data is unchanged.
- **Plus new diagnostic rules** — both of these crashes are now recognized automatically and point at the root (a removed mod's dangling troops, or a mod conflict in the save data) in the report, not at shaders or drivers.
- **Fixed the Crash Fixes tab display: fixes for mods you don't have no longer look active.** Without The Old Realms, TOR fixes could occasionally show an "active" green checkbox even though they do nothing without TOR (there's simply nothing for them to patch). Such fixes now always read "Not needed here" — dimmed, checkbox off and non-clickable — regardless of whether the mod had installed its guards by the time you open the screen.
- **New "Enable all" / "Disable all" buttons on the Crash Fixes tab.** Turn every applicable fix on or off in a single click (fixes for mods you don't have are left untouched). Your choice is saved immediately.
- **Fixed a startup crash on Bannerlord 1.2.x.** On game 1.2.x the patch engine (Harmony) bundled with the mod is incompatible, and attempting to use it could crash the game shortly after the main menu. On 1.2.x the live anti-crash guards now switch themselves off automatically — while Crash Doctor's core (crash analysis, diagnosis, Tune-Up, reports) keeps working as usual, without Harmony. On 1.3.15 and 1.4.x everything is unchanged, guards stay active.
- **The mod version stays 1.7.0.0** — the update raises no questions from the game about your saves.

---

## 2026-06-15 — New guards: troops with "broken" data (no culture / upgrade list), a troop-training crash, and the retreat victory cheer

- **New guard: troops with corrupted data no longer crash the game (root fix).** In some setups certain troop types (seen on The Old Realms' troll units) "lost" their core data at runtime — their culture, upgrade list and battle equipment became empty. That crashed almost every calculation that reads them: wages, food consumption, auto-upgrade, training, assimilation, garrison XP and **auto-resolve combat** — each in its own place, one after another. The new "Malformed-troop crash guard (TOR)" fix on the Crash Fixes tab (on by default) repairs this at the single point every system reads that data: instead of an empty value it supplies a safe one (a fallback culture / an empty upgrade list / empty equipment). This stops the whole family of crashes at once, current and future. Read-only — your save is not modified.
- **New guard: a crash while training AI parties' troops.** The daily training-XP calculation crashed (NullReferenceException in the XP model) when it hit a troop with corrupted data. The new "Troop-training crash guard" fix isolates it: the affected party simply skips its training for that day and the game continues. A backstop to the root fix above.
- **New guard: an end-of-battle crash on retreat (victory cheer).** The game crashed (NullReferenceException in `AgentVictoryLogic`) when, as one side retreated, the engine picked which soldiers play a victory cheer and hit an AI soldier with no team (typically a summoned/raised unit that was never assigned a team). The new "End-of-battle retreat-cheer crash guard" catches this: one soldier just skips its cheer animation and the battle continues.
- **Plus new diagnostic rules** — all of these crashes are now recognized automatically and point at the root (corrupted troop data) in the report, not at shaders or drivers.
- **The "Support the author" button moved to the bottom-right corner** — it's now separate from the action buttons and out of the way.
- **The mod version stays 1.7.0.0** — the update raises no questions from the game about your saves.

---

## 2026-06-12 — New guards: a siege crash by a "leaderless" party, and a daily-tick crash during TOR's troop auto-upgrade

- **New guard: a campaign-map crash when a party with no leader hero starts a siege.** The game crashed (NullReferenceException in `BesiegerCamp.AddSiegePartyInternal`) right on the campaign map when an autonomous party with no commanding hero started besieging a fortification — typically such parties are spawned by Bandit Militias-class mods and similar. The base game never expects a leaderless party to besiege a settlement. The new "Siege crash guard (leaderless party)" fix on the Crash Fixes tab (on by default) catches this before the siege begins: the impossible siege simply doesn't start and the game keeps running. Normal lord sieges are untouched. Plus a new diagnostic rule — this crash is now recognized automatically and points at the culprit mod.
- **New guard: a daily-tick crash when The Old Realms auto-upgrades AI parties' troops.** The game crashed (NullReferenceException in `TORPartyUpgraderCampaignBehavior`) on the daily campaign-map tick: once a day TOR upgrades AI parties' troops to match their culture template, and if a party contained a "broken"/null soldier (a dangling entry left by another mod, or a save referencing a troop that no longer exists), the whole daily tick died together with the campaign. The new "Troop auto-upgrade crash guard (TOR)" fix on the Crash Fixes tab (on by default) isolates the problem to a single party: that party simply skips its upgrade and the game continues. Combined with the "Fix broken troops on save load" fix, the broken entry itself is removed on the next save load. Plus a new diagnostic rule.
- **The mod version stays 1.7.0.0** — updating raises no questions from the game about your saves.

---

## 2026-06-11 — System Tune-Up rollbacks fixed; the UI-screen guard works correctly and no longer conflicts with other mods; shader & pagefile advice only with The Old Realms; more accurate save tools; safer troop auto-cleanup; big-map freezes fixed; new reinforcement-spawn battle guard; fewer false alarms

- **The UI-screen crash guard now works correctly and no longer conflicts with other mods.** This "don't crash the game because of another mod's UI error" protection used to, due to an internal bug, really wrap only the inventory screen. It now covers the game's own screens — encyclopedia (list and pages), inventory, quest log and recruit panel — and only catches errors that originate in the game's own UI code, stepping aside when the error came from another mod (UIExtenderEx-based mods like BetterHUD or BetterCore) so it never masks that mod's half-applied change. It also installs only when you enter a game session, when everything is ready — loads work and the guard keeps full coverage. You can keep it on with no side effects.
- **Crash Doctor's own guards can no longer take the game down.** Every one of the mod's interceptors and UI buttons was hardened: if something goes wrong inside Crash Doctor itself, it logs it quietly instead of dragging Bannerlord down with it.
- **Shader & pagefile advice only when The Old Realms is installed.** The "build shader cache", "enlarge the pagefile", "raise the GPU timeout (TDR)", "relocate the TEMP folder" and "fix TOR-incompatible engine_config values" cards exist because of TOR's huge custom shader set. Without TOR (on vanilla or another modpack) the game doesn't need them — so they no longer show up and nag there. The manual "Clean shader cache" button stays available to everyone (it's still useful after a driver change).
- **New: offer to close the game to apply.** After clearing the shader cache or relocating the TEMP folder — changes that only take effect once the game restarts — Crash Doctor now offers to close Bannerlord right away to apply them.
- **Saves tab: far less false panic.** The red "load will very likely crash" verdict used to fire over any missing or disabled mod — even a cosmetic one or a translation. It's now reserved for mods that actually store save data (Banner Kings, PlayerSettlement, Dramalord, etc.), whose removal really does crash the load. Every other mismatch is now an amber "the game will warn, but the save should load — back it up to be safe."
- **The automatic broken-troop cleanup no longer touches living troops.** The on-load cleanup could mistake a perfectly fine third-party unit that simply has no culture assigned for a "broken" entry — and silently delete such troops from parties. An entry is now removed only when the unit truly no longer exists for the game (it is gone from the game's object registry), and every removal is logged by name in the mod's log.
- **New guard: battle crash when reinforcements arrive.** The game crashed (ArgumentOutOfRange in ColumnFormation) when reinforcements spawned into a column formation with no soldiers left at its head — typical with marching-reinforcement mods (Immersive Battlefields) and the column order from RTS Camera. The new "Reinforcement-spawn crash guard (column formation)" fix on the Crash Fixes tab makes the troops use the default spawn position instead of crashing. Plus a new diagnostic rule — this crash is now recognized automatically.
- **Campaign-map stutter from logging is gone.** With broken parties present in a campaign, Crash Doctor's guards fired for each of them every in-game hour and hit the disk every single time — on big late-game maps that caused visible freezes. Repeated log entries are now folded together: the first one is written in full, then once a minute a single line with a repeat counter.
- **The "Open folder" button is now "Crash report".** It was unclear which folder it opened; now it's obvious — the folder with the ready-to-send report for that crash (report.txt) you can forward to support.
- **System Tune-Up rollbacks fixed.** Three serious bugs: rolling back the pagefile change without a surviving backup could leave Windows with **no pagefile at all** — it now correctly restores "Windows-managed size"; the "TDR delay" and "Game DVR" rollbacks, when run after a game restart, used to *delete* your previous registry values instead of restoring them; and a failed rollback made the Rollback button disappear forever — the entry now stays, so you can retry.
- **Saves: Russian and Chinese mod names read correctly.** Reading a save's header used to blank out all non-Latin characters — on game 1.2 (where the save stores mod *names*, not IDs) this broke mismatch checks and mod-wiping for mods with Russian/Chinese names. Names are now read as-is. Also: the save's creation date is no longer shifted by your timezone, and unusual header values no longer cut the header read short.
- **Victory-cheer protection reworked.** Catching this failure "after the fact" is impossible on the game's modern runtime — the mod now checks each soldier BEFORE the animation and simply skips the cheer for a broken (already-removed-from-battle) one. The game continues; everyone else cheers as usual.
- **The Mods tab no longer comes up empty.** If the game doesn't return its installed-module list (seen on 1.4.5), the mod now scans the Modules folder itself.
- **Shader-cache cleanup is quieter and safer.** No more hidden "file in use" system dialogs behind the fullscreen game (it looked like the Apply button froze). And if the shader folder is a junction link (multi-version launch setups), only its contents are deleted — the link itself is preserved.
- **Save cleaning: status messages in all five languages + anti-freeze.** Save Cleaner progress and errors used to show in Russian only. Backup and the built-in clean now have a 90-second watchdog — the window can no longer get stuck "working" forever.
- **The rollback-result pop-up speaks your language.** Six strings ("Rollback done", "Reboot needed", etc.) were missing from the translations and always showed in English.
- **Fewer false alarms.** Folders like `C:\Obsidian` are no longer mistaken for an OBS overlay; optional mod dependencies no longer count as "missing"; the same crash (spell cast from the RTS camera) no longer gets two verdicts at once; and the Load Order card no longer proposes moving unknown mods above TOR_Core.
- **Scheduled reboot — 5 minutes instead of 60 seconds.** The "reboot required" card now gives you time to save and plainly says how to cancel the reboot (`shutdown /a`).
- **Check marks and statuses render correctly.** The "✓/✗" marks in History and the wipe list were replaced with symbols the game font can draw (they used to show as "?"). System Tune-Up history titles are now translated into Chinese/Turkish too.
- **Clipboard copying is now reliable** (a save's mod list) — and the mod honestly tells you when a copy didn't go through.
- **Internal reliability fixes:** thread races in the save-cleaning window, crash-date parsing on non-Latin Windows locales, time limits on rule regular expressions, the "max crashes shown" setting now actually applies, and more — the result of a full code audit.
- **The mod version stays 1.7.0.0** — the update raises no save-compatibility questions from the game.

---

## 2026-06-10 — One install runs on game 1.2 / 1.3 / 1.4; works without Steam; Crash Doctor loads last; fewer false alarms; "Download Harmony" buttons

- **One install — three game versions (1.2.x, 1.3.x, 1.4.x).** Crash Doctor now detects your Bannerlord version at startup and loads the matching build. The mod works on the older 1.2.x as well as 1.3.15 and 1.4.5 — from the same subscription, with no version-specific downloads. Previously the single build wouldn't start on 1.2. On load the mod confirms, in one short line, which version it detected and that it loaded successfully.
- **Works without Steam.** If your game or mods were installed manually (not via the Steam Workshop), the false "duplicate mod (game + workshop)" warnings are gone: a manual install used to make the mod wrongly count every module twice and show a long "duplicates" list. Non-Steam installs are now recognised correctly.
- **Crash Doctor places itself at the very bottom of the mod list.** The mod declares that it loads after everything else (including LoreHardcore and the Russian translation), so its checks see the final state of your whole setup. No more dragging it down by hand in the launcher.
- **In-mod "Download Harmony" buttons.** On the "Crash Fixes" tab, where there used to be only a "you need the Bannerlord.Harmony module" note, there are now two buttons — **Download Harmony (Steam)** and **Download Harmony (Nexus)**. The Steam button opens the module's page right in Steam (one-click Subscribe); the Nexus button opens it in your browser (handy if your game isn't the Steam build). The link is picked for your game version automatically: Harmony comes in two builds (a separate one for 1.2.x and the current one for 1.3/1.4, which won't run on 1.2) and the mod sends the button to the matching one.
- **Crash Fixes tab: same layout on every game version.** The "only for mods you don't have" section now always sits at the bottom. On game 1.2 it used to jump to the top and confuse people — the tab layout is now identical on 1.2, 1.3 and 1.4.
- **Saves tab is now correct on game 1.2.** It used to flag EVERY save on 1.2 with a red "critical mismatch — almost certain to crash on load", even when all the needed mods were enabled. Cause: on game 1.2 the save records module *names*, while 1.3+ records module *IDs*, and the mod only compared by ID — so no save's mod ever "matched" an enabled one. Names are now matched to IDs correctly, so on 1.2 only genuine mismatches remain. No change on 1.3/1.4.
- **Mod-removal-from-saves — the list now reflects the save itself (on every game version).** The wipe window reads the mod list straight from the loaded save's header — exactly what the game shows on the load screen. So a wiped mod disappears from the list on 1.2, 1.3.15 and 1.4.5 (previously on 1.3/1.4 it lingered in an internal accumulating list, and on 1.2 the window showed all your installed mods instead). Also fixed on 1.2: every mod wrongly showed "not loaded", and a wiped mod's name used to reappear in the save after a restart. If the loaded save's name can't be determined, the window plainly says it's showing installed mods, not the save's contents.
- **The save-tools window pauses the game.** While it's open the campaign is paused, and your previous speed is restored on close — the world doesn't keep moving while you inspect or clean a save.
- **New fix: TOR audio crash (missing library).** If you don't have ButterLib installed (or your game's .NET runtime is damaged), a TOR music event could crash the game right on the map — the sound library (`System.Memory`) couldn't load, and TOR doesn't ship it itself. Crash Doctor now catches this: the sound is simply skipped and the game continues. And if such a crash already happened, the analyzer explains the real cause (a missing library) and how to fix it: verify the game files on Steam, reinstall the .NET runtime, or install ButterLib. New row "Audio-load crash guard (TOR)" on the Crash Fixes tab (on by default).
- **Recognises the .NET-finalizer crash on starting a new game.** If a new game crashes with a memory-access error in the engine's finalizer (TaleWorlds.DotNet), the analyzer now explains it's a random native glitch in the base game — not shaders, not a specific mod — and suggests simply retrying.
- **Fewer false alarms in System Tune-Up.** The Game DVR card, the "orphaned heroes" check and the "hero-template bloat" check no longer light up as "needs action" on healthy setups. The free-space check now looks at the Windows system drive instead of hard-coding C:.
- **Shader-cache cleanup no longer freezes the window.** The one-click forced cleanup now runs in the background with a progress indicator — the game no longer appears frozen while it works.
- **Safety-net pop-ups in Traditional Chinese.** For 繁體中文 players, the "Crash Doctor prevented a crash" pop-ups now show in Traditional Chinese (these messages previously stayed Simplified).
- **The mod writes no temporary scripts to disk.** All administrator-level actions now run inline, without creating temporary `.ps1` files (some antivirus tools reacted to that). Plus a set of internal reliability fixes from a code review.
- **Card / SBP payment in the "Support the author" window (Russian locale).** The popup now has a **"Card / SBP"** button that opens a payment page in the browser. Shown only when the game is set to Russian.
- **Mod version bumped to 1.7.0.0.** On saves made with the previous version the game will ask once "Crash Doctor changed version, load anyway?" — click yes, it's safe: the mod stores nothing in the save, so no data can be lost.

---

## 2026-06-07 — New fix: save-load crash from a broken encounter; removed the "swallow a specific mod's errors" option

- **New fix: save-load crash from a broken encounter.** If a save was made during a battle / siege / settlement entry and that "encounter" state didn't restore on load, the game crashed right on loading — the save wouldn't open at all. Crash Doctor now catches this and gently returns you to the campaign map instead of crashing. New row "Save-load crash guard (broken encounter)" on the "Crash Fixes" tab (on by default), plus a clear analyzer verdict advising "load an earlier save".
- **Removed the per-mod "swallow errors" option.** The Settings tab had a checklist of installed mods: ticking one wrapped that mod's in-battle code in an error guard. The problem is that for mods which drive unit models, that wrapper **broke character models** — soldiers froze in a T-pose or looked flipped, even when no error was thrown. It was a common complaint and the occasional crash it prevented didn't justify it. The feature and its entire UI are gone. Per-fix crash protection on the "Crash Fixes" tab, crash analysis and "System Tune-Up" work exactly as before.

---

## 2026-06-06 — Traditional Chinese (繁體中文); recognises the War Sails crash caused by the "Faster Ships" mod; new "possible culprit mod" button; the mod loads even without Harmony

- **New language: Traditional Chinese (繁體中文).** The whole mod — UI, crash verdicts, Tune-Up cards and hints — is now available in Traditional Chinese (Taiwan vocabulary), in addition to English, Russian, Simplified Chinese and Turkish. Pick it in the game's language settings.
- **Recognises the War Sails crash caused by the "Faster Ships" mod.** When the game crashes on the world map inside the War Sails naval DLC code (ship visuals), the analyzer now explains that the real cause is the third-party **Faster Ships** mod, whose file corrupts the ship-hull data (missing required fields such as `map_visual_scale`/`mission_ship`). Advice: remove Faster Ships, keep the DLC itself.
- **New "Show possible culprit mod" button.** On the Crashes tab, next to "View stack & evidence". If the game log contains a mod whose data failed the game's own validation, the doctor gently points it out — "the crash is possibly linked to this mod" (with the file name and the list of broken fields) and how to confirm. The button only appears when there is something to show.
- **The mod no longer takes the game down without Harmony.** If the Bannerlord.Harmony module is disabled, Crash Doctor could previously crash the game at startup — it now loads in observe-only mode (live fixes auto-disable) and the game starts normally. In that mode the "Crash Fixes" tab is disabled, since it manages live patches.

---

## 2026-06-05 (hotfix 2) — Removed a dead donation link

- **Removed a dead donation link.** The "tip the author (RU bank cards)" line in the "Support the author" popup pointed to a broken page — it's fully removed from the mod. The popup is also a bit more compact.

---

## 2026-06-05 (hotfix) — Fixed a crash when casting spells from the RTS / free camera (RTS Camera mod); added a dedicated toggle for this fix and analyzer recognition of the crash

A targeted hotfix for a reported crash: the game crashed when a spell was cast while in the RTS / free (commander) camera.

- **New fix: spell-cast crash from the RTS / free camera (TOR + RTS Camera).** When you cast a spell while in RTS Camera's commander view, that mod detaches control from your hero — and TOR's magic was routed into the internal AI-wizard path, which lacked your hero's data and crashed the battle. It's now intercepted: the spell is cast as your hero and the battle continues.
- **A dedicated toggle on the "Crash Fixes" tab.** The fix is a new row "Spell-cast crash guard — RTS/free camera (TOR)" with a checkbox, description and status; on by default. Shown only when TOR is installed.
- **The crash is now recognized by the analyzer.** If such a crash already happened, the Crashes tab gives a plain verdict with the cause, a workaround and a "this is not shaders/driver" note, instead of a raw stack trace.
- **Workaround without updating.** Before casting a spell, leave the RTS / free camera and take direct control of your hero — it's casting while "detached" that triggers it.

---

## 2026-06-05 — The mod no longer touches your antivirus (the Windows Defender exclusions feature is fully removed); the "swallow errors from a specific mod" list now shows only mods that actually need it and resizes to fit their count; a batch of reliability fixes after a code review

The headline of this release is **transparency and trust**. We fully removed the feature that could add the game's folders to Windows Defender exclusions. Plus the per-mod list on the guards tab is tidied up and a batch of reliability fixes landed.

- **The mod has nothing to do with your antivirus anymore.** There used to be a card under "System tune-up" that — at the player's request, with an admin prompt — could add Bannerlord's folders to Windows Defender exclusions so the antivirus wouldn't fight shader compilation. That feature is **fully removed from the mod**: Crash Doctor no longer adds, reads, or removes antivirus exclusions in any way. Antivirus configuration is entirely the player's call. (If anyone scanned the mod's files and saw mentions of touching Defender exclusions — they're gone now: none of that code remains in the build.)
- **The "swallow errors from a specific mod" list now shows only relevant mods.** This option intercepts errors *in battle* (in scene/mission code). So the list now shows only mods that actually have battle code worth guarding. Pure-XML, UI-only and balance mods (and mods disabled in the launcher) no longer clutter the list — enabling them there did nothing. If there are no eligible mods at all, instead of a blank area you get a clear "nothing to intercept here, and that's expected" message.
- **The mod-list card resizes to fit the mod count.** The block used to be a fixed height, leaving a big blank area below 1–2 mods. Now the card height grows with the number of mods, and a long list (8+) gets a scrollbar — no empty gap and no full-screen wall.
- **Fixed the checkbox in the "models may break" warning popup.** Unchecking a mod in the warning no longer enables it "anyway." The popup no longer shows up twice. And if a mod has nothing to intercept, the mod says so honestly instead of pretending it turned something on.
- **Clearer statuses on the "Crash Fixes" tab.** A fix that simply isn't needed on your setup (no matching situation) is now marked with a neutral "not needed here" instead of an alarming "required mod missing." The red "install error" mark only shows when a fix genuinely failed to install, not when it's just out of place.
- **More accurate verdicts for "code crashes."** The detection rule was tightened: it now matches both the crash location and the exception type together — less chance of a wrong verdict on a similar-but-different crash.
- **Clean migration of an old setting.** If you previously turned off the global "NRE safety nets" switch in Settings (removed last release), your choice is now carried over to the new fixes list automatically — the matching guards stay off, just as you wanted.

---

## 2026-06-03 — New "Crash Fixes" tab: see every anti-crash guard, toggle each one on/off and see its live status; two new fixes (mounted-unit battle crash in TOR and prisoner auto-sell crash in towns); "fix broken troops on save load" moved in with the other fixes

The headline of this release is a **new "Crash Fixes" tab** that shows everything the mod does against crashes and lets you turn any single fix off. Plus two new crash interceptions from reported crashes.

- **New "Crash Fixes" tab.** A list of every anti-crash guard: each has an on/off checkbox, a plain-language "what it is and why" description, and a live status (**Active** / **Off** / **Skipped — required mod not loaded** / **Install error**). All on by default. Why it matters: first, you can see at a glance how much the mod actually does; second, if one of our own fixes ever gets in the way on your setup, you can switch off just that one in a single click without touching the rest.
- **New fix: mounted-unit battle crash (TOR).** On some TOR versions the mount-speed status effect read an unfilled base value and the game crashed in battle — repeatedly, every frame. It's now intercepted and the battle continues. Newer TOR versions already fixed the root cause themselves, so for those players the fix simply sits idle and gets in the way of nothing.
- **New fix: prisoner auto-sell crash in towns.** When an AI party entered a town and auto-sold prisoners, a desynced prisoner roster could drive a count below zero and crash the game on the campaign map. It's now intercepted — the party just skips that one sale and the game continues.
- **Both crashes are now recognized by the analyzer.** If such a crash already happened, the Crashes tab gives a plain verdict with the cause and a "this is not shaders/driver" note, instead of a raw stack trace.
- **"Fix broken troops on save load" moved from Settings to the Crash Fixes tab.** It's effectively the same kind of crash fix (it removes broken troops the AI would crash on during save load), so it now sits with the other fixes. It's no longer in Settings.
- **Fixes show "Active" immediately.** Previously, when the screen was opened from the main menu (before a campaign loaded) the fixes looked inactive until you clicked a checkbox. They now activate and show the correct status as soon as the tab opens.
- **The "System Tune-up" tab no longer hangs on open.** Opening it could freeze the game for 3–6 seconds (a slow permissions check and a walk of the `%TEMP%` folder ran in a single frame). The tab now opens instantly, immediately shows "Please wait — checking your system…" with a **progress bar** that fills smoothly, and the result cards appear when it finishes. The heavy checks are cached, so re-opening the tab is instant.
- **Warning on "swallow a specific mod's errors".** For some mods, wrapping their code breaks character models (soldiers freeze in a T-pose or appear flipped). There's now a clear warning above the mod list: if your models break after ticking a mod, untick the mods one by one to find the culprit and leave it off — the models recover.

### More detail: why the "Crash Fixes" tab

Crash Doctor has long shipped a set of "safety nets" — small interceptions of the most common crashes (dangling units left by other mods, end-of-battle crash, save-load crash from an orphaned garrison, etc.). They used to be controlled by one master switch in Settings with no visibility into what was actually running. Now each fix is its own row with a checkbox, a description and a status. That's both trust (you see how much the mod does) and a safety valve against our own mistakes: if a specific fix turns out wrong on someone's setup, they disable just that one rather than all protection. The old "NRE safety nets" master switch was removed from Settings — the tab itself replaces it.

---

## 2026-06-02 — Crash Doctor now catches a "code crash" and names the culprit itself (even without ButterLib/BetterExceptionWindow), Bannerlord 1.3 and 1.4 support, works without the Harmony module, fixed RAM / pagefile / GPU on newer versions, the enchant-a-book window (TOR) is unblocked, fixed a false "mod missing" on the saves tab, crash cleanup also clears our own reports

The biggest release since the May fixes. The headline: Crash Doctor now **captures "code crashes" (.NET exceptions) itself and names the culprit mod**, the way ButterLib / BetterExceptionWindow do — but without them. On top of that the mod learned to run on several Bannerlord versions (1.3.x and 1.4.x) and to load without the Harmony module, and a pile of Tune-Up cards that silently broke on newer game versions are fixed.

- **Crash Doctor catches a "code crash" and names the culprit itself.** Previously, when a mod's code threw (.NET exception), Crash Doctor might suggest "rebuild your shaders" — which never fixes that kind of crash. The mod now captures the exception itself (the way ButterLib / BetterExceptionWindow do, but **without needing them, or BLSE**), works out the game subsystem and the **culprit mod**, writes a readable report into its own folder (ready to send to the developer), and on the Crashes tab gives the honest verdict: "this is a code bug, shaders/driver won't help — send the report to the developer." If your last session ended in such a crash, a one-time reminder appears at the main menu.
- **Bannerlord 1.3.x and 1.4.x support.** The mod adapts to the running game version at runtime: the things that differ between versions (the main-menu button, opening the Crash Doctor screen, the installed-mod list, working with a save's module list, some Tune-Up checks such as late-game health) are now resolved live instead of being baked to one version. Features a given version doesn't have are hidden cleanly rather than crashing. (Versions 1.2 and the early-access e1.x line are not supported.)
- **Works correctly without the Harmony module.** The live protections (anti-crash safety nets, UI-error guard, Save Cleaner, "swallow a specific mod's errors") need the Bannerlord.Harmony module enabled — without it they're disabled automatically, removed from Settings, and a one-time notice is shown at the main menu. The core — crash analysis, Tune-Up, reports, the screen — loads and works regardless. Enable the Harmony module and the protections come back.
- **Fixed a false "mods are missing from the system" on the saves tab.** A mod that's actually installed could be flagged as "missing". Presence is now cross-checked against three sources (loaded mods + on-disk mods + the launcher list): loaded → not flagged; on disk but disabled → "enable it" instead of "missing".
- **The enchant-a-book window (TOR) is unblocked.** Our use-item safety net was stopping the hero-selection window for enchanting a book from opening (the mod swallowed the exception as "crash prevented"). The safety net is retuned so it no longer gets in the way: the window appears as it should.
- **Correct RAM amount detection.** On newer game versions the memory card showed, for example, "15 GB" instead of 16 and could needlessly warn "TOR needs 16 GB+". The amount is now detected correctly — up to the real installed DIMM size.
- **No false "configure a pagefile" recommendation.** On newer game versions reading the pagefile settings failed, and the card asked you to create one even when it was already configured. The settings are now read reliably and the card shows the real state.
- **GPU and pending-reboot detection work again.** Graphics-card info (model, driver, VRAM) and the "a reboot is pending" check stopped working on newer game versions — they're read without failures now.
- **Crash export flags "crash NOT recognised" prominently.** When Crash Doctor finds no match in its known-crash catalogue, the exported report now says so up top — a new signature that needs a human to look at — so those cases reach the developer instead of being lost.
- **The Mods tab flags the known BetterExceptionWindow + ButterLib conflict.** This pair is often installed together and fights over the same hook; the mod now highlights that combination specifically.
- **"Clear crashes" now also removes Crash Doctor's own reports.** Cleanup used to touch only the game's dumps, so the crashes the mod itself captured (with the culprit analysis) survived and reappeared in the list. They are cleaned too now — to the Recycle Bin, with the same "keep last 3" rule.
- **The per-mod "swallow a specific mod's errors" list is populated again.** On newer game versions it was empty (the old way of enumerating mods stopped working). Installed mods are now found directly and show up in the list again — you can pre-select the ones you want.
- **The mod shows in the launcher again on supported versions.** Removed the hard version requirement in the mod's description that could hide it from the list on some versions.
- **More Chinese and Turkish.** The "bad GPU driver" card and several messages are now fully localised in 简体中文 and Türkçe.

### More detail: how the "code crash" capture works

Most Bannerlord crashes are either hardware / driver / shader problems (which Crash Doctor already diagnosed from the logs) or **a bug in some mod's code** (a .NET exception). The second kind shows up in the game logs as a bare `0xE0434352` code with no detail, and the mod could previously be misled toward shader advice.

Crash Doctor now installs its own handler (on the same boundary ButterLib / BetterExceptionWindow hook, without fighting them and without requiring them): at the moment of the crash it captures the .NET stack, works out the game subsystem and **the mod whose code threw**, and writes a compact report into its own folder (ready to send to the developer). On the Crashes tab such a case gets a high-priority "this is a code bug" verdict instead of generic shader advice. If the previous run died this way, a one-time reminder pops at the main menu.

### More detail: why the fix touched RAM, pagefile and GPU at once

Modern Bannerlord versions moved to a new runtime (.NET) where the old system way of reading hardware and Windows info (WMI) no longer works and throws an error. Because of that, several Tune-Up cards got wrong data at once: RAM was under-reported, the pagefile "couldn't be read", the GPU "wasn't found". All of those checks were switched to methods that work on the new runtime — so the data is correct again.

---

## 2026-05-31 — Fixes: a save with a broken garrison no longer crashes on load and repairs itself, removing a mod from a save actually drops it from the save's record, scrollbars are draggable again and no longer overlap data, base-game modules removed from the save-cleaning list, the mod analyser no longer flags disabled mods

A round of fixes:
- **a save with a "broken garrison" no longer crashes on load.** If a save still held a garrison with no town or castle of its own (the settlement disappeared during the campaign, or because the mod set changed between sessions), the game crashed to desktop on every attempt to load that save — during the clan-strength calculation. Crash Doctor now keeps the game from crashing there and, on entering the campaign, removes the broken garrison itself; once you re-save, the save is clean for good. This crash is now also recognised in the analyser, with the cause and the steps;
- **"Remove a mod from a save" now actually drops the mod from the save's record.** Previously the mod's name (e.g. a translation pack) stayed in the save's module list after cleaning, so it looked like nothing had happened. Now the wiped mods' names are removed from the save's record (and from the game's "this save was made with mod …" warning), and the result window honestly reports how many objects were actually removed — and says plainly when a mod stored no data in the save (a translation or content mod);
- **scrollbars are draggable with the mouse again and no longer overlap data.** On every Crash Doctor tab (and in the save-cleaning window) the scrollbar can be dragged with the mouse again, and it no longer covers the cards and lists;
- **base-game modules removed from the save-cleaning list.** A casing bug let a base-game module (Sandbox) show up in the "remove a mod from a save" list — wiping that would have destroyed the save. Base-game/infrastructure modules are no longer shown there at all, plus a guard prevents wiping them even if one slips through;
- **the mod analyser no longer flags disabled mods.** The Mods tab used to check patch conflicts, dependencies and load order across every installed mod — including ones disabled in the launcher that the game never loads — so a disabled mod could get a red "conflict" or "missing dependency" badge even though it isn't running and can't cause anything. Those checks now run only on enabled mods; disabled ones show as "off" with no false badges.

### More detail: crash when loading a save with a settlement-less garrison

In Bannerlord every garrison always has its own town or castle. If that settlement
went away during play (or because the mod set changed between sessions) while the
garrison party itself stayed in the save, then on load the game — recomputing every
clan's strength — reaches for the missing settlement and **crashes to desktop**. It
crashes at the same spot every time, not randomly. This is a crash in the game's own
code over corrupted save data, not a Crash Doctor or TOR bug.

Crash Doctor now guards that spot: instead of crashing, the load goes through, and
right after you enter the campaign the mod finds the orphaned garrison and removes it
cleanly. Just **save once** after loading and the problem is gone from the save for
good. If you'd rather have a clean save with no edits, you can instead load an earlier
save from before the problem appeared.

---

## 2026-05-26 — Fixes: characters no longer lie on their side, GPU crashes recognised more precisely, no false mod-conflict warnings, GPU driver cache card no longer sticks, false save mismatch on translation version bumps, crash logs preserved during cleanup, clear message for log-less crashes, export now attaches ButterLib logs

A round of fixes:
- **the GPU driver cache card no longer sticks on screen.** On large NVIDIA caches (2+ GB) the "clear GPU driver cache" card used to stay up after you pressed Clear and ask you to press it again — even though the driver holds those files open and they can't be deleted while the game runs. The card now appears only when there are real driver-crash markers in the logs, not just because the cache is large;
- **the Saves tab no longer raises a false mismatch.** A translation mod version bump (e.g. a localisation pack) or a minor mod update is no longer flagged as incompatible — only version changes that can actually break a save load count;
- **crash cleanup no longer deletes the files needed for diagnosis.** Clearing old crashes (while keeping dumps) used to strip the engine logs out of the folders, and the crash could no longer be recognised afterwards. Crash logs are now always preserved through cleanup;
- **a log-less crash is now explained in plain words.** If the game didn't manage to write logs (or they were already sent through the in-game reporter), Crash Doctor says "this crash folder has no engine data, nothing to analyse" instead of asking you to send an empty bundle;
- **crash export is more useful.** The bundle now also includes ButterLib logs — they carry the detailed error record that shows which mod caused the crash. This makes crashes that used to look like an "opaque exit" much faster to diagnose;
- **characters no longer "lie on their side".** If you accidentally enabled per-mod error protection for a base-game module (e.g. Sandbox), every character lost its animation and rendered in a broken sideways pose. Base-game/infrastructure modules are no longer offered in the protection list at all, and if such a box was already ticked the mod clears it automatically on launch;
- **GPU crashes are recognised more precisely.** Added detection of the engine's device-lost popup (lock_texture / GetDeviceRemovedReason) and a dedicated diagnosis for the common 4 GB-card case where the shader cache was never built and the game recompiles shaders every launch — with step-by-step advice;
- **no more false mod-conflict warnings.** Crash Doctor itself and infrastructure mods (Harmony, ButterLib, MCM and the like) are no longer tagged with a "patch conflict" badge — they used to scare players even though there was no real conflict.

---

## 2026-05-22 — Crash prevention for AI hourly tick, issue completion and save load, hybrid-graphics laptop GPU pin, pagefile respects manual split configs and keeps a small entry on C:, hero template inflation card + Ironman save backup, smarter terrain-shader crash advice, dedicated card for AMD RX 9000 driver regressions, new rule for the character-creation Back-button crash

Several changes landing together:
- **a new crash-prevention layer for the AI hourly tick and issue completion**: Crash Doctor catches four typical crashes (wage / food consumption / AI hourly tick / alternative-solution issue completion) when another mod left a "dangling" unit in a party's roster or in an issue's sent-troops list, and surfaces an in-game banner telling the player the crash was prevented;
- **new save cleanup on load**: when you enter a campaign, Crash Doctor walks every party, settlement and active issue and removes broken troop entries (units that no longer exist), before the next AI hourly tick or day rollover would NRE on them;
- two new toggles in the **Settings** tab (both **default ON**) — either protection can be disabled individually if it conflicts with another mod;
- **the Settings tab now scrolls** — with all the new cards added, the lower ones used to slip below the viewport on smaller resolutions;
- a new Tune-Up card for hybrid-graphics laptops (Intel integrated + NVIDIA / AMD discrete) that pins Bannerlord onto the discrete GPU in one click;
- the pagefile card now sees manual split configs (small pagefile on C: + big one on D:) and stops nagging about a rebuild that is already done, plus the card's own Apply logic keeps a small entry on C: instead of moving everything to another drive (so kernel memory dumps still work);
- the "Free up disk space" card drops the C: threshold from 50 GB to 20 GB when the pagefile already lives on a non-C: drive — there is no pagefile growth on C: to make room for;
- a Save Health card for mod-spawned hero template inflation with a per-template cleaner, plus safe save cleanup in Ironman mode;
- two refinements for terrain shader crashes (Missing shader from sack: pbr_terrain): a dedicated diagnosis for the AMD RX 9000 / RDNA 4 driver regression, and a split of the "rebuild shaders" advice into "cache never built" vs "sack file corrupted";
- the "rebuild shader cache" card no longer pops on harmless graphics settings (resolution, FXAA, post-processing etc.);
- a new diagnosis rule for the crash on pressing **Back** from the TOR character-creation screen (typical conflict with another mod patching the same screen).

---

### New: crash prevention for the AI hourly tick and issue completion

Every campaign hour the AI tallies wages and food for every party on the map
and decides where each one should move next. Once per in-game day the engine
completes active issues that the player sent troops to solve with the
"alternative solution" option (Lord Needs Garrison, Caravan Ambush and the
like). If **another mod** removed a character incompletely — leaving a
"dangling" entry of that character in some party's roster or in an issue's
sent-troops list — the next tick tries to read a unit that no longer exists
and **crashes to desktop**. The crash log usually shows
`NullReferenceException` somewhere inside `TORPartyWageModel.CalculateCharacterWage`,
`TORMobilePartyFoodConsumption`, `AiPatrollingBehavior.AiHourlyTick`, or
`IssueBase.AlternativeSolutionEndWithSuccess` under `IssueManager.DailyTick`.

Crash Doctor now wraps all four sites with a safety net. When it catches one:
- For hourly AI ticks: the offending party **skips that single hour** on the
  campaign map (no wage / no move decision for this tick) and the game keeps
  running.
- For issue completion: before the engine touches the broken list, Crash
  Doctor **silently scrubs the "dangling" troops** from the sent-troops
  roster — the issue completes normally. If anything still slips through,
  the day tick survives and the issue will retry tomorrow on the now-clean
  list.
- A **yellow toast** appears in the bottom-right —
  "Crash Doctor: prevented a crash while calculating party wages. The game
  continues." (or the equivalent for issue completion) — so the player sees
  the mod worked.
- Diagnostic details (party name, leader, roster size, issue ID, what
  exactly threw) go to `crashdoctor.log` — enough to file a useful bug at
  the offending mod's author.

The protection is **generic** — it works in any mod, not just The Old Realms.
Inside TOR it catches the most common scenario: another mod spawns a temporary
hero, drops it into a foreign party (as a caravan escort lead, a recruitment
candidate, etc.), then deletes the hero without scrubbing the roster.

The **"NRE safety nets (wage / food / AI tick)"** toggle in Crash Doctor →
**Settings** is **ON by default**; turn it off if it conflicts with another
mod that patches the same methods.

---

### New: dangling-troop cleanup on save load

Same root cause as the safety net above (a "dangling" unit left behind by
another mod), but caught **before** the game has a chance to crash. When you
load a campaign, Crash Doctor walks every party, settlement **and active
issue** (troops you sent to solve an issue with the alternative-solution
option) on the map and removes troop entries whose **underlying character
no longer exists** (`Character == null` or the character lost its culture).

If anything was found and cleaned, a **green toast** appears in the bottom-
right: "Crash Doctor: cleaned N broken troop entries — your save is protected
from a potential crash." If everything was clean, nothing is shown and
nothing is written to the log.

Why this needs to be separate from the AI safety net: some saves have so
much accumulated junk that the crash hits **before** the first AI tick — for
example when the game tries to compute total party strength right after
load. Cleaning before the ticks start removes that wave.

The **"Dangling troop cleanup on load"** toggle in **Settings** is **ON by
default**. Changes take effect on the next save load, no game restart needed.

---

### Improved: the Settings tab now scrolls

With two new toggles added in **Settings**, the total card count is up to six
(plus the "Per-mod error swallowing" block with its scrollable mod list). On
standard and lower resolutions the bottom cards used to slip below the visible
area.

The settings cards now **scroll vertically** — a scrollbar appears on the
right, matching the System Tune-Up tab. The section header stays pinned at
the top. Each card keeps its full size and hint text, nothing was trimmed.

---

### New: diagnosis rule for the character-creation Back-button crash

The rule library gained `tor.character_creation_back_crash` — catches the
crash when the player presses the **Back** button on the TOR character-
creation screen at the start of a new campaign. The crash is a
`NullReferenceException` somewhere inside `CharacterCreationContent`, with
no obvious mod name on the stack.

The new diagnosis card explains that the usual culprit is another mod patching
the same character-creation screen (incompatible careers / cultures /
archetypes edits) and advises temporarily disabling that mod's career patches
to get past the screen. In most cases one launch without the offending mod is
enough to identify it — the player then re-enables the mod and finishes
character creation without hitting Back.

---

### New: pin Bannerlord to the high-performance GPU on laptops (Tune-Up card)

A new card shows up in **System Tune-Up** when:
1. The PC has **both** an integrated GPU (Intel UHD / Iris, AMD Vega /
   Radeon Graphics) **and** a discrete GPU (NVIDIA GeForce / RTX / GTX,
   AMD Radeon RX / Pro, Intel Arc).
2. The most recent crash reports show that the display output went
   through the integrated GPU while the discrete one stayed idle,
   **or** terrain shader compilation flooded the log with «Missing
   shader from sack: pbr_terrain» (the classic stale-Intel-UHD-driver
   symptom).

«Apply» writes a single per-user registry entry telling Windows to
launch `Bannerlord.exe` on the **high-performance GPU**. Same as the
button under **Settings → System → Display → Graphics → Bannerlord →
High performance**, but you do not have to hunt the exe down by hand.

Why: on hybrid-graphics laptops the monitor output is usually wired
through the integrated GPU, and without an explicit pin the game
renders on it — even if there is an RTX 3050 or RX 6700M sitting
right next to it. The integrated GPU cannot handle The Old Realms
terrain shaders; in the first big battle or siege you get a
crash-on-VRAM-exhaustion followed by a corrupted save (the crash
catches the game mid-save-write).

No admin rights, no Windows reboot — just restart Bannerlord itself
for the new GPU to take effect. If nothing changes, the laptop BIOS
may have a hard MUX switch or a «discrete only» mode that overrides
the Windows preference. The card is reversible: rollback restores the
previous registry value.

The card does not show up on desktops with a single GPU or on laptops
where the display is already routed through the discrete GPU — we do
not push «helpful suggestions just in case».

---

### Fixed: Crash Doctor now sees a manually-configured pagefile on another drive

The "Increase pagefile to 40 / 60 GB for TOR" card used to read
only the **first** entry of the registry `PagingFiles` array. If
the player had manually split the pagefile through Windows System
Properties — a small entry on C: plus a large one on D: — the card
saw the C: stub, reported "Pagefile is 4096 / 4096 MB" and kept
demanding a rebuild even though D: already had the 60–80 GB it
asked for.

The "Free up disk space" card had the same shape of issue from a
different angle: it hard-required **50 GB free on C:** for every
scenario. That requirement only really applies when the pagefile
grows on C:. Once the pagefile has been moved to another drive
(≥ 30 GB max), C: just needs OS headroom and the shader compile
temp writes — 20 GB is plenty.

Now:
- M11 (pagefile) walks **every** `PagingFiles` entry and picks the
  one with the largest max. If any entry meets 40 000 / 60 000 MB,
  the card flips to Healthy and stops nagging. The text now shows
  the actual drive: "Pagefile already sized for TOR (60000/80000
  MB on D:)".
- M13 (disk space) checks whether a "big" pagefile entry
  (≥ 30 GB max) lives on a non-C: drive. If so, the C: free-space
  threshold drops from **50 GB to 20 GB**, and the evidence picks
  up a "Pagefile is on D: — C: threshold lowered to 20 GB" line.

Players who had already moved pagefile / shader cache off C: by
hand will no longer get a permanent "do this thing you already
did" alert.

---

### Fixed: pagefile Tune-Up no longer removes the pagefile from C:

The "Increase pagefile to 40 / 60 GB for TOR" Tune-Up card used to work
like this: if C: had less than 65 GB free, it picked the fixed drive
with the most free space (usually D: or E:) and **overwrote the entire
`PagingFiles` registry array with a single entry on that drive**.
Result: Windows ended up with no pagefile on the system drive at all.

Why that's bad: without a pagefile on C: Windows cannot write a kernel
memory dump on BSOD (memory.dmp stays empty), hybrid sleep refuses to
work, and some system components lose their commit-memory reservation
at boot.

The logic is smarter now:

- **C: has ≥ 65 GB free** → pagefile stays entirely on C: (the
  Windows-native case, unchanged).
- **C: has 8–65 GB free AND another drive has ≥ 65 GB** → **split**:
  a small **800 / 4096 MB pagefile stays on C:** (enough for the
  kernel memory dump on BSOD), and the big TOR-sized **40000 / 60000
  MB entry goes on the alt drive**. The C: pagefile is no longer
  silently removed.
- **C: has less than 8 GB free** → falls back to alt-drive solo (as
  before), with an explicit warning that crash dumps will be
  unavailable in this state.

If you already applied the old version and your C: pagefile is gone:
hit "Rollback" in Crash Doctor's History tab → reboot → apply again,
this time you'll get the split behaviour.

---

### New: hero template inflation (Save Health card + cleaner)

A new card shows up in **Save Health** when a single
`CharacterObject` template has **more than 100 alive Heroes** in the
loaded campaign. This is the late-game pattern caused by mods whose
`HourlyTickParty` hook spawns new Heroes without a cap — most visibly
LoreHardcore's Greenskin recruit logic, but the failure mode is
template-agnostic.

Why it matters: every Hero pulls in its own `Equipment`, which loads
(and pins) a unique set of GPU textures. Once the shader cache cannot
keep them all resident, the game starts crashing with `0xC0000005`
inside the renderer — typically a few seconds after a fast-forward
daily tick. The save itself loads fine; the damage accumulates during
play and only fires when the cache spills. Players who removed the
offending mod and kept playing the same save reported no further
crashes — confirming the diagnosis.

What the cleaner does (when you press **Clean** in the Save Health
panel): for each template over the threshold, keeps the first **20
Heroes untouched** (so the troop type still spawns going forward) and
marks the rest as removable **only** if they pass strict safety checks
— not a clan leader, not a notable, not a party leader, not a prisoner,
no settlement / governor anchor, no family ties (spouse / parent /
child), not a companion / wanderer. The Save Cleaner graph walker then
nulls all references to those Heroes and writes a separate
`CrashDoctor_cleaned_<date>.sav`. Your original save on disk is
untouched.

The card hides on healthy saves: NotApplicable when no campaign is
loaded, Healthy when every template has 100 or fewer alive Heroes.
Crash-log signature that confirms the diagnosis: `0xC0000005` plus
`Missing shader from sack: pbr_terrain` spam in `rgl_log_*.txt`,
typically right after a Speed x4–x8 fast-forward.

---

### Fixed: save cleanup in Ironman mode is now safe

In Ironman mode Bannerlord has a single save slot, and the engine
ignores the name passed to `SaveAs` — any save overwrites the one
`Ironman<UniqueGameId>.sav` file. So the usual Save Cleaner contract
("original .sav is never overwritten, output goes to a new
`CrashDoctor_cleaned_*` file") does not actually hold under Ironman:
the engine overwrites the original regardless.

The cleaner now detects this: before cleaning starts, it copies the
original `Ironman<UniqueGameId>.sav` next to itself with a `.bak`
extension. If the cleanup goes wrong, the original is recoverable —
delete the overwritten `.sav` and rename `.bak` back. After cleaning,
the UI shows an honest "save was overwritten, backup is at …" message
instead of the usual "new file created" message.

---

### New: detect the AMD RX 9000-series (RDNA 4) driver regression

After the Radeon RX 9000-series cards (RDNA 4 — RX 9060, RX 9070,
RX 9070 XT) hit mass production, AMD shipped several drivers
through spring 2026 with **unresolved D3D rendering regressions**
listed in their own official release notes: corruption in God of
War, intermittent crashes and driver timeouts in RoadCraft,
corruption in Satisfactory, intermittent system crashes with
multi-monitor + FreeSync. The same shader compiler path inside the
driver builds Bannerlord's terrain shaders into the sack at
runtime; on RDNA 4 with these drivers, a subset of TOR's
`pbr_terrain` permutations either fails to compile or stores
broken results.

Symptoms in the player's data:
- `Missing shader from sack: pbr_terrain` spam in rgl_log and a
  `0xC0000005` D3D11 crash on terrain rendering (looks identical
  to the generic corrupt-sack case).
- **Reinstalling the game did not help** (game files are fine).
- **"Build Shader Cache" did not help**, not even after several
  attempts (same compiler, same result).
- The active GPU is a Radeon RX 9000-series, with a driver dated
  **2026-03-01 or later**.

Crash Doctor now surfaces a dedicated card whose primary fix is:
**roll back the GPU driver to AMD Adrenalin 26.3.1 WHQL via DDU
in Safe Mode**. This is the highest-success fix per community
reports across several games, not just Bannerlord. The card body
spells out the intermediate steps (turn off HYPR-RX / Anti-Lag /
AFMF / FreeSync), the in-version upgrade path (26.5.1 → 26.5.2),
and why Windows 10 EOL aggravates the picture (AMD prioritises
QA for new cards on Windows 11).

The card does not show up on desktops with non-AMD GPUs, on older
Radeons (RX 5000 / 6000 / 7000), on RX 9000-series cards running
drivers **older than March 2026** (which sit outside this
regression wave), or in crashes without the
`Missing shader from sack: pbr_terrain` log pattern. The generic
"sack file corrupted" card may also fire alongside it — that is
not a contradiction, both recommendations are valid; the RDNA 4
one is just more specific.

---

### Fixed: "rebuild shaders" advice on terrain crashes no longer repeats uselessly

When the game crashed while drawing a terrain tile (the typical log:
dozens of "Missing shader from sack: pbr_terrain" lines in a row →
D3D11 access violation), Crash Doctor used to give one and the same
recommendation — press "Build Shader Cache" in the main menu. For most
players that worked on the first try. But for players with a corrupt
sack file (Steam download was interrupted, antivirus took a bite out
of the file, a Workshop mod download stalled), rebuilding the cache
did nothing: "Build Shader Cache" builds the user cache **from** those
same sack files, so a corrupt source yields a corrupt cache no matter
how many times you rebuild.

Crash Doctor now tells two cases apart by log content:

- **Cache was never built** (the log has no `read_compressed_shader_cache_package`
  read line) — recommendation: "Build Shader Cache" in the main menu.
  This is the case that gets fixed on the first try.
- **Cache was built, but the sack file is corrupt** (the read line is
  present, yet the shaders inside are missing) — the recommendation
  order is inverted: first **Steam → Game Properties → Installed Files
  → Verify Integrity**, then re-subscribe to TOR_Core / TOR_Environment
  / TOR_Armory in the Workshop (Workshop content often downloads only
  partially), and only after that a verification "Build Shader Cache".
  For brand-new GPUs (RTX 50-series, RX 9000-series) we also flag a
  driver rollback through DDU — the newest drivers occasionally fail
  to compile specific TOR shader permutations and cache the failure
  inside the sack.

Why the split: a player with a corrupt sack would have been rebuilding
shaders 4–5 times running into the exact same crash. The right step —
Steam Verify — is now the **first** and most prominent item, not the
third in a generic list.

---

### Fixed: «rebuild shader cache» card no longer fires on harmless settings

The «Graphics settings changed — clear shader cache before next launch»
card used to pop up after **any** change to nearly 40 different graphics
keys: switching resolution, toggling window mode, enabling dynamic
resolution, switching FXAA → TAA, any post-processing toggle (bloom /
vignette / depth of field / motion blur / chromatic aberration etc.),
changing anisotropic texture filtering, picking a DLSS mode, adjusting
character or environment detail.

The problem: none of those settings actually invalidates compiled
shaders — the engine applies them at runtime (as per-view scene
parameters / per-view postfx / SwapChain state). The card was asking
players to reboot and burn 20–60 minutes rebuilding shaders **for
nothing**.

The card now only fires on the 9 settings whose change can legitimately
require a rebuild: shader quality, terrain quality, shadow quality
(filtering + technique), foliage, water, lighting, tessellation, and
overall texture quality. Change anything else (for example, switch your
monitor resolution from 1920×1080 to 2560×1440 or enable dynamic
resolution) — Crash Doctor no longer suggests a rebuild, because it
isn't needed there.

---

## 2026-05-15 — Built-in save cleaner, Mods tab, Ctrl+D in-game save analysis, defensive guards, Windows TEMP relocation, support author button

Large update: a full **built-in save cleaner** (previously we just pointed
people at an external Save Cleaner on Nexus), a new **Mods tab** that
analyses every installed module and flags issues, a **Ctrl+D** hotkey that
opens save analysis directly from a loaded campaign, three new **optional
defensive guards**, a new Tune-Up card that **relocates Windows TEMP** to a
free drive, and a **Support author** button.

---

### New: built-in save cleaner

Previously, when a save had grown bloated (50+ MB, orphan parties from
removed mods), Crash Doctor could only recommend installing a separate
**Save Cleaner** mod from Nexus. Now cleaning runs **inside Crash Doctor** —
no extra mod needed.

What gets cleaned:
- **Abandoned crafted items** — items that lost their owner after a
  crafting mod was removed.
- **Glitched parties** — mobile parties with no `PartyComponent` or with
  no live faction binding (typical leftover of a removed mod).
- **Corrupted log entries** — journal events holding null references to
  heroes / settlements.
- **Per-mod wipe** — tick the mods to wipe in the list, the cleaner
  removes every object owned by those mods in one pass.

The algorithm is conservative: the original `.sav` is **never overwritten**.
Crash Doctor always writes a new file: `CrashDoctor_cleaned_<date>.sav`.
If anything goes wrong, the original is intact — reload it and carry on.

Adapted from **JungleDruid / bannerlord-save-cleaner** (MIT licence, the
licence file ships inside the mod: `Saves/Cleaner/LICENSE-SaveCleaner.txt`).

---

### New: Mods tab

A fifth tab in the Crash Doctor main menu. Analyses **every installed
module** (not just active ones) and surfaces:

- **Load issues**: missing dependencies, version mismatches, blocked DLLs
  (Windows MOTW), dependency-graph cycles.
- **Save safety**: mods that write to the save via `SaveableTypeDefiner` —
  these cannot be safely added or removed mid-campaign.
- **Module type**: pure content (XML / assets), Harmony code, BLSE plugin,
  etc.
- **Size**: see at a glance which mods are heavy.

Each row is clickable — a popup shows the full report: DLLs, dependencies,
analyser warnings, Workshop / Nexus link (if we recognised the mod).

---

### New: Ctrl+D — save analysis from inside the campaign

Until now, diagnosing a save meant exiting to the main menu. Now `Ctrl+D`
works straight from the map / town / mission:

- If a campaign is loaded → opens a dedicated **save analysis screen**:
  size, day, gold, party, mod list recorded in the save, plus buttons for
  the built-in cleaner (see above) and for wiping specific mods out of the
  save.
- If at the main menu → opens the usual Crash Doctor screen.

Handy when a save starts crashing or stuttering — you don't have to quit
just to check "what's in this save".

---

### New: three optional defensive guards

Three toggles appeared in Crash Doctor **Settings**. All **off by default** —
opt in only after running into a problem they address:

- **"Catch UI exceptions"** — wraps UI methods (inventory, encyclopedia,
  party screens) in a Harmony finalizer. If a third-party mod throws while
  rendering UI — the game shows a red error instead of dying. Strictly UI
  methods, never touches gameplay logic.
- **"Swallow mod exceptions"** — opt-in list of mods whose exceptions
  inside mission / campaign code are silently swallowed. Lets you keep
  playing when one known-buggy mod would otherwise crash the whole game.
- **"Log native crashes"** — installs a Windows VEH (Vectored Exception
  Handler). When the game dies on a native AV / heap corruption / stack
  overflow, `crashdoctor.log` gets a timestamped line with the exception
  code **before** TaleWorlds shows its crash dialog. Without this, native
  crashes are only visible in `.dmp` files.

Plus always-on (no toggle):
- **Emergency save** — on unhandled exception, the mod attempts a
  last-ditch save to `CrashDoctor_Emergency_<timestamp>.sav` before the
  game dies. Often rescues 2-3 hours of progress.
- **Late-game speed cap** — after the first native AV in the current
  session, or once the world hits ≥ 800 parties, the mod refuses x8 speed
  (a known TaleWorlds race between HourlyTick phases that deref-nulls on
  x8 in late-game). x4 still works.
- **Patch conflict detection** — startup self-test checks whether another
  mod has overridden our Harmony patches. If conflicts are found, the
  Crash Doctor main-menu button stays enabled but its tooltip lists what's
  conflicting.

---

### New: Windows TEMP relocation (Tune-Up card)

A new card appears in **System Tune-Up** when:
1. The drive holding `%TEMP%` has **less than 40 GB free**.
2. Another fixed drive has **more than 100 GB free**.

Apply creates `<BigDrive>:\Temp\<your username>` and updates the user's
`TMP` and `TEMP` environment variables to point at the new path. The
system-wide TEMP (shared across all users) is **not touched** — admin
rights are not required.

Why: Bannerlord's shader compiler writes intermediate files into `%TEMP%`
during "Build Shader Cache" and runtime shader recompiles. On a tight
system drive this fails with **out of disk space** errors that surface as
"pdb append failed" / "debug info append failed" — looks like shader bugs,
but really TEMP is full.

After Apply, **you MUST sign out of Windows and sign back in** (or
reboot) — environment changes only take effect for new logon sessions.
Bannerlord launched in the current session keeps using the old TEMP.
Reversible: rollback writes the previous value back.

---

### New: Support author button

Bottom-right of the Crash Doctor window now has a **Support the author**
button. The popup contains:

- (A Russian-card donation link is shown in the Russian localisation only.)

Plus a plain note: everything I make ships for free for everyone at the
same time. No pay-to-win updates, no donor-only content, no paying to skip
release queues. Donating is purely optional — it just keeps me going on
everything that's planned.

The `by Phoenix · t.me/CodeRickTg` line in the bottom-left is now
**clickable** — opens the Telegram channel in your browser.

---

### New crash rules for late-game

A new `late_game.yaml` collects patterns specific to long campaigns
(day 700+):

- Native AV without managed stack on x8 speed (see "Late-game speed cap"
  above — the mod now blocks this preemptively).
- Cascade crashes from orphan clans in `KingdomDecisionProposalBehavior`.
- Heavy saves (≥ 50 MB) → hint: "try the built-in cleaner, see Ctrl+D".

---

### Fixed

- **Mods showed up as "not loaded"** in the "Wipe mods from the save"
  dialog even when they were actually enabled — the mod was checking for a
  .NET assembly, but content-only mods (TOR_Armory, TOR_Environment,
  FastMode, LoreHardcore, the Russian translation) ship no DLL of their
  own. We now consult the same list the launcher uses —
  `ModuleHelper.GetActiveModules`.
- **TOR career-perk crash failed to match** when `rgl_log` was empty and
  the data came only from a BUTR report (BLSE without log capture). The
  `tor.career_perk_npe` rule now triggers on either source.
- **Save cleanup could silently report "0 objects removed"** if every
  cleanup addon refused to run during PreClean (e.g. on a broken campaign).
  Now it explicitly fails instead of falsely reporting success.
- **Duplicate entries accumulating in the "Swallow mod exceptions" list**:
  every save would persist the same mod id twice if it was already
  duplicated. Now dedup runs before write.
- **Stale `.tmp` files** in the settings folder after a crash mid-write.
  The temp filename is now unique per write, and old orphan `.tmp.*`
  siblings get swept on the next save.

---

### Under the hood

- `recovery.ps1` and `docs/r.ps1` **removed** from the mod — PowerShell
  scripts inside the mod are now banned by an internal rule (AV / Defender
  liked to flag them). Recovery instructions remain in `docs/RECOVERY.md`.
- `M21_ShaderCache` tests updated to match the 2026-05-10 change (scans
  `crashes/` instead of `logs/`).
- Save Cleaner adapter: the whole subsystem lives in
  `CSharpMod/CrashDoctor/Saves/Cleaner/`, adapted from
  JungleDruid/bannerlord-save-cleaner (MIT) — `LICENSE-SaveCleaner.txt`
  ships next to the code.
- Diagnostics guard subsystem (`Diagnostics/NativeCrashGuard.cs`,
  `UIErrorGuard.cs`, `ModSwallowGuard.cs`, `EmergencySaveService.cs`,
  `LateGameSpeedCap.cs`, `PatchConflictDetector.cs`) — Harmony patches
  strictly wrapped in try/catch with log, no unhandled exceptions leaking
  out of our code.

---

## 2026-05-10 — New Saves tab, late-game crash rules, performance subsystem removed

**New: Saves tab.**

Crash Doctor can now diagnose your save files **before you load them** —
just reads the JSON header of each `.sav`, no campaign launch needed. Shows
up as a fourth main-menu tab next to Crashes, System Tune-Up, and History.

Each card shows: file name, date, size, campaign day, hero level, gold,
party size. Below that — the modlist diff between what was saved and what's
currently active in your launcher:

- **"Installed but not selected"** — the mod is installed, just unticked.
  One-click button enables them in the launcher.
- **"Not installed at all"** — recorded in the save but absent from your
  launcher entirely. Button copies the IDs to clipboard so you can search
  them on Steam Workshop / Nexus.
- **"Selected but not in save"** — added to an existing campaign. Some are
  documented-safe (Harmony, ButterLib, MCM — purely runtime), others are
  not — for known unsafe-to-add mods (CalradianClans, BannerKings) we
  surface a warning ("not save-game compatible — start a new campaign").
- **"Version drift"** — the mod's version in the save differs from what's
  installed now.

Plus several live heuristics:

- **Save body ≥ 50 MB** — almost always means orphan-party leftovers from
  removed mods; recommends installing **Save Cleaner** (Nexus #7763).
- **Bannerlord major-version mismatch** — saves made on 1.2.x and 1.3.x
  are not save-compatible.
- **Iron Man** — always recommends a backup before loading (a load crash
  deletes the file).
- **Known save-defining mods absent** — if the save references a mod that
  writes to the save via `SaveableTypeDefiner` (PlayerSettlement,
  BannerKings, TOR_Core, Dramalord, Diplomacy, ImprovedGarrisons,
  CalradianClans) and that mod isn't installed now, we show the URL where
  to re-install it.
- **Late-game milestone (day ≥ 700, size ≥ 25 MB)** — known risk of
  orphan-clan crashes (KingdomDecision NRE) in long-running campaigns.

Per-card buttons: enable missing mods, disable extras, copy IDs to
clipboard, open Save System Fix on Nexus (#1925) when there are absent
mods, open Save Cleaner on Nexus (#7763) when bloat is detected, make a
`.bak` backup, show in Explorer, send to Recycle Bin.

---

**New crash recognition rules:**

- **TOR Assimilation IndexOutOfRange** — late-game TOR crash on settlement
  faction transitions. Recommends installing the "TOR Assimilation Fix"
  mod from Nexus.
- **KingdomDecision on dead clan** — late vanilla (day 700+) daily-tick NRE
  on a reference to an eliminated clan. Solutions: Save Cleaner, or load a
  save from 1-2 days earlier.
- **Governor change on Bannerlord 1.2.7** — known regression in the Naval
  DLC build, fixed in 1.3.x. Recommends updating the game.

---

**FPS optimization module removed.**

The optimization module (the "Optimization" tab + the in-game HUD on
`Ctrl+O` / `Ctrl+P`) has been **fully removed**.

Reason: on large late-game saves (3000+ parties on TOR / EE1700) testing
showed the FPS gain was either absent or net-negative due to Bannerlord's
internal architectural ceiling. The popular **Performance Optimizer** mod
hits the same ceiling for the same reason. Rather than ship the illusion
of optimization, we drop the feature.

- All Harmony patches removed: `HourlyTickParty`, `HourlyTickSettlement`,
  `MobilePartyAi.Tick`, `MobilePartyVisual.Tick`, Romance state cache,
  distant-faction AI throttle, NPC matchmaking throttle.
- "Optimization" tab gone from the Crash Doctor menu.
- In-game FPS HUD removed. `Ctrl+O` / `Ctrl+P` no longer do anything.
- All optimization settings removed from `user_settings.xml` (legacy
  `<PerfTuneUp>` sections are silently ignored — nothing to migrate).
- `Bannerlord.Harmony` is no longer required.

What **still works**:
- Crash log recognition with detailed bilingual diagnostics.
- "System tune-up" tab with automated remediation cards (RAM, disk,
  drivers, shader cache, and more).
- History of applied fixes with rollback support.
- The new Saves tab (see above).
- `recovery.ps1` for the case when the game won't even launch.

Technical bonus: the in-game HUD overlay technique is preserved as a
guide for future mods in `docs/Gauntlet_HUD_Overlay.md`.

---

## 2026-05-09 — Optimization HUD, new crash rules, false-positive cleanup

**New — Optimization HUD + Performance tab in Crash Doctor.**

Optional feature for users seeing FPS drops on big mod stacks (TOR, EE1700)
or just lots of parties on the map. **OFF by default** — the user opts in,
the mod doesn't push anything.

- A small overlay in the top-right of the campaign map shows live counters,
  FPS sparkline, and an A/B "with optimization vs without" comparison.
- `Ctrl+P` — toggle the throttle in real time, no restart needed.
- `Ctrl+O` — show / hide the overlay. Both hotkeys hinted in the panel itself.
- Your choice persists in `Documents\Mount and Blade II Bannerlord\CrashDoctor\state\`
  and survives any future mod update.
- Works on vanilla Bannerlord and any mod-mix, not only on The Old Realms.

What the throttle does when enabled:
- **Distant parties:** skip the hourly tick for invisible far-away parties
  (biggest FPS win).
- **Settlements:** distant towns and castles tick less often. Villages tick
  as before, food production is unaffected.
- **Distant AI:** far-away parties think 2 Hz instead of every frame.
- **Distant visuals:** far-away party animations update less often
  (OFF by default — minor flicker risk).

The A/B comparison line waits **5 minutes of activity in BOTH ON and OFF**
states before showing a delta. Until then it reads "Measuring: 4m more in
ON + 2m more in OFF". Stops the "−11 FPS, optimization hurts" line that
used to appear 12 seconds after Ctrl+P, when really only the GPU clock was
still ramping up.

The HUD switches language with the game — toggle EN/RU in Bannerlord
Options and the panel relabels on the next refresh tick (no game restart).

**Requires `Bannerlord.Harmony`** (free, on Steam Workshop). Without it
Crash Doctor still loads; the Performance tab shows a button to install
Harmony.

---

**No more `CAUTION: Crash Doctor depends on Bannerlord.Harmony(...)` dialog
on every launch.**

The vanilla TaleWorlds launcher compares the version pin strictly across
all 4 components, so every Harmony patch release was triggering the dialog.
Moved Harmony pinning to the BUTR community-extension element — vanilla
launcher ignores it, BLSE / Vortex / BUTR launchers still honor the load
order. Net result: no dialog on any Harmony version.

**New crash rules.**

- **GPU driver leak on long uninterrupted sessions.** On NVIDIA RTX 50-series
  (Blackwell) and AMD RX 9000 (RDNA 4) cards the driver gradually leaks
  memory; after 3+ hours the game crashes with a `create_texture_array`
  error. Crash Doctor now recognises this combo (GPU Crash flag + App Run
  Time > 3 h) and advises: quit to desktop every 2–3 hours (not just to
  the main menu — fully exit the process), update the GPU driver, monitor
  VRAM in Task Manager.
- The existing `CreateTexture2D` rule got a third trigger — same Blackwell
  long-session leak — with NVIDIA-specific steps (NVCP → Bannerlord.exe →
  off DLSS Frame Generation, Power management = Prefer maximum performance,
  Game Ready 580.x+).
- Rule engine learned to compare "greater than" / "less than" on crash-log
  values and to read fractional numbers correctly on Russian Windows
  (where the decimal separator is comma, not period).

**Hybrid-graphics laptops no longer get a false "low VRAM" warning.**

On gaming laptops with two GPUs (Lenovo Legion, ASUS ROG, MSI, Razer)
Windows under-reports the discrete card's VRAM as 3 GB even when the
real card is 8–12 GB (RTX 4060 / 4070 / 4080 Laptop). This is a known
Windows reporting bug, not a real shortage. Crash Doctor now detects
the hybrid-graphics setup and skips the low-VRAM warning. Desktop
behaviour is unchanged.

**Tune-Up false-positive cleanup.**

- **Temp cleanup card** no longer hangs around when there's nothing to
  delete. The card used to surface whenever `%TEMP%` was over 1 GB —
  even if every file was fresh and Apply skipped them all. Now the card
  only shows when ≥200 MB of files older than 7 days exist (something
  Apply can actually delete). If every stale file is locked by another
  process during Apply, the card stays hidden until the next Bannerlord
  launch.
- **Pending-reboot card** no longer fires 30 seconds after powering on
  the PC. Crash Doctor now checks how long Windows has been up — under
  10 minutes, the card treats any signals as stale leftovers from the
  previous boot. Also dropped one signal that's almost always non-empty
  on a healthy system.
- **Shader cache cleanup** can now strip the ReadOnly attribute from
  Steam Workshop folders. Steam occasionally pins downloaded files
  read-only and `SendToRecycleBin` was failing with access denied. If
  the Bannerlord log shows lots of missing-shader messages, Crash Doctor
  removes the attribute first.

**"Found N issues" counter no longer lies.**

Earlier the status line said "Found 3 issues" with an empty list under
it because the counter included cards the user had marked "Ignore". The
number now matches what's actually on screen.

**Stuck progress overlay after Apply launches an external app — fixed.**

Reported pattern: Apply on "close memory-hogging apps" → Task Manager
opens → Bannerlord loses focus → returning to the game showed the
progress overlay still up, refusing to close. Double protection:

- 6 cards whose Apply opens Task Manager / Disk Cleanup / browser /
  Explorer were moved to a fast path — the overlay is **never shown**
  for them.
- Watchdog: if the overlay sits for more than 30 seconds without an
  update, it self-closes. Catches any future regression.

**"CPU work saved: 12,345 times" replaces opaque "Total saved: 99%".**

The old line displayed in the optimization HUD was confusing — % of
what, exactly? The new line is concrete: that many times the CPU
didn't have to do extra work, which is the FPS gain.

---

## v1.4.1 — Splash "double loader" warning (2026-05-05)

After applying M2.1 / M2.2 / M3.3 (any module that wipes the shader cache)
the next Bannerlord launch fills the splash-screen progress bar **twice**:
modules first (normal, fast), then a long shader recompile (up to an hour).
Players mistake the second pass for a freeze, kill the game, and leave a
negative Workshop review.

Extended the post-Apply messages in those three modules with an explicit
line about the two passes: "Progress bar will fill TWICE. The slow second
pass is the shader recompile, not a freeze. Don't kill the game." Same
note added to M3.3's Preview text. No functional changes.

---

## v1.4.0 — Tune-Up Phase 2: 11 new modules + bundle export + Ignore (2026-05-04)

**New remediation modules (10):** `M1.2 RAM check`, `M1.5 TEMP cleanup`,
`M2.3 GPU info`, `M2.4 Bad driver`, `M2.6 GPU vendor cache`, `M3.6 Dependency
graph`, `M4.2 SHA-256 integrity`, `M5.2 VC++ Redistributable`, `M5.3 .NET
Runtime`, `M5.6 Pending reboot`, `M6.1 DirectX runtime`, `M6.2 HwSchMode`.
Coverage of categories 1–6 from the original roadmap is now ~80%.

**Crash bundle export.** The Export button now produces a ZIP with the full
crash folder (crash_tags + rgl_log + module_list + watchdog + minidump up to
100 MB) plus our `diagnosis.txt` and a bilingual `READ_ME_FIRST.txt` with
instructions on where to send it. Filename signals state —
`crashdoctor_unrecognised_<ts>.zip` when no rule matched,
`crashdoctor_bundle_<ts>.zip` when one or more did. The old text-only export
was useless on unrecognised crashes — support team now gets the raw artifacts.

**Ignore button on Tune-Up cards.** Persistent ignore-list at
`state/ignored_recommendations.json`, key = detection fingerprint
(severity + summary + sorted evidence lines). When state changes the
fingerprint differs and the card returns. Successful Apply wipes ignores
for that module.

**Module parser handles early-stage crashes.** `CrashCollector.BuildModules`
now falls back to parsing `[Runtime][Arguments][..._MODULES_*A*B*..._MODULES_]`
when the `Used Modules` section is missing (Bannerlord doesn't write it when
it crashes during module init). Without this fallback every `module_list:`-
based rule silently missed on those crashes — that's why "not recognised" used
to show on conflicts like NavalDLC + TOR_Core.

**iGPU detection via rgl_log.** New rule `hw.igpu_actually_selected` matches
the line `Selected graphics adapter: [N] <name>` — that's the authoritative
source, not the order of devices in DxDiag. On machines where DxDiag lists the
iGPU as `Display Devices 0` while the game actually renders on the dGPU, no
more false positives.

**Whitelist of cards DxDiag misreports VRAM on.** RTX 4070+/4080/4090, RTX
3080 Ti/3090, RX 7700+/7800+/7900, RX 9070, Arc A770/B580 — all have ≥12 GB
physically, but DxDiag sometimes reports 3–4 GB due to uint32 saturation in
`Win32_VideoController.AdapterRAM`. `SystemMatcher.MatchGpuField('vram_mb')`
now skips `lt`/`lte` for these cards (false-positive `hw.gpu_vram_likely_low`
on a real RTX 4080 Laptop is exactly what triggered this).

**8 new crash rules:**
- `tor.naval_dlc_conflict` — Naval DLC (War Sails) is incompatible with TOR
- `assets.tpac_corrupted_workshop_mod` — `.tpac` pack corrupted, evidence
  shows the mod's Workshop ID
- `assets.tpac_oversized_pool` — pack > 256 MB memory pool limit
- `assets.file_read_failed_verify_install` — generic IO fail
- `game.conversation_nre_executecontinue` — NRE in dialogue, typical
  CharacterReload / BannerCraft conflict
- `engine.team_index_invalid_burst` — combat-mod team registration storm
- `game.integrity_check_failed` — `Game Integrity is Achieved = False`
- `mods.heavy_stack_with_tor` — TOR + 5+ unofficial mods (via the new
  `module_list: { count_above: "5", excluding_official: "true" }` matcher)

**`UnhandledExceptionHandler`.** Registered at `OnSubModuleLoad` BEFORE any of
our other operations. Listens to `AppDomain.UnhandledException` +
`FirstChanceException`, writes managed stacks to `crashdoctor.log` without
swallowing. Throttled at 200 first-chance per session, filters TaleWorlds.*
expected catches.

**MSBuild target `SyncSubModuleXmlVersion`.** csproj `<Version>` automatically
syncs into `<Version value="vX.Y.Z" />` of `SubModule.xml` via
`BeforeTargets="Build"`. The old "bump version in two files" rule is now
automated.

**UI / UX fixes.**
- Apply button hidden on informational modules (M1.2 RAM, M2.3 GPU info) —
  nothing to apply, the button only added confusion
- UAC-required + URL-only modules run synchronously, without the BusyTracker
  overlay — the overlay used to freeze on screen because the UAC dialog /
  browser launch stole focus from Bannerlord and `OnFrameTick` paused
- Crash-card description has a fixed-height ceiling, no longer overlaps the
  Fix steps list below it
- M2.6 GPU vendor cache uses `File.Delete` directly — `VB.FileSystem.
  DeleteDirectory` used to pop Windows access-denied dialogs on
  driver-locked files
- M1.2 RAM now reads WMI Win32_PhysicalMemory.Capacity first — DIMM-accurate
  number (16384 MB), not the firmware-reservation-reduced
  GlobalMemoryStatusEx value

**Recovery doc bilingual split.** `docs/Recovery_If_Game_Wont_Start_EN.md` +
`_RU.md`. README.md links to the appropriate version per language section.

**Public README fix.** Broken link `docs/Recovery_If_Game_Wont_Start.md` on
public GitHub redirected to `docs/RECOVERY.md` (commit `077d8bf..d01e4bd`).

---

## v1.3.12 — .tpac async I/O fault detection (2026-05-04)

New rule `assets.tpac_async_read_burst` detects the classic Bannerlord
async-read-of-compressed-asset failure signature. When the engine can't read
a `.tpac` file (corrupted file / antivirus blocking / disk I/O error), it
spams the warning `Trying to make partial read on compressed asset data`
dozens to hundreds of times before the CLR managed exception (`0xE0434352`).
On real-world TOR + heavy Workshop-mod installs this pattern shows up
regularly.

Trigger: ≥ 100 occurrences of the partial-read warning in the log. Severity:
critical, confidence: medium (we know the signature, but there are 4 root
causes — Verify integrity, re-subscribe to Workshop, AV exclusion, `chkdsk`).

**Bonus matcher fix:** `LogLineMatcher` now correctly understands the dedup
suffix `(×N)` that `LogNormalizer.DedupConsecutive` appends to series of
identical lines. Without it `count_at_least` saw 1 hit instead of N for any
pattern with identical text — could have flapped `gpu.shader_cache_corrupt`
and any future burst rules.

`Trying to make partial read on compressed asset` and `Unable to open file
for asynchronous read` were also added to `LogNormalizer.SignificantTokens`
so they land in `SignificantLogLines`, not just the Last200 fallback.

---

## v1.3.11 — Translation completeness patch (2026-05-03)

Hotfix of accumulated translation bugs immediately after v1.3.10:

- **Typo in RU recommendations**: in `m33_engine_config.yaml:50` there was an
  awkward Latin/Cyrillic mix — `resуверный backup`. Should have been
  `резервная копия`. Fixed.
- **17 English error messages now have RU pairs.** Wherever the code caught
  `Exception ex` and returned `ApplyResult.FailLocalized(ex.Message,
  "Внутренняя ошибка: " + ex.Message)`, the English side showed bare
  `ex.Message` without a prefix while the Russian one had "Внутренняя
  ошибка:". Symmetrized to `"Internal error: " + ex.Message`.
- **13 orphan `ApplyResult.Fail()` in M14 / M21 / M33 / M35 / M37** replaced
  with `ApplyResult.FailLocalized(en, ru)`. Previously:
  - M14 / M21 / M37 Rollback (`"is not reversible from Crash Doctor"`)
  - M33 Apply / Rollback validation messages
  - M35 Apply / Rollback validation messages
  Every failure-message now has a Russian pair.

No functional changes — translations only. Build / tests clean.

## v1.3.10 — More crash patterns + late-game health + reliability fixes (2026-05-03)

Cumulative release on top of v1.3.2. 18 new rules, 2 new Tune-Up modules,
reworked shader-cache flow, and a stack of reliability fixes.

### New rules (+18 total)

Added based on real crash reports and the integrated catalog
`docs/crash_catalog_2026-05-02.txt` (BL-001…BL-100 + TOR-001…TOR-110 +
LATE-001…LATE-025 + BUTR/BLSE/Harmony):

**GPU**
- `gpu.create_texture_array_invalidarg` — `rglGPU_device::create_texture_array
  failed at d3d_device_->CreateTexture2D!` (E_INVALIDARG / "invalid
  parameter"). Real-world client on AMD Radeon RX 9070 XT + TOR + Battle
  Size 400. Fix: lower Battle Size, close VR runtimes (Oculus / SteamVR
  hold 1.5–3 GB VRAM compositor reservation), drop armor-mods, AMD Adrenalin
  profile (disable AFMF / Anti-Lag / HYPR-RX), DX11 ↔ DX12 toggle.
- `gpu.shader_compile_x3004_tbn` — HLSL X3004 "undeclared identifier '_TBN'"
  in `particle_shading.rsh` after an engine update (BL-001/002).
- `gpu.create_shader_resource_view_fail` — `CreateShaderResourceView failed at
  create_gpu_buffer` on heavy TOR locations. Tessellation overflow → device
  suspended (TOR-007).

**Native / runtime**
- `native.access_violation_taleworlds` — `AccessViolationException +
  Source=TaleWorlds.MountAndBlade` on 1.2.10 / 1.2.11. Vanilla engine
  regression (BL-032).
- `native.stack_overflow` — `0xC00000FD STATUS_STACK_OVERFLOW`, recursive AI
  loop (BannerBearer / troop upgrade), fixed in vanilla 1.1.0 (BL-034).
- `native.lordshall_div_by_zero` — `LordsHallFightMissionController +
  DivideByZero` on specific siege scenes (BL-040).

**Save / late-game**
- `save.warparty_clan_late_game` — `WarPartyComponent.get_Clan / OnFinalize /
  PreAfterLoad` NRE on save load after clan deaths. Fix: Null Hero Fix (Nexus
  4728) + update Diplomacy (BL-013 / LATE-003).
- `save.pregnancy_baby_npe` — `HeroCreator.DeliverOffSpring →
  PregnancyCampaignBehavior` on a rare-culture companion. Fix: Baby Of Rare
  Culture Crash Fix (Nexus 9487) (LATE-014).

**TOR**
- `tor.assimilation_swap_troops` — `IndexOutOfRange +
  AssimilationCampaignBehavior.SwapTroopsIfNeeded` on bind/summon wraiths in
  Hunger Woods. Fix: TOR Assimilation Crash Fix (Nexus 8872) (TOR-015).
- `tor.party_size_limit_npe_with_ig` — `PartySizeLimitModel.
  GetPartyMemberSizeLimit` NRE on TOR + Improved Garrisons. Fix: TOR-IG Party
  Size Fix (Nexus 8884) (TOR-091).
- `tor.ds_battle_results_invalid_cast` — `InvalidCastException +
  DSBattleLogic.ShowBattleResults` on TOR + Distinguished Service. Fix: DS
  Compatibility Patch (Nexus 8874) (TOR-093).
- `tor.windsofmagic_access_violation` — `0xC0000005 + WindsOfMagic /
  SpellCast` on mass vampire siege casts. Fix: Particle Detail/Quality Low +
  remove RTS Camera + WITM 1.13a (TOR-021/022).

**BUTR stack**
- `harmony.stray_dll_in_main_bin` — stray `0Harmony.dll` in
  `<game>/bin/Win64_Shipping_Client/` breaks the loader's version check.
- `blse.format_exception_locale` — `ConstantDefinition.GetValue_Patch2 +
  FormatException` on BLSE 1.6.4 with non-en-US locales. Fix: downgrade to
  1.6.3.
- `butterlib.string_reader_settings` — corrupt ButterLib settings JSON
  (`StringReader.ctor + SettingsProvider`). Fix: delete
  `Documents/Mount and Blade II Bannerlord/Configs/ModSettings/ButterLib/`.
- `mcm.prefab_injector_field_info` — `PrefabInjector + ArgumentNullException
  fieldInfo` on MCM 4.0.7 / 5.0.4. Fix: update to MCM 4.3.13 / 5.0.5+.

**Hardware**
- `hw.gpu_vram_likely_low` — DXDIAG reports < 6 GB dedicated VRAM. With
  awareness of the DXDIAG bug on RDNA3/4 (RX 7000/9000) and high-end NVIDIA:
  the first fix step says "if you actually have a 7900/9070/4080/4090,
  ignore this card". Otherwise tips on lowering Texture Quality + Texture
  Budget + closing VRAM-eaters.

### New Tune-Up modules

**M2.2 GraphicsConfigChanged.** Auto-detector of user-side graphics changes.
On mod startup snapshots 35 graphics keys from `engine_config.txt` into
`<Documents>/Mount and Blade II Bannerlord/CrashDoctor/state/
engine_config_snapshot.txt`. Next time Tune-Up opens — diff against current
config. If the player changed something in Options → Graphics, the card
appears with one button: clear shader cache + sync snapshot. After Apply the
UI explicitly demands REBOOT + Build Shader Cache, because otherwise the next
launch crashes on the imperial-soldier splash (old cache vs new settings).

**M5.8 HeavyVramApps.** Scanner of running processes for heavy VRAM consumers.
33 names, evidence-based ranking:
- **Worst** (1.5+ GB even idle): Oculus / Meta Quest Link
  (`OVRServer_x64`), SteamVR (`vrcompositor`, `vrserver`), Mixed Reality
  Portal, Virtual Desktop Streamer; Ollama, LM Studio; DaVinci Resolve,
  Premiere Pro, After Effects, Topaz Video AI.
- **High** (0.5–4 GB): Blender, Photoshop, Lightroom, OBS Studio, NVIDIA
  Broadcast / ShadowPlay, XSplit, Epic Games Launcher.
- **Medium**: Chrome, Edge, Firefox, Brave, Opera, Discord (HW accel +
  overlay), Teams, Wallpaper Engine.

If at least one Worst-tier is found, severity escalates to Critical. Apply
opens Task Manager (we don't kill VR runtimes ourselves — cold-killing them
can lock the headset until reboot).

**M5.9 LateGameHealth.** Look-ahead diagnostic for late campaigns. Reads live
`Campaign.Current` (via TaleWorlds API): campaign day, alive heroes,
destroyed kingdoms, active wars on the player's kingdom. Fires per thresholds
from `docs/crash_catalog_2026-05-02.txt`:
- Hero bloat — 800+ → Warning
- Snowball — destroyed/total ≥ 0.4 with day < 200 → Warning
- War cascade — 3+ wars on player's kingdom → Info
- Long campaign — day 500+ with 600+ heroes → Info

Apply opens the most relevant fix-mod page on NexusMods in the browser:
hero bloat → Heroes Must Die (1164), snowball / war cascade → Diplomacy (832),
long campaign → Death Reduced (2497). Card hidden when
`Campaign.Current == null` (clean main menu without a save loaded).

### Changes to M3.3 EngineConfig

`Apply` now:
1. Changes `terrain_quality` (with backup — same as before).
2. **Immediately** deletes the shader cache (`ProgramData/Shaders` +
   `compressed_shaders_cache.sack` + per-module `.sack` files → Recycle Bin).
3. `NeedsReboot=true` → reboot banner on the tab.
4. UI message explicitly demands the **mandatory sequence**: REBOOT → launch
   game → Main Menu → Build Shader Cache → wait 20–60 minutes.

Root cause: before v1.3.10, M3.3 changed `terrain_quality` but didn't touch
the cache. Cache for the old value → next launch hit a mismatch → splash-
screen crash. Users reported "after Crash Doctor's fix the game won't start".

### Recovery doc

`docs/Recovery_If_Game_Wont_Start.md` — manual instructions for the case
when the in-game UI is unreachable (game crashed on splash). Steps: delete
engine_config.txt, delete the three shader-cache locations, Steam Verify,
reboot, Build Shader Cache. NVIDIA fallback via NVIDIA Optimize. Linked from
the Workshop description in the "If the game won't launch" section.

### CrashCollector reads all rgl_log_errors

The crash folder often contains several consecutive launches (PIDs 5136,
8144, 8312…). The watchdog correlates to a specific PID, but the engine's
text error can be in `rgl_log_errors_<another_PID>.txt`. We used to read
only `rgl_log_<watchdog_PID>.txt` and miss errors. Now
`CrashCollector.BuildContext()` merges all `rgl_log_errors_*.txt` into
`SignificantLogLines` — rules see the full session picture.

### ElevatedExec — stderr capture

`Verb=runas` + `UseShellExecute=true` (required for UAC) prohibit stdout/
stderr redirection, so when an elevated PowerShell script failed and wrote
`[Console]::Error.WriteLine($_.Exception.Message)` the message was lost; the
user saw the bare "Elevated helper exited with code 1". Fix: `RunPowerShell`
now automatically injects a prelude that redirects `[Console]::Error` to a
temp file, reads it after `WaitForExit`, and puts it in `r.ErrorMessage`.
All four call-sites (M1.1 Apply+Rollback, M2.5 Apply+Rollback, M5.5 × 2)
now show the precise failure cause in the UI.

### YAML audit as pre-flight gate

A new test `All_module_data_yaml_files_parse_cleanly` in
`tests/CrashDoctor.Tests/YamlRuleLoaderTests.cs` runs every
`Mod/CrashDoctor/ModuleData/**/*.yaml` through YamlDotNet on every build and
fails on the first syntax bug. Caught a hidden bug in `gpu.yaml` v1.3.2 —
escape sequences `\P`, `\S`, `\D`, `\M` in double-quoted YAML strings broke
parsing of the entire `gpu.yaml`, all `gpu.*` rules silently dropped.
Replaced `\` with `/` in paths (Windows accepts both).

### Reliability fixes

- **Crash deletion: "only 1 of N deleted"**. The junction redirect makes
  `BannerlordCrashesDir → CrashCacheDir` physically the same folder. Each
  crash folder was enumerated twice — under different paths. The loop deleted
  the first one → the junction redirected to the physical target, the
  second iteration silently `continue`'d. Net result: half actually deleted.
  Fix in `RecycleBinDeleter.CleanupCrashesFolders` and `M14_DumpCleanup.
  Detect`: skip paths with the `ReparsePoint` attribute — junction paths
  enumerate separately from physical targets.
- **M2.1 Clear shader cache** no longer shows "1 finding" in the absence of
  crash markers in the logs. If the last 30 days has no shader-OOM / X3004 /
  `DXGI_ERROR_DEVICE_REMOVED`, the card is hidden (`Status=Healthy`).
  Previously the card always appeared with Severity.Info and a "not
  required" disclaimer — violated "recommendations only when relevant".
- **YAML escape bug in `gpu.yaml`** (see above) — all 6 `gpu.*` rules work
  again.
- **Universal scope** — release positioned as a crash analyzer for **any
  Bannerlord mod** (not just TOR). TOR-independent rules work on vanilla
  and any mod set; TOR-specific rules gate via `module_list: TOR_Core`.

### Compatibility

Bannerlord v1.2.x – v1.3.15. Steam build only. M5.9 LateGameHealth requires
`TaleWorlds.CampaignSystem` — added to csproj reference. No mod
dependencies: Harmony, ButterLib, BLSE, MCM not required.

---

## v1.3.2 — Tune-Up & Remediation (2026-05-02)

Big release. From v1.0.10 (the version stuck on Steam Workshop) Crash Doctor
turned from a "crash reader" into a full diagnostic + **semi-automatic
remediation** tool. The window is now three tabs: `Crashes`, `Tune-Up`,
`History`.

### Tune-Up — 13 semi-automatic remediation modules

Each module: `Detect` → `Preview` (diff) → `Apply` → `Rollback`. Before any
change — registry snapshot to `.reg` backup (for UAC operations) or a file
copy. History with rollback on the `History` tab.

| Id | What it does | UAC | Reboot | Reversible |
|----|-----------|-----|--------|------------|
| **M1.1** | Pagefile auto-managed → 40/60 GB on the chosen drive | yes | yes | yes |
| **M1.3** | Disk space check + one-click `cleanmgr` launcher | no | no | — |
| **M1.4** | Old crash-dump cleanup from `Bannerlord\crashes\` | no | no | — |
| **M2.1** | Shader cache clear (vanilla + TOR-aware popup) | no | no | — |
| **M2.5** | TdrDelay = 60 s in HKLM (fix for shader-OOM in TOR) | yes | yes | yes |
| **M3.2** | Detection: Documents on OneDrive (incl. pinned mode) | no | no | — |
| **M3.3** | `engine_config.txt` → terrain_quality optimization | no | no | yes |
| **M3.7** | Unblock DLLs (NTFS Zone.Identifier ADS) for every mod | no | no | — |
| **M4.1** | BLSE / ButterLib / Harmony / MCM versions (read-only) | no | no | — |
| **M5.4** | Disable Fullscreen Optimizations for Bannerlord.exe | no | no | yes |
| **M5.5** | Game DVR / Xbox Game Bar full off (HKLM + HKCU) | yes | no | yes |
| **M5.7** | Background apps audit + one-click `taskmgr` launcher | no | no | — |
| **M3.5** | Load order instructions (read-only, no auto-rewrite) | no | no | — |

### Architecture

- `IRemediationModule` — interface with `Detect/Preview/Apply/Rollback`.
  `DetectionResult` has status `NotApplicable / Healthy / NeedsAction /
  AlreadyApplied / Failed`.
- `RemediationContext` — shared block with `Lang`, game paths,
  `BannerlordDocumentsDir`, `StateDir`, `BackupsDir`, `BusyTracker` sink
  for progress reporting from modules.
- `RemediationHistoryStore` — JSON journal at
  `<Documents>\Mount and Blade II Bannerlord\CrashDoctor\state\history.json`.
  Outside the Workshop folder — Steam re-validation would otherwise
  restore files.
- `RemediationHistoryStore.Clear()` — preserves un-rolled-back reversible
  entries (so the user doesn't lose Rollback ability).
- Recommendation YAML: `ModuleData/recommendations/m{Id}_*.yaml` — long
  texts (description + 4-5 fix steps) for each module, separated from the
  C# code.

### UAC and progress UI

- `ElevatedExec` — single `Verb=runas` wrapper for `powershell.exe` /
  `reg.exe`. One UAC consent dialog per operation, Bannerlord doesn't need
  to be elevated, no helper-exe in the mod (memory rule).
- `BusyTracker` + `Task.Run` — Apply runs on the ThreadPool, UI reads
  progress in `TickFrame()`. A heartbeat timer moves the bar smoothly
  even when a module doesn't report.
- Full-screen progress overlay: module name, details ("Deleting C:\foo
  (123 MB)"), green progress bar with percentage, dark backdrop.
- `RemediationFeedback` — single popup for Apply / Rollback with an
  `onDismissed` callback for re-scan after close (M3.2).
- `ApplyResult.FailLocalized(en, ru)` — bilingual errors (UAC declined,
  helper crashed, file not found, etc.).

### Reboot / Steam handling

- Reboot-pending banner on the Tune-Up tab after Apply/Rollback with
  `NeedsReboot=true`.
- `ResolveStateDir` falls back to the Workshop folder if `Documents` is
  unresolvable, but by default writes to Documents — Steam re-validation of
  the Workshop folder kills files.
- One-time migration of legacy state from Workshop → Documents on startup.

### TOR specifics

- `TorDetector` — scans `<game>\Modules\` AND `<workshop>\261550\<id>\`
  (Workshop folders have numeric names, we read `SubModule.xml`).
- M2.1 popup before clearing the shader cache: warns if TOR is detected —
  after a clear, TOR requires 10–50 minutes of recompilation on next launch.
- New rule `gpu.shader_compile_oom`: catches `out of memory during
  compilation`, `pdb append failed`, `debug info append failed`, OOM
  patterns `pbr_metallic.rs` / `faceshader_high.rs`. 8 fix steps.

### UI / Gauntlet

- The "Show all" button in Crashes is no longer hidden behind a `(dev)`
  build flag.
- Black overlay: `Color=` on a Widget vs `Brush.Color=` on a TextWidget
  (correct Gauntlet pattern — without a Sprite the fill is transparent).
- Correct ScrollablePanel pattern (`ClipRect` + `InnerPanel` +
  `ScrollbarWidget`) on Tune-Up and History tabs.
- Auto-refresh on tab switch.
- Author credit `by Phoenix · t.me/CodeRickTg` on the bottom-left.
- Full localization (en + ru) for all new keys: 46 new strings in
  `str_crashdoctor_strings.xml` / `*-rus.xml`.

### Build / publish hygiene

- `dotnet build` writes directly to
  `steamapps\workshop\content\261550\3717685432\` — not to
  `Mod/CrashDoctor/`. Bannerlord loads the mod from there.
- New MSBuild target `StripPdbFromWorkshop`: removes `CrashDoctor.pdb` and
  legacy `Launch_with_backup.bat` from the Workshop folder after every
  build (privacy: `.pdb` contains absolute paths with the dev-machine
  username).
- XSD validation of `SubModule.xml` against vendored BUTR schemas
  (`docs/butr/SubModule.xsd`) before every Build — catches typos in
  attribute names at compile time, not at Bannerlord launch.
- `SubModule.PurgeOwnPdbFile()` runtime safety net: deletes `.pdb` next to
  the DLL on mod startup, for already-published builds.

### Known limitations (see `TODO.md`)

- Pagefile rollback lost for users on v1.2.x (clear before v1.3.1 didn't
  preserve reversible entries). Workaround: `sysdm.cpl` → Virtual Memory
  → Auto.
- M4.1 temporarily hidden in `BuildRemediationModules` — user wants to
  manually verify it's needed before re-enabling.
- M3.5 (Load Order) moved to display-only mode: vanilla launcher rewrites
  `LauncherData.xml` on every launch, auto-write is useless.

---

## v1.0.10 — strip .pdb (2026-04-30)

Hotfix before publish: `.pdb` files contain absolute paths with the dev-
machine name and can't be published to Steam Workshop / GitHub.

- `.gitignore`: `*.pdb` added without exceptions.
- `Mod/CrashDoctor/bin/Win64_Shipping_Client/CrashDoctor.pdb` removed from
  git tracking via `git rm --cached`.
- `SubModule.PurgeOwnPdbFile()` — runtime deletion of `.pdb` on mod
  startup (defence-in-depth for already-published builds).
- v1.0.10 bumped synchronously in `csproj` and `SubModule.xml`.

## v1.0.9 — junction redirect, force-crash test (2026-04-29)

- Junction `ProgramData/.../crashes` → `Modules/CrashDoctor/cache/` so
  Bannerlord doesn't wipe crash files on every launch.
- Force-crash test button (dev-only).
- Telegram-only fallback for unrecognised crashes in Copy/Export.

## v1.0.4 — localization, dialog, cleanup (2026-04-28)

- Full UI and diagnosis translation to en + ru.
- Confirmation dialog before Clear.
- Telegram header at the start of every Copy/Export.
- Mod version display in UI footer.

## v1.0.0 — initial release (2026-04-27)

- Two-pane Gauntlet UI in the main menu (crash list on the left, diagnosis
  on the right).
- 34+ YAML rules (`gpu.yaml`, `tor.yaml`, `modules.yaml`, `memory.yaml`,
  `assets.yaml`, `hardware.yaml`, `saves.yaml`).
- Parsing of `crashes/<ts>/` (crash_tags, watchdog_log, rgl_log,
  engine_config, BannerlordConfig, module_list, optionally
  crash_report.json/.html).
- Cleanup to the Recycle Bin (Microsoft.VisualBasic.FileIO).
- No dependencies: neither Harmony nor ButterLib nor BLSE — the mod works
  even when other mods are broken.
