# Changelog

All notable changes to ForeverSurvivalBuffs are listed here.

## Unreleased

## 1.4.4

- In the game's AddOns list, with Zul's Toolkit installed, it's listed inside Zul's Toolkit (as Spoken's
  modules are). It still works on its own: without the toolkit it's listed by itself.

## 1.4.3

- Zul's Toolkit's mark on the icon is bigger, the same as on CurseForge.
- The game's AddOns menu by the minimap keeps the plain icon, without the mark.

## 1.4.2

- The icon (in the game's AddOns list and in Zul's Toolkit's window) carries Zul's Toolkit's mark
  in the bottom-right corner, as on CurseForge.

## 1.4.1

- Part of [Zul's Toolkit](https://www.curseforge.com/wow/addons/zuls-toolkit), a set of small
  quality-of-life addons: in the game's AddOns list it's now under "Zul's Toolkit", and on
  CurseForge the toolkit shows up as an optional dependency. The addon works as before without it.
- With Zul's Toolkit installed, the options page is under Options > AddOns > Zul's Toolkit.
  Without it, it stays where it was.

## 1.4.0

- Alchemy: the elixirs, flasks and protection potions in your bags show up in the buffs window,
  in their own section, to be ticked like any other buff. The reminder shows while the buff is
  off and you still have one to use; with none left the row stays (greyed, "None in bags") as long
  as it's ticked. The expiry warning works on them too.

## 1.3.0

- Warn before any buff runs out: a clock on each buff in the buffs window (apart from the
  reminder: it warns whether or not the buff is ticked), and one below the list
  for all of them. Only the sleeping bag is ticked at first. Weapon enhancements count
  too.
- How long before the end to warn is set in the options: 1 to 10 minutes (3 by default), the same
  for every buff.
- Buffs window: ticked buffs in full white, the others faded, spells not learned yet
  left out, and the ones that can't apply say why
  on the right; whether a buff is on you is in the row's tooltip. A gear under the title bar opens the
  options.
- Options: "Default choices" puts this class's buffs back to the defaults (both lists and the expiry
  warnings), after asking.
- The minimap button's right-click menu is just Settings and Hide minimap button, like Old Friends
  List's (the rest is in the options; left-click opens the buffs window).
- The minimap button's cheese is a little smaller and centred, so the ring doesn't cut it.

## 1.2.0

- Sleeping bag: 3 minutes before Well Rested runs out its reminder shows again, softly fading in
  and out with a golden tint, so you can use the bag again in time. The tooltip says how long is
  left, and the buffs window shows "Ending soon".

## 1.1.7

- The cheese in the buffs window's portrait is centred in its circle.

## 1.1.6

- The buffs window's round portrait shows the whole cheese instead of a close-up.
  (It's a new file: restart the game after updating, a /reload isn't enough.)

## 1.1.5

- New icon: a single cheese wedge, easier to make out at small sizes (minimap button, buffs window,
  addon list).

## 1.1.4

- The reminders start a little lower, so they don't cover your character. If you never moved them
  they move by themselves; otherwise use the Reset button in the options or `/fsb reset`.

## 1.1.3

- Simpler minimap button tooltip: just the name and what the left and right clicks do.
- Portuguese: "Clique esquerdo" and "Clique direito" in the tooltips.

## 1.1.2

- A list of buffs for dungeons and raids: the buffs window has two tabs, "Outside" and "Dungeons and
  raids", and the addon switches between the two lists by itself when you go in and out. Until you
  change it, the dungeon list is the same as the other one.

## 1.1.1

- Class buffs are recognised at every rank, also when the game names the higher ranks differently.
  In Portuguese, rank 1 of Arcane Intellect is "Inteligência Arcana" and the others "Intelecto
  Arcano": only rank 1 counted, so the buff showed as missing.
- The buffs window shows the names of the ranks you learned when they differ
  ("Inteligência Arcana / Intelecto Arcano").

## 1.1.0

- Fixed the Lua error "Auras cannot be accessed when secret while tainted": in combat and in some
  instances the game hides your buffs from addons. The addon no longer reads them then, and keeps
  what it last saw until you can be checked again.
- Choose your buffs: besides Well Fed, the camp buff and the sleeping bag, you can tick the buffs of
  your class that stay on you (Arcane Intellect, the mage armors, Ice Barrier, Inner Fire, Power Word:
  Fortitude, Battle Shout, blessings, aspects and more) and the temporary enhancements on your
  weapons (sharpening stones, oils, poisons, shaman imbues). The three survival buffs are still on by
  default, and each can be turned off. Choices are kept per class.
- A window lists every buff you can choose, with whether it's on you right now.
- Minimap button: left-click opens the buffs window, right-click the options. The same in the
  game's AddOns menu.
- An options panel (Options > AddOns > ForeverSurvivalBuffs): turn the reminders off, hide them in
  combat (on by default), unlock to place them, icon size, reset the position, the minimap button.
- The sleeping bag reminder no longer shows at the maximum level (it only gives experience).
- The reminders keep their position from 1.0.x. Slash command `/fsb` (`/fsb help` lists the rest);
  `/sb` and `/fbr` are gone.
- English and Português (Brasil).

## 1.0.0

- First release (CurseForge only): reminders for Well Fed, the camp buff and the Cozy Sleeping Bag.
