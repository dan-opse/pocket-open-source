# Pocket

Pocket is a small macOS app that turns the notch at the top of a MacBook screen into a live panel, a bit like the Dynamic Island on iPhone. It shows what is playing and what your AI coding agents are doing.

![Pocket in action: the Liquid Glass notch with music controls, a list of coding agents, and messaging and answering Claude](assets/pocket-demo.gif)

> [!IMPORTANT]
> **This is the open source version of Pocket. It stops at version 0.4.0. The paid version has all the features.**
>
> The paid version is developed separately and is not on sale yet. It adds, among other things:
> - lyrics and a timer
> - popups for AirPods, drives, chargers and other devices, and for iMessages
> - Claude's questions as popups you can answer without opening the notch
> - a panel you can resize, pull out of the notch and move between displays
> - the exact tab in more terminals
> - updates from inside the app

It is a personal project, built to be used every day and to learn Swift and SwiftUI from.

## Features

- **Notch panel.** Sits around the camera notch and opens when you need it. It is black while closed and Liquid Glass while open. Glass is the only theme for now. If you turn on Reduce Transparency or Increase Contrast in macOS, it stays black.
- **Now playing.** Cover art, title and artist, with play, pause, skip, seek, shuffle and repeat.
- **Volume.** A slider in the Music tab sets the Mac's output volume.
- **Waveform.** Bars that move with the music. The live version that follows the real audio is optional and off by default.
- **Agent status.** Shows whether your AI coding tools are working, finished or waiting for you. It knows about Claude, Codex, Gemini, Grok, Cursor and OpenCode. How much it can show depends on what each tool allows. Cursor cannot report that it needs approval, and Codex and Gemini cannot report failures.
- **Answer from the notch.** Click an agent to see what it is working on. With Claude's hook installed, and Pocket open with Agents switched on when Claude asks, you can allow or deny a request, answer a question or type your own. This works for Claude in a terminal, in Orca's chat, in the VS Code extension (tried in Cursor) and in the Claude desktop app, which has not been tried with a real question yet. You can also message agents in Orca, and Claude in Apple's Terminal, once they are done. In Terminal, Pocket won't send if there is any text in Claude's prompt, including Claude's own suggestions, because it can't tell them from something you typed. Agents in Orca show their tab names.
- **Go to agent.** Jumps to the agent's tab in Orca or Apple's Terminal. For the Claude extension in VS Code or Cursor, it shows the window with that project. For anything else, it opens the app. macOS asks once if Pocket may control Terminal.
- **Settings.** Choose what appears and on which display, pick a theme for the notch, open the notch or play a sound for alerts, and launch at login.

## Get it

There is no ready-made download of this version. Build it yourself with the steps below. It needs macOS 26 or later, and has only been tried on macOS 27.2 with Apple silicon. Macs without a notch get a small black pill at the top of the screen instead.

It does not update itself. It uses the same settings and `~/.pocket` folder as the paid version, so run only one of them at a time.

**To remove it,** first press Remove for each agent in Pocket's settings, then quit Pocket and delete the app. You can also delete the `~/.pocket` folder.

## Build and run

You need macOS 26 or later and Xcode 27.

```bash
scripts/dev.sh
```

This builds Pocket, opens it, and rebuilds each time you save a file. Press Ctrl+C to stop. You can also open `Pocket.xcodeproj` in Xcode and press Run. To only check that it compiles, run `scripts/check.sh`.

Pocket has no Dock icon. Look for the tray icon in the menu bar to open Settings or quit.

## Permissions and what Pocket changes

- **Audio recording.** macOS asks for this the first time the live waveform is on and music is playing. Pocket uses the sound of your music player to move the bars. Nothing is recorded or saved.
- **Controlling Terminal.** macOS asks for this the first time you go to an agent in Apple's Terminal or send it a message. Pocket uses it to show the right tab, check that Claude's prompt is empty and type your message. It reads the tab's text only when you send.
- **Agent hooks.** Pocket only changes another tool's settings when you press Install or Remove for that tool.
  - After an update, Pocket replaces its own script and OpenCode plugin with the new version, if you installed them and have not edited them.
  - Install adds several hooks, one for each event Pocket follows, and puts a small script in `~/.pocket/bin`. Grok and OpenCode get a file of Pocket's own.
  - When Pocket changes an existing settings file, it keeps the old one beside it as a backup. The file is saved with two-space indents.
  - Remove takes Pocket's hooks out. It does not restore the old layout, and it may drop an event list that was already empty. The script and backups stay.
  - While you use a hooked tool, `~/.pocket/sessions` holds its state, project folder path and tool name.
  - When Claude asks for permission or asks you a question, the full request (which can include a command or file contents) is kept in `~/.pocket/requests` until it is answered, then deleted. Pocket only answers when you click or press Return.
- **Chat previews.** While you look at a Claude agent, Pocket reads the end of its chat from `~/.claude`. It keeps no copy.
- **Launch at login.** Off unless you turn it on.

### What Pocket contacts online

Nothing. This version never goes online.

### The App Sandbox is off

Sandboxed apps are walled off from the rest of the Mac. Pocket needs to run a helper program to read what is playing, and to read and edit the settings files of your coding tools. The sandbox would block both, so it is turned off.

### Not for the Mac App Store

Pocket reads what is playing through MediaRemote, a private Apple framework. Apple does not allow private frameworks in the Mac App Store, and a future macOS update could break this part.

## How it works

```mermaid
flowchart LR
    Player[Music or video player] --> Adapter[mediaremote-adapter]
    Adapter --> NowPlaying[NowPlayingService]
    Player -- audio --> Levels[AudioLevels]
    Tools[AI coding tools] -- hooks --> Monitor[AgentMonitor]
    NowPlaying --> Notch[Notch panel]
    Levels --> Notch
    Monitor --> Notch
    Settings[AppSettings] --> Notch
```

- **Now playing.** Recent versions of macOS do not let ordinary apps read the current song. Pocket starts the system's own `/usr/bin/perl`, which loads mediaremote-adapter and sends the song details back.
- **Waveform.** `AudioLevels` measures how loud the player is in a few pitch bands.
- **Agents.** A hook is a small command a coding tool runs when something happens. Pocket's hook notes what the agent is doing, and `AgentMonitor` reads it. A tool without a hook can only show as open or closed.
- **Reaching an agent.** `AgentPlace` works out which tab an agent is in, then Orca's command line tool or Terminal's own scripting shows the tab or types into it.
- **Wiring.** `Services` creates these parts once and shares them with every view.

## Folder map

| Folder | What is in it |
| --- | --- |
| `Pocket/App` | App start, menu bar item, settings |
| `Pocket/Notch` | The panel around the notch |
| `Pocket/Media` | Now playing and audio levels |
| `Pocket/Agents` | Agent status and hook install |
| `Vendor` | Third-party code and licences |
| `scripts` | Build and development scripts |

## Credits

- Pocket is inspired by, and partly adapted from, [Isle](https://github.com/matthewhamilton3141/isle) by Matthew Hamilton (MIT). See `Vendor/isle-LICENSE.txt`.
- [mediaremote-adapter](https://github.com/ungive/mediaremote-adapter) (BSD-3-Clause). See `Vendor/mediaremote-adapter/mediaremote-adapter-LICENSE.txt`.
- The update code, which is switched off here, uses [Sparkle](https://github.com/sparkle-project/Sparkle) (MIT, with parts under other licences). See `Vendor/Sparkle-LICENSE.txt`.
- Agent logos come from [Lobe Icons](https://github.com/lobehub/lobe-icons) (MIT). See `Vendor/lobe-icons-LICENSE.txt`. The logos are trademarks of their owners.

## Licence

Pocket is released under the [GNU General Public License v3.0](LICENSE). The third-party parts in `Vendor` keep their own licences.
