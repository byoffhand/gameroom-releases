# GameRoom

**Cull and edit photos in Lightroom Classic with a game controller.**

GameRoom lets you sit back from the keyboard and edit with a controller in your hands. 

Flag and rate photos, apply presets, and make Develop module edits with the thumbsticks, while Lightroom stays front and centre. A small heads-up display (HUD) floats over Lightroom and shows which control you're on and its value, without ever taking focus away from your photo.

GameRoom is a small menu-bar app for your Mac. It installs a companion plugin into Lightroom Classic, and the two work together to translate game controller inputs into photo edits.

**GameRoom is in beta.** Expect rough edges, and please report what you find (see [Reporting a problem](#reporting-a-problem)).

---

## Download

**Get the latest version from the [Releases page](https://github.com/byoffhand/gameroom-releases/releases).**

If you're new to GitHub:

1. Open the **[Releases page](https://github.com/byoffhand/gameroom-releases/releases)**. The newest version is at the top. Betas carry an orange **Pre-release** label.
2. Under the newest version, scroll to **Assets** (click it if it's folded) and click the file ending in **`.dmg`**, for example `GameRoom-0.1.0-beta.2.dmg`. Your browser downloads it.
3. Open the downloaded `.dmg`. In the window that appears, drag **GameRoom** onto the **Applications** folder.
4. Open **GameRoom** from your Applications folder. The **Setup Assistant** walks you through the rest (see [Getting started](#getting-started)).

Ignore the "Source code" downloads under Assets. They're not needed to install GameRoom.

**You only download once.** After that, GameRoom checks for new versions by itself. To check right away, click the controller icon in the menu bar and choose **Check for Updates…**.

---

## Requirements

| | |
|---|---|
| **Mac** | macOS 14 Sonoma or later. Apple silicon and Intel Macs are both supported. |
| **Lightroom** | **Lightroom Classic** 15 or 16 (recommended). 13 and 14 should work but aren't tested. Some features need Lightroom Classic 16 (for example Glow). GameRoom doesn't work with the cloud-based "Lightroom" app. |
| **Controller** | An **Xbox Wireless Controller**, **PlayStation DualSense**, or **DualShock 4**, connected by Bluetooth or USB. A USB (wired) Xbox controller needs macOS 15 Sequoia or later. |

Pair your controller in **System Settings > Bluetooth** before you start.

---

## What it does today

### Cull
- **In the Library:** pick and reject, star ratings, colour labels, step through photos, switch between Grid and Loupe, and zoom.
- **In the Import dialog:** include or exclude photos before they're imported, and switch between Grid and Loupe.

### Presets
- Browse through Develop presets without applying them (until you're ready). Bumpers move between folders (Favourites, Recent, then your folders), and triggers step through the presets in a folder.
- **A** applies the highlighted preset. Presets stack, so each one goes on top of your edits as a single undo step.
- Both sticks then set the **Amount** of the last preset you applied (0 to 200). Click either stick to reset it to 100.
- To choose which folder the controls use, click the controller icon in the menu bar and pick one from **Presets Folder**.

### Adjust (Develop module)
- **Basic:** White Balance (Temp, Tint), Tone and Presence. The A button sets Auto White Balance or Auto Tone depending on the active section within Basic.
- **Tone Curve:** Thumbsticks control the parametric curve's four regions (Shadows, Darks, Lights, Highlights). Up-down moves the output luminance of each region, while left-right adjusts the targeted input luminance for each region.
- **Color Mixer:** Hue, Saturation and Luminance for each colour, or the B&W mix on black-and-white photos. Triggers move between colours while bumpers move between H/S/L adjustments.
- **Color Grading:** Shadows, Midtones, Highlights and Global wheels. The left stick moves the selected colour wheel's puck (combined Hue/Saturation) while the right stick sets its Luminance.
- **Effects:** Vignette, Grain and Glow, including stepping through styles.

### Crop
- Open the crop tool, step through aspect ratios, and adjust scale, position and angle.

### How the controls work
- **Both sticks move the active control.** The left stick makes big moves, the right stick makes fine ones. There are a few exceptions such as in the Color Grading panel.
- **Triggers** step through every slider in a panel, in Lightroom's order, crossing from one section into the next and wrapping only at the panel's ends. **Bumpers** jump between sections or panels. Color Mixer is the exception (see above).
- **View** opens the **Workflows** switcher (Cull, Presets, Adjust, Crop). **Menu** opens **Controls**, to jump straight to a panel, section, folder or preset. **Hold View or Menu** to see a map of every button.
- **B** is Undo and **X** is Redo. Each stick movement is a single undo step.
- **On a PlayStation controller:** L1/R1 are the bumpers, L2/R2 are the triggers, Create and Options are View and Menu, and Cross, Circle, Square and Triangle are A, B, X and Y.

### Customizations
In **Settings** (from the menu-bar icon):
- **Tuning:** stick dead zones, how quickly the sticks ramp up, and speed per control. Changes apply live, so you can tune with Lightroom open beside it.
- **Buttons:** reassign A, B, X, Y and the D-pad for each workflow and panel, with an optional hold action. You can also swap what the triggers and bumpers do, for every workflow.
- **Workflows:** hide the workflows, panels or sections you don't use.
- **HUD:** choose Full or Minimal.

---

## Getting started

1. Open **GameRoom**. A controller icon appears in the menu bar at the top of your screen, and the **Setup Assistant** opens.
2. The Setup Assistant takes you through four steps:
   - **Lightroom:** installs the GameRoom plugin into Lightroom Classic.
   - **Controller:** lets you test the sticks and buttons. Lightroom won't react while you test.
   - **Accessibility:** asks for Accessibility access in System Settings, which GameRoom needs to work alongside Lightroom. Turn on the switch next to GameRoom when asked.
   - **Ready:** leave "Open GameRoom at login" ticked if you'd like it to start with your Mac.
3. **Restart Lightroom Classic** so it loads the plugin.
4. Pick up the controller and press **View** to choose a workflow.

You can close the Setup Assistant at any point. It won't open by itself again unless Lightroom Classic or the plugin is missing. You can also open it any time from the menu-bar icon.

---

## Reporting a problem

1. Click the controller icon in the menu bar and choose **Copy Diagnostics**. It copies your versions, connection details and recent logs, without photo names.
2. **[Start an email to me](mailto:andy@byoffhand.com?subject="Something%20broke")**.
3. Paste the diagnostic into your email, along with what you did and what you expected to happen.

---

## Uninstalling

1. Quit GameRoom from its menu-bar icon, then drag **GameRoom** from Applications to the Trash.
2. Quit Lightroom Classic. In Finder, choose **Go > Go to Folder…**, paste in `~/Library/Application Support/Adobe/Lightroom/Modules` and press Return. Drag **GameRoom.lrplugin** to the Trash.

Optionally, you may also...

3. Remove GameRoom from **System Settings > Privacy & Security > Accessibility** with the **−** button.
4. Remove the GameRoom .plist file. In Finder, choose **Go > Go to Folder…**, paste in `~/Library/Preferences` and press Return. Drag **com.byoffhand.gameroom.plist** to the Trash.

---

## Privacy

GameRoom runs entirely on your Mac. It talks to Lightroom over a local connection, and the only time it goes online is to check this page for updates. It doesn't collect or send any data about you or your photos.

---

GameRoom is made by [offhand](https://byoffhand.com). Adobe and Lightroom are trademarks of Adobe Inc. GameRoom isn't affiliated with or endorsed by Adobe.
