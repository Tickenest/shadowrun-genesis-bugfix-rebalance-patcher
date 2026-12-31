Shadowrun (Sega Genesis): every change, with explanations
==========================================================

This lists the bug fixes and optional changes in the Shadowrun (Genesis, USA) patcher, which is in beta. They're built on the
game's disassembly. Every one is a separate switch that can be turned on or off, and with all of
them off the ROM is byte-for-byte the original. Nearly all were tested in an emulator against a build without it, usually by setting up the
situation directly in memory; a few rare cases haven't been seen in real play yet. None has been
tested on a real console.

The list has five parts:

  1. Bugs fixed by Shadowrun Defragged (ported here, with credit)
  2. Defragged's balance changes (optional; on by default)
  3. New bug fixes (not in Defragged)
  4. Restorations: things the code meant to do but never did (off by default, but for the greetings)
  5. New balance changes (off by default unless marked) and a faster start (on by default)

Credits: the annotated disassembly and call-tree by rudosteiner
(https://rudosteiner.neocities.org/sr-tree.html), and Shadowrun Defragged by benfoxworthy
(https://github.com/benfoxworthy/shadowrun-defragged, MIT licence), whose fixes in parts 1 and 2
were ported from their patches and checked byte for byte against them. One port is amended
(marked below): where this list's version differs from Defragged's, it says so.


-----------------------------------------------------------------------------------------------
1. Bugs fixed by Shadowrun Defragged (ported)
-----------------------------------------------------------------------------------------------

See Defragged's own release notes for full details. In short, as Defragged describes them:

- Gun accessories (Smartgun system, Laser Sight, Gas Vents) were looked up by the gun's item
  number instead of its inventory slot, so they applied to the wrong guns. (With that fixed,
  Renraku's Strike Team, Ito included, lose the accessories that suddenly started working on
  them, or they'd be far too deadly.)
- Melee instant death: with Wired Reflexes or some other cyberware, a melee hit could kill
  outright, because the defence roll was read with a stale value.
- Spell Foci, Power Foci and Fetishes did nothing in the 8th (bottom-right) inventory slot.
- The Magic screen's dice for second-row spells used the wrong spell's Spell Focus.
- A garbled party panel after a magician ran low on stun. (We haven't seen it ourselves.)
- Tar Pit could fire the moment you entered the Matrix after a shop or certain conversations.
- Lone Star: heat made "answer all their questions convincingly" easier instead of harder.
- Thon could get stuck after casting nine times (spell drain), and killing him with stun damage
  could stall the finale.
- Rockskin and the Protection Talisman reduced the damage of your spells and blows instead of the damage you took.
- A stray "1" on the Attributes screen when switching runners with an attribute of 10+.
- A garbled Contacts screen if you met a gang leader before having any contact.
- Crashing a CPU kept maglocks open for the rest of the game, not just in that building. Now they're set again whenever you go into
  a building, so crash it from a terminal inside.
- Running from Lone Star was harder in a Lined Duster or Light Combat Armour, instead of Light or
  Heavy Combat Armour.
- Agira's notebook entry said Power Focus 3; she sells rank 4.
- The Lined Duster's concealment from Lone Star's search was never implemented.
- "Hack the management database" in corp runs used Joshua's Computer skill, not the party's best.
- Defence and dice bars above 22 drew garbage graphics.
- Muscle Replacement never raised Quickness in play (only on the character sheet).
- Spells leaked graphics slots until, eventually, no spell or grenade worked and no new enemies appeared until the map changed.
  (Amended here: in Defragged's version a Confusion or Stink could, in a rare overlap with another
  area spell, stall for good with its penalty stuck on its targets; this version passes them on
  as the original game did.)
  A side effect, found in testing: in the original, Sleep, Hellblast and Mana Storm could also
  start a stray copy of their effect on the first character in range, often the caster, carrying
  whoever had last cast a spell at that character as its "caster". Against Thon, Joshua's Sleep
  was rolled as Thon's own (his dice, physical damage). With this fix it's Joshua's spell, at his
  force, against Thon's Willpower, and does stun damage, as intended.
- Repeated spells restarted an enemy's death animation, which could leave it stuck dying.
- Lone Star never treated the Allegiance shotgun as illegal, despite its description.
- Clearer Slow and Sorcery descriptions.
- An option for flash cartridges that need the save-RAM switch set before saving or loading.
- An option to make Agira's Power Focus rank 3, as the notebook first said, instead of correcting
  the notebook.

One of Defragged's fixes, "a gunshot with 0 successes still does damage", is included but
switched off: in our testing the game already turns such a shot into a miss earlier on.


-----------------------------------------------------------------------------------------------
2. Defragged's balance changes (optional; on by default)
-----------------------------------------------------------------------------------------------

- Thon's spell and Hell Hound breath at force 5 instead of 6: one die fewer, and easier to resist.
- Rockskin can't push armour past 9. A bullet does 10 boxes at most; Heavy Combat Armour stops 8 and
  Rockskin 2, so together they made you immune to guns.
- Gas Vents toned down, as SMGs became too strong once accessories worked. Recoil makes an SMG's
  shots 3 harder. A Gas Vent III took off all 3 and a Gas Vent II 2. Now a III takes off 2 for the
  first shot of a burst and 1 for the rest, and a II takes off 1.
- A Power Focus adds its rating to every spell's dice (like a Spell Focus) instead of to Sorcery.
  Because it no longer adds to Sorcery, it also no longer helps resist drain or adds to the
  party's shared spell defence, and the Magic screen and the game menu show Sorcery without it.
- Dermal Plating counts against physical spells and Hell Hound breath too.
- A Protection Talisman adds its rank as resistance dice, instead of taking half its rank off each hit.
- Tar Pit blocks a program until the run ends instead of erasing it.
- Deck Storage upgrades reworked: two of 50 Mp for each point of MPCP, whatever the deck came with. The
  first costs 200 nuyen, and each one after that 150 more. The Excalibur starts with 1,250 Mp, not 1,000.


-----------------------------------------------------------------------------------------------
3. New bug fixes (not in Defragged)
-----------------------------------------------------------------------------------------------

COMBAT AND MAGIC

- Invisibility did nothing against guns or grenades.
  The game makes an invisible target 4 harder to hit (unless the attacker has cybereyes, or is a
  dwarf or troll), and the Bandersnatch 2 harder. But for gunshots and grenade throws it checked
  the bullet or grenade itself instead of the target. So Invisibility only ever protected you from
  melee and spells.

- With a magician in the party, every spell on your runners was resisted with Body.
  Sleep, Stink, Confusion, Mana Zap, Mana Blast and Mana Storm should be resisted with Willpower. Working out
  the party's magical defence overwrote which spell it was, so with a magician along everything
  was resisted with Body. Without one, the right attribute was used.

- Stink and Confusion often did nothing when you cast them.
  The spell's strength was stored in whichever spell book was opened last, while the game reads it
  from the caster's book. So they worked only if the caster's own book was the last one opened.
  After another magician's book, or before any book had been opened since the console was
  switched on or reset (loading a game doesn't open one), the target's penalty was 0 or left over from an earlier cast. Now
  the strength always goes into the caster's book. (How big the penalty is depends on the roll;
  in one forced test with 8 successes, Stink added +4-5 to the victims' target numbers and
  Confusion +2-4.)

- A Sleep spell or concussion grenade that did nothing to one of your runners made the next hit
  on your runners do stun damage.
  These set a "this damage is stun" mark, which was cleared only if damage landed. If nothing got
  through, the next spell, Hell Hound bite or frag grenade on a runner did stun instead of
  physical damage.

- Guns came back with the wrong number of rounds after casting a spell.
  When a magician switched to a spell, the game stored the gun's rounds as a share of its clip,
  but measured against the wrong item's clip (whatever number was left over from the last thing
  the game drew), so it came back with the wrong count: in testing, a 12-round gun put away with 7
  came back full, or with more rounds than its clip holds. Both the AI's mages and the leader's
  Magic screen were affected.

- A shot that hurt someone made the game update some characters twice in that frame.
  The game lost its place in the list of characters to update, so several of them were updated
  twice and some skipped a frame. (No visible effect was seen in testing; it's fixed because the
  double updates run timers and movement twice.)

- Enemies got free shots while the menu closed.
  When you close the menu or finish a talk during a fight, the game runs about half a second of the fight before the picture
  is back and the buttons work, and enemies could shoot in it. You could heal and be hit again before seeing anything. Now the
  fight stands still until you can act, for your runners too, so it's no free reload either. The same goes when you arrive in
  a place where a fight is already on. A shot already in the air still lands. It doesn't make enemies any weaker.

- The Smartlink never sped up reloading.
  The game worked out the faster reload for a smartgun with a Smartlink, then stored it where
  nothing reads it. Now it works. For the AI's runners it halves the wait, or for guns with a slow
  reload (the Warhawk, shotguns) removes the slowdown. The leader's reload was never slowed for
  those guns, so for the leader it halves the wait in every case.

- A magician runner holding a gun who backed off a spell too draining to cast lost the gun's rounds and wasted a clip reloading.

- A magician runner you weren't controlling cast Heal Wounds at a badly hurt runner behind a wall, failed, and tried again every turn. Now they heal only someone they can see, or themselves, and otherwise fight on.

- A runner you weren't controlling, or an enemy, with a gun and a target almost on top of them often held their fire until someone else had shot.

- A magician runner putting a spell away for a gun took an empty slot before it instead, and fought bare-handed.

- A hired runner given the Electronic Kit or Enchanted Dagger to hold fired it like a gun (endless shots, or every clip wasted); now it puts it away and fights bare-handed.

- A hired runner kept aiming at a foe already removed or downed until the foe list caught up (up to a second), or at one dying from a spell until it had finished dying; now it picks a live one.

- An earlier version of the fix above, which doesn't skip a foe dying from a spell. (Off by default)
  Kept so that the patcher can recognise it and take it out. Only one of the two can be on.

- A hired magician whose gun was empty with no clips picked a spell and dropped it for its fists
  at once: it never cast.

- A hired runner holding grenades, with an empty gun and no clips, threw one, then dropped the rest for its fists.

- The leader kept a target after it was gone (left the screen, or a map change): A could then aim
  at whatever spawned into its place, off the screen, and start a fight.

- Leaving the Start menu in a fight moved your target off the last foe the game tracks, to the first one on screen.

- Every bare-handed blow that did damage counted as a kill towards karma.
  Each blow that hurt a foe counted, down or not, so one ordinary foe counted four to six times. Now each
  foe counts once, when the blow puts them down. A kill with hand blades that left exactly no
  health wasn't counted at all; now it is.

- A foe already out could count as a kill twice.
  A blast catching one who was falling, or a shot hitting one who had just run out of stun, counted the
  kill again: towards karma, a ghoul bounty and Lone Star's interest in you.

- Ghouls killed hand to hand didn't count towards a ghoul bounty.
  Only those killed by shots, spells and blasts did. The same gap let you kill pedestrians by hand
  without drawing Lone Star's attention; now it counts as shooting one does.

- An enemy mage knocked out mid-spell could get back up.
  As the spell landed, its cost to the mage left them 1 stun even if they were already out. They stayed up or
  stood again, sometimes with bullets passing through them, and could count as a kill twice.

ITEMS, MONEY AND SHOPS

- Hiring a runner undid the rest of the party's progress.
  When you hired someone, the game reloaded Joshua and your other runner from their last
  snapshot (taken when you enter or leave a place, save, dismiss someone or get paid). Damage, karma spent and
  items gained since then were undone, and used medkits came back. It could also put the
  "hired for good / one run only" mark on the wrong runner.

- A runner hired for one run stayed after a courier or bodyguard run. (Off by default)
  Only Mr. Johnson's payment sent one-run runners home, and these two runs pay at the drop-off, so
  they stayed until a run he paid for. Now they leave at the drop-off too, and the run counts towards
  the later fee and greeting of every hired runner still standing. One who is down leaves as left behind. Off unless chosen, as it takes
  free help away.

- Discarded armour could stay worn.
  Some runners' first armour (Winston's, for one) carries no worn mark, so discarding it or giving it away left them wearing it, though they no longer carried it.
  And selling a spare of the kind worn took off the one being worn. Now armour comes off when it leaves, and only then,
  unless the runner keeps a spare of the same kind.

- Equipping new armour took a second press, and the runner was left with none in between.
  With armour on, Equip on another armour only took off the one worn; the old armour also kept its worn mark.
  Now different armour goes on in one press. Equip on the armour already worn, or a spare of the same kind, still takes it off.

- Answering "No" to discarding your equipped item, or selling it, could later cost you your gun.
  Both set an "equipped item removed" flag that wasn't cleared afterwards. The next item removed
  for any reason (using up your last medkit, blasting a door with a grenade, the next sale) then
  unequipped your gun and lost its loaded rounds.

- What you did next changed the spell already in flight.
  A spell's damage came from the spell, force and roll its caster had when it landed, not when it was cast. Changing spells gave
  it the new spell's damage; changing to one that does no damage, such as Rockskin, usually killed whoever it hit. Casting again
  or firing a gun while Sleep or Mana Storm was passing through a group gave the rest the new roll. Now a spell lands as you
  cast it.

- Being paid by Mr. Johnson switched you to another runner.
  With a hired runner in the party, control usually passed to the next runner. Now it only does
  when the runner you control was hired for that one run and leaves.

- Safes gave "you find nothing" when the leader's inventory was full.
  The safe meant to give its medkit or item to any runner with room, but only ever checked the
  leader.

- Safes said "you find nothing" when no one could carry the find.
  With every runner's inventory full (or clips that would take the leader past 20 spare), the find was lost without a word, and
  a safe on the ground floor still made the next ones more likely to be empty. Now the message names the
  find and says no one has room, and that safe doesn't count against you. The find is
  still lost; after a lift ride the safe holds a new roll.

- Loot next to an item you couldn't take couldn't be picked up.
  After refusing one drop (full inventory, or 20 clips), the game lost track of where you were
  standing, so nuyen or clips beside it stayed on the ground.

- The hospital refused a treatment costing exactly what you had.
  Every other payment in the game accepts the exact amount.

- Accessories could be bought for a gun you'd already sold.
  The weapon shop kept your choice of gun after you sold it, took the money and "fitted" the
  accessory to an empty slot.

- Kipp's level-6 programs could overfill your deck, and Wilma refused sales that fit.
  Kipp checked the storage for level 4 when selling level 6, and neither seller counted the copy
  you were replacing.

- Buying cyberware cut the wrong magician's spells.
  Cyberware lowers essence, so a magician's spells above the new Magic get lowered. The game
  lowered the spells in the last book opened, possibly another runner's (or, before any book had
  been opened since the console was switched on or reset, nothing at all).

- Giving away the gun in your hand left its round count on the panel beside your fist, and the
  next gun you drew from bare hands took that count as a percentage of its clip (a full 30-round
  clip given away: 30% of the next gun's clip).

- The panel's round count beside the hand wasn't redrawn when the hands were emptied: after
  giving away or discarding the gun in hand it kept the gun's count beside the fist, and after a
  Lone Star arrest that didn't send the party to the station, every runner kept theirs. Blowing a
  locked door with a frag also left the count one too high (with the last frag in hand: its "01"
  beside the fist). Now each redraws the count, as the game does elsewhere.

- Hitting a Hell Hound with a spell while it was biting could leave no spells or grenades working.
  The hound's bite and a spell on the hound kept their pictures in the same place, so a spell at
  a biting hound (or a hound biting under a spell) lost one of the 18 graphics slots that spells,
  grenades, bites and enemies share, until the map changed. Run out of them and no spell or grenade works. Now the spell's picture
  replaces the bite's (the bite's damage still lands) and no slot is lost.

- A dead enemy that had gone off the screen was "removed" again every frame, each time giving
  back a graphics slot that might by then belong to something else (a Hell Hound's bite, another
  enemy, a spell), so two things could end up drawing in one slot. Now it's removed once.

- A Stink or Confusion could get stuck on an enemy that had already been taken away (killed and
  gone off the screen), losing a graphics slot until the map changed and leaving its penalty on
  every target. Now the spell ends there, as when it runs out.

- Picking up the Spirit Eyes item a Hell Hound leaves could take away a new enemy that had since
  taken the hound's place in the game's list, or free a graphics slot twice. Now only the hound's
  own body is taken away.

- Someone escorting the party (a bodyguard run's client, for example) left a stale record behind
  after a map change. When the run ended, the game took that stale record away again and gave
  back its graphics slot, which by then could belong to an enemy, a spell or a grenade, so two
  things could end up drawing in one slot. Now a stale record only has its mark cleared, and
  live ones are taken away as before.

- After a Lone Star arrest, a legal gun you kept came back with the wrong number of rounds.
  The arrest empties every runner's hands but kept the gun's round count where the game expects
  a percentage of a clip, so a pistol with 10 of 12 rounds came back with 1. Now its rounds are
  kept as they would be if you had put it away.

- Switching straight from grenades in hand to a gun reloaded the gun for free.
  With grenades in hand the game keeps your put-away gun's clip as a percentage; choosing a gun
  from the grenades skipped the step that turns it back into rounds, so the percentage was read
  as rounds (a pistol at 6 of 12 came back with 12). Choosing another kind of grenade erased the
  gun's rounds. Now both work as they do from bare hands.

- Discarding or selling the grenades in your hand emptied your put-away gun's clip.
  Now the gun keeps its rounds, as when the grenades are given away or the last one is thrown.

- Blowing a door with the last frag grenade you were holding left your hand "holding" the empty
  slot, and the next throw threw a frag you didn't have. Now your hands are emptied.

STORY, NOTEBOOK AND SAVES

- Finding Vigore's bunker deleted an unrelated clue.
  Along with Vigore's case files, the game also removed the Fuchi NewsNet story about the
  computer at the Shiawase nuclear plant. That note carries passcode letters, and it's one of the
  five stories that unlock the optional UCAS job ("CHERNOBYL", 50,000 nuyen).

- Mitsuhama's branch-office door did nothing in part of the Aragorn story.
  While you're looking for Aragorn, holding certain notebook files (such as Boris Errascoe's
  release file, which is never removed) made the door do nothing at all.

- A new game started after pressing Reset, or after finishing the game, inherited the last
  game's state: Lone Star's and Renraku's interest in you, a previous bodyguard client following
  Joshua, Spirit Eyes' quest, and the count towards Electronics karma. Only switching the console off and on cleared them.

- A damaged Game 2 save was "repaired" from Game 1's copy.
  The game keeps two copies of each save. When Game 2's first copy was bad, the repair code used
  Game 1's addresses, which could overwrite Game 1. Now Game 2 repairs from its own good copy.

- Lone Star's permit and ID checks hardly ever failed: the roll against Joshua's Charisma read the next attribute with it.
  Now the roll is against Charisma, so expect more arrests: with Charisma 3 the fine is accepted 4 times in 10 and an ID 4 times
  in 20; with 6, 7 times in 10 and 7 in 20. Being short of the 500 nuyen fine gets you arrested, as before.

- Lone Star's search skipped the runner after an empty party slot.

- The last grenade of a kind was thrown as the wrong kind.
  The inventory slot was emptied before the grenade's type was read, so the last concussion or
  scatter grenade did a frag's damage.

- Certain large numbers were displayed wrongly. For example, 655,360 nuyen showed as 0.

- A spell already at its maximum level could still be bought, at a stale price, pushing its force
  above the caster's Magic.

- After looking at a shop's gun page, selling an item could pay another page's price.

- The karma screen let Pistols, SMGs or Shotguns go to 13 when bought from 0 with Firearms at 12. (Off by default)

DECKING

- A failing Rebound still bounced the IC's attack back at it.
  When the IC hit harder than Rebound could take, the program should break without bouncing
  anything. Its reload overwrote the "failed" result, so the game treated it as a draw.

- Opening the deck screen from a computer node cut your dice there.
  A node's attempts get two thirds of your pool. Visiting the deck screen from the node put back
  the half-pool setting, so every attempt afterwards rolled with half.

- The "Double Retreat" trick skipped a node's IC.
  Retreat from a cleared node's own menu put you straight into the next node's menu without meeting its IC. So you could enter
  a guarded node, Retreat to the cleared node you came from, Retreat again, and use the guarded node freely. Now its IC is
  waiting, as on any other arrival.

- After a successful Relocate, the next Trace IC met, in any later node or run, derezzed on its
  own with no roll.

- Jacking out while Tar was taking a program carried the take into the next run, where it
  scrambled that node's IC. The program is still lost, as before.

- Jacking out during Slow made the next run's first Attack fire Slow instead.

- The shop's descriptions of deck stats were vague, and Evasion's was wrong: it does nothing against IC attacks. It makes your
  Attack, Slow and Degrade work better, and makes it harder for Trace IC to lock on. The descriptions of Evasion, Masking, Sensors,
  the MPCP and Response now say what each one does. Only the text changes.

- Jacking out while Slow's shot was flying let it land in the next run.

- Jacking out while Degrade was flying froze it; the next run's Degrade picked it up and landed early.

- Smoke kept working after you left its node.
  Leaving a node while Smoke was still running switched off its picture and its countdown, but not
  its effect: nearly every roll, yours and the IC's, stayed harder in later nodes and even in the
  next run, with no smoke on screen.

- Mirrors kept protecting you after you left its node.
  The same fault, in your favour: IC in later nodes went on missing you more often, with no copies on
  screen.

- Erasing Smoke from memory while it ran left its effect on.
  Its countdown stopped but not its effect, so nearly every roll stayed harder for both sides. Mirrors was already right.

- One destroyed IC could count twice towards karma.
  If Attack and Rebound hit it almost together, the second hit counted the kill again. An Attack landing
  just after Deception or Relocate got rid of the IC no longer counts as a kill either.

- The first kill after switching on gave a free karma point. (Off by default)
  The count towards the next point isn't saved, and began at its last step. A new or loaded game
  now starts it whole. Off unless chosen: every load then restarts the count, so someone playing in
  short sessions may never reach a point.

- Jacking out in the middle of Deception left its scan running: in a later run, the first IC met
  could be passed with no roll.


-----------------------------------------------------------------------------------------------
4. Restorations (off by default, but for the greetings)
-----------------------------------------------------------------------------------------------

Things the game's code clearly meant to do but never did. They change how the game plays, so
they're choices rather than fixes. In the patcher they're under "Game balance", and the greetings under "Story and saves".

- Corp scientists' floor hint: a persuaded scientist names the floor of the package you're after.
  The routine exists but is never called.
- Gunderson's and Mortimer Reed's unused "back again" greetings. (On by default) Normally they greet you as a
  stranger every time. (Uses one spare byte of the save; old saves still load. With an old
  save, the first greeting plays once more before the "again" one.)
- The Security Pass is taken back when you leave a building, as the code computes but never
  stores. Harder: one pass, one visit.
- Gun range counts: every shot is rolled as point-blank in the original, because the routine
  that works out the range is never called. With this on, the target number is 4/5/6/8 at
  roughly under 50, 120 and 250 pixels, and beyond, for both sides. In testing, close fights barely change
  but a street fight at range roughly halves the hits.


-----------------------------------------------------------------------------------------------
5. New balance changes (off by default unless marked) and a faster start (on by default)
-----------------------------------------------------------------------------------------------

THE MATRIX

- Medic heals as well however badly you're hurt. (On by default)
  The original Medic needs a 4 or better on each die while your Persona is nearly whole, a 5 once
  it's damaged and a 6 when it's badly damaged, so it heals least when you need it most. Now it
  always needs a 4.

- High-security nodes hamper your programs less.
  A node's security takes dice away from every program that rolls them, except Medic: one at
  security 2, two at 3, three at 4. A starting deck has few dice to lose, so its programs fail
  more often in such nodes. Now they lose none, one and one. The rating bars and the deck screen's
  dice bar count it the same way, and so do the node's own tries (such as Transfer Data).

- High-security nodes: choose what each colour costs. (On by default; instead of the one above)
  The same dice taken away, set by the node's colour: blue nodes take none in any case; green,
  orange and red take 1, 2 and 3 in the original. You choose each (green 0-1, orange 0-2, red
  0-3), each on its own. As given, green nodes take none and orange and red keep the original's. The
  rating bars and the dice bar count it the same way, and so do the node's own tries (such as Transfer Data).

- Smoke lets you slip out of a fight.
  Smoke makes everything harder for both sides, which is rarely worth a turn. Now, while it's running,
  Sleaze and Deception work in the middle of a fight, and Smoke doesn't make them harder. Deception still
  does nothing against Barrier and Black IC. It needs the Smoke fix in part 3.

- A, B and C matter more in the Matrix. (On by default)
  The button you run a program with splits your dice between attack (A), both (B) and defence (C) until
  the next program or node. Limits on those dice left A seldom better than B. Now Attack with A has no limit,
  but while you're on A your deck's Hardening takes nothing off a hit. C's defence has no limit either.
  B is unchanged. A deck with no Hardening, like the first one, gives up nothing extra on A.
  On A, Attack's rating bar beside its slot shows the extra dice too.

- More karma in the Matrix. (On by default: 6 destroyed, 8 got past)
  The original gives a karma point for every 8 IC destroyed, and nothing for getting past IC with Deception,
  Sleaze or Relocate. Two separate rates: a point for every 6, 4, 3 or 2 destroyed, and for every 16, 8, 6,
  4, 3 or 2 got past (each IC once a run; destroying it later
  still counts too). Both add to one count, which starts again at each point.

- Far fewer worthless datafiles.
  A third of the files you find in datastores are worth nothing to Roscoe. Now 1 in 14 is, and the rest are
  spread more evenly. The average price is the same, so the best prices turn up less often.
  A second choice also raises the average price by 15% in the simple and moderate systems, leaving the big corporate ones'
  average as it is.
  Files from blue nodes, the least secure, are always worthless, as before: the security multiplies the price, and theirs is 0.

- A Decker starts with a better cyberdeck.
  Every class finds the same deck among Michael's belongings, so a starting Decker is little better in the Matrix than a Samurai.
  Now a Decker's has Attack 4, Deception 4, 70 Mp of memory and 150 of storage, for 3, 2, 30 and 100. Only for a new game.
  With Attack at 5 in the patcher, both programs load together only with more memory: 90 Mp is enough.
  With Deck Storage upgrades reworked (part 2), its extra 50 Mp of storage counts as the first upgrade: the next costs 350 nuyen.
  The patcher sets the programs' levels and the memory.

- Computer skill counts for more in the Matrix.
  Your skill gives your programs bonus dice, but never more than the program's level. Now the limit is the program's level or your
  Computer skill, whichever is higher. It helps when your skill is above your programs' levels.

- Good Masking can save a program from Tar. (On by default)
  Tar Paper and Tar Pit take any Attack, Slow, Degrade, Rebound, Sleaze, Deception or Analyze that fails in
  their node, however good your deck. Now Tar must
  first roll its rating against your Masking. Against rating 5, with no alert, you keep the program 40% of the time at Masking 6
  and 87% at 12; at 3, hardly ever. An alert makes it harder.

- Delete programs from your cyberdeck. (On by default)
  The original has no way to remove a program, except Tar Pit erasing it. Now, outside the Matrix, the deck screen's Storage, Erase
  goes on past your data files to your programs, each with its level and size. The answer starts on No; Yes deletes the program
  and frees its storage. Shops sell most programs again from level 1; Rebound and Degrade come only from Wilma Temmenhoff (level 3) and Kipp David (level 6).

- New Matrix maps, in three sets. (Off by default)
  For those who know the original's 25 systems by heart. Each system keeps its own nodes, with the same contents, security and IC, each
  as many steps from the entrance as before. What changes is where they are and which ones connect; about 7 connections in 10 are
  the original's, and there are some more of them. Where a system has a department that suits a file or module in the right place, it is
  behind it, a little more often than in the original. The safest ways from the entrance to the CPU and the datastores meet about as much IC. From a terminal inside a building the CPU is about as far as it was, but a datastore
  can be easier or harder to reach. The smallest systems can't change much, and two keep the same connections. If you explore
  instead of taking the shortest way, you can meet somewhat more IC than on the original maps. You can switch in the middle of a game.

- Simpler Matrix help from inside a building. (Off by default)
  Almost half of the original's Slave Modules do nothing when you turn them off, and a corporate building's terminals enter its system at
  different I/O Ports, some far from any useful module. With this there are only two kinds: Security Cntrl turns off the
  cameras and ends the alarm (though one that was sounding when you jacked in starts again when you jack out, as in the original: see the
  next one), and Maglocks opens the locked doors. All of a building's terminals enter at the same I/O Port, with one of each kind 1 to 3
  nodes away. Each node's security and IC stay the same. On some floors, mostly Ares's, the CPU and the datastores are farther away than
  before. The two kinds are also what you find on runs from the city. Made to go with the new maps, and works with the original ones too.

- Turning off a building's security stops its alarms for good. (Off by default)
  In the original, shutting off Security Cntrl through the Matrix ends an alarm and the cameras, but a loud gun or a failed trick soon sets
  off a new one, and an alarm that was sounding when you jacked in starts again when you jack out, unless you cancelled the alert at the
  CPU. With this, nothing sets off an alarm in that building until you leave it. Crashing the CPU does the same. Guards still patrol, and
  one who catches you still fights. The Security Terminal works as before. A few texts still say that an alarm goes off when none does.
  The story's own alarm at Renraku's safe still sounds, and after it the building's alarms work again.

- More beginner Matrix work from Mortimer Reed.
  One in 8 of his offers is a simple Matrix run. Now 2 in 8 are: the second, from 425 nuyen and 2 karma, takes the place of his ghoul bounty.

- Johnsons want the file you were sent for. (On by default)
  On a Matrix job to bring back a file you could delete it as soon as you had it and still be paid. Now it must still be on your
  deck when you see the Johnson. Without it the job isn't paid, but that visit opens it again, with its passcode: fetch another copy, or give it up. The Johnson won't say why.

THE STREETS AND STREET JOBS

- Cabs are free on courier and bodyguard runs.
  Only to the run's next stop. A typical run for Julius Strouther or Mortimer Reed pays about 190 nuyen and its cabs
  cost about 86 with the way back, which still costs.

- Better work from Gunderson.
  He offers two fights with the Halloweeners in place of one escort and one courier run. When he complains of vandals it's
  three thugs with only their fists, from 100 nuyen and 1 karma. Otherwise it's four, two of them with light pistols and vests, from 150 nuyen
  and 2 karma. The patcher sets their aim, or brings the original four, whose leader has an SMG and an armor jacket. The patcher offers one to four of the thugs with fists. Both his ghoul bounties start at 20 nuyen a ghoul; one started at 10. Negotiation
  still adds to each.

- More karma for Reed's and Strouther's street jobs.
  Mortimer Reed's and Julius Strouther's escort and courier runs give 2 karma, not 1. Their gang fights give 3 karma and pay from 300 nuyen;
  they gave 2 and paid from 160 (Strouther) or 190 (Reed).

- Gang fights pay for the gang you beat.
  In the original you can slip out of a gang fight and still be paid in full. Now beating part of the gang earns that share of the nuyen
  and karma, rounded down (a job worth 1 karma gives it only for the whole gang), and beating none leaves the job open.

- A bonus for an escort who saw a fight.
  If an enemy attacks while you're escorting a client, hit or miss, or goes down before they can, the client pays half as much again, and at least 50 more.

- More encounters while escorting.
  While your client is with you, each check for an encounter on the street is twice as likely to bring one. Before the pick-up and after
  the drop-off, nothing changes.
  Until you've picked up Michael's belongings at the motel, the chance stays as in the original. The patcher can start it from the first escort.

- Street enemies drop more nuyen.
  On the streets of Redmond and Puyallup, half of those who fall drop nuyen, 50 or 30. In the original 3 in 10 do, 25 or 10. Medkits drop as often as before.

- Gangs drop things in their hideouts.
  On a Johnson's job against a gang, those who fall can drop what enemies on that district's streets do: nuyen or a medkit in Redmond and
  Puyallup, nuyen, clips or their own gun in Penumbra. In the original they never drop anything.

- More ghouls on a ghoul bounty.
  While you're on a bounty, the abandoned buildings where ghouls live check for an attack every 13 seconds, not 17. Two in three of the
  gargoyle groups, which pay nothing, stay away while you're on one, wherever you are.

- Treasure in the abandoned buildings.
  The original leaves them empty. Now there may be nuyen, clips, medkits, patches, grenades or a gun lying inside. Each
  building gets one chance, then none until you finish a job. The one with the Hell Hounds and gargoyles holds better things.
  Now and then the find lies close to the entrance.

- Karma for finding treasure.
  The first treasure you pick up in an abandoned building after each job gives every runner 1 karma too.

- Locked strongboxes.
  About one treasure in three (35 in 100) is a locked strongbox, drawn as a small corporate safe. Stepping onto it makes your best
  Electronics try its lock, as at a locked door (a kit helps). It needs 2 successes, kept between tries: step off and back
  on to try again. A try with no successes jams it for good. Inside: double the nuyen, or clips, medkits, grenades,
  patches, a Predator, an Electronic Kit, an AK-97 or an HK227-S; in the Hell Hounds' building trauma patches, grenades,
  an AK-97, a Roomsweeper, an Allegiance, a level 1 Power Focus or a Fetish. The message says what you found ("Electronics opens the strongbox: AK-97 SMG.");
  the find goes to the first runner with a free slot; with everyone's hands full it stays open, the same find waiting while
  you're still in the building. Passkeys don't help: a strongbox isn't a maglock.
  Clips past 20 are lost, as with any clip you pick up; with 20 already, the box waits.

The numbers in these job and street options (pay, chances, how often, how many) can be changed in the patcher; those given are its defaults.

CORPORATE BUILDINGS

- Corporate safes are locked.
  Open one with Electronics, much like a maglocked door (but no passkey or grenade opens it), or do well at a floor's Security Terminal and all that floor's
  safes unlock until you leave the building. Ares's second floor and Renraku's first have no terminal. Turning the maglocks off through the Matrix unlocks them too. A job's package is never in a locked safe (once taken, that safe locks like the rest after a lift ride), and the story's safes are never locked (once opened, after a lift ride one is an ordinary locked safe; the original gave a job's package again). The patcher sets the lock's level.

- Better things in corporate safes.
  A safe held at most 250 nuyen, or clips, a medkit, patches or grenades. Now some hold 300 to 1,000 nuyen: the most at Fuchi, which rarely
  has a level 2 passkey or an Electronics Kit too. Ares has guns and grenades, Lone Star clips and medical supplies. Mitsuhama has Fetishes, Spell Foci no shop sells and, rarely, a level 1 Power Focus,
  Protection Talisman or Combat Sense Spell Lock (the Talisman does nothing at level 1 without the Talisman change above). At Renraku you may find a datafile that goes onto
  your cyberdeck, for Roscoe to buy at 1,000 to 1,500 nuyen; with no deck or no room on it you get 300 nuyen. The patcher sets the least it sells for. Level 1 foci, talismans and spell locks, wherever you got them, sell for half the usual.

- Emptying a floor's safes makes the rest emptier.
  Each safe opened on a floor should make the next there likelier to be empty, but the game looked only at the ground floor's count: safes opened there spoiled your luck on every floor, those upstairs never did. Now each floor counts its own.

- Security Terminals count the floor's safes. (On by default)
  A line such as "Safes: 8, opened 3." Safes close again after a lift ride, as they always have.

- Maglock Passkeys stop at level 3.
  One level 5 passkey, 20,000 nuyen, opens every maglocked door in the original. Now no key counts as more than level 3, which still opens about three
  quarters of the corporations' doors. On a better lock its level comes off the door's when you use Electronics. Hobbs and Max
  sell level 2 and 3 keys in place of their higher ones (Hobbs' 5, Max's 4 and 5). Level 2 now costs 20,000 to 25,000 nuyen and level 3 25,000 to 37,500, before any discount.
  Keys don't help with locked strongboxes.

- The Electronics Kit helps a little less.
  With a kit each die on a maglock needs 4 or better, not 3. You still roll 2 more dice. The patcher sets both.

- Karma for Electronics work. (On by default)
  Every 8 maglocked doors, locked safes or strongboxes opened with an Electronics roll, each runner gets 1 karma (adjustable, 2 to 15).
  Passkeys that open a door outright, grenades and Security Terminals don't count. The count is saved; old saves load.

- Electronics can spot corporate traps.
  Hidden cameras, floor sensors and laser fields test your party's average Quickness. Now your party's best Electronics is used instead when it's higher.

- Invisibility only fools eyes.
  While your leader is invisible, the original brings no chance meeting of any kind. Now, in corporate buildings, what doesn't go by sight still
  comes: hidden cameras, floor sensors, laser fields, Hell Hounds, security mages, open security panels and database terminals. Patrolling guards,
  clerks, scientists and Company Men still pass you by. If one of these sets off the alarm, its guards fight you, invisible or not.

- A way out of Mitsuhama's back lift.
  The only way out of its floors was a level 4 door. Now the door by the lift on the third and fourth floors is level 3, so a level 3 passkey always gets you out, and in to those rooms' safes.

- Break into corporate buildings without a job.
  With no job in hand (or only a ghoul bounty), a corporation's door, or Lone Star's, offers to break in. Inside it's as on a job, with
  no package and no pay, and nobody inside names a floor for one. Lone Star's heat rises as you
  break in: 1 for a corporation, 3 for Lone Star's offices (the patcher sets both).

- Search the database from a building's terminals.
  The single terminals in corporate buildings offer Database beside Cyberspace: your best Computer against 5, 2 or more
  successes name the package's floor, 1 finds nothing, none sets off the alarm. In the original only a random encounter's terminal did.

- Shorter building alarms.
  A building's alarm sounds for 25 seconds, not 40, while the lifts and the way out are shut and guards come instead of the
  usual encounters. Being caught again starts it over, as before. Adjustable from 10 to 35 seconds (at 60 frames a second).

- Alarm countdown beeps.
  In a building's alarm's last 10 seconds the klaxon stops and a short beep sounds once a second instead, so you can hear the
  alarm running out; the alarm itself is unchanged. Caught again during the beeps, the alarm starts over and the klaxon comes back
  (unless the alarm is set no longer than the countdown: then it is all beeps). Adjustable: 3, 5, 10, 15 or 20 seconds.

THE REST

- Skills by class.
  Each class has its own skills: a Samurai's are Firearms, SMGs, Shotguns, Melee and Throwing; a Decker's Computer and
  Electronics; a Shaman's or Mage's Sorcery. Pistols, Biotech, Reputation and Negotiation belong to everyone. A skill
  outside the class stops at 8, not 12, and costs half as much karma again (both adjustable). Skills already higher are
  kept. Hired runners follow their own class.

- Hired runners open fire from farther away. (On by default)
  Runners you aren't controlling only shot at a target within about 120 pixels, or 90 on the offensive, and held their fire while
  walking up to it; enemies soon shoot from any distance. Now they shoot at anyone in sight within 160 pixels (adjustable,
  120 to 200; above 170 they may shoot at someone behind a wall). In Full Defense they don't fight, as before.

- Hired mages save their strength and use their guns.
  A Mage or Shaman you aren't controlling draws their gun once their stun bar is down to 8 of 10 (adjustable, 2 to 10; at 10 they always shoot), not only
  when the next spell could knock them out. They still heal, and without a gun and ammunition they cast for as long as they can.
  Their own spells seldom stun them, so below 10 you'll seldom see it.

- Quick spell switch. (On by default)
  With a spell in hand, hold B and press C to take up the next spell in your book, at its full force. C alone still
  changes the leader.

- Skip the SEGA and FASA screens. (On by default)
  The game starts at the title.

- Faster title screen. (On by default)
  The title appears in about 1 second instead of 4, and Start works at once. In the original a press isn't acted on for the first 7 seconds.
  The patcher can make Start wait up to 5 seconds.

- Save-RAM switch for flash carts: see part 1. (Off by default)

- Party invulnerable, from Defragged. (Off by default; for testing only)
  Your runners take no damage, and casting doesn't tire them.

## The game's own numbers

The patcher can also change 488 numbers in the game's own tables: weapons, armor, item and cyberware prices, spells, job pay and
enemies. They're all the original's until you change them, and none of them has been play-tested at other values.
