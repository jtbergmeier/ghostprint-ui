# Ghostprint: UI/UX brief (new design)

Ghostprint is a client-side Minecraft mod (Fabric, 26.3). It shows a see-through hologram of a saved build in the world so you can
build it for real, block by block. It aims to be a much friendlier version of
[Litematica](https://github.com/sakura-ryoko/litematica), which is powerful but has dozens of hotkeys and many menus.

This repository holds screenshots of the interface **after its first redesign and a round of polish**, all taken in the real game, and what a designer
needs to know to improve it further. It has no source code. Earlier versions are in this repository's history.

## Useful feedback
1. What is still confusing to someone who has never used a schematic mod
2. Anything cramped, misaligned or hard to read
3. Better wording
4. Ideas for the problems listed near the end

## Controls

| Do this | To |
| --- | --- |
| Tap `B` | Open the library |
| Hold `B` + scroll | Change layer while building |
| Hold `B` + right-click | Place a block that Block Lock would stop |
| Middle-click while building | Get the right block into your hand |

While positioning a build:

| Do this | To |
| --- | --- |
| Arrow keys (`Shift` for 5 blocks) | Nudge it, as seen from where you stand |
| `Page Up` / `Page Down`, or `B` + scroll | Raise or lower it |
| `R` or scroll | Rotate it on the spot |
| `M` or middle-click | Flip left to right, front to back, then back to normal |
| Drag an arrow | Slide it |
| Tap `B` | Show buttons for rotating, flipping and *Snap to ground* |
| `Enter` or right-click | Done |
| `Esc` | Cancel, putting it back where it was |

## Screens

### Library
The build in progress sits on top with its controls. Saved builds are cards underneath, and *Place it* appears on the one you point at or pick.
Stopping a build that is more than 10% done asks first. Notices appear below the window, which shortens to make room, so they never cover a card.
In a small window *Save a build* becomes *+ Save* and *Open folder* becomes an icon.

![Empty library](screenshots/01-library-empty.png)
![Library with a build picked](screenshots/02-library.png)
![Library while building](screenshots/03-library-while-building.png)
![No search matches](screenshots/04-library-no-match.png)
![Notice after adding files](screenshots/05-library-import-notice.png)
![Confirming Stop build](screenshots/06-stop-confirm.png)
![Settings](screenshots/07-settings.png)

### Positioning
The bottom edge glows so you can tell whether the build sits on the ground, and an arrow marks its front.

![Hologram following the crosshair](screenshots/08-placing.png)
![Arrows to drag](screenshots/09-arrows.png)
![The panel with buttons](screenshots/10-position-panel.png)

### Building
The tracker lists what you still have to find as "carried / needed". Once you carry enough of a block it leaves the list and joins the "done" count,
together with blocks that are all placed. In creative mode every block is listed, since there is nothing to find.
A label appears under the crosshair only when there is something to say.

![Tracker](screenshots/11-building.png)
![Block Lock stopping a wrong block](screenshots/12-block-lock.png)
![Block Lock paused while B is held](screenshots/13-block-lock-paused.png)
![Looking at a wrong block](screenshots/14-wrong-block.png)
![One layer, with a wrong and an extra block](screenshots/15-one-layer.png)
![Finished](screenshots/16-finished.png)

### Saving a build
![Picking two corners](screenshots/17-save-pick-corners.png)
![Naming it](screenshots/18-save-name.png)

### Window sizes and backgrounds
![Library in a small window](screenshots/19-small-window-library.png)
![Tooltip in a small window](screenshots/24-small-window-tooltip.png)
![Notice in a small window](screenshots/25-small-window-notice.png)
![Positioning in a small window, with an earlier notice still showing](screenshots/20-small-window-positioning.png)
![Library in a large window](screenshots/21-large-window-library.png)
![Tracker against snow](screenshots/22-tracker-on-snow.png)
![Tracker in the dark](screenshots/23-tracker-in-the-dark.png)

## Style

| Use | Colour |
| --- | --- |
| Tracker and hints | `#121216` at 85% |
| Library and dialogs | `#18181F` at 88% |
| Cards | `#22222B` at 90% |
| Hover, search box | `#2C2C38` |
| Borders | `#FFFFFF` at 12% |
| Selected or focused border | `#5EEAD4` at 60% |
| Text: main, secondary | `#F4F4F5`, `#A1A1AA` |
| Text: faint in menus, faint over the world | `#71717A`, `#9A9AA4` |
| Progress, ready | `#4ADE80` |
| Missing, extra, warnings | `#FBBF24` |
| Wrong, destructive | `#F87171` |
| Switched on, main buttons | `#38BDF8` |
| Wrong block in the world | `#FF4040` |

## Problems we can already see
- In a small window the library shows little more than one saved build at a time
- Tooltips use Minecraft's own purple style, which does not match the rest
- "Done" mixes blocks you have placed with blocks you only carry, so a build at 0% can say "1 done"
- Minecraft's own pop-ups (top right) can cover *Save a build* and notices beside the tracker
- Red, amber and green carry meaning. Words back most of them up, but it may still be hard for colour-blind players

## Limits to design within
- It is drawn inside Minecraft with Java, not HTML or CSS. Rectangles, images, item icons and text are easy, and so is pixel art. Soft shadows and smooth rounded corners are harder
- Text uses Minecraft's pixel font, about 9 pixels tall, in regular or bold. Sizes are in "GUI pixels", which the player scales. The 1280 x 720 shots are about 427 x 240 GUI pixels, and the 640 x 480 ones are 320 x 240, so **there is very little room**
- While building, the crosshair, hotbar, hearts and hunger, chat (bottom left) and pop-ups (top right) must stay clear
- The mouse aims the camera while playing, so only screens opened with a key can have clickable buttons
- Keep it to one main key, plus the mouse

## Not in the screenshots
"New Recipe(s) Unlocked!" and "Your game mode has been updated" come from Minecraft, not the mod. Features that may come later, so leave room for them:
several builds at once, a full material list, finding the nearest mistake, and renaming, deleting and sorting builds into folders.
