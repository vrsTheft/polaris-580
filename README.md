# Polaris 580

A launcher for GTA VI on older PCs. It starts the game through the VIctory runtime (Simo's RX 580 build) the same way Old Wolf does, and adds more settings and tools on top.

> **Only download Polaris 580 from https://github.com/vrsTheft/polaris-580.** Copies from anywhere else may have been changed and may not be safe.

Polaris is not made by or connected to Rockstar Games or Take-Two. It doesn't include any game files. You need your own copy of the game and the runtime.

## Install

1. Download `Polaris580-V2.zip` from [Releases](https://github.com/vrsTheft/polaris-580/releases) and extract it into its own folder.
2. Open `Polaris580.exe`. It makes a `PolarisData` folder next to it for your settings.
3. On the **Advanced** page, pick your runtime folder and your game folder.

Updating from v0.1: extract it over your old folder. Your settings in `PolarisData` stay.

This is a beta. Back up your saves, and save your work before you use Hide and Play, More Games? or Playstation Launch, because they close your apps.

## Tested on

| | |
|---|---|
| CPU | Intel Core i7-4770 (4 cores, 8 threads) |
| Graphics | AMD Radeon RX 580 8 GB |
| RAM | 16 GB DDR3 |
| Windows | Windows 11 Home |
| Result | About 11 FPS on average: 14 to 15 on foot and about 10 while driving, at 1280 x 720 with the Series S profile |

On a PC like this the CPU is the main limit, and the graphics card is often full too. Polaris can't turn that into 30 real FPS.

## What it does

- **Play**: starts the game with Old Wolf's launch settings (checked against Old Wolf's own launch log: 85 of 86 settings match, and the other one is the window title). It also runs the mod menu and a memory guard.
- **More graphics settings**: window sizes down to 640 x 360 (and custom sizes), render scale, console profile, card memory, sun shadows, texture filtering, sharpening, and frame generation.
- **Hide and Play**: closes the apps you pick, hides the taskbar and desktop behind a blank screen on every monitor, pauses background services (with your permission), and brings everything back when the game closes. Press **Ctrl+Alt+Q** at any time to bring Windows back.
- **Beta mode**: Hide and Play, plus it closes background apps and reopens them afterwards, pauses more services, and lets you choose how far ahead the map loads.
- **Smooth video** (experimental): while it records, the game runs in even slow motion and the recorder keeps every frame once, so the video plays at normal speed and a steady 15, 20 or 30 FPS. The game's sound is fitted to it.
- **Customize**: every part of trytopush25fps, trytopush35fps and trytolooklikeps5 has its own switch, so you can take one out (frame generation, for example) and add it back later.
- **Chase boost** (experimental, off by default): when the FPS falls far below your usual (police chases, driving fast into a new area), it leaves out small far objects until you're closer and loads fewer map files at once, for a minute at most. It didn't clearly raise the FPS in the games measured so far.
- **trytolooklikeps5** (experimental, on Home): full map, ultra trees, shadows, clouds and fog, with the speed-ups that don't change the picture. Slower than trytopush35fps. The looks test on the Performance page measures what each part costs.
- **Old PC preset and Lighter effects** (Performance page): turn off motion blur, background blur, ray-traced shadows, smoke shadows and detailed water reflections, and halve the people and traffic. Each has its own switch, and your normal settings come back after the game. The gain hasn't been measured yet.
- **Easier aiming** (experimental, off by default): when the FPS drops below your limit, the game runs in light slow motion, so less happens between two frames. It doesn't raise the FPS. **Ctrl+Alt+S** turns it on and off while you play.
- **Less traffic** (needs the trainer): halves the traffic 20 seconds after you are in the world, so the CPU has fewer cars and drivers to run.
- **What holds the game back**: while you play, Home shows whether the CPU or the graphics card is the limit.
- **Speed test** (experimental, Performance page): starts the game once per setting on a copy of your save, measures real FPS in the same spot, and shows which settings beat yours. It can run in Beta mode.
- **Optimize**: scripts that tune Windows for the game, each with an Undo button, plus read-only checks of your PC. Your own `.ps1` scripts go in `PolarisData\my-scripts`.
- **GameLoaders**: your own PowerShell or CMD commands, `.bat`/`.cmd`/`.ps1` files or programs, run before the game starts, when its window shows up, or after it closes.
- **Mods and saves**: import ScriptHook VI `.asi` mods (or a `.zip` of them), turn mods on and off, and back up, export and import saves.
- **Game recorder**: records the game window with ffmpeg for bug reports.
- **More Games?**: Hide and Play for any other game. Pick the apps that stay (File Explorer, your browser, Discord and Claude to begin with), and the rest closes. You get a light desktop with a taskbar, a search on the Windows key, a "Close all apps" button, and Windows back with Ctrl+Alt+Q. **Linux mode** is for the most free RAM and CPU: everything closes, the Windows desktop, Start menu, widgets and background extras are shut down, and only a restart brings Windows back. It also finds the apps that came with Windows and uninstalls the ones you choose.
- **Playstation Launch** (experimental): turns the whole PC into one window with a console style home screen. GTA VI starts from there and fills that window, with your real FPS and frame generation at the top left. **Power > Exit to System** or **Ctrl+Alt+Q** brings Windows back. For a cover and music on the game's tile, put your own `cover.jpg` and `theme.mp3` in `playstation\media`. This part is new, so expect rough edges.
- **Launcher page**: colors, accent and size of the launcher, a video or picture behind it (blur, darkness, or your own file), ten effects that can each be turned off, and what happens when it opens.
- **Quit screen**: Alt+F4 or the close button shows a "Quit the game?" screen. Choosing Yes backs up your saves, closes the game cleanly, and brings Polaris back.
- **Results zip**: packs your PC info, settings and the end of the game log (with your user name removed) for bug reports.

Polaris never deletes the effects (shader) cache or the AMD driver's cache, and it only prepares effects when you press Prepare.

## Building

You need Windows 10 or 11 (with .NET Framework 4.8, which Windows includes) and the C# compiler from Visual Studio 2019/2022 or its free Build Tools.

```powershell
.\build.ps1
```

This makes `dist\Polaris580.exe`, along with the `optimize` scripts. For `Playstation Launch.exe`, first put `Microsoft.Web.WebView2.Core.dll` and the x64 `WebView2Loader.dll` from Microsoft's [WebView2 package](https://www.nuget.org/packages/Microsoft.Web.WebView2) in `playstation\webview2`. Settings are saved in `dist\PolarisData`.

## Credits

- VIctory runtime by Marvisak, and the RX 580 fork by Simo (@Nharzallah)
- Old Wolf launcher by bymsec, which Polaris's launch settings are based on
- ScriptHook VI by modpapi, and VIctoryTrainer by Keel62155
- Microsoft WebView2 (see `playstation\WebView2-LICENSE.txt` in the download)
- The background video is from DesktopHut.com and is not covered by the license below

## License

GPL-3.0, the same license as Old Wolf. See [LICENSE](LICENSE).
