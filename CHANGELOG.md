# Changelog

## 0.14.82-beta

### Added

- **CPU, RAM and disk of every machine on Home.** Each connected machine now shows its CPU, RAM and disk use next to its name on Home, so you can compare your servers at a glance.
- **CPU % for servers.** A server's page shows CPU use next to its load, on Linux and on Mac servers. Mac servers now show RAM too. There is nothing to install on the server.

### Fixed

- A server's numbers could stand still on screen while nothing changed in its tmux sessions. They now update every time new ones arrive.
- Servers without tmux now show their numbers too.
- The load chip on a server's page was cut off (6.2/…) on machines with many cores.

## 0.14.81-beta

### Changed

- Maintenance build: the app is now built on a new Mac with a newer Swift compiler. No features changed.

## 0.14.80-beta

### Fixed

- The model next to a Claude badge for a session on a server or in a container could stay on an older conversation's model after you renamed the conversation or switched models with /model. AIminal now always reads the current conversation.

## 0.14.79-beta

### Added

- **Open files follow the file on disk.** When a file you have open changes on disk (you rebuilt a PDF, a script saved a new plot or log, a notebook was saved), the pane reloads the new version by itself and stays where you were: the same PDF page, the same image zoom, the same scroll position and cursor. A text file with unsaved edits is left alone, and you're warned about the change when you save, as before. AIminal waits until the file stops changing, so you never see a half-written file, and keeps the old view if the new one can't be opened.
- **Page number for PDFs.** The PDF pane's header shows the page you're on, like **3 / 12**.

### Changed

- A Claude session that ended its turn but left a command running in the background (Claude Code's "· 1 shell") now shows **Done · Background** and sends the usual notification. It used to stay **Working** until the command ended, so a session that keeps a watcher running never showed Done. Background agents still count as Working.

## 0.14.78-beta

### Added

- **⌘Q asks before quitting**, so a stray keypress doesn't close every window and tab at once. tmux sessions keep running either way. Quitting from the menu with the mouse, from the Dock, at logout or shutdown, and the restart after an update don't ask.

## 0.14.77-beta

### Added

- **Zoom PDFs and images.** Pinch on the trackpad, or click the pane and press ⌘= / ⌘-; ⌘0 fits the document to the pane again. The same three are under **Zoom** in the pane's header. Images used to stay at fit-to-pane size. A document keeps its zoom while you switch tabs.

### Changed

- In a PDF or image pane, ⌘= / ⌘- / ⌘0 now zoom that document instead of the interface size. ⌃⌘= / ⌃⌘- still change the interface size from anywhere.

## 0.14.76-beta

### Added

- **Pop a tab out into its own window.** **Pop Out**, next to the + in each pane's tab bar, moves the terminal, file or PDF you're looking at into a separate window you can put on a second display. The session keeps running. **Merge Back** in that window, or closing it, brings the tabs back into the main window. Also in the tab's right-click menu, the split button and the View menu.

## 0.14.75-beta

### Added

- **Several Claude Code accounts on one machine.** If you keep more than one Claude Code account in separate settings folders, the hooks and status line now go into every folder (and **Remove…** takes them out of all of them). Each pane shows the status, usage, account chip and model of the account its own Claude is signed in with, so two accounts no longer mix. Machines with a single account behave exactly as before.

## 0.14.74-beta

### Added

- **Every session row shows its alert state.** A small bell at the end of each session row (sidebar and Home cards) shows whether alerts are with sound, without sound or off, so you can tell at a glance which Claude conversation will notify you. Turning all alerts off crosses out the bell on every row.

## 0.14.73-beta

### Added

- **One-click alerts toggle in the sidebar.** A bar at the bottom of the sidebar turns every alert off or on at once (same as the Alerts menu's Turn All Alerts Off / On).
- **Grid lines on the usage graphs**, so values are easier to read.

### Fixed

- The numbers in the toolbar strip (CPU, RAM, DISK, GPU, AIminal) no longer shift their neighbours sideways as the values change.

## 0.14.72-beta

### Added

- **Turn all alerts off or on at once.** The toolbar **Alerts** menu has **Turn All Alerts Off** and **Turn All Alerts On**. They also clear any per-machine, container or session choices, so "on" means everything is on.

## 0.14.71-beta

### Added

- **Usage graphs for this Mac.** Click CPU or the AIminal chip in the toolbar strip to see the last 10 minutes as a graph, with named axes.
- **AIminal's own share.** A chip at the end of the strip shows how much CPU and RAM AIminal itself uses.

### Changed

- The strip's MEM chip is now called RAM.
- Stats are polled every 10 seconds, aligned to the clock, for this Mac and for remote machines.

## 0.14.70-beta

### Added

- **A Files button in the window toolbar.** Show or hide the file tree (⇧⌘E) from a button that is always visible, even when a narrow pane header tucks its buttons into the ⋯ menu.

## 0.14.69-beta

### Changed

- **The usage bar shows when your Claude limits reset, without hovering.** The pane header now reads like "5h 78% (18:50)  Week 25% (Fri 17:00)", in your Mac's time zone and always on the 24-hour clock. In one-line pane headers the weekly limit is shown too when there is room. When a pane gets too narrow, the reset time goes before the buttons do; hover the usage to see it.

## 0.14.68-beta

### Fixed

- **The file tree no longer shows "Cannot connect to the Docker daemon" for a session that only talks to a remote server's docker.** A command like `ssh server docker exec …` running in a session (for example from Claude Code) made AIminal think that window was inside a container on this Mac. Only a `docker exec` run on the machine itself counts now.

## 0.14.67-beta

### Fixed

- **The Claude account chip shows the account that is signed in now.** On a machine or container where Claude Code was signed in again with another account, it could still show the old email. AIminal now asks `claude auth status` first (falls back to the old way on older Claude Code), and no longer shows an account after signing out.

## 0.14.66-beta

### Fixed

- **⌘1…⌘9 and ⇧⌘]/[ switch to the terminal tab even when a file (PDF, image, text) is in front of it in the same pane.**
- **PDFs keep their place**: switching to another tab and back returns to the page you were reading, and the PDF takes the keyboard when its tab is picked.

## 0.14.65-beta

### Fixed

- **Clicking inside a PDF, image, Office or web preview selects its pane**, the same as clicking its tab.

## 0.14.64-beta

### Added

- **Excel, Word and PowerPoint files open beside the terminal**, read-only (also Numbers, Pages, Keynote), from this Mac, SSH machines and containers.

## 0.14.63-beta

### Added

- **Images, Jupyter notebooks, CSV tables and SVG open beside the terminal.** Read a training plot or a results table on a server without downloading it.

## 0.14.62-beta

### Added

- **PDFs open beside the terminal.** Double-click a `.pdf` in the file tree to read it in a pane, on this Mac, SSH machines and containers alike.

## 0.14.61-beta

### Fixed

- **`exit` in the last session on a machine closes its tab too.** 0.14.60 missed the case where tmux stops its server after the last session ends.
- **Uploading asks before replacing, every time.** AIminal now re-reads the folder right before each upload and matches names regardless of case (`Readme.md` vs `README.md`). If a replace upload is interrupted, the original files stay intact: the upload goes to a hidden folder first and moves into place only when it finishes.
- **Saving in the editor warns if the file changed outside**, also when it grew past 5 MB or isn't UTF-8.
- **Cancelling an unsaved-editor prompt during an update** no longer leaves the app stuck in "updating".
- **Copy To… refuses to copy a folder into itself** (it used to copy until the disk filled).
- **Claude hook updates reach machines that already have hooks.** An older hook now shows as off, and **Install…** replaces it.
- **"Needs confirmation" clears** once you approve a long-running command.
- Search finds sessions that are only in containers. Machine pages keep your dragged session order. Hook install errors stay on screen.
- Remote sessions no longer show the server's host name as a subtitle. Folder names with a trailing space and session or window names starting with `-` work. Autostart tries a failing SSH login only once. Disconnecting ends waiting file requests right away.
- ⌘K runs the item you picked even if the list refreshes.
- Less work per refresh: containers no longer run `nvidia-smi`/`df` for numbers nobody saw, and a hung remote listing times out after 20 seconds.

## 0.14.60-beta

### Changed

- **Ending a session closes its tab.** When you type `exit` in a tmux session's last shell (or the session ends some other way), its tab now closes right away and the next tab shows. Before, the tab stayed on a "Session ended" screen. Detaching (Ctrl-b d) still keeps the tab with **Reconnect**.

## 0.14.59-beta

### Changed

- **Three sizes: terminal, message box, everything else.** ⌘= / ⌘- change what you clicked last: the terminal text, the message box ("Message for Claude"), or the rest of the app. The rest means the sidebar, headers, buttons, editors, previews and the file tree, the same as **Interface size** in Settings (⌃⌘= / ⌃⌘- still work from anywhere). Interface size now moves in smaller steps (about 1pt each), and Settings has **Terminal text size** back.

## 0.14.58-beta

### Changed

- **One text size for terminals, editors and the file tree.** ⌘= / ⌘- (and **Text size** in Settings) now change all three together. The message box ("Message for Claude") keeps its own size: click in it and press ⌘=. Interface size (⌃⌘= / ⌃⌘-) is unchanged.

## 0.14.57-beta

### Fixed

- **Presets from another Mac open on that Mac.** Loading a Mac mini's presets on a MacBook Air used to turn the mini's own sessions into Air sessions, so autostart tried to open the mini's folders on the Air. Now AIminal asks which of your SSH machines is the mini (it preselects the one that matches in `~/.ssh/config`) and moves those presets, and the containers on it, to that machine. Presets that pointed at the Air over SSH become local. You can still keep them on this Mac.

## 0.14.56-beta

### Changed

- **File tree Size link** now also shows on the selected row, so you can reach it with the keyboard (↑↓ to pick a row). Right-click and **View ▾ → Calculate Sizes** still work too.
- Log entries' expand arrow and the settings − / + buttons have tooltips.
- More consistent hover, selection and outline colors across the home cards, tabs and buttons.
- README: what the server needs (tmux; `tar` for file transfers; `nvidia-smi` for GPU stats).

## 0.14.55-beta

### Fixed

- **Session cards stay inside their column.** A card with a Claude badge, a container chip and a window count no longer grows wider than the grid on narrow layouts. The model name is dropped first (it stays in the tooltip).
- **Claude hooks on a container row.** The green "Claude hooks on" text is now just a status, with a separate **Remove…** link. Before, clicking the status text started removing the hooks.
- **Tidier machine page.** The machine icon sits next to the title even when the GPU table is shown, GPU memory and temperature line up in columns and scale with the interface size, and the container buttons wrap their descriptions instead of cutting them off.
- **Overview window cards.** **Open This Window** has a solid background, so preview text no longer shows through.
- **No scroll bar under the tab strip** when macOS is set to always show scroll bars.
- The shortcut overlay lists ⌘K once, and a few labels now use the same wording everywhere (**Edit Machine…**, **Delete Machine…**, **Autostart**).

## 0.14.54-beta

### Fixed

- **A session no longer shows Done while Claude is still waiting on background work of mixed kinds.** When Claude ended its turn with, say, two background shells and a monitor running, the session was marked Done and a notification was sent. It now stays Working until all of them finish.
- **Terminal sometimes black on the first screen.** A terminal could stay black right after launch until you switched tabs and came back. The terminal is now redrawn a few more times as it settles in.

## 0.14.53-beta

### Added

- **Clear the transfer list.** The download/upload list under the file tree now has a **Clear** button. It removes finished, failed and cancelled transfers; ones still running stay so you can still cancel them.

## 0.14.52-beta

### Added

- **Rename a file as you download it.** **Download To…** (and **Copy To…** on this Mac) now opens a save window, so you can change the name as well as the folder. If the name is taken, it asks before replacing, and the old file goes to the Trash. Downloading several items still asks only for a folder.

## 0.14.51-beta

### Added

- **Expand and Collapse in the file tree.** Two buttons next to the folder name: **Expand** opens every folder you can see one more level (click again to go deeper), **Collapse** closes them all. Also in **View ▾** and the right-click menu of the empty area. Expand reads one level at a time, so a huge folder on a server isn't read all at once.

### Changed

- **Claude usage stays visible in narrow panes.** The pane header now drops the account chip, button labels and the model name before the 5-hour usage. It shrinks to "5h 78%" but no longer disappears, even in the narrowest header.

## 0.14.50-beta

### Added

- **Pick several files in the file tree and download them at once.** ⌘-click adds or removes one item and ⇧-click picks a range, like Finder. Right-click one of the picked items for **Download N Items To…** or **Download N Items to Downloads**, which fetches them all in one transfer row with one progress bar. The same menu can insert or copy all their paths and calculate their sizes. A plain click or an arrow key goes back to one item.

### Fixed

- **Long Korean file names failed to upload with "File name too long".** macOS stores Korean names in decomposed form, which can make a long name more than 255 bytes, the limit on Linux servers. Uploads now send names in the composed form, so they fit and look the same as names typed on the server.

## 0.14.49-beta

### Added

- **Stop Retrying for a machine that keeps reconnecting.** A machine that failed to connect, or dropped off and keeps trying to come back, retries every 30 seconds. Its page, home card and right-click menu now have **Stop Retrying**, which stops that until you click **Connect**. The machine page also says when it is retrying in the background.
- **Cancel on the machine page.** A connection that hangs can be cancelled from the machine page and the right-click menu too, not only from the home card.

## 0.14.48-beta

### Fixed

- **No "Done" while Claude is waiting on a background command.** When Claude Code leaves a long command running in the background and says it will continue once it finishes, the session stays "Working" (the footer shows "1 shell") instead of flipping to "Done" and sending a completion notification too early.

## 0.14.47-beta

### Fixed

- **Korean: "AIminal에서 열림" where it describes a state.** The home summary card, the sidebar heading, the session chip and the preset filter said "AIminal에서 열기", which reads as an action. Buttons and menus keep "열기".

## 0.14.46-beta

### Fixed

- **File transfers no longer say "Zero KB/s".** A stalled transfer shows `0 bytes/s`, and an empty file shows `0 bytes`.
- **The Open button on home cards is solid.** The last line of the terminal preview used to show through its label.
- **The − and + buttons for the terminal font size are the same height** in Settings.
- **Summary cards on the home screen line up with the rest.** On wide windows the four cards now reach the right edge, and at in-between widths they no longer wrap three and one; they go four across or two by two.

## 0.14.45-beta

### Added

- **A reminder when an update has been waiting.** If a newer version has been out for two days and you are still on the old one, a line at the bottom of the window says how long it has been and how many versions you are behind, with **Update…** and **Later** (hides it for two days). The toolbar button and the daily notification work as before.

### Fixed

- **Container rows in a narrow sidebar.** The small "docker" label used to shrink to a single "d", and next to a long container name the status badge and session count were squeezed into dots. The label now disappears when it does not fit, and the badge and count keep their size.

### Under the hood

- The test harness now changes things inside one open window (file panel on and off, message box, split, close and merge panes) and checks that the terminal takes its place again each time.

## 0.14.44-beta

### Fixed

- **AIminal could freeze when many shell commands ran at once** (for example several file operations on different machines while sessions refresh). The helpers that feed and read those commands now always get a thread of their own.

### Under the hood

- More automated tests: remote command wrapping under sh, bash, zsh, dash, tcsh and csh; reading, editing and deleting `~/.ssh/config` entries; update checksum checks; a broken or unreadable settings file; cut-off session lists; ⌘1–⌘9 and next/previous tab; version comparison. The Claude Code hook test now runs on every build against its own throwaway tmux server.

## 0.14.43-beta

The remaining small items from the audit.

### Fixed

- **A moment when `~/.ssh/config` could not be read** (permissions being changed, another program writing it) dropped every machine and reconnected them all. The current machines are kept until the file can be read again.
- **Move… with a folder starting with `~`** looked for a folder literally named `~` under the current one. `~` and `~/x` now mean the home folder of that machine.
- **Names containing a line break or tab** could be created and then never showed up in the file tree. They are refused as invalid names.
- **The red error count in the toolbar kept growing while the Logs window was open.** Errors you can already see in the open window are not counted.
- **The resize cursor could stay on screen** after the handle under it went away (collapsing the message box, closing a panel).
- **A pane title containing a tab** shifted the Claude Code hook state out of place for that pane.
- The upload question now says that folders are merged, not replaced. A machine whose session list keeps arriving cut off leaves a line in the log. The menu-bar search no longer risks clearing the main window's search.

## 0.14.42-beta

A full code audit. Nothing new to learn; several things now behave the way they should.

### Fixed

- **Moving a symlink onto the file it points to could destroy that file.** The file tree now refuses with "already exists", as it does for any other name clash. Renaming a file to change only its letter case still works.
- **Ending a session while a half-typed prompt sat in Claude's input sent that text to Claude.** Exit now clears Claude's input line before typing `/exit`, so the session ends and nothing is sent. A pending permission prompt is cancelled, not accepted.
- **A server whose `docker`, `nvidia-smi` or disk check hangs no longer looks connected with stale sessions.** When a machine stops answering for 90 seconds, AIminal restarts its watch session and shows the machine as failed if it still gets no answer.
- **Slow file operations on a remote machine were cut off after 30 seconds.** Calculating the size of a large folder, duplicating it, deleting it or moving it to another disk now gets up to 10 minutes.
- **Reload from disk could replace what you typed while it was loading.** If you type before the file arrives, your text is kept.
- **Renaming a session whose tab was detached** left the tab under the old name, and Reconnect failed. The tab now follows the new name.
- **A preset or machine page left open while it was changed elsewhere** showed a Save bar and could write the old values back.
- **Claude Code hooks row stuck on "checking…"** when the machine could not be read. The button now says Try Again.
- **Autostart stopped creating sessions** after one preset failed to open in an external terminal. The remaining sessions are still created.
- **Uploading a symlink** sent a broken link. The file or folder it points to is uploaded.
- **A folder that was expanded when you renamed or moved it** looked empty until you collapsed and reopened it.
- **`~/.ssh/config` lines with a trailing `# comment`** produced bogus machines or blocked saving that machine. Files with Windows line endings are read correctly too.
- **A project path containing "permission"** made the Claude Code hook report "needs confirmation" for an ordinary idle notice. Reinstall the hooks on a machine to pick this up.
- Closing a tab during a file transfer no longer skips the "transfer still running" question when you quit. A failed update no longer reopens old tabs on a later launch. Closing a new SSH shell tab stops its connection checks. The installer waits up to a minute for the app to quit when it is asking about unsaved files.

### Changed

- **An unsent message is kept when you close a tab.** ⌘W only detaches from the tmux session, so the text in Message for Claude now comes back when you open that session again. It is dropped when the session ends or AIminal quits.

## 0.14.41-beta

### Fixed

- **Saving a Happy session as a preset filled in only `happy`.** The start command is now `happy claude`. Updating a preset keeps a command you already set with options, such as `happy claude --resume`, and a preset saved earlier as just `happy` is corrected to `happy claude`.

## 0.14.40-beta

### Changed

- **The keyboard stays in the message box after you send to Claude.** In a Claude session, ⌘↩ now leaves the cursor in Message for Claude so you can write the next message right away. Paste Only still moves to the terminal, and sessions without Claude follow the "Keep typing in the message box after sending" setting as before.

## 0.14.39-beta

### Changed

- **Presets share one icon.** Every preset now shows the same bookmark icon; an autostart preset adds a small orange lightning badge instead of swapping the whole icon, so the list no longer mixes two kinds of icons.

## 0.14.38-beta

### Changed

- **The keyboard starts in the message box.** Opening or switching to a Claude session whose Message for Claude box is open now puts the cursor in the box, so you can start writing right away. Click the terminal or press esc to type there. Sessions without Claude still start in the terminal.

### Fixed

- **Two sidebar buttons after hiding the sidebar.** On macOS 26 and later, the toolbar showed the Show Sidebar button twice side by side.

## 0.14.37-beta

### Fixed

- **A session without Claude could show a "Done" badge.** After Claude was killed (a restarted container, a crash), a later shell or script that got the same process number was taken for Claude. AIminal now checks that it is still the same process.

## 0.14.36-beta

### Fixed

- **"Claude finished" arrived while Claude was still working.** When Claude runs agents in the background and writes an interim report, the session now stays "working" until the agents are done, and the notification comes once, at the end.
- **A usage limit could go unnoticed** when the message had blank lines above it or its reset time on the next line.
- **Two Claude panes in one tmux window:** "needs your OK" in the second pane was hidden while the first one was working.
- **Renaming a file by letter case only** (`readme.md` to `README.md`) said the name already exists.
- **Copy Attach Command** for a container on an SSH machine copied a command that ran on this Mac. It now includes the `ssh` part.
- **Settings and the This Mac screen could freeze for seconds** on a Mac without tmux.
- **Sending text with ⌘↩:** if the text was pasted but Enter could not be sent, AIminal now says so. A new session whose start command could not be typed is logged.
- **An unreadable settings file is no longer replaced** by a fresh one at launch.

### Security

- **A program in a terminal can no longer read your clipboard.** Copying from tmux to the Mac clipboard works as before.
- **File names with control characters are not typed into the terminal** by Insert Path and cd Here, and names containing a line break are left out of the file tree. Such names could run a command or point a row at a different path.
- **File tree on SSH machines:** a file with a specially crafted name could mix up the answers for the next folders.
- **Saving a remote file** no longer leaves a temporary copy that other users of that server could read.
- **Links in a Markdown preview** open web and mail addresses only, like the HTML preview.

## 0.14.35-beta

### Changed

- **Claude notifications now say which session, and nothing else.** The session name is the title (with the machine for a remote one), and the text says what happened: finished, needs your OK, or hit the usage limit. They no longer show the window title, which Claude sets when a conversation starts and was often about something long finished.

## 0.14.34-beta

### Fixed

- **"3 min. ago", the date and the greeting on Home stood still** while every session was quiet: a card could say "1 min. ago" for hours, and Home showed yesterday's date after midnight. They now refresh every minute.
- **"in 0 sec."** showed for a session that was active this very second, or on a server whose clock runs ahead. It now says "just now".

## 0.14.33-beta

A round of fixes from a full check of the app.

### Changed

- **The Home tile now says "done"** instead of "waiting", the same word as the session badge.

### Fixed

- **Settings → Reload** said "Settings reloaded." even when config.json couldn't be read. It now shows the error.
- **New Session**: pressing Create twice quickly on a remote machine could start it twice and, with "save as preset" on, save the preset twice.
- **Updates**: an update could start twice if it was triggered again while a dialog was open.
- **Alerts bell**: it showed "off" when the main switches were off but one machine or session had alerts turned on.
- **"Needs you" alert sent twice** after renaming a session that was waiting for permission, and a stray alert after removing a machine and adding it back under the same name.
- **Renaming a machine** left open editors for its files pointing at the old name, so saving failed.
- **Replacing presets from a file** and **adding Claude Code hooks** now stop if the backup copy can't be written, instead of going ahead without one.
- **Upload**: dropping files twice in a row onto a folder that hadn't been listed yet could skip the "Replace existing items?" question.
- **File tree**: sizes and an error line from one machine could show up after switching to another.
- **"in 3 min."** instead of "now" for a session on a server whose clock runs ahead.
- **Usage bar inside a container** no longer disappears for a while after one failed read.
- The Claude Code hooks dialog now mentions the small usage file it writes (`~/.claude/aiminal-usage`).
- Guide and README: the file tree's **View ▾** menu (Calculate Sizes, Show Hidden Files) and the update progress bar were described wrongly or missing.

## 0.14.32-beta

### Fixed

- **Usage-limit alerts for a session that wasn't at its limit**, and a session stuck on Working after it finished. Both happened when Claude's own reply (or a file on screen) contained the words AIminal looks for. It now reads them only where Claude Code itself prints them.

## 0.14.31-beta

- No changes in the app. This release exists to try the faster update download and its progress bar from 0.14.30.

## 0.14.30-beta

### Changed

- **Updates download several times faster** on connections where GitHub is slow, because the update now comes down over several connections at once.
- **A progress bar while an update downloads**, with the percentage, in the toolbar and in Settings.

## 0.14.29-beta

### Fixed

- **Side by side, a pane with the usage bar lost its large header** while the pane next to it kept it. The usage bar now shrinks to "5h 78%" first, so both panes keep the same header.

## 0.14.28-beta

### Changed

- **Text sizes are whole numbers.** The message box and the editor now start at 13pt instead of 12.5pt, and a size you had set to something like 18.5pt becomes 19pt.

## 0.14.27-beta

### Changed

- **Waiting is now Done.** A Claude that isn't working always reads **Done**: green until you've looked at it, gray after.

## 0.14.26-beta

### Fixed

- **Claude showed as waiting while it was still working**, and "Claude finished" alerts arrived in the middle of a task. Recent Claude Code versions changed what the screen shows while working; AIminal now reads the new working line, and it double-checks before it tells you Claude is done.

## 0.14.25-beta

### Added

- **A crossed-out bell** on every machine, container or session whose alerts are off, in the sidebar and on Home. Alerts stay on by default.

## 0.14.24-beta

### Added

- **Alerts per machine, container or session.** Right-click one and open **Alerts** to choose With Sound, Without Sound or Off, or follow the level above. The closest choice wins, so you can silence one server or keep a single session alerting while the rest are off.

## 0.14.23-beta

### Added

- **Refresh button in the file tree**, next to the folder name. It spins while the folder is being read.

## 0.14.22-beta

### Fixed

- **File tree right-click menus are smooth now.** They're standard macOS menus built once when you right-click, so nothing in the background (sessions, Claude status, sizes, transfers) touches an open menu.

## 0.14.21-beta

### Fixed

- **Right-click menus in the file tree no longer lag.** The open menu was being rebuilt every time session or Claude status changed in the background; now it stays put while you move through it.

## 0.14.20-beta

### Fixed

- **"Download To…" and "Upload Files…" pickers could keep spinning.** The folder picker now opens after the menu closes, so its file list loads. The same goes for choosing the presets folder and loading presets.

## 0.14.19-beta

### Fixed

- **Downloading a big remote folder no longer sits at 0 bytes first.** The transfer starts right away while the folder size is measured alongside, instead of measuring everything first. Links inside the folder aren't followed when measuring, so the size is right and quick.
- **Clearer transfer status.** A download that hasn't received anything yet says "Waiting for the server…", and a zip download says "Making the zip…" after the files arrive.

## 0.14.18-beta

### Changed

- **Tidier file tree buttons.** One row: Up, Terminal, a New menu (file, folder, upload) and a View menu (sizes, hidden files, refresh, text size), all in the same button style.

## 0.14.17-beta

### Changed

- **File tree buttons are words now.** Up, Terminal Folder, Refresh, Upload, New File, New Folder, Sizes and Show Hidden replace the icons above the tree, and wrap onto a second line when the tree is narrow.

## 0.14.16-beta

### Added

- **Usage bar for Claude Code inside `docker exec`.** Claude started with `docker exec` from a tmux pane (no tmux in the container) now shows its usage too, once the hooks are installed in that container. Hooks installed by 0.14.11–0.14.15 show "usage bar needs an update"; click **Install…** again.
- **Folder total in the file tree.** **Sizes** now also measures the whole current folder and shows the total next to its name.

### Changed

- **Stronger hover everywhere.** Buttons, links, sidebar rows, tabs and container rows highlight more clearly under the pointer.
- **"Add Claude hooks…" on container rows is a real button now**, so it's easier to spot.

## 0.14.15-beta

### Added

- **File and folder sizes in the file tree.** Hover a row and click **Size**, or click **Sizes** above the tree to measure everything shown. Nothing is measured until you ask; the size appears at the right of the row.
- **Download a folder as a zip.** Right-click a folder on a server or in a container → **Download as Zip** saves one `.zip` to Downloads.
- **Hover highlight** on file tree rows.

## 0.14.14-beta

### Fixed

- **Dialog buttons now respond to the mouse.** Dialogs opened from a button (for example **Install…** for Claude Code hooks) ignored clicks on their own buttons; only ↩ and esc worked.
- **Black terminal panes after an update.** When AIminal reopened itself after updating, a quiet terminal pane could stay black until you switched tabs. Panes now redraw when the window becomes visible.

## 0.14.13-beta

### Fixed

- **Dialog buttons still not responding to the mouse.** Dialogs now sit on the same window layer as system alerts, so another window can't take the click. If a click still goes elsewhere, AIminal writes which window got it to the log.

## 0.14.12-beta

### Fixed

- **Dialog buttons that didn't respond to the mouse.** In some dialogs (for example "Add Claude Code hooks") clicking the buttons did nothing and only esc worked. Dialogs no longer treat a click on their background as a window drag.
- **Claude shown as "waiting" while a subagent is running.** The pane header now counts the subagent line Claude Code shows under the prompt as "working".

## 0.14.11-beta

### Added

- **Claude usage bar in each pane header.** Next to the Claude badge, a bar with the percentage shows how much of your **5-hour** and **weekly** limit is used (green, orange from 70%, red from 90%; hover for the reset times). It follows the account that pane's Claude is signed in with, and works on remote machines and in containers. It needs the Claude Code hooks: **Install…** (or **Add Claude hooks…**) now also adds a status line that shows nothing in Claude, and an existing hooks install offers to add it. If you already use your own status line, AIminal leaves it alone and skips the bar. Narrow panes shrink it to "5h 78%", then hide it, and it never costs you the header buttons

## 0.14.10-beta

### Added

- **Text size is always visible.** The terminal, message box, editor and file tree headers show their current size (for example **13pt**). Click it for Bigger, Smaller or Default Size, the same as ⌘= / ⌘- / ⌘0

## 0.14.9-beta

### Changed

- **⌘= / ⌘- now zoom every tab.** Zooming a terminal sizes every terminal, and the same goes for message boxes and editors. New tabs open at that size, and it's kept after a restart. The terminal size is the same setting as **Terminal font size** in Settings
- **Clearer Claude status on tabs and in the sidebar.** Each state has its own color, icon and word: **Working** (orange), **Done** (green, finished and not viewed yet), **Waiting** (gray) and **Needs you** (red). Tabs show the word too. The separate bell for finished sessions is now the green **Done** badge

## 0.14.8-beta

### Fixed

- **Long dialogs keep their buttons on screen.** Uploading many files over existing ones listed every name, and the dialog grew taller than the screen with Replace and Cancel out of reach. Long text now scrolls inside the dialog
- Dropping files on a folder you haven't opened in the file tree no longer freezes the window while "Replace existing items?" is open

## 0.14.7-beta

### Fixed

- **Updating no longer freezes the app.** In 0.14.5 and 0.14.6, clicking Updates could open the "Update AIminal?" dialog at zero size. You couldn't see it, but it still blocked the whole window. If you're on one of those versions, update once with the install command in the README
- Dialogs with three buttons no longer cut off the button text

## 0.14.6-beta

### Fixed

- **Changing the interface size no longer disturbs what you're writing.** ⌃⌘= / ⌃⌘- used to rebuild the window, so the message box and file editor lost the cursor, scroll position, keyboard focus, and any Korean syllable still being composed. All of them now stay put
- Settings switches keep their place in the row after a size change

## 0.14.5-beta

### Fixed

- **The app no longer stalls behind the update dialog.** After you clicked Updates, terminals and the rest of the window stopped refreshing for as long as "Update AIminal to …?" was open. The same stall is gone from the "Save changes?" dialog, the save-conflict warning, and the file tree's error and upload-check dialogs

## 0.14.4-beta

### Fixed

- **Force-quitting AIminal no longer ends your tmux sessions.** When AIminal started the tmux server on this Mac (a preset at launch, or the first new session), macOS treated the server as part of the app, and Force Quit took every session down with it. AIminal now starts the server through launchd, so it runs on its own. A server that an older version already started stays tied to the app until that server is restarted. One visible change: when a program in a session first opens a protected folder such as Documents or Downloads, macOS may ask once under the name "tmux"
- **Quit from the Dock while a dialog is open** brings that dialog to the front. Before, the request was dropped without any sign, and the app looked stuck
- AIminal's dialogs stay on screen when you switch to another app, follow you to the current Space, and come forward when you click the Dock icon

## 0.14.3-beta

### Fixed

- **Opening a session in an external terminal** now quotes every argument safely. A `;` or quote followed by an accent mark could slip through unquoted
- **HTML preview stays offline.** It blocked only http and https before, and would load the page anyway if the block couldn't be set up. Now anything that isn't a local file is blocked, and the preview doesn't open if blocking fails
- **"Needs you" shows everywhere.** A Claude waiting for your permission was shown as just "waiting" on the sidebar's Home badge, machine and container rows and Home's Claude tile. They now agree with the session row, and Home counts "need you" separately
- Reading a remote machine's output no longer mistakes text on a screen for AIminal's own markers
- First run with nothing set up: the menu bar list no longer repeats "No running sessions" and says what to do next, **Run autostart** appears only when you have autostart presets, and Home hides Expand/Collapse All until there is something to expand
- Korean: a few messages no longer attach a particle (를/가) that could be wrong after a name

## 0.14.2-beta

### Changed

- **Follows Reduce Motion.** With System Settings → Accessibility → Display → Reduce motion on, AIminal's transitions (card hover, banners, the shortcut overlay, collapsing the sidebar, scrolling to a tab) happen instantly

### Fixed

- If settings can't be saved (for example the disk is full), it now shows up in Logs with the toolbar's error count instead of being lost silently. The same goes for keeping the original copy of your SSH config and for the outside-changes check before saving a file

## 0.14.1-beta

### Fixed

- **Shell quoting with accented names.** A single quote directly followed by a combining accent mark (for example in a session, folder or file name) was not escaped, so the rest of the name could run as a shell command. Every escape in AIminal now matches characters exactly

### Changed

- Internal cleanup to current SwiftUI APIs (no visible change): durations and load figures use the system formatters, and a few older view modifiers were replaced

## 0.14.0-beta

### Added

- **Interface size.** ⌃⌘= / ⌃⌘- (and ⌃⌘0) make the whole app bigger or smaller, from 85% to 150%: text, icons and controls together. Also in Settings → General. ⌘= / ⌘- still zoom just the panel you clicked
- **Session and Machine menus** in the menu bar, with the same items as the right-click menus for whatever is selected in the sidebar, so everything works from the keyboard. View has Expand All, Collapse All and Start Autostart Presets

### Changed

- **A consistent look across the app.** Confirmation dialogs (rename, delete, end session, unsaved changes, quit) are drawn in AIminal's own style, and Settings is laid out as cards with app-styled choices. Every button reacts when you point at it
- **A fixed green accent**, the green of the icon's prompt. It no longer turns red or purple when your system accent color is set that way
- **Easier to read in light mode.** Secondary text, status colors and badges were darkened to meet a 4.5:1 contrast ratio
- **Nothing hides until you hover.** The Open buttons on Home and window cards, the open buttons in the menu bar list and the × on tabs are always in place
- **The Claude badge stays still.** Working shows ✦✦ on a stronger badge and waiting a single ✦, instead of a blinking star
- **The icon uses three colors.** The pink inside the ears is gone

## 0.13.21-beta

### Changed

- **The cmux socket password now lives in your macOS Keychain.** It used to be saved as plain text in `~/.config/aiminal/config.json`; on the first launch it is moved to the Keychain and removed from the file. After an update macOS may ask once whether AIminal can use it (when you open a session in cmux or open that settings field); choose Always Allow

### Fixed

- The app now builds without compiler warnings (including three in the bundled terminal library)

## 0.13.20-beta

### Fixed

- **Korean (and other input-method) typing in the terminal.** While a syllable was being composed, the text you had already typed on that line could disappear, so it looked like only one character was there; from the second message on in Claude Code it happened most of the time. With GPU drawing on, the box that shows the character being composed stayed at an old cursor position and covered the line. It now follows the cursor, and the input method's candidate window opens in the right place too. What was sent was always correct

## 0.13.19-beta

### Added

- **Claude Code hooks (optional).** One click on a machine page (or a container row) adds a few hooks to that machine's `~/.claude/settings.json`, after asking. Claude Code then tells AIminal itself when it starts, finishes, or waits for your permission to run a tool, instead of AIminal reading the screen. A session waiting for you shows **Claude · Needs you** and you get a notification. The hooks only mark the tmux pane (nothing is sent anywhere), the original file is backed up, and Remove takes out only AIminal's hooks

## 0.13.18-beta

### Changed

- **A new app icon.** The terminal grew ears: a screen with two round ears, its eyes a green `❯` prompt and `_` cursor (AI + terminal, and an animal). It replaces the old split-pane icon in the Dock, Finder, the menu bar popover and the welcome screen

## 0.13.17-beta

### Changed

- **Toolbar buttons stay at the right edge** while the name, clock and stats stay at the left (in 0.13.16 the buttons followed right after the stats on wide windows). The stats chips are a touch smaller, the update button reads **Updates**, and **New** is no longer cut to "N…"

## 0.13.16-beta

### Changed

- **A tidier toolbar.** The AIminal name sits at the left of the toolbar (it used to show the selected session's name, so a session called `aiminal` looked like a misspelled app name), with the clock and CPU / MEM / DISK right next to it in a slightly larger size. The Refresh button is gone from the toolbar (lists update on their own every few seconds; ⌘R and the View menu still refresh), so New no longer falls into the overflow menu on smaller windows

## 0.13.15-beta

### Fixed

- **The sidebar button now really stays at the sidebar's right edge.** In 0.13.14 it moved there once but stayed put when you widened the sidebar

## 0.13.14-beta

### Added

- **Rename, move, duplicate and delete in the file tree.** Right-click → Rename… (F2), Move To…, Duplicate, and Move to Trash on this Mac or Delete… on a server or container (⌘⌫, with a clear warning since remote machines have no Trash). Drag a row onto a folder to move it. Works on this Mac, SSH machines and containers; existing names are never overwritten, and an open editor follows its file to the new name

### Fixed

- **The sidebar button moves with the sidebar.** Widening the sidebar left its hide/show button behind next to the window buttons; it now sits at the sidebar's edge, and in the toolbar's leading spot while the sidebar is hidden

## 0.13.13-beta

### Added

- **Keyboard in the file tree.** Click a row, then ↑ ↓ to move, → to expand or step into a folder, ← to collapse or go to the parent, ↩ to open it like a double-click

## 0.13.12-beta

### Fixed

- **The keyboard follows the pane you pick.** Clicking a tab in another pane, or ⌥⌘← / ⌥⌘→, now moves typing to that pane's terminal or editor; before, only the outline moved and keys still went to the previous terminal
- **⌘↩ no longer sends a message box from a file editor** or the search field. It sends only while you're typing in the box or its terminal
- **Renaming a session inside tmux** (prefix + `$`) keeps its tab, Claude badge, file tree and notifications instead of leaving a dead tab behind
- **Quitting during a download or upload asks first**, since an unfinished upload can leave a partial file on the server
- The menu bar search no longer leaves its filter on the main window's sidebar and Home
- Very narrow panes keep **End…** and **⋯** reachable (the file tree and message box move into ⋯), and Home fits a narrow window (buttons shrink to icons, the summary tiles wrap)

## 0.13.11-beta

A full review of the code and documents. No new features; fixes only.

### Fixed

- **Saving a file over a dropped connection could leave it cut short.** The editor now replaces the file only when every byte arrived
- **Adding a machine with a space in a field could break `~/.ssh/config`** for every host. An IdentityFile with spaces is quoted, and other fields refuse spaces
- **A Mac that has been up for about 250 days could crash AIminal** when it read the CPU counters
- **A pane whose screen showed AIminal's own marker text** (for example, when viewing its logs) could make a machine's sessions disappear from the sidebar
- **Disconnect and Cancel are final.** A reconnect attempt that finished after you pressed Disconnect no longer brings the machine back, and pressing Connect twice no longer opens two logins
- **Disconnecting a machine clears its 🔔 marks** and the Dock count. Coming back to AIminal clears the mark for every session you can see, not only the selected one
- **Renaming a machine** now carries its container tabs and terminal tabs along
- **Sending the message box to a terminal that has ended** keeps your draft and tells you, instead of dropping the text
- **Clicking an editor or a message box makes its pane the focused one**, so ⌘W, ⌘S and ⇧⌘M act where you clicked
- **Updates**: unsaved editors are checked again after the download, an update you cancelled at the last step is dropped instead of installing itself hours later, and the app reopens if replacing it fails
- **Uploading into a folder that couldn't be listed** asks first instead of replacing files silently
- **Docker on this Mac hanging** no longer makes container sessions flicker or lose their Claude state
- The ⌘ shortcut overlay no longer stays up after ⌘-Tab; the working ✦ keeps pulsing after scrolling; the Alerts button notices when you allow notifications in System Settings; the Files button matches the tree in Overview; the welcome sheet closes with esc; a full disk no longer crashes the app when it writes its log
- `install.sh` finishes even when it runs inside one of AIminal's own terminal tabs

### Added

- **Find in the editor**: ⌘F and ⌘G (Edit → Find)
- **Equal Sizes** in ⌘K

### Changed

- Guide and README corrections: Happy remote mode, where the cmux password goes, what AIminal reads on each machine, and uninstall steps that name only AIminal's own files

## 0.13.10-beta

### Added

- **Alerts button in the toolbar.** Turn the "Claude finished" notification, its sound and the count on the Dock icon on or off without opening Settings. The bell is crossed out when they're all off, and the menu warns you if macOS is blocking AIminal's notifications. The Dock count can now be turned off on its own (also in Settings → General → Notifications)
- **Every tab shows its machine**, including 💻 This Mac: 🖥 SSH machine, 📦 container · machine. Two sessions with the same name on different machines no longer look alike

## 0.13.9-beta

### Changed

- **Terminals draw with the GPU.** Each terminal now renders with Metal instead of re-typesetting changed lines on the CPU. In a stress test with six panes of Claude-style output updating ten times a second, AIminal's CPU fell from about 19 % to 13 % and the main thread went from about 27 % busy to 3 %, so the window stays smooth however many agents are working. Tabs you aren't looking at cost nothing: 6 and 24 streaming sessions use the same CPU. Turn it off in Settings → Advanced → **Draw terminals with the GPU (Metal)** if a terminal ever draws incorrectly
- **The Claude badge looks like before**: the light orange capsule with ✦, and the ✦ pulses while Claude works. The pulse is now a Core Animation layer that the window server runs, so it no longer costs CPU (it was about 15 % in 0.13.7)
- **The sidebar can be much wider**: drag it up to 640 points (it stopped at 340)

## 0.13.8-beta

A quality pass aimed at a first-time buyer: lighter on the CPU, clearer when something goes wrong, steadier on flaky networks.

### Added

- **Welcome screen on first launch.** It checks what you already have (tmux, tmux sessions, SSH machines from `~/.ssh/config`, notification permission) and gives one button for each next step. Open it again from Help → **Welcome to AIminal…**
- **Machines reconnect by themselves.** When Wi-Fi drops or the Mac wakes from sleep, a machine that was connected tries again every 30 seconds with your ssh key, and right after wake. It never opens a password prompt by itself, and **Disconnect** stops it
- **"Lost connection" is no longer "Session ended".** If a remote session disappears because its machine dropped, the pane says so and offers **Reconnect**. A session that really ended offers **Start Again** (when it has a preset) and **Close Tab**
- **SSH errors come with a hint**: address not found (VPN/Tailscale off?), no answer, connection refused, host key changed, key not accepted. Home cards show the reason and a **Try Again** button, plus **Cancel** while connecting
- **File → Save (⌘S) saves the editor you're working in**, and **Save All** (⌥⌘S) saves every changed file. **⌥⌘→ / ⌥⌘←** move between panes; **Equal Sizes** and **Merge All Panes** are in the View menu and ⌘K
- **Help → Report a Problem…** opens a GitHub issue with your AIminal, macOS and tmux versions filled in. Nothing is sent until you submit it
- Failed uploads and downloads show the reason in the row. The file tree error line has **Try Again**. Search with no matches says so. Home shows an **Add Machine (SSH)…** card when you have none

### Changed

- **Much lighter while Claude works.** The pulsing "working" badge redrew the whole window every frame (about 15 % CPU on its own). It is now a solid badge with "…": filled while Claude works, light while it waits
- Ending a session is called **End Session** everywhere (it was "Kill" in some alerts), and the session header menu is **End…** so it isn't confused with a tab's **Close**. Buttons that stop things are marked destructive
- Menus use Title Case. ⌘W is **Close Tab (Detach)**. The sidebar header is **Machines**
- Settings: app, terminal and notification options are in separate groups, the **Terminals** tab is **External Terminals**, a warning appears when macOS blocks AIminal's notifications, and the Advanced tab shows how to install tmux when it's missing
- New sessions on a machine without tmux turn the tmux option off and say why
- Notification permission is asked from the welcome screen (or when you turn notifications on) instead of at first launch
- Icon-only buttons, status dots and the Claude badge have VoiceOver labels

### Fixed

- Renaming a session or an SSH machine no longer moves its tab into another pane
- Choosing **Cancel** in "Save changes?" after closing the last terminal tab kept your edits instead of discarding them
- A detached or ended tab can be closed with ✕, and ⌘W on it no longer closes the whole window
- Clicking a terminal in another pane moves pane focus there, so ⌘W closes what you're typing in
- A screen showing AIminal's internal marker text could freeze a machine's list
- A hung Docker or tmux could freeze this Mac's session list until restart; timeouts now stop the whole command
- The ssh connection step gives up after 40 seconds instead of waiting forever (for example on a pending Tailscale approval)
- The file tree no longer drops all expanded folders on slow links when several folders reload at once
- The remote watch loop removes its temp file on Ubuntu/Debian servers when the connection drops
- Smart Exit no longer ends a session because its machine dropped while it waited for Claude to quit
- A collapsed message box stays collapsed when you reconnect a tab
- A background update check could bring back the **Update** button during a download
- Dragging a pane divider in a very narrow window could produce a negative width
- New File no longer empties a file created at the same moment, and says "Couldn't reach" instead of "no permission" when the machine is offline
- A running transfer can no longer drop off the list (and become uncancellable) when a fifth one starts

## 0.13.7-beta

### Changed

- **Message for Claude is open by default.** New tabs start with the message box unfolded. Fold it with ✕ or ⇧⌘M and that tab stays folded; turn the default off in Settings → General → **Open the message box in new tabs**
- **"AIminal" reads as AIminal.** In the system font a capital I looks exactly like a lowercase l, so the name read as "Alminal". The sidebar headers, the menu bar popover title, Home and the status chips now use the font's legible variant, where the capital I has crossbars

## 0.13.6-beta

### Added

- **Transfer timing and speed.** While a file or folder uploads or downloads, the progress row shows the current speed, when it started, how long it has been running, the time left and the ETA. Finished transfers keep their start → end time, how long they took and the average speed

### Changed

- **Panes keep the full session header when there's room.** Splitting no longer forces the one-line header: the avatar, folder, Claude model and account stay as long as the pane is wide enough, and only narrow panes step down (icons, then one line). The Terminal / Overview switch shows only on the active pane, the one it applies to

### Fixed

- In a very narrow pane the one-line header no longer spills over the pane next to it; the session name shrinks first

## 0.13.5-beta

### Fixed

- **⌘1…⌘9 follow the order you see.** After merging panes or moving tabs between them, ⌘ numbers (and ⇧⌘] / ⇧⌘[, the numbers shown while holding ⌘, and the **Open in AIminal** list) used the order tabs were opened in. They now count tabs as they appear on screen, pane by pane from the left

## 0.13.4-beta

### Changed

- **Dragging a tab shows where it can go.** While you drag a tab, the other panes' tab bars light up with *Drop to move to this pane*, and a line marks the spot when you hover another tab. Before, only the "new pane" area at the edge was highlighted, even though dropping on another pane's tabs already worked
- **Claude's account in split view.** With several panes, the one-line session header now shows which account Claude is signed in with, next to the model

## 0.13.3-beta

### Added

- **Disk usage.** The toolbar shows this Mac's **DISK** next to CPU and MEM (the volume with your home folder; hover for free space), and each server's page shows the disk where `$HOME` lives
- **New files and folders from the file tree.** **File** and **Folder** buttons under the tree header (and in the right-click menu) create one in the selected folder, on your Mac, a server or a container. A new text file opens straight in the editor; an existing name is never overwritten
- **Hidden** button in the file tree to show files and folders whose names start with `.` (the same as ⇧⌘.)

### Changed

- The toolbar buttons at the top right have room between them instead of sitting in one tight group

## 0.13.2-beta

### Changed

- **Update from the top right, start to finish.** **Check for Updates** in the toolbar now goes straight to the "Update and restart?" dialog when a new version is out (with a **Release Notes** button), instead of only saying so and leaving the actual update to a banner at the bottom of the sidebar. The banner is gone
- **Buttons say what they do.** The toolbar (**Check for Updates**, **Logs**, **Refresh**, **New**), the session header (**Files**, **Message**, **Split**), the sidebar (**Expand All** / **Collapse All**, **Save Running…**, **Folder**), Home (**Expand All**, **Collapse All**), the snippet bar (**Edit**), a preset's **Delete**, and the menu bar popover (**Open**, **Settings**) now show words, not just icons. When the window is too narrow, the session header falls back to icons and then to one line
- **Message box: Send ⌘↩ and Paste Only.** The main button is now **Send ⌘↩** (paste and press Enter), so its name matches the shortcut; the other one is **Paste Only** (no Enter)

### Fixed

- In a narrow window the session header no longer wraps the folder and "1 window" into a column of single letters

## 0.13.1-beta

### Fixed

- **⌘↩ in the Message for Claude box works every time.** After the first send, **Send + Enter** stayed greyed out while you typed the next message, so ⌘↩ did nothing until you closed and reopened the box

## 0.13.0-beta

### Changed

- **Panes now each have their own tab bar.** Splitting used to happen inside one tab's content area, and the layout changed whenever you switched tabs. Now the terminal area is divided into panes, like editor groups in VS Code: every pane has its tabs at the top and shows one of them
  - **Drag a tab** to another pane's tab bar to move it, or to the edge to give it a new pane; right-click a tab for **Move to a New Pane** / **Move to Pane N**
  - ⌘D / ⇧⌘D open a new terminal in a pane beside / below; closing a pane's last tab removes the pane
  - **Files are tabs too**: a file opened from the file tree becomes a tab in the pane next to the terminal, with an unsaved-changes dot, and stays open when you close the terminal tab it came from
  - The pane you click becomes the active one (outlined tab); the sidebar, the file tree, ⌘W, ⇧⌘M and ⌘↩ follow it
  - With several panes the session header shrinks to one line; **Merge All Panes** in the split menu brings everything back into one
- One file tree for the window, following the active pane's terminal
- **Much lighter on shared servers**: an idle machine now costs about 0.5 KB every 3 seconds instead of tens of KB. AIminal sends only the processes under your tmux panes (not the whole server's process list), skips the session list when nothing changed, checks `docker ps`, `nvidia-smi` and Claude's session files every 15 seconds, and only looks inside containers that run tmux (all containers once a minute)
- Large files in the editor no longer slow down typing (syntax colors catch up a moment later)

### Fixed

- A message box draft is no longer redrawn with the whole window on every keystroke
- Downloading a folder that changes while it's being sent (a running training job's logs) no longer fails at the end
- Notifications for a session you're looking at are skipped only when the main window is in front and that session is visible in any pane
- Renaming a machine or session keeps its place in the order you dragged
- Problems in a sheet ("Enter a session name", "already exists") now show inside the sheet instead of behind it
- English: "1 session running", "1 error", "+1 window"
- VoiceOver reads session cards, rows and tabs as buttons

## 0.12.29-beta

A second full audit — data safety, performance, and the rough edges a first-time user hits.

### Fixed — things that could lose work

- **Message for Claude lost long messages**: anything over about 16 KB (roughly 5,000 Korean characters, or a pasted log) failed with "command too long" and the draft was already gone. Text of any length now goes through, and if a send ever fails the draft comes back
- **A message starting with `-` followed by non-English text** (a Markdown bullet in Korean, for example) arrived empty on this Mac. The same bug made **uploading a file named like `-메모.txt`** send the whole parent folder instead; both are fixed
- **A file that failed to open could be overwritten**: a too-large or non-text file showed an empty editor, and saving it replaced the real file. It now shows **Try Again** and can't be saved
- **Uploading into a folder you hadn't expanded** replaced same-named files without asking
- **Opening a seventh pane** silently dropped the first one even when it was an unsaved editor; unsaved editors are never pushed out now
- **Editing a machine removed the quotes** around values such as `IdentityFile "~/My Keys/id"`, after which ssh rejected the whole config. Untouched lines are left exactly as they were
- **A `~/.ssh/config` that isn't UTF-8** was treated as empty, so adding a machine replaced the file. AIminal now refuses to rewrite it, and keeps the very first original as `config.aiminal-original`
- **Saving a remote file** no longer leaves it empty if the connection drops mid-save
- **End tmux session…** now always asks first (it used to end the session without a prompt when Claude was idle); **deleting a preset** asks too, and **Replace** when loading presets keeps a copy of the old ones
- **Closing or quitting with something running in a terminal without tmux** asks first, like Terminal does
- **Cancelling an update at the "save changes?" prompt** left the button stuck on "Downloading…" and swapped the app hours later when you quit. Unsaved files are asked about before the download, and a failed swap is reported instead of saying "Updated"

### Faster and lighter

- **Much less background CPU**: the 3-second check on this Mac used to start dozens of small processes each time; Claude's model and status are now read directly, and previews reuse what the check already captured
- **Slows down when you aren't looking**: with the window closed or covered, this Mac is checked every 9 seconds instead of 3
- The window no longer redraws itself every 2–3 seconds for unchanged data (the CPU/MEM figures update on their own), and the editor stops recompiling its syntax rules on every keystroke
- A stuck `docker` or `tmux` can no longer pile up background checks, and machines you aren't connected to cost nothing

### Improved

- **tmux installed after AIminal** is picked up within seconds (no restart), with the install command shown on Home; the menu bar popover still lists your SSH sessions when this Mac has no tmux
- **Hidden files**: ⇧⌘. (as in Finder) and a right-click item, in addition to the eye button
- **Previews are read-only and offline**: the HTML preview doesn't run scripts, neither preview loads remote images, and links open in your browser
- Messages such as "Copied" look like information, not errors, and fade after 5 seconds
- SSH connections notice a dead network within 45 seconds instead of staying "connected" with a frozen screen, and a leftover socket from a crash no longer causes repeated logins
- Uploads into a root container are owned by that user (not uid 501); container shells fall back to `sh` when the image has no `bash`; files opened from a server are quarantined like any download
- A session that ends by itself cleans up its panes, and an unsaved editor beside it moves to the next tab; a detached pane has a **Reconnect** button
- ⌘W in a sheet or the Settings window no longer closes the tab behind it; ⌘K gives the keyboard back to the terminal; the tab bar scrolls to the selected tab and long tab titles are shortened
- A fresh login no longer hides the window when you open AIminal yourself right after a restart
- `config.json` is readable only by you; the log no longer contains any text from the message box
- `install.sh` updates AIminal where it already is (no second copy), asks the running app to quit normally, and can't leave you without an app if the download is cut off
- Guide: what AIminal reads and stores, spelled out; how to uninstall

## 0.12.28-beta

Full code and documentation audit before wider release. Nothing changes in how AIminal looks; these are the fixes.

### Fixed

- **Servers whose login shell is csh or tcsh**: every remote query and transfer failed (`Unmatched '''`) because csh can't take a multi-line command in quotes. Remote scripts are now passed in a form that works the same in sh, bash, zsh, fish, csh and tcsh
- **Renaming a session or machine could crash the app** when a tab with that name had been open before (duplicate keys while moving per-tab state). It also lost the stacked/side-by-side choice, per-pane zoom and the file tree's expanded folders; all are carried over now
- **A broken `config.json` no longer wipes your presets**: a copy is kept as `config.json.broken`, and **Reload config** keeps your current settings instead of replacing them with empty defaults
- **`~/.ssh/config.aiminal-backup` was useless when `~/.ssh/config` is a symlink** (the backup was the link itself); it now holds the previous contents
- **Preset startup commands ending in `;`** (and session names ending in `;`) were silently ignored by tmux; they are escaped now
- **Message box**: the Clear button didn't clear while the last Korean syllable was still being composed; the Preview toggle leaked between tabs; after switching to a tab with panes beside it, keystrokes went to the side pane instead of the main terminal
- **Machines with a Korean (non-ASCII) alias** in `~/.ssh/config` connected but never listed sessions or files (the alias reached ssh in a decomposed form); all ssh paths now go through the same safe route
- File tree showed a stale folder after being hidden and shown again or after returning to a tab; the file-tree and message-box buttons turned the feature *off* when clicked from the Overview page
- Uploading a file whose name starts with `-` or `@` failed; downloading a symlink produced a dangling link instead of the file it points to
- Claude's 🔔 badge stayed on for a container session that had been killed, and for machines you renamed or deleted
- A host alias with trailing spaces was saved with the spaces, leaving presets pointing at a machine that didn't exist
- Container sessions in **Autostart** and tab restore after an update didn't check the machine's SSH connection
- Reconnecting a shell tab lost the editor panes and draft beside it
- Home hid a connected machine that has no tmux; ⌘K could show the wrong row for sessions whose names collide (`ssh:a` + `bc` vs `ssh:ab` + `c`); a pane screen that itself contains `@@INITIA-…` no longer corrupts parsing
- **Save sessions as presets** → *All sessions* ignored sessions filtered out by the sidebar search

### Changed

- `install.sh` now refuses to install when the release has no checksum file, waits for a running AIminal to quit before replacing it, and no longer depends on `head` closing a pipe
- LICENSE lists MarkdownUI, NetworkImage and cmark-gfm; the full license texts ship inside the app bundle
- Guide: table of contents, session-header description, keyboard table (⇧⌘M, ⌘↩), settings list and the SSH "one login" note brought up to date; "nothing to install on the server" now says "beyond tmux"

## 0.12.27-beta

### Fixed

- **Message for Claude**: after typing in one tab's message box and switching back to another tab, your typing went into the other tab's draft (closing and reopening the box made it right). Each tab now has its own box, and an editor always writes to the tab it's showing

## 0.12.26-beta

### Changed

- A session's right-click menu always offers presets: **Save as preset…**, or **Update preset from this session…** when a preset with that name already exists (before, the item was hidden)
- Updating a preset from a session keeps its startup command when it runs the same program (`claude --model opus` stays instead of becoming `claude`)

## 0.12.25-beta

### Changed

- Right-click a session → **Save as preset…** now fills in the same things as **Save sessions as presets**: the container and its folder when the session `docker exec`s into one, and `claude`/`happy` when Claude Code runs there

## 0.12.24-beta

### Added

- **Save sessions as presets**: the new button next to **Presets** in the sidebar (also in ⌘K) turns the tmux sessions you have running into presets in one go. It handles every kind of session: on this Mac, on an SSH machine, tmux inside a container, and a machine's tmux that `docker exec`s into a container (the container and its `-w` folder are kept). Folders and the `claude`/`happy` command are filled in and editable; sessions that are already presets can be updated in place, and **Include in Autostart** brings the whole setup back with one click

### Fixed

- AIminal crashed at launch when the language was set to Korean (since 0.12.17): three translations were listed twice. A release check now blocks this

## 0.12.23-beta

### Changed

- **Sidebar**: sessions that are already open in a tab are dimmed under their machine, and the "Open in AIminal" group can be collapsed
- **Home**: the "New session" card is a slim row instead of a full-size card
- **Session header**: fewer buttons (opening in another terminal moved to the ⋯ menu), a pencil next to the name for renaming, and the ⌘ shortcut overlay now explains the header buttons
- **Settings → General**: "Keep typing in the message box after sending" keeps the keyboard in the box; by default it goes to the terminal

## 0.12.22-beta

### Changed

- UI/UX pass: **esc** in the message box returns the keyboard to the terminal; the box's hint now reads "⌘↩ sends it as one message · esc back to the terminal"; container names in the sidebar no longer get truncated before the "docker" caption does

## 0.12.21-beta

### Fixed

- **⌘= / ⌘- zoomed only the file tree** no matter where you clicked, and a click on the terminal might not have given it the keyboard back (both since 0.12.19): the click-location test used a view property that lies inside SwiftUI. Both now use plain window coordinates

## 0.12.20-beta

### Fixed

- **Closing the message box sometimes only changed the button's colour.** The ✎ button and ⇧⌘M could act on a box in a tab you had clicked earlier but weren't looking at. The header button now always toggles its own tab's box, and ⇧⌘M only follows the focus to a pane that is on screen

## 0.12.19-beta

### New

- **Zoom the panel you clicked.** ⌘= / ⌘- / ⌘0 now act on the last panel you clicked: a terminal (each side-by-side pane separately), the message box, an editor pane, or the file tree. With nothing clicked yet they act on the current terminal, as before. Settings → General still sets the default terminal size for new terminals

### Fixed

- A click inside the message box can no longer be mistaken for a click on the terminal behind it (terminal hit-testing now uses the visible area and skips text editors). Logged under `terminal` if it ever happens, to chase the remaining "dropped letters after switching tabs" report

## 0.12.18-beta

### Changed

- The toolbar strip shows only the Mac AIminal runs on (clock, date, CPU, memory). Remote load, memory and GPU readings stay on each machine's page

## 0.12.17-beta

### New

- **Clock and machine stats in the toolbar.** Time to the second, the date, this Mac's CPU and memory, and, while you look at a remote session or machine, that machine's load per core, memory and each GPU's utilization and temperature (`nvidia-smi`). Machine pages show the same with a bar per GPU. Remote numbers come with the existing tmux snapshot, so no extra logins. Settings → General turns the strip off

## 0.12.16-beta

### Changed

- The three container buttons on a machine page now say what they do: **New tmux inside** (tmux lives in the container), **Machine tmux → docker exec** (tmux on the machine, shell in the container), **Shell only** (docker exec, no tmux), each with a one-line caption and a fuller tooltip

## 0.12.15-beta

### New

- **Start tmux sessions inside a container.** The ⊕ next to a container in the sidebar (or right-click → New tmux session inside…), the "new session" card in the container's group on Home, and **tmux inside** on the machine page create the session inside the container (`docker exec <container> tmux new -s …`), so one container can hold several tmux sessions, each with its own Claude. Opening a shell inside the container is in the same right-click menu

## 0.12.14-beta

### Fixed

- A terminal that gets (re)attached to the window no longer takes the keyboard away from a message box or editor you are typing in. Suspected cause of dropped letters in a message box while another pane's Claude was working; this build also logs focus moves (⇧⌘L, categories `terminal` and `compose`) to confirm

## 0.12.13-beta

### Changed

- **Sessions stay under their machine in the sidebar when you open them.** Opening a session used to move it from the machine tree into "Open in AIminal"; now it appears in both places, so the machine tree always shows everything that is running there

## 0.12.12-beta

### Fixed

- Clicking the terminal after the message box really moves the keyboard focus now (0.12.11 tried, but looked up the clicked view in the wrong coordinate space)

## 0.12.11-beta

### Fixed

- **Clicking the terminal gives it the keyboard back.** After clicking into the message box (or an editor pane), a click on the terminal didn't move the focus there, so you had to use ⌘↩ or a tab switch to get back

## 0.12.10-beta

### Fixed

- **Korean typing in the message box dropped letters again** (0.12.7 to 0.12.9): while the input method was composing a syllable, a routine refresh could overwrite the box with its last saved text. The box is now left alone whenever a syllable is being composed. Reproduced and verified with a simulated input-method sequence

## 0.12.9-beta

### Fixed

- **Send + Enter now always empties the box.** The text is read straight from the box (including a syllable the Korean input method is still composing) and the box is cleared directly, instead of going through SwiftUI state, which the input method could override

## 0.12.8-beta

### Fixed

- **Split panes are first-class.** Every pane of a split view now has its own **Message for Claude** button and box, and ⇧⌘M / ⌘↩ go to the pane you last clicked or typed in, not always the left one
- **The box really clears after Send + Enter.** Sending now resets the input method's state too, so a syllable the Korean IME was still composing can't come back
- Removed the old "Termoor is now AIminal" notice from the README and guide

## 0.12.7-beta

### Fixed

- **Send + Enter left the text in the box** after typing Korean, and the last syllable could be missing from what was sent: the input method still held that syllable as "composing". The box now commits it before sending and clears properly

### Changed

- **"Message for Claude" is a button.** Every terminal has a slim bar with a **Message for Claude** button (or **Multi-line input** where Claude isn't running); click it or press ⇧⌘M to unfold the text box, ✕ to fold it. The bar shows the first line of an unsent draft. The box no longer takes space until you ask for it

## 0.12.6-beta

### Fixed

- The multi-line box showed icon-only buttons even in a wide pane; it now drops the hint text first and the labels only in a narrow pane

## 0.12.5-beta

### Changed

- **The multi-line input box is now always there** under every terminal (hide or show it with the ✎ button in the session header or ⇧⌘M; the choice is remembered). Drafts are still kept per tab

### Fixed

- **Korean (and other IME) typing in the multi-line box and the file editor no longer drops letters.** The editor re-coloured the text on every keystroke, which interrupted the input method while it was composing a syllable; it now waits until the syllable is committed

## 0.12.4-beta

### New

- **Resizable split panes.** Drag the divider between side-by-side (or stacked) panes to change their size; the split menu has **Equal Sizes**. Up to six panes now (the current terminal plus five), instead of four
- The multi-line input box shows icon-only buttons when its pane is narrow

## 0.12.3-beta

### New

- **Multi-line input box** (⇧⌘M, or the ✎ button under the terminal). Write long prompts with Markdown and code blocks below the terminal, preview them, and send them with **Send + Enter** (⌘↩) as one message, or **Send** to paste without Enter. The text is pasted as one block (tmux paste buffer, or the terminal's own paste), so Claude Code gets line breaks instead of an early submit. Drafts are kept per tab; drag the top edge to resize

## 0.12.2-beta

### New

- **Presets in iCloud Drive, one file per Mac.** The folder button next to **Presets** in the sidebar saves your presets to a folder you pick (iCloud Drive/AIminal by default) as `AIminal presets (<Mac name>).json`, and keeps it updated. On another Mac, **Load from Folder** lists each Mac's file; choose **Merge** or **Replace**. Nothing is loaded automatically, so each Mac's own presets stay as they are

## 0.12.1-beta

### New

- **Claude model badge.** Every Claude badge (home cards, session header, window cards; tooltip in the sidebar and tabs) now says which model that Claude is using, like **Claude · Fable 5.1**. AIminal reads it from Claude Code's own session files on each machine and container (`~/.claude/sessions` plus the last reply in the transcript), never the conversation or tokens
- **Happy remote mode** (phone screen) now shows working/waiting too, using Claude Code's own busy/idle state instead of the hidden screen

### Fixed

- **Korean (non-ASCII) session names and folders on remote machines.** macOS turned them into decomposed characters on the way to `ssh`, so tmux on a Linux server reported "session not found" for rename, /exit and new sessions. Every command now goes through the same byte-safe path the file browser already used
- An upload whose target folder doesn't exist (or isn't writable) now fails with the server's message right away instead of hanging in the transfer list
- A command that printed a lot to stderr could hang the refresh forever; stderr is now read concurrently
- **Unsaved edits are no longer lost silently.** Closing a tab, "Close All Panes", or quitting AIminal first asks to save each changed file; if a terminal ends on its own, its unsaved editor panes move to the next tab
- The updater refuses a release that has no checksum file instead of installing it unverified

## 0.12.0-beta

### Aiminal is now spelled AIminal

Same app, same name, capital **AI**: the app is a terminal for AI agents, and the name now says so at a glance. Nothing else changes.

- **Updating is automatic.** Aiminal 0.11 (and Termoor or Initia) update themselves like any other release; on its first launch the app renames itself to AIminal.app
- Settings stay in `~/.config/aiminal` and logs in `~/Library/Logs/AIminal/aiminal.log`; notification permission, presets, open tabs and the sidebar layout carry over
- The GitHub repository is now [hyeok-jong/AIminal](https://github.com/hyeok-jong/AIminal). The old links and install commands keep working
- Install command: `curl -fsSL https://raw.githubusercontent.com/hyeok-jong/AIminal/beta/install.sh | bash`

## 0.11.0-beta

### Termoor is now Aiminal

Same app, new name, one more time. "Termoor" turned out to be taken by another tmux app (termoor.app, tmux on iPad) and sits one letter from Termora, an existing terminal. **Aiminal** (AI + terminal) is unique and says what this app is for: a terminal for many tmux sessions on many machines, with Claude Code agents running in them.

- **Updating is automatic.** Termoor (and Initia) update themselves to Aiminal like any other update. On its first launch the app renames itself to Aiminal.app
- **Everything carries over**: settings, presets and snippets move from `~/.config/termoor` (or `~/.config/initia`) to `~/.config/aiminal`, with links left at the old paths; notification permission, open tabs and the sidebar layout stay as they were
- The GitHub repository is now [hyeok-jong/Aiminal](https://github.com/hyeok-jong/Aiminal). Old links and the old install commands keep working
- New install command: `curl -fsSL https://raw.githubusercontent.com/hyeok-jong/Aiminal/beta/install.sh | bash`. It also removes an old Termoor.app or Initia.app next to it
- Logs now live in `~/Library/Logs/Aiminal/aiminal.log`, and the ssh config backup is `~/.ssh/config.aiminal-backup`

## 0.10.0-beta

### Initia is now Termoor

Same app, new name. Termoor is a terminal for people who run many tmux sessions on many machines, often with several Claude Code agents, and it deserved a name that says so (and that no other tool already uses).

- **Updating is automatic.** Initia updates itself to Termoor like any other update. On its first launch the app renames itself to Termoor.app
- **Everything carries over**: settings, presets and snippets move from `~/.config/initia` to `~/.config/termoor` (a link is left at the old path), and notification permission, open tabs and the sidebar layout stay as they were
- The GitHub repository is now [hyeok-jong/Termoor](https://github.com/hyeok-jong/Termoor). Old links and the old install command keep working
- New install command: `curl -fsSL https://raw.githubusercontent.com/hyeok-jong/Termoor/beta/install.sh | bash`. It also removes an old Initia.app next to it

## 0.9.3-beta

### New

- **Split without dragging.** ⌘D opens a new terminal beside the current one, in the same machine and folder; ⇧⌘D opens it below. The new split button in the session header also opens any tab, or any session that isn't open yet, beside the current one
- **Side by side or stacked**: switch the layout from the split button
- **Syntax colors in the editor** for shell, Python, JavaScript/TypeScript, C-family, Go, Rust, Swift, YAML, JSON, HTML, SQL and Dockerfiles
- Panes beside the terminal show which machine and container they're on
- **New screenshots** in the README showing the file tree, editor, side-by-side terminals and transfers

## 0.9.2-beta

### Changes

- **Clicking a file in the file tree only selects it**; it no longer types the path into the terminal. To insert a path, right-click → **Insert Path** (or **Insert as @mention** in a Claude session)

## 0.9.1-beta

### New

- **Choose where downloads go.** Right-click a file or folder → **Download To…** to pick any folder (Initia starts in the last one you used). **Download to Downloads** still saves in one click. On this Mac, **Copy To…** copies a file or folder anywhere

## 0.9.0-beta

### New

- **Edit files without vim.** Double-click a text file in the file tree (`.md`, `.html`, `.sh`, `.py`, `.json`, `.yaml`, and more) to open it beside the terminal. Markdown opens as a rendered preview (tables, task lists, code blocks) and HTML has a preview too. ⌘S saves back to this Mac, the SSH machine or the container, and Initia warns you if the file changed since you opened it
- **Terminals side by side.** Drag a tab onto the terminal, or right-click a tab → Open Beside Current Tab, to see up to four terminals and files at once
- **Progress bar for transfers**, with the size, percent and a Cancel button
- **The file tree is now shown by default** (⇧⌘E still hides it)

## 0.8.1-beta

### Fixes

- **File tree: downloading files with Korean (or other non-English) names from a Linux server failed** with "Cannot stat: No such file or directory". macOS changed the name's Unicode form on its way to the server, so the server didn't recognize it. Names now reach the server byte for byte, for downloads, uploads, folder listings and opening in VS Code

## 0.8.0-beta

### New: file tree

- **A folder tree beside the terminal** (⇧⌘E, or the sidebar button in the session header), like VS Code's Explorer. It follows the session's current folder and works on this Mac, SSH machines and docker containers
- **Click a file** to type its path into the terminal (no Enter). In a Claude session it types `@path`, so Claude reads the file
- **Double-click** to open: the default app on this Mac, VS Code Remote on an SSH machine (if VS Code is installed), or a downloaded copy
- **Download and upload**: right-click → Download to Downloads, or drop files and folders from Finder onto a folder to upload. Folders work too, and Initia asks before replacing anything. Transfers run over Initia's existing SSH connection with `tar`, so nothing needs to be installed on the server
- Right-click also has Copy Path, Copy Relative Path, cd Here and Show in Finder; the header has Parent folder, Go to the terminal's folder, hidden files and Refresh

## 0.7.3-beta

### Fixes

- **Dragging in the sidebar now actually reorders.** Machines and sessions could be dragged but snapped back, because the sidebar list swallowed the drop. The machine section now uses the list's own reordering: drag an SSH machine to move it among machines, or a session to move it within its machine or container (an insertion line shows where it lands). This Mac stays at the top

## 0.7.2-beta

### New

- **Drag to reorder** machines, sessions (within a machine or container), presets and the tabs at the top. The order is saved, and Home follows it
- **Home sections collapse**: click a machine or container heading to fold it, or use Expand all / Collapse all at the top. What you fold is remembered
- **Clearer hierarchy**: on Home, a machine's containers now sit inside the machine's section, indented with a colored line ("research (docker, in gpu-box)"). In the sidebar, child rows are indented further with stronger guide lines

## 0.7.1-beta

### New

- **Claude account.** Machine pages, container rows and Claude session headers show which account Claude Code is signed in with there, and its plan (for example `you@example.com · Max 5x`). Read from `~/.claude.json` on each machine and container; tokens are never read
- **User guide**: [GUIDE.md](GUIDE.md) and a Korean edition, [GUIDE.ko.md](GUIDE.ko.md)
- **Help menu**: Initia Guide, Keyboard Shortcuts, Release Notes and Show Logs. The guide and shortcuts are in the ⌘K palette too

## 0.7.0-beta

### New: keyboard and navigation

- **Hold ⌘** to see every keyboard shortcut, with tab numbers shown on the tabs
- **⌘K command palette**: search sessions (including those inside containers), machines, presets and commands, then press Enter
- **Zoom the terminal** with ⌘= / ⌘- and reset with ⌘0
- **Tabs**: ⌘1…⌘8 jump to a tab, ⌘9 to the last one, ⇧⌘] / ⇧⌘[ for next/previous; ⌘W closes the current tab like Ctrl-b d (the session keeps running)
- ⇧⌘H goes Home, ⌃⌘S shows or hides the sidebar, and the new Go menu lists all of these

### Sidebar

- Machines are clearly grouped: a divider between machines, bold machine names, and guide lines that show what sits under each machine and container
- **Containers collapse** like machines (collapsed by default) and still show Claude and attention badges when collapsed
- **Expand all / Collapse all** buttons next to "Machines (SSH)"; what you expand or collapse is remembered

## 0.6.9-beta

### Changes

- **An update button that is always there.** The toolbar (and the menu bar popover) has an update button: when a new version exists it reads "Update to <version>" and installs it in one click; otherwise it checks right away and tells you whether you are up to date
- Update notifications appear at most once a day; in between, the button and the sidebar banner show that an update is waiting
- The sidebar section is now "Machines (SSH)" and its button "Add machine (SSH)". Containers sit under their machine, and the tmux sessions inside a container sit under the container

## 0.6.8-beta

### New: tmux inside docker containers

- Initia now also reads the tmux sessions running **inside** each docker container on a machine (this Mac or over SSH). They appear under the machine as "🐳 container" with their sessions, on Home, and on the machine page, with live previews and Claude detection
- Open one and Initia runs `docker exec -it <container> tmux attach -t <session>` in its own terminal. Notifications, Exit, rename and the other session actions work the same way
- Container tmux is checked every 15 seconds over the machine's existing SSH session, so it adds no logins

### Changes

- **Clearer close actions**, each named after what it does: **Close window (Ctrl-b d)** closes only Initia's tab and keeps the tmux session running, **Quit Claude (/exit)** ends only Claude, and **End tmux session…** ends the session (quitting Claude with /exit first). There is no longer a one-click default, so nothing ends by accident
- Container buttons show the exact command: **docker exec** opens a shell without tmux, **tmux + docker exec** starts a tmux session on the machine that enters the container

## 0.6.7-beta

### New: Claude usage limit

- Initia notices when Claude stops at its usage limit ("Usage limit reached · limit resets 8:50pm") and shows a ⚠ **Limit** badge with the reset time on the session's card, sidebar row, tab and window card
- You get one notification when a session hits the limit ("Claude hit its usage limit · Resets at 8:50pm") instead of a "Claude finished" one, and the Home summary counts sessions at the limit
- Works on this Mac, on SSH machines and inside docker containers

## 0.6.6-beta

### New: docker containers

- **Claude inside docker is detected.** When a tmux pane runs `docker exec` into a container, Claude's processes are not under the pane, so Initia now also recognizes Claude from its window title and screen. Working/waiting, notifications and Exit work as usual
- **Sessions and presets can enter a container.** Pick a running container (or type its name) in New session or a preset: tmux stays on the machine and Initia runs `docker exec -it -w <folder> <container> bash -lc '<command>; exec bash -l'` for you
- Machine pages list running containers with **New session** and **Shell** buttons, and session cards, rows and window cards show the container a session is in (🐳)

### New

- Sessions started with `happy claude` show a **Happy** badge. In Happy's remote mode, where Claude's screen is hidden, the badge says so
- "Device" is now "Machine" in the session and preset forms, and crowded session cards shrink the status chip to an icon

## 0.6.5-beta

### Changes

- **Machines.** The sidebar now has one Machines section: this Mac and your SSH machines side by side. Expand a machine to see its tmux sessions; click the machine itself for its page (open a shell, start a session, and for SSH machines, connection and config). This Mac gets its own machine page too
- The sidebar no longer uses the system disclosure control, which could misdraw selection and indentation; sessions under a machine are indented and no longer repeat the machine name
- **Sessions open in Initia by default** everywhere, including a preset's Open and "Open a specific window". External terminals stay one click away under their own names. Existing settings are switched to Initia once
- README: why Initia exists, and new screenshots

## 0.6.4-beta

### Fixes

- **SSH to a Mac: tmux sessions now show up.** macOS's SSH server starts sessions without a language setting, and in that case tmux replaces tabs and non-ASCII text with "_" in its output, so Initia couldn't read the session list. Initia now runs tmux with `-u` (UTF-8 output) on every host, which also keeps Korean and box-drawing characters intact when you attach to a remote session

## 0.6.3-beta

### Fixes

- **SSH: Initia no longer logs in to your server every few seconds.** It now keeps one SSH session open per host and streams the session list, Claude status and screen previews over it, so a login monitor (or Tailscale SSH's session log) sees a single login while Initia is connected. Before, every refresh and every preview was a new SSH command, and on Macs where connection sharing failed (see below) each one was a full new login
- **SSH: fixed "path … too long for Unix domain socket".** Connection sharing failed on Macs with a long user name, which broke password logins (for example from a MacBook to another Mac) and forced a new login for every request. Initia now uses a short per-host socket name, and falls back to a private folder in /tmp when the home folder path is too long
- Smart Exit sends its keys to a remote host in one SSH command and waits on the streamed status instead of polling

## 0.6.2-beta

### Fixes

- **Claude finished notifications now work inside tmux.** Current Claude Code keeps its window title fixed (starting with ✳) when it runs in tmux, so Initia could not tell when it was working and rarely sent a notification. Initia now reads the bottom of each Claude pane and treats Claude as working while it shows "esc to interrupt". Checked end to end on a real remote server: working → finished → notification → Exit
- Claude is now detected when its process is named `claude.exe` (recent npm installs on Linux), not only `claude`

## 0.6.1-beta

### Changes

- New installs start with an `example` preset (Claude Code in your home folder)

### Fixes

- **SSH: connecting no longer closes right away when a host can't be reached.** Before, if Initia couldn't connect with your SSH key for any reason (Tailscale off, address not found, network unreachable), it opened a login tab that closed at once. Now a login tab opens only when the host needs a password or a host-key confirmation; otherwise you see the actual error
- SSH terminal tabs stay open after the connection ends, showing the last output and exit code, with **Reconnect** and **Close** buttons

## 0.6.0-beta

### New: Home

- Initia now opens on a **Home** screen: a summary of your tmux sessions, windows, Claude sessions and background sessions, then a card for every session with a live preview, plus Quick start cards for presets that aren't running
- Every session shows where it is open: in Initia (green), in another terminal (blue), or only in the background (gray)
- **Claude Code detection**: Initia finds Claude in each tmux window (also over SSH) and shows whether it is working or waiting for you

### New: Claude notifications

- Get a macOS notification when Claude finishes working in a session you aren't looking at, with the task name. Click it to jump straight to that session
- Finished sessions you haven't viewed yet get a bell on their tab, sidebar row and card, and the Dock icon shows how many there are
- Turn notifications or their sound off in Settings → General

### New: automatic updates

- Initia checks for new versions (every 6 hours) and shows an **Update** button at the bottom of the sidebar. One click downloads the release, verifies its checksum, replaces the app and restarts it
- Your tmux sessions keep running through the update, and the tabs you had open come back
- Settings → General → Updates: check now, turn automatic checks off, or skip beta versions. Also in the app menu: Initia → Check for Updates…

### New: SSH hosts

- The sidebar lists the hosts from `~/.ssh/config`. Connect to one to see and open its tmux sessions, with previews and Claude detection
- Works with key and password logins: if a host needs a password, you type it once in a terminal tab and Initia reuses that connection
- Add, rename, edit and delete hosts in the app. Initia only changes the lines you edit, keeps your comments and other options, and backs up the previous file to `~/.ssh/config.initia-backup`
- Presets can now start sessions on an SSH host

### New: terminals without tmux

- Open a plain terminal (⌘T), locally or on an SSH host. New sessions still use tmux by default

### New: Exit and snippets

- **Exit** quits Claude with `/exit`, waits for it to finish, then ends the session. The menu next to it has "Quit Claude only", "Detach" and "Kill session"
- **Snippets**: a row of buttons under the terminal that types text for you (`/clear`, `/compact`, `continue`, Esc by default). Edit them or add your own

### Changes

- Selecting a session always shows its terminal first. Detaching shows a Reconnect button instead of switching to Overview
- Closing a tab moves to the next tab, or back to Home

## 0.5.0-beta

### New: built-in terminal

- Initia is now a terminal too. Select a session and it opens in a real terminal inside the app (powered by [SwiftTerm](https://github.com/migueldeicaza/SwiftTerm)): full keyboard input, colors, mouse and resizing, so TUIs like Claude Code work as they do in iTerm2
- Every session you open gets a tab at the top of the window. Closing a tab only detaches; the tmux session keeps running
- Switch between **Terminal** and **Overview** (live previews of every window) per session
- New settings: where clicking a session opens it (Initia or your default terminal), and the terminal font size
- External terminals (iTerm2, Terminal, cmux and others) are still one click away

### Fixes

- Fixed iTerm2 failing to open sessions with an AppleScript error ("Expected end of line but found class name"). Initia now targets iTerm2 and Terminal by bundle identifier instead of app name.

## 0.4.0-beta

First public beta of Initia, a macOS menu bar and Dock app for working with tmux sessions.

### Highlights

- **Session browser**: every tmux session with its attach state, folder, running command, pane title (for example, what Claude Code is working on), and last activity
- **Live preview**: the terminal contents of each window, refreshed every 2 seconds
- **Open anywhere**: open a session, or one specific window, in iTerm2, Terminal, cmux, Ghostty, WezTerm, kitty or Alacritty
- **Manage tmux**: create sessions from a folder; rename sessions and windows (double-click a name); create and close windows; kill sessions
- **Presets**: save a folder and a startup command, then start it in one click or automatically at login
- **Menu bar popover** for quick access, plus a full window with a sidebar
- English and Korean UI (Settings → General → Language)

### Requirements

- macOS 15 or later, Apple Silicon or Intel
- tmux (`brew install tmux`)

### Known limitations

- The app is not notarized by Apple yet. The install script handles this for you; for a manual install, see the README.
- cmux blocks outside apps by default. See the README for how to allow Initia.
