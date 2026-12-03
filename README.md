<p align="center">
  <img src="docs/img/icone.png" width="88" alt="">
</p>

<h1 align="center">Trailshot</h1>

<p align="center">
  <b>English</b> &nbsp;|&nbsp; <a href="README.pt-BR.md">Português</a>
</p>

<p align="center">
  The screenshot and screen recording tool for Windows that your AI agent can use.
</p>

<p align="center">
  <a href="https://github.com/lucasndas/trailshot-releases/releases/latest/download/trailshot-setup.exe"><b>Download for Windows</b></a> (4 MB installer)
  &nbsp;&nbsp;&nbsp;
  <a href="#connect-your-agent">Connect your agent</a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://trailshot.app">trailshot.app</a>
</p>

<p align="center">
  <a href="https://github.com/lucasndas/trailshot-releases/releases/latest"><img alt="Latest version" src="https://img.shields.io/github/v/release/lucasndas/trailshot-releases?label=latest&color=1968c8"></a>
</p>

Agents like Claude Code and Cursor use Trailshot through its MCP server (the standard way AI agents plug into tools). They capture any app, check every image against what you asked for, leave you a trail of screenshots and, if you allow it, operate the app themselves. For you, there's instant Print Screen, correct HDR colors, video and GIF.

**Free** for Windows 10 and 11 (64-bit). No account, no telemetry. Closed source: this repository holds the installers and release notes.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="docs/img/trilha-claro-en.png">
    <img src="docs/img/trilha-escuro-en.png" width="560" alt="Example: asked to document how to switch Trailshot to Portuguese, the agent saves 01-open-settings.png and 02-general-page.png, notices a tooltip covering the option in 03-pick-portuguese.png and retakes it, checks each image and saves the set with a README">
  </picture>
</p>

## Built for AI agents

Ask your agent to document a flow, check a UI change or record a bug. It gets the app into the right state (with its own tools, or through Trailshot if you let it act) and uses Trailshot to see the result: it captures each step, looks at every image to check it shows what you asked for, retakes what didn't come out right and saves the set, numbered, in a folder.

Many screenshot tools for agents only see web pages. Trailshot captures whatever is on your Windows screen: desktop apps, games, several monitors, HDR.

<p align="center">
  <picture>
  <source media="(prefers-color-scheme: light)" srcset="docs/img/agente-claro-en.gif">
  <img src="docs/img/agente-en.gif" width="800" alt="An AI agent is asked to document how to switch Trailshot to Portuguese, captures each step through Trailshot, checks the images, retakes one where a tooltip covered the option and delivers the screenshot trail with a README">
  </picture>
</p>

## Connect your agent

1. [Install Trailshot](#install) and keep it open: it lives in the tray, next to the clock.
2. Open Settings → **AI agents** and turn on **Allow AI agents**.
3. Under *Connect an agent*, click **Command** (Claude Code) or **JSON** (Cursor, VS Code, Claude Desktop and others). Both already include your access token and the path to Trailshot.
4. Claude Code: paste the command in a terminal. Others: paste the JSON into the app's MCP settings. Then start a new chat with the agent.

The Command is a stdio MCP server, with no network port (Trailshot fills in your token and path):

```powershell
claude mcp add --scope user trailshot --env TRAILSHOT_TOKEN=YOUR_TOKEN -- "C:\Users\you\AppData\Local\Programs\Trailshot\trailshot.exe" --mcp
```

The JSON has this shape:

```json
{
  "mcpServers": {
    "trailshot": {
      "command": "C:\\Users\\you\\AppData\\Local\\Programs\\Trailshot\\trailshot.exe",
      "args": ["--mcp"],
      "env": { "TRAILSHOT_TOKEN": "YOUR_TOKEN" }
    }
  }
}
```

Put it in your user-level MCP settings, not in a project file you commit. If a token leaks, click **New token** in Settings.

<details>
<summary><b>Not connecting?</b></summary>

- **Is Trailshot open?** Its icon needs to be by the clock while the agent uses it.
- **Is Allow AI agents on?** When it's off, nothing is listening.
- **Made a new token?** Copy the Command or the JSON again. A wrong token waits a few seconds and shows a notice in the corner of the screen.
- **Using the portable `trailshot.exe`?** Use the Command or JSON copied by Trailshot itself: it has the right path.
- **Agent running in WSL, a container or another machine?** Trailshot only answers programs running as your Windows user on the same PC. Run the agent on the Windows side.
- **The agent still doesn't see Trailshot?** Start a new chat. In Claude Code, `claude mcp list` shows whether it's connected.

</details>

<details>
<summary><b>All the tools the agent gets</b></summary>

| Tool | What it does |
|---|---|
| `capture` | Screenshot of a monitor, a region or a window (even when covered by other windows), with correct HDR colors. Can save it with a name, in a folder, so a documented flow stays in order, draw arrows, boxes, highlights and text on it, blur personal data, and copy it to the clipboard if you allow it. |
| `annotate` | Mark up a saved screenshot with the same tools you use (arrow, rectangle, highlighter, line, text, blur). Redoing it replaces the previous marks, so the agent can fix a mark that landed in the wrong place. |
| `record` | MP4 or GIF of a monitor, a region or a window, up to your limit. You see the recording bar and can stop it. |
| `list_monitors`, `list_windows` | The monitors and open windows, with names and sizes. |
| `find_elements` | The buttons, fields and links of a window, by name, with their exact position. Annotations can point at an element by name instead of pixels. |
| `get_settings` | The limits you set, before it starts. |
| `request_settings_change` | Ask for a longer recording or larger images, if you allow it. |
| `desktop_*` | Operate apps: read a window, click, fill in fields, pick options, scroll, press keys and open programs. **Only if you allow it** (see below). About 55 tools from the open-source [agent-desktop](https://github.com/vercel-labs/agent-desktop) (Vercel Labs, Apache-2.0), included with Trailshot. They're always listed; while Agent actions is off, Trailshot refuses them. |

Every image result says how its pixels map to screen coordinates.

</details>

## You stay in control

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="docs/img/config-agentes-claro-en.png">
    <img src="docs/img/config-agentes-escuro-en.png" width="720" alt="Settings, AI agents page: allow agents, connect an agent (command or JSON), access token, permissions for screenshots and recordings, changes requested by the agent and the clipboard, and limits for recording length, image size and the wait after a wrong token">
  </picture>
</p>

- **Off until you turn it on.** Then Trailshot only answers your own Windows user, opens no network port and every request needs your access token. A new token cancels the old one at once.
- **Screenshots and recordings:** ask first, show a notice, or silently. Requests show up in the corner of the screen without taking focus from your game.
- **Your limits:** the maximum recording length (or no recording at all) and the size of the images sent to the agent.
- **Settings changes are up to you:** the agent can ask; you choose whether that's refused, asked or allowed. Access and the token are never up to the agent.
- **Where your screenshots go:** Trailshot itself sends nothing anywhere. Images go only to the agent you connected, and from it to its AI provider, so use blur, a smaller image size or *Ask* for sensitive screens. Update checks only contact GitHub and can be turned off.
- Trailshot's own notices never show up in your screenshots or recordings.

| | |
|---|---|
| <picture><source media="(prefers-color-scheme: light)" srcset="docs/img/aviso-pedido-claro-en.png"><img src="docs/img/aviso-pedido-escuro-en.png" alt="An AI agent asks for permission to record a video of the Chrome window for 30 s, with Deny and Allow buttons and the time left before it denies on its own"></picture> | <picture><source media="(prefers-color-scheme: light)" srcset="docs/img/aviso-mudanca-claro-en.png"><img src="docs/img/aviso-mudanca-escuro-en.png" alt="An AI agent asks to raise the max recording length from 1 to 2 minutes and says why"></picture> |
| **Ask first:** nothing is captured until you click Allow. | **Changing a limit:** the agent says what it needs and why. |

### When the agent operates your apps

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="docs/img/config-acoes-claro-en.png">
    <img src="docs/img/config-acoes-escuro-en.png" width="720" alt="Settings, Agent actions page: click, type and open programs (don't allow, ask or allow), show the agent's cursor, real mouse and keyboard, the shortcut to stop the agent and how it's protected">
  </picture>
</p>

- **Off by default.** In Settings → Agent actions: don't allow (the default), ask before each action (with *All for 5 min* to stop asking for a while), or allow with a notice.
- **Out of your way.** It works through Windows accessibility: the programs it opens stay behind your windows and your mouse stays yours. A second cursor of its own shows where it acts; when the program is covered, a notice says what it's doing.
- **Never types passwords.** Password fields are always refused, even with everything allowed.
- **Real mouse and keyboard** stays off unless you turn it on, for apps without accessible controls; then the agent does move your mouse.
- **Stops at once:** Ctrl+Shift+F12, a click on the tray icon (amber while the agent acts), or the notice's *Stop* button.

More in [How agent access is protected](https://trailshot.app/security/#agents).

## And for you: press Print Screen, then paste

<p align="center">
  <img src="docs/img/demo-en.gif" width="800" alt="Print Screen freezes the screen, a region is selected, an arrow is drawn and the image is copied">
</p>

The screen freezes, you drag to pick a region and, when you let go, the image is already on the clipboard. Ctrl+V works right away, with no waiting for the app to save anything.

Hover a window, a panel or even a button inside your browser and click: Trailshot selects the whole element. The mouse wheel moves between levels (button, panel, window). Then adjust the edges and annotate with pencil, line, arrow, rectangle, highlighter, text and blur, in eight colors, with undo. Copying is still just Enter.

### Hide names, emails and phone numbers

<p align="center">
  <img src="docs/img/borrar-en.gif" width="800" alt="Print Screen on a customer list, the Blur tool goes over the email and phone columns, which become unreadable, and the image is copied">
</p>

Pick **Blur** (the drop icon) in the toolbar and drag over what shouldn't show: it becomes unreadable before the screenshot ever leaves your screen. Your agent can blur too: in a documented flow, it hides personal data before handing over the trail.

## Video and GIF

<p align="center">
  <img src="docs/img/gravando-en.png" width="800" alt="Region outlined in red with the recording bar: time, computer sound, microphone, pause and stop">
</p>

- **MP4 video** (H.264 or HEVC) using your graphics card's hardware encoder, with computer sound and the microphone you pick. Turn either on or off, or switch microphones, while recording.
- **GIF** with colors picked frame by frame; each frame only stores what changed, so files stay small.
- Record a region, a window (followed if you move it) or the full screen. Recording spans monitors and pauses by itself if the recorded window is minimized.

## The right colors in HDR

With HDR on, many capture tools produce washed-out screenshots because they read the screen through the older SDR capture path (GDI). Trailshot captures the full HDR image and converts it using your monitor's white level. The result looks just like what you see, even on top of full-screen games, and your agent gets the same correct colors.

## Settings and shortcuts

Every change applies right away, with no save button. Shortcuts are configurable and Trailshot tells you when one is already taken by another program. The window follows the Windows light or dark theme, works fully from the keyboard and with screen readers, and the whole app speaks English and Portuguese (Automatic follows the Windows language).

| Default shortcut | What it does |
|---|---|
| Print Screen | Screenshot of a region |
| Shift+Print Screen | Record video |
| Ctrl+Shift+Print Screen | Record GIF |
| Ctrl+Shift+F9 / F10 | Pause / stop recording |
| Ctrl+Shift+F7 / F8 | Computer sound / microphone |
| Ctrl+Shift+F12 | Stop the agent's actions |

## Install

1. Download **[trailshot-setup.exe](https://github.com/lucasndas/trailshot-releases/releases/latest/download/trailshot-setup.exe)** (always the latest version).
2. Open the installer. It installs just for your user, without asking for an administrator password.
3. Trailshot lives in the tray, next to the clock. Right-click it to open Settings.

Next: [connect your agent](#connect-your-agent).

Rather not install? Download **trailshot.exe** from the [latest version](https://github.com/lucasndas/trailshot-releases/releases/latest) and open it directly (agent actions need the installer, which brings the agent-desktop component).

**"Windows protected your PC"**: the installer isn't digitally signed yet, so Windows shows this warning the first time. Click *More info* and then *Run anyway*. To check your download, compare it with `SHA256SUMS.txt` in the [release](https://github.com/lucasndas/trailshot-releases/releases/latest): `Get-FileHash trailshot-setup.exe` in PowerShell.

**Does Print Screen open the Snipping Tool?** On the General page in Settings, Trailshot shows a warning and fixes it in one click.

**Uninstall** from Windows Settings → Apps. The portable `trailshot.exe` only leaves its settings in `%APPDATA%\Trailshot`.

## Updates

Trailshot checks for new versions on its own and lets you know with a notification; one click updates and reopens it. After updating, another notification shows what changed, and the What's new page in Settings keeps the history of every version. You can turn the checks off in Settings → General.

## Requirements

Windows 10 or 11, 64-bit. On "N" editions of Windows, video recording needs the Media Feature Pack.

## Support, privacy and terms

- Found a bug or have an idea? [Open an issue](https://github.com/lucasndas/trailshot-releases/issues).
- Security problem? See [how to report it privately](https://trailshot.app/security/).
- [Privacy policy](https://trailshot.app/privacy/) and [terms of use](https://trailshot.app/terms/).

## Licenses

Trailshot is free to use under its [terms](https://trailshot.app/terms/); the source code is not public. It uses the [IBM Plex Sans](https://github.com/IBM/plex) font (SIL Open Font License) and, for agent actions, [agent-desktop](https://github.com/vercel-labs/agent-desktop) (Apache-2.0). The full list is at [trailshot.app/licenses](https://trailshot.app/licenses/) and in THIRD-PARTY-NOTICES.txt in the install folder.
