# Ghostprint: UI/UX redesign brief

Ghostprint is a client-side Minecraft mod (Fabric, 26.3). It shows a see-through "ghost" of a saved build in the world so you can
build it for real, block by block. It aims to be a much friendlier version of
[Litematica](https://github.com/sakura-ryoko/litematica), which is powerful but has dozens of hotkeys and many menus.

This repository holds screenshots of the current interface and what a designer needs to know to redesign it. It has no source code.

## What we want
A redesign that looks better and is easier to understand, especially for someone who has never used a schematic mod, without losing the one-key simplicity.

Useful things to produce:
1. A critique of the current screens, most important problems first
2. A visual style: colours, spacing, type, icons, button and panel styles
3. New layouts for the library, the building display, positioning, and saving
4. Anything confusing in the flow or wording, with replacements

## Controls today

| Do this | To |
| --- | --- |
| Tap `B` | Open the library |
| Hold `B` + scroll | Change layer while building |
| Middle-click | Building: get the right block into your hand. Positioning: flip the ghost |
| Hold `B` + right-click | Place a block the guard would refuse |

## The flow
1. **Library**: drop files in or pick a saved build, then *Place it*
2. **Position**: the ghost follows the crosshair. Click to place, scroll to rotate, drag arrows to nudge, right-click when done
3. **Build**: a panel lists what is needed next. Wrong blocks turn red, and finishing a layer moves on to the next
4. **Save your own**: click two corners, name it, save

## Screens

### Library
Search, 3D thumbnails, and a preview you can drag to spin. While a build is in progress, its controls appear at the top.

![Library](screenshots/01-library.png)
![Library while building](screenshots/09-library-while-building.png)

### Positioning
![Ghost following the crosshair](screenshots/02-placing.png)
![Arrows to nudge it](screenshots/03-arrows.png)

### Building
The panel shows progress and the next blocks as "carried / needed". The slider beside it picks the layer. The label under the crosshair names the block to place or what is wrong.

![Building](screenshots/04-building.png)
![What goes here](screenshots/05-what-goes-here.png)
![The guard refusing a wrong block](screenshots/06-guard.png)
![After middle-clicking to fetch the block](screenshots/07-middle-click-pick.png)
![One layer, with a wrong block](screenshots/08-layer-and-wrong-block.png)
![Finished](screenshots/12-finished.png)

### Saving a build
![Picking two corners](screenshots/10-save-pick-corners.png)
![Naming it](screenshots/11-save-name.png)

### Small windows and large builds
The large-build shot is mostly hidden behind the finished cottage: the grey-blue area on the left is the ghost.

![Library in a small window](screenshots/13-small-window-library.png)
![Hints in a small window](screenshots/14-small-window-hints.png)
![Large build](screenshots/15-large-build.png)

## Problems we can already see
- "Nothing left to place here" nearly runs out of its panel, which also leaves an empty gap below
- Long build names are cut off on the library cards
- The six build controls look equally important, and *Stop build* looks like any other button
- *Up to layer* and *Guard: on* are hard to understand without explanation
- Messages appear in different places and can cover other things, such as *Place it* in a small window
- The empty search box gives no clue what it is for while it is selected
- The build panel and layer slider take up a lot of the top left
- Red, amber and green carry meaning, which may not work for colour-blind players

## Limits to design within
- It is drawn inside Minecraft with Java, not HTML or CSS. Rectangles, images, item icons and text are easy. Custom textures and pixel art are fine. Blur, soft shadows and smooth rounded corners are harder
- Text uses Minecraft's pixel font, about 9 pixels tall. Sizes are in "GUI pixels", which the player scales. The 1280 x 720 shots are about 427 x 240 GUI pixels, and the 640 x 480 ones are 320 x 240, so **there is very little room**
- While building, the crosshair, hotbar, hearts and hunger, chat (bottom left) and pop-ups (top right) must stay clear
- The mouse aims the camera while playing, so only full screens can have clickable buttons
- Keep it to one main key, plus the mouse

## Colours today

| Use | Colour |
| --- | --- |
| Accent, outlines | `#5CC8FF` |
| Enough / progress | `#7BE07B` |
| Missing / wrong text | `#FF7070` |
| Wrong block in the world | `#FF4040` |
| Doesn't belong | `#FFB347` |
| Text, dim text | `#FFFFFF`, `#A8B4C0` |
| Panels | `#101418` at 69% |

## Not in the screenshots
"New Recipe(s) Unlocked!" and "Your game mode has been updated" come from Minecraft, not the mod. Features that may come later, so leave room for them:
several builds at once, a full material list, finding the nearest mistake, and renaming, deleting and sorting builds into folders.
