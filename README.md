<p align="center"><img src="docs/header.svg" alt="Overdesk: see every window at once, on Windows 11" width="100%"></p>

See all your windows at once on Windows 11, switch desktops, and drag windows between desktops and monitors.

<h2><img src="docs/title-look.svg" alt="What it looks like" height="44"></h2>

**Every open window, minimized ones too.** They all shrink by the same amount and stay close to where they were. Each one shows its name. Click the one you want.

![All open windows spread out as tiles, with one highlighted](docs/overview.png)

**Your desktops along the top, with live previews.** Move the pointer to the top and they slide down in one row. Click one to switch, or the **+** that looks in from the right edge to add another.

![The top bar opened, showing previews of three desktops](docs/desktops.png)

**Rest the pointer on a desktop to see it full size.** You stay where you are until you click.

![Another desktop shown full size while the pointer rests on its preview](docs/peek.png)

**Start typing to find a window.** It looks on every desktop, and shows where each window is. Press `Enter` to go to it.

![The letters li typed, with three matching windows left, one of them on another desktop](docs/find.png)

**Drag a window onto a desktop to move it there.** It shrinks as you get close, so you can see where it will land.

![A window being dragged towards a desktop in the top bar](docs/drag.png)

**All your desktops as a grid, with your open windows below.** Click a desktop to go to it, or press its number. Drag a window onto any desktop to move it there. The top bar turns into the grid by itself when the desktops no longer fit in one row.

![Fourteen desktops in a grid at the top, with the open windows of the first one below](docs/grid.png)

**Leave a note where you stopped, and see where an app needs you.** The note is under the desktop's name. The red dot marks a desktop where an app wants your attention.

![Three desktops in the top bar, two with a short note under their name and one with a red dot](docs/notes.png)

**Put a desktop away and open it again later.** It first shows what will happen to each window. The box button on the left brings it back.

![A question listing which windows of a desktop will close and which keep running](docs/putaway.png)

<sub>The pictures use demo windows with made-up content.</sub>

<h2><img src="docs/title-install.svg" alt="Install" height="44"></h2>

1. Download `OverdeskSetup` from the [download page](https://github.com/z3tssu/overdesk-download/releases/latest) and open it.
2. Choose whether Overdesk should start when you sign in, and click **Install**.

It needs Windows 11, and no administrator rights. Windows may say it doesn't know the publisher, because the installer isn't signed. If you trust this page, click **More info**, then **Run anyway**.

Overdesk tells you when there is a new version, with a button to install it. You can also open the newer installer yourself. Your settings and notes stay. To remove it, go to **Settings > Apps > Installed apps**. It asks whether to delete your settings and notes too.

If you still have the older version called Mission Control, the installer closes it and brings your settings along.

<h2><img src="docs/title-use.svg" alt="Use" height="44"></h2>

| Action | How |
| --- | --- |
| Open or close | `Windows+Tab`, `Ctrl+Alt+Up`, or the top-left screen corner |
| Only the current app's windows | `Ctrl+Alt+Down`, then `Tab` for the next app. Shows its windows from every desktop |
| Find a window | Just start typing its name or its app's name. It looks on every desktop. `Enter` goes to it, `Esc` clears it |
| Pick a window | Click it, or arrow keys and `Enter` |
| Enlarge a window | `Space` |
| Close a window | The **X** on its corner, or `Ctrl+W` |
| More for a window | Right-click it: keep it on every desktop, or always open its app on that desktop |
| Move a window | Drag it to a desktop, to **+**, or to another monitor |
| Switch, look inside, reorder a desktop | Click it, `Alt`+click it, drag it |
| Show all desktops as a grid | `Ctrl+Alt+G`, or `Ctrl+G` or the four-squares button while it is open. The button is there from four desktops on, and pressing it again goes back to one row |
| See what is on another desktop | Rest the pointer on its preview. Click it to go there |
| Rename a desktop | Click its name in the open bar or grid, or press `F2` |
| Step between desktops | `Ctrl+Left` / `Ctrl+Right` while it is open |
| Back to the last desktop | ``Alt+` `` at any time. Press it again to return |

### Keeping several things going at once

| Action | How |
| --- | --- |
| Leave yourself a note | `Ctrl+Alt+N` at any time, type one line about where you stopped, and press `Enter`. It is shown under the desktop's name, and for a few seconds when you come back to that desktop. Click it to change it, empty it to remove it |
| See where an app needs you | A red dot next to a desktop's name, and on the blue icon near the clock. It goes when you open that window |
| Put a desktop away | Right-click its preview and choose **Put away**. Its windows close, or keep running out of the way if closing would lose something. The desktop goes, and you can get it back later |
| Open it again | The box button at the left end of the bar, or **Open again** in the tray menu |

Each of the three can be switched off in the settings, under **Desktops**.

### Settings

Right-click the blue icon near the clock and choose **Settings**. Every change works straight away.

<img src="docs/settings.png" alt="The settings window, with a list of pages on the left and switches on the right" width="640">

| Page | What is there |
| --- | --- |
| General | Starting with Windows, animations, the glass effect, and opening your apps again after a restart |
| Opening | The top-left corner, dragging a window to the top edge, and a touchpad swipe that follows your fingers |
| Shortcuts | Your own keys, the Mac ones (`Ctrl+Up` and `Ctrl+Down`), and giving `Windows+Tab` back to Windows |
| Overview | Window names, minimized windows, window sizes, desktop previews and the grid |
| Desktops | Where new windows open, putting them side by side (off by default), notes, the red dot, and putting desktops away |
| About | Your version, updates, and the folder with your data |

<h2><img src="docs/title-know.svg" alt="Good to know" height="44"></h2>

- What you open stays on the desktop you are on, even if that app is already running on another one. You may see the other desktop for a moment. Some apps keep every document in one window (Acrobat does by default), and then that whole window comes to you. You can turn this off with **Open new windows on the desktop I'm on** under **Desktops**.
- After you restart the PC and sign in, Overdesk offers to open the apps you had, each on its own desktop. Click the message, or choose **Put my apps back as before the restart** in the tray menu later. Nothing opens unless you ask. It can bring back apps and files they were started with, but not always every tab or document. Apps running as administrator, folders and Settings are left out.
- For this it keeps a list of your open apps, their window titles and files in `%LOCALAPPDATA%\Overdesk`. The list stays on your PC. Turn off **Remember my apps for after a restart** under **General** to stop this and delete the list.
- Putting a desktop away never forces a window to close. If an app asks whether to save, you answer it first. If you keep that window open, the desktop stays.
- What can't be opened again as it was is not closed. Browser tabs, terminals, code editors, Claude, and apps with several windows keep running on a desktop called **Put away**, and move back when you open yours again. Documents, folders and apps with one window are closed and opened again. An app opens where it starts, not always at the page you were on.
- The dot only works for apps that make their taskbar button flash. Some never do.
- Notes, and the list of what you put away, are kept in that same folder and never leave your PC.
- Once a day it asks the download page on GitHub what the newest version is. It sends nothing about you or your windows, and installs nothing until you press the button. Turn this off with **Tell me when there is a new version** under **About**.
- Movements follow the animation setting in Windows. **Smooth animations** under **General** turns them on or off for Overdesk only.
- The bar, window names, the search field and messages look like glass: they take on the colours behind them and turn light or dark with them. Turn off **Glass effect** under **General** for a plain look. It is also plain when **Transparency effects** are off in Windows, or with a contrast theme.
- To draw that glass, Overdesk looks at what is on your screen behind it. That picture is only kept in memory while it is needed.
- Every window shows its name. If you prefer the Mac way, with the name only on the window you point at, turn off **Always show window names** under **Overview**.
- Resting the pointer on a desktop preview shows that desktop on all your monitors, without leaving the one you are on. Turn it off with **Preview a desktop when I point at it** under **Overview**.
- Windows that have free space around them get larger, if that makes a clear difference. Turn off **Make windows larger when there is room** under **Overview** to shrink them all by the same amount, as on a Mac.
- If a program such as Wallpaper Engine draws your wallpaper, you see a still picture of it, at most about half a minute old. That picture is only kept in memory.
- Windows switches desktops on all monitors together.
- Overdesk takes the place of the Windows Task View, also when you open that with its taskbar button or a touchpad gesture. While a program running as administrator is in front, you may see the Windows version for a moment first. `Alt+Tab` stays as it is. Turn off **Use Overdesk instead of Windows + Tab and Task View** under **Shortcuts** to get the Windows version back.
- Adding, removing and reordering desktops, and moving windows between them, uses parts of Windows that Microsoft does not document. The app checks them at startup and turns those features off if they don't match. The rest keeps working.
- This is an independent project, not made by or connected to Apple or Microsoft.
