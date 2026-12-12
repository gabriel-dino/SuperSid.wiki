## Create and test a trail

1. Choose **Level editor** on the main menu. Set a name and author at the top of the editor.
2. Pick a tool on the left and draw on the 24-pixel grid. Drag rectangles with **Terrain** for solid ground or drag horizontally with **Platform** for a ledge Sid can jump through from below. To make gaps, erase the template floor and replace it with separate terrain rectangles.
3. Place **Sid start** and **Finish flag** near supporting surfaces. Add a **Checkpoint** if you want a resumption point on retries.
4. Browse tool pages with the arrows below the tool list or **Page Up/Page Down**. The second page has expedition terrain such as moving platforms, floating ice, water, lava and rockfall. Later pages contain enemies and guardians.
5. Select **Test** or press **F5** to play. Pause and choose **Back to editor** to keep editing. Check that the route, ledges and finish are reachable before you share it.

| Task | How |
| --- | --- |
| Place a walking enemy or guardian | Click near a supporting surface. Guardians must be defeated to finish. |
| Place a flying enemy | Click in the air. Eagles use the upper part of the map. |
| Add pickups | Use **Coins (7)**, **Ammo (8)**, **Heart (H)** or **Grenade (G)**. |
| Change scenery | Use **Theme** or set a six-digit hex color with **Sky**. |
| Change width | Use **− / +**. Move or remove objects outside the new boundary before shrinking. |
| Add decorations | Buy packs in **Shop**, choose an unlocked object with the **Decor** selector, then place it using **V**. |
| Remove an object | Use **Eraser (E)** or right-click. To move an object, erase it and place it again. |
| Undo or redo | Use the buttons, **Ctrl+Z** to undo or **Ctrl+Y** to redo. |
| Pan | Use the on-screen arrows, **A/D**, **Left/Right** or the mouse wheel. |

## Save, share and import

- Select **Save** or press **Ctrl+S** to create a `.sidlevel` file. **Save copy** creates a separate file.
- Select **Folder** to find the file and send it to other players. On Windows, the folder is usually `%APPDATA%\LOVE\hero-supersid\levels`.
- To play a shared trail, open **Contrib levels**, select **Import level**, and drop the `.sidlevel` file onto the game window. You can also use **Open folder**, copy the file there and select **Refresh**.
- **Contrib levels** lets you play or reopen saved and imported trails. A custom play session keeps its coins, pickups and retries separate from your campaign. Imported decorations are visible and playable even if you don't own their packs.

Version 4 supports expedition terrain, enemies, themes and custom skies. Earlier `.sidlevel` files are still supported. [Level file format](https://github.com/gabriel-dino/SuperSid/blob/main/docs/LEVELS.md)
