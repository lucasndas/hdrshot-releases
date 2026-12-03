<p align="center">
  <img src="docs/img/icone.png" width="88" alt="">
</p>

<h1 align="center">Trailshot</h1>

<p align="center">
  <b>English</b> &nbsp;|&nbsp; <a href="README.pt-BR.md">Português</a>
</p>

<p align="center">
  The screenshot and screen recording tool for Windows that your AI agent can use.<br>
  Agents like Claude Code capture any app through its MCP server, check every image against your request and leave you a trail of screenshots.<br>
  You get instant Print Screen, correct HDR colors, video and GIF.
</p>

<p align="center">
  <a href="https://trailshot.app"><b>trailshot.app</b></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://github.com/lucasndas/trailshot-releases/releases/latest/download/trailshot-setup.exe">Download for Windows</a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://github.com/lucasndas/trailshot-releases/releases">All versions</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="docs/img/trilha-claro-en.png">
    <img src="docs/img/trilha-escuro-en.png" width="560" alt="Example: asked to document how to switch Trailshot to English, the agent saves 01-open-settings.png and 02-general-page.png, retakes 03-pick-english.png because a tooltip covered the option, checks each image and saves the set with a README">
  </picture>
</p>

## Built for AI agents

Ask your agent to document a flow, check a UI change or record a bug. It drives the app (with its own tools, or through Trailshot itself if you let the agent act) and uses Trailshot to see the result: it captures each step, looks at every image to check it shows what you asked for, retakes what didn't come out right and saves the set, numbered, in a folder.

Many screenshot tools for agents only see web pages. Trailshot captures whatever is on your Windows screen: desktop apps, games, several monitors, HDR.

<p align="center">
  <picture>
  <source media="(prefers-color-scheme: light)" srcset="docs/img/agente-claro-en.gif">
  <img src="docs/img/agente-en.gif" width="800" alt="An AI agent is asked to document how to switch Trailshot to Portuguese, captures each step through Trailshot, checks the images, retakes one where a tooltip covered the option and delivers the screenshot trail with a README">
  </picture>
</p>

| Tool | What it does |
|---|---|
| `capture` | Screenshot of a monitor, a region or a window (even when covered by other windows), with correct HDR colors. Can save it with a name, in a folder, so a documented flow stays in order, draw arrows, boxes, highlights and text on it, blur personal data, and copy it to the clipboard if you allow it. |
| `annotate` | Mark up a saved screenshot with the same tools you use (arrow, rectangle, highlighter, line, text, blur). Redoing it replaces the previous marks, so the agent can fix a mark that landed in the wrong place. |
| `record` | MP4 or GIF of a monitor, a region or a window, up to your limit. You see the recording bar and can stop it. |
| `list_monitors`, `list_windows` | Find what to capture. |
| `find_elements` | The buttons, fields and links of a window, by name, with their exact position. Annotations can point at an element by name instead of pixels. |
| `get_settings` | Learn your limits before starting. |
| `request_settings_change` | Ask for a longer recording or larger images, if you allow it. |
| `desktop_*` | Operate apps: read what's in a window, click, fill in fields, pick options, scroll, press keys and open programs. Powered by Vercel's [agent-desktop](https://github.com/vercel-labs/agent-desktop), included with Trailshot. Works through Windows accessibility, behind the scenes: the programs it opens stay behind your windows, your mouse stays yours, and a second cursor of its own shows where it acts (or a notice, when that program is covered). Only if you allow it. |

### You stay in control

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="docs/img/config-agentes-claro-en.png">
    <img src="docs/img/config-agentes-escuro-en.png" width="720" alt="Settings, AI agents page: allow agents, copy the configuration, access token, what happens on each use, changes requested by the agent, recording limit, image size and wait after a wrong token">
  </picture>
</p>

- **Off until you turn it on.** Then Trailshot only answers your own Windows user, opens no network port and every request needs your access token. A new token cancels the old one at once.
- **On each use:** do nothing, show a notification, or ask first. Requests show up in the corner of the screen without taking focus from your game.
- **Your limits:** the maximum recording length (or no recording at all) and the size of the images sent to the agent.
- **Acting on your computer is up to you:** in Settings → Agent actions, don't allow (the default), ask before each click, or allow with a notice. The agent never types into password fields, and Ctrl+Shift+F12 stops everything at once.
- **Settings changes are up to you:** the agent can ask; you choose whether that's refused, asked or allowed. Access and the token are never up to the agent.
- Trailshot's own notices never show up in your screenshots or recordings.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="docs/img/config-acoes-claro-en.png">
    <img src="docs/img/config-acoes-escuro-en.png" width="720" alt="Settings, Agent actions page: click, type and open programs (don't allow, ask or allow), real mouse and keyboard, the shortcut to stop the agent and the agent-desktop component">
  </picture>
</p>

| | |
|---|---|
| <picture><source media="(prefers-color-scheme: light)" srcset="docs/img/aviso-pedido-claro-en.png"><img src="docs/img/aviso-pedido-escuro-en.png" alt="An AI agent asks for permission to record a video of the Chrome window for 30 s, with Deny and Allow buttons"></picture> | <picture><source media="(prefers-color-scheme: light)" srcset="docs/img/aviso-mudanca-claro-en.png"><img src="docs/img/aviso-mudanca-escuro-en.png" alt="An AI agent asks to raise the recording limit from 1 to 2 minutes and says why"></picture> |
| **Ask first:** nothing is captured until you click Allow. | **Changing a limit:** the agent says what it needs and why. |

### Connect your agent

1. [Install Trailshot](#install). It lives in the tray, next to the clock.
2. Open Settings → **AI agents** and turn on **Allow AI agents**.
3. Click **Copy** next to *Agent configuration* and paste it into your MCP client's configuration.

For Claude Code, the same in one command (get the token with **Copy** next to *Access token*):

```powershell
claude mcp add --scope user trailshot --env TRAILSHOT_TOKEN=YOUR_TOKEN -- "$env:LOCALAPPDATA\Programs\Trailshot\trailshot.exe" --mcp
```

Trailshot needs to be open while the agent uses it.

## And for you: press Print Screen, then paste

<p align="center">
  <img src="docs/img/demo-en.gif" width="800" alt="Print Screen freezes the screen, a region is selected, an arrow is drawn and the image is copied">
</p>

The screen freezes, you drag to pick a region and, when you let go, the image is already on the clipboard. Ctrl+V works right away, with no waiting for the app to save anything.

Hover a window, a panel or even a button inside your browser and click: Trailshot selects the whole element. The mouse wheel moves between levels (button, panel, window). Then adjust the edges and annotate with pencil, line, arrow, rectangle, highlighter, text and blur, in eight colors, with undo. Copying is still just Enter.

### Hide names, e-mails and phone numbers

<p align="center">
  <img src="docs/img/borrar-en.gif" width="800" alt="Print Screen on a customer list, the Blur tool goes over the e-mail and phone columns, which turn into a mosaic, and the image is copied">
</p>

Pick the drop in the toolbar and drag over what shouldn't show: it turns into an unreadable mosaic before the screenshot ever leaves your screen. Your agent can blur too: in a documented flow, it hides personal data before handing over the trail.

## Video and GIF

<p align="center">
  <img src="docs/img/gravando-en.png" width="800" alt="Region outlined in red with the recording bar: time, computer sound, microphone, pause and stop">
</p>

- **MP4 video** (H.264 or HEVC) using your graphics card's hardware encoder, with computer sound and the microphone you pick. Turn either on or off, or switch microphones, while recording.
- **GIF** with colors picked frame by frame; each frame only stores what changed, so files stay small.
- Record a region, a window (followed if you move it) or the full screen. Recording spans monitors and pauses by itself if the recorded window is minimized.

## The right colors in HDR

With HDR on, many capture tools produce washed-out screenshots because they read the screen through the old Windows format. Trailshot captures the full HDR image and converts it using your monitor's white level. The result looks just like what you see, even on top of full-screen games, and your agent gets the same correct colors.

## Settings

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="docs/img/config-atalhos-claro-en.png">
    <img src="docs/img/config-atalhos-escuro-en.png" width="720" alt="Trailshot Settings, shortcuts page">
  </picture>
</p>

Every change applies right away, with no save button. Shortcuts are configurable and Trailshot tells you when one is already taken by another program. The window follows the Windows light or dark theme, and the whole app speaks English and Portuguese (Automatic follows the Windows language).

| Default shortcut | What it does |
|---|---|
| Print Screen | Screenshot of a region |
| Shift+Print Screen | Record video |
| Ctrl+Shift+Print Screen | Record GIF |
| Ctrl+Shift+F9 / F10 | Pause / stop recording |
| Ctrl+Shift+F7 / F8 | Computer sound / microphone |

## Install

1. Download **[trailshot-setup.exe](https://github.com/lucasndas/trailshot-releases/releases/latest/download/trailshot-setup.exe)** (always the latest version).
2. Open the installer. It installs just for your user, without asking for an administrator password.
3. Trailshot lives in the tray, next to the clock. Right-click it to open Settings.

Rather not install? Download **trailshot.exe** from the [latest version](https://github.com/lucasndas/trailshot-releases/releases/latest) and open it directly.

**"Windows protected your PC"**: the installer isn't digitally signed yet, so Windows shows this warning the first time. Click *More info* and then *Run anyway*.

**Does Print Screen open the Snipping Tool?** On the General page in Settings, Trailshot shows a warning and fixes it in one click.

## Updates

Trailshot checks for new versions on its own and lets you know with a notification; one click updates and reopens it. After updating, another notification shows what changed, and the What's new page in Settings keeps the history of every version. You can turn the checks off in Settings → General.

## Requirements

Windows 10 or 11, 64-bit. On "N" editions of Windows, video recording needs the Media Feature Pack.

## Licenses

Trailshot uses the [IBM Plex Sans](https://github.com/IBM/plex) font (SIL Open Font License) and, for agent actions, [agent-desktop](https://github.com/vercel-labs/agent-desktop) (Apache-2.0). The full list is at [trailshot.app/licenses](https://trailshot.app/licenses/) and in THIRD-PARTY-NOTICES.txt in the install folder.
