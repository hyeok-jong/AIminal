<img src="screenshots/icon.png" width="128" height="128" alt="AIminal app icon: a terminal screen with two round ears, its eyes a green ❯ prompt and _ cursor">

# AIminal

**English** | [한국어](README.ko.md)

**The macOS terminal for people who run many tmux sessions, on many machines, with many Claude Codes.** See every session on your Mac, your servers and their docker containers in one window, know the moment Claude is done, open terminals side by side, and browse, edit, download and upload remote files without leaving the app.

> Status: **public beta**, free during the beta. · 📖 **[Guide](GUIDE.md)** · **[한국어 README](README.ko.md)** · **[한국어 사용설명서](GUIDE.ko.md)**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/setup-dark.svg">
  <img src="screenshots/setup.svg" alt="My setup: a few MacBook Airs SSH into a Mac mini and two GPU research servers. The Mac mini runs many tmux sessions with several Claude Code at once. Each server has one admin tmux on the host and several docker containers, each with its own tmux inside; my own container also runs Claude Code. AIminal shows all of it in one window.">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/files-dark.png">
  <img src="screenshots/files.png" alt="AIminal: sessions on this Mac, a GPU server and a docker container in the sidebar; a file tree, Claude Code working in the terminal, and a rendered README beside it">
</picture>

<img src="screenshots/tour.gif" alt="A 25-second tour: the home with every session, a Claude done notification, the file tree, writing a Markdown message and sending it to Claude, two machines side by side, editing deploy.sh, a download from a container with a progress bar, live GPU stats, and the ⌘K palette">

## Highlights

| | |
|---|---|
| 🏠 **A home for all your tmux sessions** | Every session on this Mac, your SSH servers and the docker containers on them, as live cards in one window |
| 🤖 **Knows when Claude Code is done** | **Working**, **Done** or **Needs you** (your permission), each in its own color on the tab and in the sidebar, or stopped at the usage limit (with the reset time), and which model it runs. A notification the moment it finishes or needs you, even on a remote server or inside a container. Optional Claude Code hooks make it exact and add a **5-hour and weekly usage bar** to each pane header. The toolbar **Alerts** button turns the notification, sound and Dock count on or off, and each machine or session can have its own alert setting |
| ✍️ **Multi-line prompts** | A **Message for Claude** button under every terminal unfolds a box for long prompts with Markdown and code blocks. Preview, then ⌘↩ sends it to Claude as one message |
| 🗂 **File tree beside the terminal** | ⇧⌘E. Open every visible folder one more level, or close them all at once. New, rename, move (drag onto a folder), duplicate, delete, **View ▾ → Show Hidden Files** (⇧⌘.) for dotfiles. Follows the session's folder, on your Mac, servers and containers. Right-click a file to hand it to Claude as `@path` |
| ✏️ **Edit files without vim** | Double-click a `.md`, `.html`, `.sh`, `.py`, `.json`, `.yaml`… to open it next to the terminal, with syntax colors. Markdown and HTML preview, PDFs, images, Jupyter notebooks, Excel/Word/PowerPoint files and CSV tables open as previews, pinch or ⌘= / ⌘- zooms a PDF or an image, open files reload when they change on disk, ⌘S saves straight back to the server |
| ⬇️⬆️ **Download and upload** | Right-click to download a file or folder to any folder you pick (or a folder as one zip); ⌘-click or ⇧-click to pick several and download them at once. Drag from Finder to upload. Calculate file and folder sizes on demand. A progress bar with speed, elapsed time, time left and ETA, and a Cancel button |
| 🪟 **Panes, each with its own tabs** | ⌘D, the split button, or drag a tab to another pane. Side by side or stacked, up to six panes, drag the dividers to resize. Watch Claude on two servers at once, or pop a tab out into its own window for a second display |
| ⏱ **Clock and machine stats** | Time, date, this Mac's CPU, memory and disk in the toolbar; every connected machine's CPU, memory and disk side by side on Home; each server's load and every GPU's utilization and temperature on its machine page |
| 🔍 **Three sizes: terminal, message box, everything else** | ⌘= / ⌘- change whichever you clicked: the terminal text, the message box, or the rest of the app (sidebar, headers, editors, file tree), in every tab at once. Each panel shows its size (**13pt**, **100%**). ⌃⌘= / ⌃⌘- always change the rest of the app (85–150%) |
| 🐳 **Docker containers, first class** | Enter containers for you, find the tmux sessions inside them, open them in a tab, and start new ones inside |
| 💾 **Save your setup as presets** | One button turns the sessions you have running, on your Mac, servers and containers, into presets with their folder and `claude` filled in. Autostart brings them all back |
| 🔐 **Server-friendly SSH** | Uses your `~/.ssh/config`, keys or passwords, one shared connection per machine, and reconnects by itself after sleep or a dropped network. Nothing to install on the server beyond tmux (file transfers use `tar`, which every system has; GPU stats appear where `nvidia-smi` is installed) |
| 👋 **Ready in a minute** | A welcome screen finds your tmux, sessions and SSH machines and walks you through the rest. Light on the CPU even with several Claudes working: terminals draw on the GPU, hidden tabs cost nothing |

## See it

### Every session, one home
Every tmux session on your Mac, your servers and inside their containers, as live cards. Claude's state on each, and a 🔔 when one is done.

<img src="screenshots/home.gif" alt="Home: every tmux session as a card with a live preview; when Claude finishes, the card shows a bell and a Done chip">

### Two machines, side by side
Claude on your Mac and Claude inside a container on the GPU server, next to each other. Every pane has its own tab bar: drag a tab to another pane or to the edge for a new one, press ⌘D, or use the split button. Up to six panes, drag the dividers, and ⌘= makes every pane's terminal text bigger at once. Each pane has its own **Message for Claude** box.

<img src="screenshots/split.gif" alt="A gpu-box container session opens beside the local Claude session; the divider is dragged, then the layout switches to stacked">

### A tab in its own window
When side by side gets cramped, **Pop Out** in the tab bar moves the tab you're looking at (a terminal, a file or a PDF) into its own window, ready for a second display. The session keeps running. **Merge Back**, or closing that window, returns the tab to the main window.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/popout-dark.png">
  <img src="screenshots/popout.png" alt="The main window with the api-server Claude session, and in front of it a separate window holding the ml-train session from the GPU server, with a Merge Back button in its tab bar">
</picture>

### Write to Claude like a document
Long prompts don't belong on one terminal line. The **Message for Claude** button under every terminal unfolds a box for paragraphs, Markdown and code blocks; ⌘↩ sends it to Claude as one message. New tabs start with the box open.

<img src="screenshots/compose.gif" alt="Writing a Markdown message with a list and a code block in the box under the Claude Code terminal, then sending it with ⌘↩: the text goes up into Claude's prompt and the box empties">

### Know what the machine is doing
The toolbar keeps the time and this Mac's CPU, memory and disk in view; each server's page shows its load, memory, disk and every GPU with utilization and temperature.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/stats-dark.png">
  <img src="screenshots/stats.png" alt="Toolbar: clock and date, CPU, RAM and disk of this Mac, AIminal's own CPU and RAM, and the Files, Updates, Alerts and Logs buttons">
</picture>

<img src="screenshots/machine.gif" alt="A GPU server's page: load, memory and two GPUs whose utilization and temperature update live">

### Three sizes: terminal, message box, everything else
⌘= and ⌘- change what you clicked last: the terminal text, the message box, or the rest of the app (sidebar, headers, editors, file tree). Every tab gets the same size.

<img src="screenshots/zoom.gif" alt="⌘= grows what you clicked: the file tree, then the message box, each on its own">

### Edit without vim
Double-click a script or config in the file tree and edit it next to the terminal, with syntax colors. ⌘S saves straight back to the server.

<img src="screenshots/files.gif" alt="Expanding folders in the file tree, previewing README.md beside the terminal, then editing deploy.sh with syntax colors and an unsaved-changes dot">

### Pull results off the server
Download a checkpoint or a whole folder from a container with a progress bar, drop files from Finder to upload, and read the results as rendered Markdown.

<img src="screenshots/transfer.gif" alt="A 1.84 GB checkpoint downloading from a container with a progress bar while a dataset uploads, then RESULTS.md rendered beside the terminal">

### See Claude's state at a glance
Every Claude Code session shows whether it is **Working**, **Needs you** (waiting for your permission) or **Done**, on its tab, card and sidebar row, with the model it runs. You get a notification when it finishes or needs you, and the pane header shows your 5-hour and weekly usage.

<img src="screenshots/claude.gif" alt="Claude works in the api-server session, stops to ask permission for a Bash command and the tab turns red with Needs you, then finishes and the tab shows Done">

### Docker containers, too
Containers on each machine are listed under it, with the tmux sessions running inside. Open one, start a new session in it, or install Claude hooks there.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/containers-dark.png">
  <img src="screenshots/containers.png" alt="Home with a GPU server and its containers nested underneath, each with its tmux session cards">
</picture>

### Save your sessions as presets
One click saves the sessions you have open as presets, so the whole set starts again with one click (or by itself when AIminal opens). Presets live in a folder you choose, like iCloud Drive, so every Mac gets them.

<img src="screenshots/presets-dark.png" alt="Save sessions as presets: a list of open sessions on this Mac, a server and a container, each with a checkbox">

<table>
<tr>
<td><picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/ssh-host-dark.png">
  <img src="screenshots/ssh-host.png" alt="A remote machine: its tmux sessions, containers and editable ssh config">
</picture></td>
<td><picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/palette-dark.png">
  <img src="screenshots/palette.png" alt="⌘K command palette searching sessions, machines and commands">
</picture></td>
</tr>
<tr>
<td align="center">Machines from your <code>~/.ssh/config</code></td>
<td align="center">⌘K to jump anywhere</td>
</tr>
<tr>
<td><picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/hints-dark.png">
  <img src="screenshots/hints.png" alt="Holding ⌘ shows the shortcut on every button, tab and session">
</picture></td>
<td><picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/menubar-dark.png">
  <img src="screenshots/menubar.png" alt="Menu bar popover: sessions on every machine with Claude badges">
</picture></td>
</tr>
<tr>
<td align="center">Hold ⌘ to see every shortcut</td>
<td align="center">Everything from the menu bar too</td>
</tr>
</table>

## Why I built AIminal

My day runs on tmux, across more machines than one terminal window was built for. This is my actual setup (the figure at the top of this page):

- **One Mac mini** is the main development machine. Every project has its own tmux session there, and several of them run Claude Code at the same time
- **A few MacBook Airs** for working somewhere else. They have no sessions of their own and reach the Mac mini and the servers over SSH, so the real work always stays there
- **Two GPU research servers** over SSH. I am an admin there: one tmux on the host, and several docker containers I keep running for the lab, each with its own tmux inside. My own research happens in my own container, with tmux and Claude Code running in it

A plain terminal made me do all the bookkeeping by hand. Which session is on which machine, or inside which container? Is Claude in that one done, or still working, or waiting for me? What was the folder and command for that project again? I kept typing `ssh`, then `docker exec`, then `tmux ls`, then `tmux attach -t …`, over and over.

AIminal is the app I wanted for that:

- **Manage tmux sessions comfortably.** Every session is a card with a live preview. Open, rename, split into windows, or close it in a click, and closing a tab never kills the work
- **Presets for the things you start every day.** A machine, a folder and a startup command (like `claude`) become one click, or start on their own when AIminal launches
- **Know when Claude is done.** AIminal sees which sessions run Claude Code and whether it is working or done, and notifies you when it finishes, even on a remote server
- **Many machines, one window.** Your `~/.ssh/config` machines sit next to this Mac, whether they are Linux servers or another Mac. Connect once and see every tmux session running on each of them, and open any of them in a tab
- **And containers inside them.** Real work often happens one level deeper, in a docker container on the server. AIminal keeps tmux on the server, enters the container for you, and still knows when Claude in there is done
- **A home, not just a terminal.** Start from an overview of everything that is running, then dive into a session in AIminal's own terminal

## Features

- **Home**: a start screen with a card for every session, live previews, and a summary of what's running
- **Built-in terminal**: open any tmux session in a real terminal inside AIminal, with a tab for each one that says which machine or container it is on, drawn on the GPU. Plain terminals without tmux work too (⌘T)
- **Clear close actions**: Close Tab (Detach) keeps the session running, Quit Claude (/exit) ends only Claude, End Session ends it all. A dropped machine shows **Lost connection** with **Reconnect**, not "session ended"
- **Keyboard first**: hold ⌘ to see every shortcut, ⌘K to jump to any session, machine or command, ⌘1…⌘9 for tabs, ⌥⌘← / ⌥⌘→ between panes, ⌘S saves the editor you're in (⌥⌘S saves all), ⌘F finds in it, ⌘= / ⌘- for the terminal, the message box or the rest of the app, whichever you clicked, in every tab, ⌃⌘= / ⌃⌘- to scale the whole interface. **Session** and **Machine** menus in the menu bar do everything the right-click menus do
- **Claude Code aware**: see which sessions run Claude (or `happy claude`) and whether it is working or done, even inside a docker container. Get a notification when Claude finishes, waits for your permission (with optional Claude Code hooks, one click per machine) or hits its usage limit (with the reset time), see how much of your 5-hour and weekly limit is used (a bar with the percentage in each pane header), see which model each Claude is using (**Claude · Fable 5.1**) and which account and plan it is signed in with on each machine, and quit it cleanly with **Quit Claude (/exit)**
- **Machines**: this Mac and your `~/.ssh/config` machines side by side in the sidebar. Connect (key or password) to see and open each machine's tmux sessions, and add or edit machines in the app. AIminal keeps one SSH session per machine, so your server sees a single login. Connection errors come with a hint, and machines reconnect by themselves after sleep or a Wi-Fi drop (**Stop Retrying** when you don't want that)
- **Docker containers**: keep tmux on the server and work inside a container. A session or preset can name a container, and AIminal runs `docker exec` into it for you (with your folder and startup command). AIminal also finds the tmux sessions running *inside* each container, opens them with `docker exec -it <container> tmux attach`, and starts new ones inside the container from the sidebar, Home or the machine page. Each machine page lists its running containers
- **File tree** (⇧⌘E, shown by default): a folder tree beside the terminal that follows the session's folder, on this Mac, SSH machines and inside containers. Right-click a file to type its path into the terminal (as `@path` for Claude). Create, rename, move (drag onto a folder), duplicate and delete files and folders, show hidden files, move with the arrow keys, download files and folders (⌘-click or ⇧-click to download several at once), or drag them in from Finder to upload, with a progress bar, speed, time left and Cancel
- **Built-in editor** with syntax colors: double-click a text file (`.md`, `.html`, `.sh`, `.py`, `.json`, `.yaml`, …) to open it next to the terminal. Markdown and HTML have a live preview. PDFs and images zoom with a pinch or ⌘= / ⌘- (⌘0 fits the pane). A PDF shows its page number. Open files reload by themselves when they change on disk, staying where you were (a file with unsaved edits is left alone). PDFs, images, Jupyter notebooks (cells, outputs and plots) and Office/iWork documents (Excel, Word, PowerPoint, Numbers, Pages, Keynote) open read-only, CSV/TSV files as a table, and SVG has a preview. ⌘S saves back to the machine or container, and AIminal warns you if the file changed since you opened it. Other files open in their app, or in VS Code Remote on SSH machines
- **Side by side**: ⌘D opens a new terminal beside the current one (⇧⌘D below it). Each pane has its own tab bar, like editor groups: drag tabs between panes, or use the split button in the header to open any tab or session beside it. Up to six panes of terminals and files, side by side or stacked, with draggable dividers. **Pop Out** moves a tab into its own window for a second display, and **Merge Back** returns it
- **Multi-line input** (the **Message for Claude** button under every terminal, or ⇧⌘M): write a long prompt with Markdown and code blocks in a box under the terminal, preview it, and send it to Claude as one message with ⌘↩
- **Snippets**: one-click buttons under the terminal that type text for you (`/clear`, `/compact`, …)
- **Manage tmux**: create sessions; rename sessions and windows; create and close windows
- **Opens in AIminal by default**, and still one click away in iTerm2, Terminal, cmux, Ghostty, WezTerm, kitty or Alacritty
- **Presets and autostart**: save a machine, folder and startup command, and bring your sessions up at login. Turn every running session (local, SSH, container) into presets at once. Keep them in iCloud Drive, one file per Mac, and load another Mac's presets with a click (its own sessions open on it over SSH)
- **Automatic updates**: AIminal checks for new versions and updates itself in one click, with a fast multi-part download and a progress bar. Your tmux sessions keep running
- **Clock and stats**: time, date, CPU, memory and disk of this Mac in the toolbar; CPU, memory and disk of every connected machine on Home; CPU, load, memory, disk and GPUs (utilization, temperature) on each server's page. Nothing to install on the server
- **Menu bar and Dock**, English and Korean UI, dark and light, with a fixed green accent that doesn't change with your system accent color, and no motion when Reduce Motion is on

## Install

Requires macOS 15 or later (Apple Silicon or Intel) and [tmux](https://github.com/tmux/tmux) (`brew install tmux`).

```sh
curl -fsSL https://raw.githubusercontent.com/hyeok-jong/AIminal/beta/install.sh | bash
```

The script downloads the latest release, verifies its checksum, and installs AIminal to `/Applications` (or `~/Applications`).

**Manual install:** download `AIminal-<version>.zip` from [Releases](https://github.com/hyeok-jong/AIminal/releases) and unzip it into `/Applications`. AIminal is not notarized by Apple yet, so the first launch is blocked. Allow it in **System Settings → Privacy & Security → Open Anyway**, or run:

```sh
xattr -dr com.apple.quarantine /Applications/AIminal.app
```

## Presets

A preset is a session you start often: a machine, a folder, and a startup command. Start it in one click from Home, or mark it **autostart** to bring it up when AIminal launches. A new install comes with an `example` preset that opens Claude Code in your home folder; edit or delete it in the sidebar.

**Save Running…** next to **Presets** turns the sessions you have running into presets in one go: local, SSH, tmux inside a container, or a machine tmux that `docker exec`s into one, each with its folder and `claude` filled in. Tick **Include in Autostart** and your whole setup comes back with one click.

**Folder** next to **Presets** in the sidebar saves them to a folder you pick (iCloud Drive, say) as one file per Mac, and loads another Mac's presets with a click.

Presets are stored in `~/.config/aiminal/config.json`, so you can also write them by hand:

```json
"presets": [
  { "name": "api-server", "path": "~/dev/api-server", "command": "claude", "autostart": true },
  { "name": "notebook", "path": "~/research", "command": "jupyter lab", "device": "gpu-box" },
  { "name": "train", "path": "/workspace/train", "command": "claude", "device": "gpu-box", "container": "research" }
]
```

`device` is the machine's `Host` name from `~/.ssh/config`. Leave it out for this Mac. With `container`, tmux stays on the machine and the session runs `docker exec -it -w <path> <container> bash -lc '<command>; exec bash -l'`, so `path` is a folder inside the container.

## Configuration

Settings live in `~/.config/aiminal/config.json`. Open the Settings window with ⌘,.

**Logs:** errors and warnings go to `~/Library/Logs/AIminal/aiminal.log`. Open the log viewer with ⇧⌘L.

**SSH:** AIminal reads hosts from `~/.ssh/config`. When you edit a host in AIminal, only the lines you change are rewritten, and the previous file is kept as `~/.ssh/config.aiminal-backup`. AIminal never stores SSH passwords: if a host needs one, you log in once in a terminal tab and AIminal keeps reusing that connection (and for 30 minutes after it was last used).

**cmux:** by default, cmux accepts socket connections only from processes it started itself. To let AIminal open workspaces in cmux, go to cmux **Settings → Automation**, set socket access to `password`, and enter the same password in AIminal under **Settings → External Terminals**.

## Privacy

AIminal has no telemetry or analytics. On its own it only connects to your SSH machines and to GitHub (to check for updates). On each machine it reads tmux's state, the processes under each pane (and `happy` / `docker exec` command lines), CPU, load, memory, GPU and disk usage, the bottom of each pane's screen, the running containers, the account and plan from `~/.claude.json` and the model name from Claude Code's session files, never your conversations or tokens. SSH passwords are never stored. Details: [Files and privacy](GUIDE.md#files-and-privacy).

## Feedback

Report bugs and request features in [Issues](https://github.com/hyeok-jong/AIminal/issues), or use Help → **Report a Problem…** in the app, which fills in your versions.

## License

AIminal is proprietary software, free to use during the beta. See [LICENSE](LICENSE).
