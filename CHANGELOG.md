# Changelog

## 0.5.0

- On first load a hunter gets the "GigaTrack" macro (`/click GigaTrackButton`) made for them, in the Character tab, with one chat line saying where it is. It is made once per character, so a macro you delete is not made again. Saved in the new per character variable `GigaTrackCharDB`.
- New settings panel (Options, AddOns, GigaTrack, or `/gigatrack options`) with a "Raptor Strike combo macro" checkbox, off by default and greyed out until you know Raptor Strike. Ticking it makes the character macro "GT Raptor Strike" (`#showtooltip`, `/click GigaTrackButton`, `/cast Raptor Strike`). Unticking deletes it. `/gigatrack combo on` and `off` do the same. A "Make tracking macro" button makes the plain macro again.
- GigaTrack records what it wrote and only edits or deletes a macro that still reads the same, ignoring trailing blank space. This applies to "GigaTrack" as well, so `/gigatrack macro` no longer overwrites a macro of yours with that name. A macro of yours with the same name is left alone, and you are told. A macro that already reads exactly like ours is adopted, so unticking the box removes it. Nothing is made or deleted in combat, it waits for combat end. A full macro list and a failed create, update or delete are reported in chat instead of being called a success.

## 0.4.0

- Renamed from AutoTrack to GigaTrack, because another add-on already uses the name "AutoTrack" on CurseForge, and the CurseForge app overwrites a folder that shares a project's name. Folder `GigaTrack`, title "GigaTrack", `GigaTrack.toc`.
- The track button is now `GigaTrackButton`: use `/click GigaTrackButton`. `AutoTrackButton` and `HunterHelperAutoTrackButton` still work and follow the same rules: out of combat only, nothing set when the track is already active.
- `/gigatrack` is the command, and `/autotrack` still works. `/gigatrack macro` makes a macro named "GigaTrack" (`/click GigaTrackButton`). An existing macro named "AutoTrack" is updated in place, not duplicated.
- Saved variable is now `GigaTrackDB`. Your settings are copied once from `AutoTrackDB`. That variable only loads while the old `AutoTrack` folder is installed, so keep the folder for one launch, then delete it. The import is tried again at login and is safe to repeat.
- If the old AutoTrack add-on is loaded at the same time, GigaTrack stays hidden for that launch (it only imports settings) and prints one line asking you to remove the AutoTrack folder. Otherwise you would see two icons.
- The key binding is under "GigaTrack" in the Keybindings screen. It clicks `GigaTrackButton`.

## 0.3.2

- The icon is steady, it no longer flashes, and it is now the track button: click it to cast the track your target needs. Hover reads "Click to track Beast" (or the creature type), or "Nothing to track" when a click would do nothing.
- In combat the icon always shows what a click will cast. If the target needs a different track it keeps the current one, greyed out, with the tooltip "Can change after combat". It updates when combat ends.
- `/autotrack macro` makes or updates a per-character macro named "AutoTrack" (`/click AutoTrackButton`) and puts it on your cursor. Out of combat only.
- Minimap button: left click turns the reminder on or off, right click locks or unlocks the icon, drag to move. `/autotrack minimap` hides or shows it.
- Shift+drag moves the icon any time out of combat.
- New installs start at scale 0.75. A saved scale is left alone.
- `/click AutoTrackButton`, key bindings and mouse clicks cast exactly once, with the "cast on key down" setting on or off.

## 0.3.1

- Now ships as plain "AutoTrack": folder `AutoTrack`, title "AutoTrack", `AutoTrack.toc`. It replaces the earlier AutoTrack 0.1.x and the 0.3.0 build that shipped as `HunterHelper_AutoTrack`. No HunterHelper wording is left in anything you see in game.
- New button `AutoTrackButton`: use `/click AutoTrackButton` from now on. `HunterHelperAutoTrackButton` is kept as an alias so the macro already handed out keeps working. Both follow the same rules: same spell, attributes changed only out of combat, brought up to date when combat ends.
- Saved variable is now `AutoTrackDB`. On first load the values from `HunterHelper_AutoTrackDB` (on or off, locked, scale, position) are copied in, once. AutoTrack 0.1.x data in `AutoTrackDB` keeps `enabled`; `scope`, `default` and `version` are dropped, new defaults are added. Running it again changes nothing. The old variable is only readable while the old folder is still installed, see the README.
- The key binding is now under "AutoTrack" in the Keybindings screen. The old on or off key of 0.1.x is gone.
- The login warning no longer fires for AutoTrack itself. It appears only when `HunterHelper` or `HunterHelper_AutoTrack` is loaded, and asks you to remove those folders.

## 0.3.0

- New add-on, written from scratch and much simpler than AutoTrack 0.1.2 and HunterHelper's AutoTrack module. It never switches tracking itself. It shows a reminder icon and gives you one button to press.
- Icon: shows the Track spell the target needs, while that track is not active. Pulses gently, and does not pulse if the game's reduced motion setting is on. Centred by default, locked. `/autotrack unlock` draws a border and a "drag me" label while it can be moved.
- Button: secure, type spell. Its spell is only changed out of combat; a change wanted in combat is applied when combat ends.
- Players are always Track Humanoids. Creatures use the creature type ID. Secret values mean "unknown" and show nothing.
- Every handler is wrapped so one error cannot stop the next event. The last 20 errors are kept in the saved variables, shown by `/autotrack report`, and never printed on their own.
- A light re-check every half second corrects the icon if an event was missed.
- Commands: `/autotrack`, `on`, `off`, `unlock`, `lock`, `scale`, `test`, `report`, `reset`.
- Hunters only.

## Earlier: AutoTrack 0.1.x

The 0.1.x line switched tracking by itself and is replaced by this add-on.
