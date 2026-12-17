# Changelog

All notable changes to Operum Desktop are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/).

## [0.67.0] - 2026-12-17

### What's New
- **Add MCP servers from a provider list or a URL.** Add MCP Server now starts with presets for Gmail, Google Calendar, GitHub, Supabase, Notion and Linear, or with any server URL, and you sign in from the same dialog. Gmail and Google Calendar come with a step-by-step guide to creating your own Google sign-in client. Pasting JSON is still available under Advanced.
- **Sign-in status on MCP servers.** A server that still needs you to sign in shows a **Needs sign-in** or **Sign-in expired** badge on its Integrations card. Agents get the server once you sign in.
- **Agents can start GitHub workflow runs and download build artifacts.** Two new GitHub tools let agents trigger a manually started workflow and save an Actions artifact.

### Improvements
- PM keeps its conversation with you when you switch teams, quit and reopen the app, or change PM's engine.
- PM hands implementation work to the team instead of writing code itself.
- Schedules: daily and weekly schedules follow the timezone you set, a schedule catching up after downtime no longer reports a false timeout, and nothing is delivered twice at startup.
- Codex agents suggest reconnecting only when the problem really is the connection or sign-in.
- Mission Control: the Recent Activity filter now reads "Show messages from:", and the Requests filter is hidden.
- A repository that GitHub keeps reporting as not found now shows up as a setup problem for you to fix, instead of failing quietly.
- The separate Claude Code pane is no longer offered. An agent saved on it runs on another engine and tells you why.
- Operum mobile (in testing, not yet in the app stores): voice mode can read new PM replies aloud, you can explore a sample team without a desktop, and agents show correctly as Waiting for CI or Stopped.
- Windows: sandbox enforcement stays off unless a machine opts in. This release adds test tooling for opted-in machines only; nothing changes for anyone else.
- When a GitHub connection fails, Operum now logs the cause (DNS, connection, timeout, TLS or proxy) to help diagnose dropped connections. Tokens and proxy settings are never logged.

### Bug Fixes
- When the GitHub connection drops briefly, the alert now says Operum recovers on its own, instead of asking you to restart.
- The update banner comes back in a session that has been running for days.
- The "agent is stuck" alert no longer fires after an agent has finished, and explains why when it does fire.
- Putting your computer to sleep is no longer counted as GitHub polling stalling.
- A task you just dispatched is no longer overwritten by automatic recovery of an earlier one.
- "No active team" is no longer reported while a team is active.
- Fixed a rare hang when To Dos were reloaded and saved at the same moment.
- Chat: status chips keep the spaces around them, and a chat card no longer says a file was attached when it wasn't.
- Chat attachments keep uploading after the storage release they go to fills up.
- Secret redaction hides secret-shaped values without blanking out ordinary code and text.
- Mobile: live updates connect reliably, and the Tailscale connection check shows the real reason it failed and detects Tailscale running on macOS.
- Security: the desktop no longer follows symbolic links that agents create in their workspaces, and agent instructions and workspace resets come from a trusted copy of the main branch.

## [0.66.0] - 2026-12-11

### What's New
- **More options for MCP server sign-in.** For HTTP servers that use OAuth, you can now enter your own client ID, client secret, scopes and callback port, and copy the redirect URI. Client secrets are stored in your system keychain.

### Improvements
- Codex and OpenCode agents now show when they are working and stream their responses as they arrive. Sending a new message interrupts the current turn and starts the new one.
- The Workflow Board and Mission Control now consistently show blue when work is waiting for CI.
- Operum can recover from some stuck GitHub connections and gives clearer restart guidance when it cannot.

### Bug Fixes
- Agent replies remain visible in conversation history after a reload when their agent filter is off.
- Messages sent while an agent session is restarting are queued for the new session instead of being lost.
- Windows: corrected a file-locking problem that could interrupt agent work and lead to repeated dispatches.
- Tasks in progress are retained through repeated agent stop-and-restart cycles, with an alert if repeated recovery attempts reach their limit.
- Stopping an OpenCode agent in one team no longer cuts off the same agent role in another team.

## [0.65.0] - 2026-12-08

### What's New
- **Codex in first-run setup.** When you create a team or finish setting one up, you now choose from OpenCode, Codex or Cursor. Pick Codex and sign in with your ChatGPT plan or an OpenAI API key on the same screen. OpenCode stays the default, and Claude Code with an Anthropic API key is still available under AI Engines.
- **Live Codex models.** The Codex model picker lists the models your account actually offers, and Refresh fetches them again. A session on Default now shows the model it is really running.
- **Plans in Settings match the new pricing.** Operum is free. Standard leads with priority email support, and Premium with dedicated human support in a private Discord room. Prices are unchanged.

### Improvements
- Agents waiting on an engine sign-in now start once you sign in or press Re-check, and Mission Control names each waiting agent with its next step.
- The Workflow Board's member filter now lists everyone assigned to a card on the board.
- The "time in app" tile has been removed from the status bar. Issues closed and PRs merged are still shown.
- The "Most Popular" badge has been removed from the plan cards.

### Bug Fixes
- macOS: the app raises its open-file limit at startup, addressing the "too many open files" errors some Mac users saw in 0.64.0.
- Updates from agents to PM are no longer lost when PM is busy or the app restarts. An update that doesn't get through is resent and marked as a redelivery, and after five failed attempts you get a To Do.
- OpenCode agents running without Operum's sandbox (every Windows start, or a team with the sandbox turned off) can now run commands and edit files, as they can when sandboxed. Folders outside the project and the web stay blocked.
- An agent that starts with no task no longer shows a "File not found" error.
- After using Back or Forward, the sidebar highlights the page that's actually on screen.
- When the knowledge base syncs while agents are saving work in progress, it now restores your own uncommitted changes, never an agent's.
- Security: tightened how the app creates folders and moves files inside agent workspaces, including OpenCode, Codex and Cursor sign-in files and chat attachments.
- Dependency security updates: DOMPurify 3.5.1 (GHSA-hrxw-jjj6-2g2j, GHSA-qm7q-q8h9-jg8q) and serde_json 1.0.157 (RUSTSEC-2026-0649, RUSTSEC-2026-0650).

## [0.64.0] - 2026-12-03

### What's New
- **OpenCode is now a main engine.** Run your agents on OpenCode with an OpenCode Go sign-in (the default) or an API key. All agents on a team share one Go allowance, and Operum tells you when a 5-hour, weekly or monthly limit is reached.
- **Simpler first run.** New users choose between two engines, Cursor or OpenCode. Codex and Claude Code are still available under AI Engines.
- **AI Engines page.** Each engine has its own tab, showing how it's signed in and which agents use it. Each agent now shows the model it is actually running.
- **Engine errors show up in chat.** When an engine turn fails (for example, an invalid credential or a rejected request), the agent's chat shows one short notice naming the engine and the reason.
- **Read-along transcript.** With Developer Mode on, every agent chat can switch between Terminal and Transcript for any engine.
- **Sign in with ChatGPT for Codex**, offered to everyone alongside the API key.

### Improvements
- The OpenCode model picker lists the live models even before an agent is running, and Refresh queries them again.
- Models that use the Anthropic- or Google-style API on OpenCode Go (such as Qwen4 Max) now work.
- Images you attach reach OpenCode agents. When an attachment can't be delivered, the chat says why.
- The OpenCode context gauge now reflects real per-call usage.
- The agent overview shows usage as summary tiles plus a per-model table.
- Creating a team takes fewer steps: one account choice, an automatic repository check, and a name filled in from the repository.
- Usage-limit banners clear when the pause ends, can be dismissed, and label an estimated reset time.
- Schedules show a short title, one details row and a two-line preview on each card.
- Sign-in recovers on its own if the saved credential store is unreadable.
- Quick Start has been removed. Every team now connects to your own GitHub repository.

### Bug Fixes
- A message delivered to an agent that never turns into a turn is now caught and reported, instead of being lost silently.
- An OpenCode turn that never starts is reported instead of waiting forever.
- OpenCode to-do updates reach the progress bar reliably.
- The Terminal/Transcript switch no longer disappears from the sidebar chat when you go back to Mission Control.
- Linux: in-chat video playback is turned off because it froze the app; video previews still work through ffmpeg.
- The app no longer relaunches itself unless the window is really frozen, and it tells you when it declines to relaunch.
- Local previews renew an expired session lease instead of showing the card as expired.
- An idle PM is no longer flagged as stuck, and a task can no longer be delivered to an agent twice.
- GitHub polling no longer stalls when a polling pass hangs.
- Scheduled tasks that are skipped now say why.
- Agents waiting on CI are released correctly when the CI result arrives after QA has already started.
- A frozen model list can no longer block a model your engine actually offers.
- Dependency security updates (ws, tar, cross-spawn, SvelteKit).

## [0.63.0] - 2026-11-16

### What's New
- **Founders pipeline.** A new Founders tab on the Workflow Board holds the tasks only you can do. Agents hand those tasks back to you there and pick the work up again when you're done.
- **Live main preview.** A running preview of `main` now keeps up with new merges, updating in place or restarting as needed.
- **Clearer GitHub diagnostics.** Account sign-in, repository access, workflow permission and required-check problems are now reported separately, each with its own fix.

### Improvements
- Codex agents keep working when you switch between ChatGPT sign-in and an API key.
- Codex agents now get your remote (HTTP) MCP servers too, and you can see which MCP servers each agent received.
- Large PDFs are handed to Codex by file path when they're too big to send directly, and partial pages are labelled.
- An agent that ends its turn with a task still open gets a nudge, and the PM is told.
- A usage-limit pause now affects only the agents on the engine whose quota ran out.
- Claude models with a 1M context window are shown correctly, and a refused call no longer resets the context meter to 200K.
- On Linux, the AppImage uses your system's settings schemas first and falls back to its bundled ones.

### Bug Fixes
- Fixed "regex validation" errors on Windows by removing the shell plugin that caused them.
- Codex on Windows now shares the team sign-in reliably, and every sign-in renewal is logged.
- A Codex sign-in banner no longer shows on a team it doesn't belong to, and the "refreshing sign-in" banner clears when the agent resumes.
- Codex now checks a credential the same way before it starts as it does at launch. A rejected key pauses the agent and shows how to fix it, instead of failing silently.
- Codex and OpenCode agents now show as busy when a queued turn starts.
- Commits made from Codex now use the commit identity you selected.
- Agents waiting on CI are released when their PR merges or closes, and when CI checks are left stuck in the queue.
- Recovered and restarted tasks now go to the agent that owns the work.
- Stopped agents are reported as stopped before any work is sent to them.
- GitHub polling recovers on its own after losing its sign-in.
- Auto-merge no longer gives up on a PR just because another merge was in progress.
- Required checks that never reported back are now shown instead of silently ignored.
- Teams without a repository get a working agent setup.
- The team label works whether you name the team or use its ID, and new PRs get it automatically.

## [0.62.1] - 2026-11-11

### Fixes

- **Setup recognises a newly installed engine.** After you install Claude Code, Cursor or Codex during setup, the wizard shows it as installed right away, with no restart needed. A Refresh button re-checks on demand.
- **Linux AppImage no longer freezes at launch** with a saved Codex team. If the window ever fails to respond at start-up, Operum recovers it, and Settings loads without blocking the app.
- **Linux: chat previews work.** PDFs, images, video and documents attached in chat open in the preview again.
- **GitHub sign-in shows the device code clearly**, so you can copy it without hunting for it.
- **The right team opens on first sign-in.** If no team was saved on this machine, Operum selects your account's team instead of showing none.
- **Clearer agent engine settings.** The AI Engine section shows only what the engine cards don't, and uses red only for real errors.
- **"NO KEYCHAIN MODE", not "DEV MODE".** On a machine without an OS keychain, Settings and the login screen now say what is true: your credentials are in a local encrypted file. The banner links to Move to OS keychain.
- **Security hardening** from our pre-launch penetration test: agents can no longer write through symbolic links in the folders they are allowed to change.

## [0.62.0] - 2026-11-09

### What's New

- **Codex is a main engine.** Choose OpenAI's Codex for a team or a single agent. It signs in with your OpenAI API key, installs in one click, and shows its progress on issue cards like the other engines.
- **Hand a task to your own Claude Code or Codex.** When a task suits your own coding tool, an agent can hand it off: Operum opens it in an in-app pane with the command ready, and you press Enter. The card turns yellow while it waits. When the work comes back, Operum runs its own checks before the agent opens the pull request. If nothing happens for 2 hours, you get a reminder, then a choice to run it on the team's engine or cancel it.
- **Engines in one list.** Settings → Engines shows every engine as a card, Cursor first and marked Recommended, with a short note on why. Each card says how that engine signs in: your plan or an API key. You can be signed in to several at once and mix them per agent.
- **Watch a Cursor agent work.** A Terminal view shows what a Cursor agent is doing as it happens, alongside the usual transcript.
- **See whether your agents are sandboxed.** Settings shows the sandbox state each agent actually started with, not just the setting.
- **Per-agent MCP access.** Choose which MCP servers each agent can use. Two servers of the same kind (for example a staging and a production database) now get distinct names, so an agent never silently reaches the wrong one.
- **Timezone and Language** in Settings → You. Agents now know your timezone, so the times they tell you are in your local time.
- **Spotify with no setup.** Play, pause and skip through your system's media controls. Connecting your own Spotify app is now an optional upgrade.
- **PM shows deliverables right in chat.** When PM reports a finished PDF, image, video or document, it attaches a preview, including files that so far exist only on a pull request.

### Improvements

- **Claude Code runs on your Anthropic API key.** New teams set up Claude Code with an API key.
- **Safer sign-in.** Operum only accepts a sign-in link it started itself, and asks "Sign in as …?" before switching accounts. Accounts sign in through the app's own flow, with a confirmed email.
- **Codex reads your attachments.** PDFs, text documents, images, video and audio you attach reach Codex agents, and Codex shows its real context usage.
- **Publish cards tidy up.** Published cards close by themselves, bulk actions explain what they skipped, and there is a "Reject N publish cards" action.
- Onboarding always shows the engine step, with Cursor pre-selected and marked Recommended.
- Switching a team's engine, or one agent's engine, restarts every agent still running on the old engine. That includes agents in the middle of a task, and the task is kept. The dialog shows "Switching…" while it runs.
- The Agents page shows the engine an agent is actually running on, and its Usage card shows only the selected agent.
- Team switching waits until the current operation finishes.
- Agents no longer spend a model turn when nothing they need to act on has changed.
- Quitting Operum stops all agents in parallel within the shutdown window, and the next start cleans up any left over from a hard exit.
- Language & region is a searchable list, with Team details first.
- Images over 5 MB are delivered to agents, without a false "Not delivered".
- macOS: Open and PDF preview work for documents in chat.
- Usage syncs with the server at most every 10 minutes.
- Sidebar: Integrations has a plug icon, Settings a wrench.
- "Start a project" cards sit below PM's welcome message.
- If the server refuses a team engine change, Operum says so plainly.
- Security hardening from our pre-launch security review, including a stricter boundary on the files agents can write.

### Bug Fixes

- Mixed-engine teams: a Cursor agent finishing a turn no longer restarts Claude agents in a loop when Claude's sign-in has expired, and Start All on a Cursor team no longer checks Claude at all. The message points to the API-key field.
- An agent whose workspace needed repair no longer fails to start with "workspace link missing" when its instructions are regenerated at startup.
- Switching engines no longer lets the old engine's session stop the new agent.
- Agents keep their task after a context rotation, and a task in progress is no longer cleared as stale.
- An idle agent that has already answered its task is no longer restarted as "silent".
- A task already acknowledged by an agent is no longer sent to it again.
- Linux: engine installers always finish and report back.
- Codex: startup and recovery after a restart reconcile correctly, and chat shows no stray diagnostics.
- Agents find the installed integration tool, and workspace folders are no longer misread as refusals.

## [0.61.0] - 2026-10-24

### What's New

- **One-click Sign in for remote MCP servers.** Add a server such as Supabase or Linear, click Sign in, and finish in your browser. Operum stores the sign-in per team, keeps it fresh, and every agent gets the server's tools with no terminal step. The card shows "Signed in · N tools", or Reconnect when a sign-in expires.
- **Use your own Claude Code as an agent.** Choose "Your Claude Code (attached)" as an agent's engine, start Claude Code yourself, and it takes that role: tasks arrive, its replies show in Operum's chat, and its statistics appear like any other agent's.
- **MCP Servers are back in Integrations,** and Sentry now connects through the Sentry MCP server instead of a DSN card.
- **Images, video, audio and PDFs inline in chat,** each with Save to Downloads.
- **YouTube: Connect with Google,** see the connected channel, and approve a video or X post before it's published, straight from your To Do list.
- **Spotify remote control** from the status bar.
- **Rename a team** in Settings, and give a new team a description and colour when you create it.

### Improvements

- Mission Control's header tiles say what they count, and Stop All / Start All sit on the page title row on Mission Control and Agents.
- Installing Cursor explains its Git note, shows progress, and allows up to 10 minutes.
- Create Team reuses only the current team's GitHub sign-in, with clearer step names and a full-width Description.
- Claude sign-in status refreshes right after you reconnect.
- OpenAI and eBay are no longer predefined integrations; keys you already saved keep working.

### Bug Fixes

- Saved MCP servers now reach both Claude Code and Cursor agents.
- macOS: no "install developer tools" dialog on a Mac without Command Line Tools.
- macOS: sandboxed Claude Code agents get a temp folder they're allowed to write.
- Cursor: no false "running without the Operum MCP tools" alert.

## [0.60.0] - 2026-10-21

### What's New

- **Cursor is now the default engine for new teams.** Install it in one click, sign in with your Cursor account or an API key, and pick from Cursor's own model list. Claude Code remains available.
- **Choose the engine per team, and per agent.** Settings → This team holds the team engine; switching it can also reset agents that were set to a different one. PM, Marketing and Community can now choose their engine too.
- **Agents' file writes stay inside their workspace** on Linux and macOS, for both Cursor and Claude Code. When an agent needs to write elsewhere, it asks and you approve in the app. On Windows there is no OS sandbox yet, and the setting says so.
- **New Create Team wizard.** Connect GitHub with a device code, choose your AI engine, then name your team. Already signed in? Add another team with "+ New team".
- **"Start a project" cards** in Mission Control: pick the kind of project, and PM asks you a few questions before proposing a scope.
- **Local preview.** Ask PM to show you the app running; you approve the exact commands once, and PM replies with working links.
- **Usage by engine and model**, recorded for every agent turn.
- **Per-agent Integration Access.** Choose which credentials each agent receives; each Integrations card shows which agents get it.

### Improvements

- Quick Start is hidden for new teams, and a GitHub account is required. Existing Quick Start teams keep working.
- Agent Settings: the save bar stays pinned, you're asked before leaving with unsaved changes, and the restart notice is a toast.
- Agent Settings: "Reset settings to defaults" (engine, model, creativity, style, integrations) is now separate from "Clear instruction changes" on the Agent.md tab, so resetting settings never touches your instructions.
- Settings are reorganised: This team holds the repository, workspace, engine and an at-a-glance agent list. Claude sign-out is a button.
- Workflow cards show CI as running, passed, failed, cancelled or no checks.
- A message you send to a busy Cursor agent reaches it at the next safe point.
- Telegram: "connected" means your chat is actually reachable, founder alerts arrive with no extra setting, and Integrations has a group field with validation.
- Chat: tables render formatting, and "**Label:** text" lines show bold, code and links.
- Start All / Stop All follow the team's engine and count idle agents correctly.
- After your computer wakes from sleep, agents and the Workflow board pick up where they left off.
- The all-time "tokens" tile and the command-bar terminal button are gone.

### Bug Fixes

- **macOS: Cursor sign-in no longer shows "Keychain Not Found".** Browser sign-in on a Mac is shared by every team on that Mac; use a per-team Cursor API key if a team needs a different account.
- **"Connect with GitHub" works in installed builds.**
- An agent's own engine setting no longer silently overrides the team engine.
- A model is never carried over to the wrong engine after a switch.
- Quick Start teams keep their GitHub access during long sessions.
- A brand-new team's knowledge files are no longer reported as your unsaved edits.
- The "template updated" banner no longer shows Operum's own changes.
- The Creativity slider is disabled for agents on Cursor, which doesn't use it.
- Vercel accepts project-scoped tokens.

## [0.59.0] - 2026-10-13

### What's New

- **Use your own Anthropic API key.** Paste it into the Claude row in Integrations; it's stored in your system keychain. New teams start with an API key. Teams already signed in with a Claude plan keep working as before.
- When Claude Code asks to edit a protected file, you can approve it with one click. Requests are denied unless you approve them.

### Improvements

- Chat: one click on the paperclip opens one file dialog.
- Auto-merge merges into the PR's own base branch instead of always assuming `main`.
- A PR that was waiting on CI is released as soon as every required check has passed.
- Freeing the build cache works on Windows.
- Screenshots attach without the GitHub CLI and display correctly in private repositories.
- Messages about blocked actions name the right owner.
- Marketing items waiting on your review are no longer treated as agent work.

### Bug Fixes

- **An agent that had been idle for a while is no longer restarted the moment a new task reaches it.**
- A resumed Engineer no longer raises a false "needs manual recovery" alert.
- The build-cache check is no longer delivered twice.
- A "stalled" health warning clears on the next on-time run.

## [0.58.0] - 2026-10-12

### What's New

- Chat: attach video and audio files through the paperclip. The agent receives the file's location rather than the file itself, so large recordings work.
- Chat: quoted text in agent replies shows as a quote with a Copy button.

### Improvements

- Settings → Billing: "Get Standard" and "Get Premium" open the pricing page, where you can now subscribe.
- Agent Settings: a save tells you it worked, and tells you when an agent restart is needed. Integration Access saves what you chose, and a failed save says so.
- Integrations → X: field names match X's developer console, and a read-only token tells you how to fix it.
- Posting to X uses X's current API: videos upload, errors are clear, and a thread that failed partway is no longer reported as posted.
- If an agent fails to start, its card shows the error and a Restart button instead of looking idle.
- Every in-app "go to…" hint opens a page that exists.
- Workflow board: issues land in the correct column, and the Marketing and Community chips use those agents' colours.
- Chat attachments: one paperclip for every file type; the separate camera button is gone.
- Status dots, bars and stripes use brighter colours.

### Bug Fixes

- **Switching accounts no longer carries the previous account's GitHub token into Create Team, or shows the previous account's activity feed.**
- **Team sign-in no longer loads your claude.ai connectors into agent sessions.**
- The Integrations page no longer spins forever for an account with no team.
- Light theme: diff lines in the GitHub view are readable.
- Chat: nested numbered lists keep their 1, 2, 3 numbering and bold text.
- Renaming a team keeps its GitHub label in step.

## [0.57.0] - 2026-10-07

### What's New

- macOS: Cmd+1 through Cmd+8 and Cmd+0 switch between pages, matching Alt+digit on Windows and Linux.

### Improvements

- The status bar shows "Trial · N days left" during your trial and "Free" after it ends.
- Settings → Setup: the three setup steps now share one status indicator, so every "Ready" looks the same.
- Disk Usage now tells "declared, nothing built yet" apart from "no build cache declared".
- Light theme: warnings use a clear orange, and that colour is no longer used for decoration.

### Bug Fixes

- **Signing out from another device now stops all of this device's agents, exactly like Sign out in the app.**
- **macOS: if the app is installed somewhere it can't update itself, you're told before the update starts. Every failed update install now gives you a next step.**
- Linux AppImage: the app no longer forces X11, so it runs natively on Wayland.
- The product tour now starts at the right step once your repository finishes cloning.

## [0.56.1] - 2026-10-06

### Improvements

- Create Team → Connect Repo now has a GitHub access step: paste a token, or reuse the one from another of your teams (shown by team name and GitHub login, never the token itself), then pick from your full repository list.
- Settings → Setup: the GitHub step now shows which GitHub account the team uses, how it's connected, and the token's scopes, and flags a token that's missing `repo` or `workflow`.
- Settings: the Git identity card is gone. Operum no longer changes your global git configuration; agent commit identity is set in Agent Settings.

### Bug Fixes

- **Connect Repo no longer fails to create the team. The GitHub token is now collected right after the team is created.**
- **Linux AppImage: fixed a blank window on Arch, Fedora and other distributions with a recent Mesa.**
- Linux AppImage: agents and Claude sign-in now run with your normal environment, so tools such as Python work as expected in agent sessions.
- Updated dependencies to clear new security advisories.

## [0.56.0] - 2026-10-05

### What's New

- Build cache: a new **Detect** button asks the Architect to work out the right cache settings for your project. Re-detecting shows what would change before you apply it.

### Improvements

- Settings: Build cache is now an aligned table below Disk Usage, the Git identity card sits directly above About, and the Claude account now appears inside the Claude Code setup step, which also lists what Workspace readiness covers.
- The agent instructions tab now explains that those files are protected, in place of an edit button that couldn't save.
- Mission Control opens on your newest 50 messages.
- PM no longer receives repeated or echoed notifications about the same event.
- A PR that is already merged or closed no longer shows an "Auto-merge failed" error.
- Integrations (X/Twitter, YouTube, Instagram, Reddit, Vercel) now retry temporary network errors automatically.

### Bug Fixes

- **Linux: on NVIDIA graphics, the window no longer freezes or paints only partly after the screen dims and you unlock.**
- **An expired or briefly unreachable sign-in no longer logs you out. If a sign-out did stop your agents, signing back in with the same account restarts them.**
- **An app update or quit no longer loses the task an agent had just accepted.**
- Turbo and Auto-merge now turn on as soon as the app finishes loading, without having to click into the window.
- After sleep, a navigation click that did nothing now recovers.
- Claude "OAuth session expired" now opens the sign-in screen once, instead of repeatedly.
- Chat: image-only messages keep their thumbnail, and in the docked panel a sent image appears under its text.
- Workflow: a duplicated device ID no longer freezes a board column, and the refresh banners read correctly again.
- Knowledge-base sync now works for repositories whose default branch isn't `main`.
- Updated dependencies to clear known security advisories in the desktop app.
- operum.ai: fixed an error on the affiliate page.

## [0.55.0] - 2026-10-03

### What's New

- Pasted images now show as thumbnails, both while you write a message and after you send it.
- Pipeline Concurrency is now a single team-wide setting, kept in sync across your devices.
- A new Team setting lets you declare a build cache for your agents.
- Knowledge: both tabs now use the same "Edit with PM" flow.
- One support assistant now answers on the website, in the app and on Discord.

### Improvements

- Start All is faster: agents start without fixed waits, and the app waits only until they actually report in.
- The PM chat panel now shows formatting properly: code blocks with a Copy button, inline code and bold text, instead of raw markdown symbols.
- An agent that reaches its Claude usage limit is now paused until the limit resets, instead of being restarted into the same limit over and over.
- After an app restart, only PM greets you; other agents no longer post greetings or idle reports to you.
- The Workflow board's "saved board" banner now appears only when a refresh is slow or GitHub can't be reached.
- Settings: Git identity and account rows match the rest of the layout, and the Claude account moved to the Team section.

### Bug Fixes

- **Claude "Sign out" now really signs you out of Claude, and confirms it before the app forgets the account.**
- **"Sign out everywhere" now ends every session on every device.**
- Windows: no more stray console windows flashing open.
- Linux: Copy now shows success only when the text actually reached the clipboard; otherwise it says "Couldn't copy".
- A Quick Start team that couldn't be created because of a quota limit no longer leaves an empty team behind.
- Signed-in pages on operum.ai are never stored in a shared cache.
- Tightened security checks in several backend functions.

## [0.54.0] - 2026-10-01

### What's New

- Team setup now checks the two things every team needs before it starts — a signed-in Claude account and GitHub access — in one place, and prepares the workspace silently in the background with no separate clone dialog.
- The status bar's Free Trial chip now shows how many trial days you have left.
- Workflow issue cards show the green in-progress bar again while an agent works on them.
- Accepting the Terms is now remembered on each device; you are only asked again when the Terms change.

### Improvements

- On a slow or unstable connection the Workflow board keeps showing your last cards and refreshes when the data arrives, instead of a loading skeleton and a timeout error. The "githubstatus.com" link on its error screen now opens in your browser.
- Linux: the AppImage menu launcher now shows the Operum icon and pairs with the running window, and the download page explains how to make the AppImage executable on first launch.
- Referral discounts are now applied automatically at checkout, and the affiliate page shows the referral perk.
- Unsubscribe links and one-click unsubscribe headers have been added to our emails.

### Bug Fixes

- **Fixed in-app Claude sign-in on Windows (it hung before showing a sign-in link) and on macOS ("couldn't start the sign-in" when Claude was installed outside the app's search path).**
- **Agents you stopped are no longer started again automatically after your computer wakes from sleep.**
- Windows: billing and checkout links now open correctly in your browser.
- The "of work" total no longer restarts from zero after switching teams; it resumes your stored total.
- Fixed a managed-repository sign-in error that retried every 10 minutes indefinitely and could show a false re-authenticate prompt on other teams.
- Sign-in now repairs a broken keychain entry on every sign-in path instead of treating it as missing.
- Fixed a team-creation dialog that could get stuck after a background retry.
- Tightened database permissions on several functions that handle personal data.

## [0.53.0] - 2026-09-29

### What's New

- The first-run tour now starts with a "Connect Claude Code" step, and the Start step no longer says there's "nothing to configure".
- Linux: a new AppImage download that updates itself automatically, with signed updates.
- Settings now shows your Operum account (email and user ID, with a copy button) and the connected Claude account, to make support look-ups easier.

### Improvements

- Claude sign-in is now the primary way to connect: pick "Sign in with your Claude account" first, or "Use an API key instead" as a secondary option. The old setup-token connect flow has been removed.
- **Removed the Operum-paid trial Claude key.** Operum is now fully bring-your-own-Claude — starting agents always uses your own Claude sign-in or API key, with no Operum-provided trial credits.
- Team setup now shows one combined panel for GitHub and Claude sign-in before Start, instead of separate prompts.
- Claude Code now installs via the native one-click installer only; the npm install instructions have been removed.
- The Integrations page now shows a single page header — the redundant "Service Integrations" sub-header is gone.
- Agents no longer load the claude.ai connectors (Gmail, Drive, Calendar, …) from your personal Claude account. Only the team's own MCP servers are used.

### Bug Fixes

- **Switching teams no longer starts agents against the previous team's folders, and no longer leaves a stale "still re-provisioning" banner behind.**
- Start All now stays disabled for the whole auto-start waiting window, so it can no longer race an automatic start.
- Starting a team with no Claude account signed in now shows one clear "Sign in to Claude to start this team" prompt instead of an error per agent.
- Fixed in-app Claude sign-in getting stuck and timing out without ever showing a sign-in link.
- Fixed the Claude Code install command failing on Debian/Ubuntu-based systems.
- Links in Mission Control chat now include the whole URL instead of cutting off after the first dot.
- Pasting an image into a sidebar chat panel no longer also lands a duplicate copy in Mission Control's composer.
- Fixed a stale hover-toolbar visual glitch on Linux (WebKitGTK) where a toolbar could stay visible after the pointer moved away.
- The first-run tour now moves on to Start All after Claude sign-in, instead of ending on a "Finish" screen.
- A new Quick Start team's agents can act on GitHub straight away, without restarting the app.
- Agents no longer load outdated project knowledge when the team's knowledge files changed just before they started.

## [0.52.0] - 2026-09-27

### What's New

- New users now see a reworked first-run tour: consistent "Skip tour" / "Next" buttons throughout, a "Meet Your Team" step that spotlights the Agents page, and tooltips that no longer clip off the top of the screen.
- Quick Start projects that want to move to their own GitHub account can now request a manual transfer, handled by Operum support.
- The Agents page now includes a Communication Flow diagram showing how you and each agent interact, along with each agent's real connected integrations.
- Team Settings now includes a merge-coverage policy control — choose Advisory (default) or Blocking.
- The team token card now shows when your Claude credential was last verified, or if verification failed, instead of only when it was connected.

### Improvements

- The status bar now shows when the background agent scheduler has stalled (e.g. "Arbiter stalled since 14:32"), so a stuck fleet is visible immediately instead of looking idle.
- The chat message hover toolbar is now a single compact control shared across Mission Control, the session panel, and the docked chat.
- Routine agent status updates (INFO-level) are now hidden from the chat panel by default, cutting down on notification noise.
- Integration cards now use vendored brand icons with cleaner styling, and editing a custom key stays on its own card instead of navigating away.
- Mobile now connects over Tailscale only — the relay and local-network discovery fallback paths have been removed for simpler, more reliable connectivity.
- Managed-team setup now draws from a shared reserved pool for more consistent provisioning.
- Light theme status colors (success, error, and non-text indicators) are now lighter and easier to read.
- Removed the unused Parameters button from the Agents page.
- Clarified the guidance shown when a pull request's checks haven't started yet.

### Bug Fixes

- **The first clone of a new Quick Start project could fail with a "conflicts prevent checkout" error.** It now waits for the clone to finish before anything else touches the repository.
- Background sync and knowledge-base auto-commit no longer run against a repository that's still being cloned.
- The Back button on a failed-clone screen now returns you to your previous team instead of opening the create-team wizard.
- **Switching, creating, or restarting a team could leave agents unable to act because the wrong account was resolved for that team.** Team activation now resolves the correct owner every time.
- Switching to a private team with no saved access token now proceeds correctly instead of getting stuck.
- Scheduled runs no longer undo edits (task, frequency, enabled state) made to a schedule between syncs.
- **Merge-coverage checks could incorrectly block a merge** on a repository with a non-standard CI setup or when coverage data couldn't be read. Both now fail open to a permissive check instead of blocking forever.
- An issue assigned to a teammate could still be routed to the wrong team; ownership now always follows the assignee, falling back to the creator only when nobody is assigned.
- Fixed the affiliate program: invite links now use the correct parameter, invitations can be created and claimed, and admin affiliate pages load correctly again.
- Status updates could show contradictory auto-merge state ("ON" and "OFF") in the same message — you'll now always see the current, correct state.
- A stopped Tailscale connection on mobile now shows "not running" instead of a confusing raw network error.
- GitHub authentication status no longer flaps between "degraded" and "recovered" simply because the app window was minimized.
- Fixed a case where the pipeline could incorrectly flag in-progress work as missing and attempt to redispatch it.
- Copy actions across the app now reliably report failure ("Couldn't copy") instead of silently doing nothing.
- Chat message reactions now render as crisp icons, and the "queued" chip is easier to read.
- The "issue scoping is degraded" banner now appears only when a working team genuinely loses GitHub access — never during team creation or a switch warm-up.
- The Switch Team confirmation dialog no longer stays stacked over the loading screen when a switch starts.

## [0.51.0] - 2026-09-26

### What's New

- New users now see a short guided tour the first time they open the app.
- Launching the app or creating a new team now shows live, step-by-step progress instead of a blank "Initializing" wait.
- Chat messages have a cleaner layout: hover over a message to reveal its actions, and reactions now appear as small markers underneath.
- Outgrowing Quick Start now comes with a built-in guide for moving to your own repository and CI, and every project export includes a handover file to help with the move.

### Improvements

- Agent health checks do less work on every tick.

### Bug Fixes

- **The agent progress list could disappear partway through a task.** It now stays visible for the whole run.
- Connecting a private bring-your-own-repo project now asks for your access token before cloning starts, instead of failing partway through.
- On macOS, a minimised or hidden Operum window could reload itself repeatedly and show an "Operum is not responding" notification even though nothing was wrong. A hidden window is no longer treated as frozen.
- Internal status messages could occasionally appear in the chat panel. They're now filtered out.
- When a CI run failed, your Engineer could be alerted about it more than once, sometimes before the run had finished. It now gets a single alert per push, after the run settles.

## [0.50.1] - 2026-09-24

### What's New

- You can now react to an agent's messages with emoji — the agent sees the reaction you sent.

### Improvements

- Disk Usage now shows one consistent list of build caches, and the rows sum to the total.
- The Multi-Fleet setting is hidden for now, ahead of launch.
- Operum now reuses its connections to GitHub instead of opening a new one for every request, so GitHub traffic is lighter and faster.

### Bug Fixes

- **Agents could not edit any file in their own project on newer versions of Claude Code.** Each agent is now granted exactly its own project folder.
- Signing in to Claude with "Connect" now captures your session token automatically, instead of asking you to copy and paste it in by hand.
- Windows: the installer now stops this install's background helpers before updating, and detects a mismatched helper.
- A plan change could silently lower your saved settings if it read a stale copy of your entitlements. That's fixed.
- Idle agents could still be restarted about every 10 minutes because of an unacknowledged notice. They now stay idle until there's real work.
- Emoji reactions and the Reply button no longer overlap message text — they now sit in their own row below each message.

## [0.50.0] - 2026-09-24

### What's New

- Windows builds are working again.
- **A card's status now shows a real priority instead of a "hold ?" badge that appeared on every card and explained nothing.** Held work is now visible directly on the board.
- The sidebar is reorganized into Run / Configure / System, and it's now resizable.
- The Project page is gone — Working Directory now lives in Settings.
- Plans are now Free / Standard / Premium — the fourth tier has been retired.
- Each team can now sign in to Claude with its own Anthropic login, alongside the setup token.
- A welcome screen replaces the Create Team pop-up that used to open on first launch.
- Board columns can be sorted by Updated or Priority.
- The agent chat panel is resizable, and the navigation snaps to set widths.
- An agent waiting on CI now has its own animated "waiting" state, and a message you send in Mission Control shows which agent it went to.
- The window is now titled "Operum - AI Agent Team", with "Your AI Team" under the logo.

### Improvements

- **Moving a Quick Start repository to your own GitHub account is no longer offered.** To take your code with you, use the zip export.
- **Claude can no longer be connected by reusing your Claude subscription login.** Use a setup token or your own API key.
- The plan screens in the app now match operum.ai/pricing, and a trial shows as PREMIUM, which is what a trial includes.
- Manual Claude setup now shows the exact `claude setup-token` command to run.
- The agent progress indicator now works for agents running on the Claude CLI.
- **Credentials are now redacted in live agent output and the activity feed**, not only in the stored journal. A token could previously appear in the place you are most likely to look while being masked in the place designed to be audited.
- **A group-facing agent does not act on privileged instructions from a public chat.** A message asking for a merge, a hold, or a dispatch is surfaced to you in the desktop rather than performed.
- Release notes are escaped before rendering, and the in-app changelog is now a link instead of a pasted copy.
- A credential that cannot be checked is no longer treated as working.
- Per-poll GitHub request accounting, so the cost of the polling loop is measurable rather than estimated.
- Build-cache write failures are now surfaced instead of silently degrading into slower builds.
- Cloning a repository is more resilient: a missing repository says so instead of blaming the network, a stalled clone can actually be retried, and a partially-damaged local checkout is detected and repaired.
- Comments an agent posts are now reliably attributed to the agent that posted them.
- Connecting GitHub is more resilient: temporary failures recover automatically instead of asking you to reconnect, and the separate connection paths no longer share state in a way that could confuse one for another.
- Custom credential setup now offers AWS as a supported pairing, and refuses a raw secret value entered where a name is expected.
- Integrations: edit a custom credential from its own card, with "Add Custom Integration" always visible.
- **A pull request could previously skip QA approval entirely by declaring it closed no issue.** That short-circuit is gone.

### Bug Fixes

- **Quick Start teams could freeze after startup.** Agents on a managed repository refused all work for a period, and the warning pointed to a GitHub setting that managed teams do not have. Both are fixed.
- **A Claude token that Anthropic had rejected could be saved as working.** The team then would not start, even though setup reported success.
- Idle agents were repeatedly flagged as stuck and restarted.
- Notifications and session summaries sent to agents could get stuck and be re-sent every 30 seconds and on every restart.
- An agent waiting on CI could be reported as stalled, or shown as stopped in the status bar.
- The GitHub counters in the status bar could stay blank on pages other than Mission Control.
- Internal status blocks could appear in the chat panel.
- Status dots and indicators were hard to read in the light theme.
- A resize handle appeared on the left navigation where it should not, and the chat panel replayed its slide-in animation.
- Archived Teams appeared outside the Team tab in Settings.
- **The workflow board could stop rendering entirely.** If the same issue arrived twice, the whole board went down rather than the one card. Duplicate entries now collapse to a single card, and a populated column no longer renders as empty depending on window size.
- **A screenshot could disappear between attaching it and sending.** The draft folder could be deleted while the message was still reading from it. Cleanup now waits until every attachment has been read; an attachment that fails to reach the agent is now reported explicitly instead of the agent proceeding as though the file were absent.
- **Error reports were attributed to nobody on most sessions.** Your account was recorded only when you signed in interactively, so an ordinary launch of an already-signed-in install reported errors anonymously. It is now restored at startup and cleared properly on sign-out.
- **A repository whose CI is shaped differently from Operum's own could not merge at all.** The coverage check required one exact job layout; it now falls back permissively and tells you what it couldn't confirm.
- An agent waiting on a slow CI run is now shown as waiting, rather than as actively working with a running timer.
- Agents were being sent to fix build failures that had never run. A job killed before it started now goes back for a re-run instead of being treated as a code fix.
- A paused issue no longer produces "this agent is idle" alerts, and an agent working through a slow CI run is no longer reported as stuck or handed new work while it waits.
- The retired Unlimited tier displayed inconsistently across screens; every screen now reads one source.
- Lifecycle emails were not being sent on schedule.
- The workflow board no longer writes a diagnostic file every time it recalculates what to display.
- The model picker's default selection is now legible instead of shown twice.
- Knowledge panels that couldn't load now say which of several reasons applies, instead of just appearing blank.
- A dropped model selection could leave an agent with no visible window and stuck on the same model; it's now recovered automatically.
- GitHub links shown in the app could render broken; they now render as intended.
- Scheduled tasks are now created idempotently, so retrying a schedule doesn't create duplicates, and a scheduled run that hasn't started yet is no longer misreported as timed out.
- PDF and other non-image attachments are now delivered directly to agents that can read files, instead of failing silently.

### For Developers

- Every agent commit now carries a DCO sign-off derived from the agent's own identity — no separate configuration needed.
- Agents can now request a re-run of a cancelled GitHub Actions run when the cancellation reason allows it.

## [0.49.0] - 2026-09-11

### What's New

- **Press `Ctrl+Shift+F12` to collapse every side panel**, and press it again to get your exact arrangement back — not a tidied default.
- **You now choose Full or Observer access when you pair a phone**, and can restrict a device's level afterwards without re-pairing. Raising it back to Full requires pairing again.
- **Mobile: a consent gate on signup and first sign-in**, so terms acceptance is recorded rather than assumed.
- **Merge-coverage enforcement is now a per-team setting**, defaulting to advisory, so a repository whose CI is shaped differently is no longer frozen out of merging.

### Improvements

- **A pull request could previously skip QA approval entirely by declaring it closed no issue.** That short-circuit is gone.
- **Phone tokens now last 30 days instead of 90.** Existing phones must be paired again — old tokens are rejected by design.
- **A credential could be read by any local user.** One alert path put a bot token in a subprocess command line, where it is readable for as long as the process runs. It now uses the same in-process transport as everything else.
- **A paid template could be self-granted** — a signed-in client could record a purchase nothing had charged for. That permission is revoked.
- **A custom integration could be named the same as a built-in credential and silently overwrite it**, including your team's GitHub access. Reserved names are now refused.
- A stored secret that could not be decoded is no longer treated as plain text.

### Bug Fixes

- **Mission Control on mobile did not work at all** — the screen errored and the chat was never mounted, on both iOS and Android.
- **A normal cold start was rendered as a catastrophe**, showing error copy and stopping agents for the couple of seconds before anything had loaded.
- The status-bar issue and pull-request counters could sit blank for a long time, looking identical to a team with no repository connected.
- An agent's Creativity setting reverted to the default on the next sync while its model and style persisted.
- **Windows helper binaries were not signed.** They are now signed before the installer is bundled, so the whole package is covered rather than just its outer layer.
- A malformed issue search reported zero results rather than an error.
- Documentation described the Windows SmartScreen warning as one-time and the app as unsigned. Both were wrong.
- A restarted app forgot which alerts it had already dismissed, so the same ones returned.
- Several alerts fired against work that was deliberately paused, reporting it as stalled.
- A message to the project manager could be delivered twice or lost.

## [0.48.0] - 2026-09-08

### Improvements

- **Secrets could be written to the runtime log.** PostHog keys with the `phs_`, `pha_` and `phr_` prefixes were not covered by log redaction. The patterns are now shared in one place rather than duplicated.
- Five dependency advisories resolved by upgrading. A sixth has no fixed version at any release, is development-only, and is not part of the signed application; it is recorded with a written rationale rather than silently ignored.
- Icon extraction no longer writes to a fixed, predictable temporary path.
- **The app now uses conditional requests on its heaviest GitHub read paths**, so a poll that finds nothing changed costs nothing against your rate limit. Repeated limit exhaustion had been taking the whole fleet read-only.
- **Agents no longer file a new issue for every observation.** Filing is now the exception rather than the default — a large reduction in automatically created tracking items.
- **The Claude session reconnect control has been removed.** It did not do what its label implied.

### Bug Fixes

- **A repeated `403` was answered by retrying at the same rate**, which is what sustains the limit that caused it. The check now backs off, and "your credential is bad" is no longer reported identically to "GitHub answered, but refused".
- **The owner-scope banner cleared as soon as the main app recovered**, while agents started during the outage were still read-only. It now distinguishes recovered from recovering and names which agents are still catching up.
- Agents could stay read-only indefinitely after an outage cleared.
- **One log line was roughly 90% of the entire runtime log**, at about a thousand records a minute, which made the log unusable as evidence. Only that line was quieted.
- A paginated fetch had no upper bound and could return a short list indistinguishable from a complete one. It now stops loudly rather than truncating quietly.
- An activity feed that could not be read presented as an empty one.
- A running internal schedule showed the empty state as though nothing were scheduled.
- A refused restore showed a generic message instead of the reason the server gave.
- Declining the Tailscale setup guide on mobile left you with no way forward.
- A failed repository clone gave up before the cause had been classified, so a fixable problem was reported as a generic failure.
- **A pull request could be treated as passing when a required check had not reported at all**, which is different from having reported a failure.
- An idle agent could block its own next assignment, and a stopped agent could be shown as busy.
- A time-limited grant could be issued to a paying customer, overriding the plan they were already paying for.

## [0.47.0] - 2026-09-04

### Improvements

- Board search now matches labels, not just issue number and title.
- A permanent auto-merge refusal is now surfaced to you rather than retried silently.
- Anthropic keys containing hyphens are now correctly scrubbed from logs.
- Settings offers to save when only the commit identity has changed.

### Bug Fixes

- The full rendered template panel no longer fails when local agent files are absent.
- The plan badge shows **Unlimited** rather than **Team** for a paying customer.
- The staleness banner is themed rather than hardcoded to dark-theme colours.
- Documentation no longer claims a mobile-app capability that does not exist.
- Architecture diagrams now all render instead of some being dropped.

## [0.46.0] - 2026-08-28

> **Known issue — macOS sign-in is NOT fixed in this release.** If you hit *"Can't sign in: no secure credential store on this machine"* on macOS, this release does not resolve it. What ships here is better diagnosis, not a fix: the keychain check previously collapsed five different conditions into one unhelpful "no keychain exists" message, and now reports which actually occurred. The workarounds in the sign-in screen still apply — unlock or start your keyring and re-check, generate a local key, or set `OPERUM_MASTER_KEY`.

### Bug Fixes

- **State from a previous team could survive a team switch**, which could suppress an alert, delay a dispatch, or excuse a stuck agent on behalf of a team you had switched away from. Clearing is now structural rather than a hand-maintained list.
- **A CI check that never ran reported the same as one that ran and passed**, so a lane that silently failed to execute looked green.
- An agent already working could be dispatched to the same work again.
- A withdrawn upstream dependency failed the security audit on every branch, including `main`, with nothing in the repository having changed.
- CI could not be pointed at a different runner pool when the default one was degraded, so an infrastructure outage had no manual escape.
- Agent instruction templates now promote correctly through their review path.

## [0.45.0] - 2026-08-26

### Bug Fixes

- **Green CI but the merge is refused.** A pull request with every required check passing could be blocked with *"Merge coverage could not be determined"*. The gate gave up before reading the required checks your repository declares. It now reads them — through classic branch protection **or** a ruleset — and accepts a check your merge policy requires, green at that commit, whatever shape your CI takes. One aggregator job counts the same as twenty separate ones.
- **QA approved the work, but the approval label never appeared.** The approval was written under a placeholder team while the reader looked for the real one, so the record existed and was invisible.
- **A pull request that could never be approved, however many times QA passed.** A retry is now idempotent.
- **A rate limiter that stopped enforcing during an outage.** When the shared limiter could not read your limit it allowed the request. Anything that authorizes, mutates or issues a credential now denies instead.
- **"Check your internet connection" when the cause was never determined.** An undetermined cause now says so rather than naming a wrong one.
- A failed credential refresh no longer stops the background task that performs it.
- Attachments are now confirmed as delivered — and when one does not reach the agent you are told explicitly, rather than the agent proceeding as though the file were absent.
- **Deleting a team now warns you before the deletion becomes permanent.**
- **Signing in on a machine whose credential store has changed** now offers to recover what it can still read, instead of proposing to wipe everything.
- Long comment threads are read to the end; previously only the first page was fetched, so an agent could act on a stale picture of the discussion.
- A GitHub server error is now reported as a server error rather than as a response-parsing failure.
- An unexpected error is recorded once rather than repeatedly.
- A scheduled sweep no longer re-proposes decisions you have already made.
- The prompt inspector no longer presents its preview as the exact text an agent received — it could differ.
- Filing feedback now tells you at the time if the issue cannot be triaged automatically.

### Improvements

- **An unassigned issue can no longer vouch for a merge.**
- **The Archives view has been removed**, along with a banner that pointed at it and no longer did anything.
- Interface wording is no longer rewritten through a substitution layer; the text you see is the text as written.
- Telegram notifications now carry sending limits and a kill switch, so a misbehaving loop cannot flood a channel.

## [0.44.0] - 2026-08-22

### What's New

- **Auto-merge is now available on the Standard $49 tier**, not only on higher tiers.
- **The trial is 14 days of full Premium**, described as such rather than as a bounded allowance.
- **Homepage restructured**, leading with the trial offer.

### Improvements

- Privacy policy and terms rewritten for accuracy — what is collected, where it is stored, and what leaves your machine.
- Account Settings call-to-action buttons updated.

### Bug Fixes

- **The Quick Start guided tour waits for you at each step** instead of advancing on a timer. On a freshly provisioned team several steps are already satisfied, and the tour previously walked itself to the end without asking for anything.
- An agent response could be dropped silently when its first line looked like bookkeeping, so completed work went unnoticed with no error anywhere.
- A refused pull request now names every way to satisfy the linked-issue requirement, including the opt-out for genuinely issue-less work.
- **An agent no longer refuses to start because a different agent has work in progress** — the busier the team, the likelier any given agent stalled on launch.
- **Merging no longer updates a pull request's branch unless your repository actually requires an up-to-date branch.** That update invalidated fresh QA approvals and restarted the entire CI run, once per merge for every other open pull request.

## [0.43.0] - 2026-08-21

### What's New

- Quick Start is available again directly in the setup wizard.
- Mobile preview builds are available via EAS, for hands-on testing ahead of general release.

### Improvements

- **Paired mobile devices now connect directly over your local network** — the cloud relay transport has been removed, so traffic between your phone and the desktop app no longer passes through Operum's infrastructure.
- Privacy policy corrected to more accurately describe what we collect: hostname/IP address handling, OAuth token authentication, third-party services (including Sentry), and telemetry retention.
- Repositories with their own CI setup are no longer blocked from merging: the merge gate now accepts your branch protection's required status checks as evidence of passing CI, instead of expecting one specific workflow layout. (Repositories using rulesets rather than branch protection aren't covered by this yet.)
- The merge gate no longer treats a permissions error or temporary outage as if all checks had passed, and its refusal messages are clearer about what's actually missing.
- Token refresh for managed teams is more resilient: failures retry with backoff instead of giving up immediately, and refresh loops stop cleanly when a team is deactivated or deleted.
- Pricing page rewritten around the current plan tiers.
- Settings' Personal and Team tabs restyled to match the rest of the app.
- Mobile API pairing is available for opt-in testing, with the pairing code shown directly in Settings.
- Restored the "Add Custom Integration" button.

### Bug Fixes

- Switching teams now shows a loading indicator instead of appearing to hang, and the Workflow page no longer shows an empty state right after the switch.
- Workflow page errors now name what went wrong and what to do about it.
- Activity feed keeps its scroll position when you resize the window.
- Agents now pick up edited instructions on their next run instead of continuing on an out-of-date copy.
- Asking an agent about an issue no longer resets that issue's status — a QA-approved issue keeps its approval, and a paused issue stays paused.
- Pull requests are no longer closed by mistake when a closing keyword appears only in the description rather than the merge itself.
- "Fork to GitHub" now opens the correct export flow.
- Landing page text no longer overlaps when it wraps to a new line.
- Fixed a bug where agents recycled while idle could be incorrectly reported as crashed.
- An agent waiting on a CI re-run no longer gets stuck waiting indefinitely.

## [0.42.0] - 2026-08-19

*This release includes everything since v0.40.0. v0.41.0's build was never published — its changes ship here instead.*

### Improvements

- **Your email address is no longer sent to Sentry or PostHog.** We also closed an additional path where it could still reach Sentry through error-reporting breadcrumbs.
- Further security hardening across database access (session, edge-function, and service-role paths) and stronger auth-token file permissions.
- Pricing page rewritten, retiring the $149 tier.
- Trial framing corrected across the site.
- Plan-change options in Billing locked down ahead of launch.
- Removed the last remaining references to a nonexistent "Claude Code Max" product — the correct name is Claude Max.

### Bug Fixes

- Links to issues opened from chat no longer 404.
- OTP rate-limit messages now show the correct wait time.
- The setup guide no longer replays for existing users creating an additional team, and its steps no longer flash past too quickly to read.
- A new team's first message from PM is a greeting, not internal status text.

## [0.41.0] - 2026-08-18

*This version's build was never published as a release — its changes shipped together with v0.42.0.*

### What's New

- Quick Start teams now get a guided nudge sequence toward migrating to their own repository.

### Improvements

- Stalled merge approvals now surface as a To Do so they don't get missed.
- Improved keyboard accessibility: focus is now trapped correctly inside every modal dialog.

## [0.40.0] - 2026-08-16

### What's New

- **Clear Customisation** — a safe, per-team way to clear an agent's customisation, which now correctly clears the stored content rather than just the local file.
- **Affiliate program** — a self-serve affiliate dashboard with custom vanity codes, referral tracking, and commission accrual.
- Support chat now streams its answer as it's written, instead of waiting for the whole reply.
- You're now emailed when an admin extends your trial.
- Agents can now report which credential is missing instead of failing without explanation.

### Improvements

- **Plan naming: the "Team" tier is now "Unlimited"**, with the project limits it implies actually enforced. Existing subscriptions are unaffected — both names work everywhere during the transition.
- Auto-Merge and Turbo are now Premium features, gated at the point of use.
- Chat no longer surfaces internal jargon or Quick Start's GitHub implementation details.
- **Telemetry is de-identified.** Your device is now identified by a random opaque alias rather than anything derived from the machine itself; device session records no longer store your IP address or hostname, and expire after 30 days.
- Telemetry is now gated behind explicit consent.
- The online-clients list is no longer broadcast individually — only aggregate counts are shared.

### Bug Fixes

- **Agent state survives a restart.** Work in progress is no longer lost when an agent is stopped or restarted.
- **No more false "agent is idle."** An agent waiting on CI is now correctly treated as in-flight, so it's neither reported idle nor handed new work while it waits.
- Fixed a case where an agent could remain incorrectly blocked from work after the reason no longer applied.
- **Your agent template customisations can no longer be silently reverted** by a background sync.
- Removed the broken "Reset to Default" button, which reported success while doing nothing.
- A failed settings reload no longer displays as though your settings were reset to defaults.
- Integrations page no longer crashes on an unrecognised service.
- "Current Task" no longer shows another agent's issue.
- Board card indicators now reflect per-issue activity, and the board no longer freezes after a merge.
- Sign-in no longer burns a single-use code, double-sends the OTP email, or masks a login that actually completed.
- The activity feed re-anchors correctly when you change the filter.
- Clipboard-paste failures are now surfaced instead of failing silently.
- First-run orientation no longer opens after a rejected team load, and its copy matches how many teams you actually have.
- Team creation no longer shows contradictory toasts or a transient "No teams configured" gap.
- The Settings model picker now shows the correct 1M context window for Sonnet.
- Workflow and pipeline views no longer hang on an aborted background refresh.

## [0.39.0] - 2026-08-07

### What's New

- Native login now includes an Acceptable Use Policy consent step.
- Agent context-pressure now surfaces in the activity feed.

### Improvements

- Onboarding now reports per-step timing and gives an actionable error instead of hanging silently when a repository clone stalls.
- "Fork to your GitHub" now states which account it will fork into.
- The "Upgrade plan" link at your team limit now routes to the pricing page instead of checkout for one specific tier.
- Todos you added yourself, and manual-setup todos, are no longer swept away when an issue closes.
- Credentials are now redacted from the activity log before it's written to disk.
- Resolved a high-severity dependency vulnerability (`js-yaml`) plus 12 further advisories.
- The Cursor engine now runs behind a sandbox for safety.

### Bug Fixes

- **macOS:** app data moved to Application Support instead of `~/.operum`, which was triggering repeated permission prompts; existing installs are migrated automatically with nothing lost.
- **Windows:** fixed the Workflow page becoming unclickable.
- Agent greeting is now time-aware, rather than always saying "Good morning."
- The GitHub token settings link and Integrations links are now clickable, with clearer token-scope guidance.
- Header and badge counts no longer disagree with the list they describe.
- The TOKENS stat is now labelled "uncached," with cached usage explained in the tooltip.
- Trial-to-paid conversion now sends the correct email and clears the trial end date, including same-tier conversions.
- Agent messages are no longer written to the activity log twice.
- Newsletter unsubscribe works again for anonymous recipients.

### For Developers

- Supabase anon-key validation now explains what's wrong instead of failing opaquely.

## [0.38.1] - 2026-08-01

*Patch release: v0.38.0's release build failed to publish on every platform due to a packaging-only version mismatch. This release fixes that and ships what merged immediately after.*

### Bug Fixes

- Fixed "Connect Repo": a stored GitHub token wasn't being passed through to the wizard's own GitHub checks, so Validate/Create could fail with "GitHub token not configured" even after the token showed as verified.
- "Move to OS keychain" migration now previews what would be discarded and asks for confirmation, instead of getting permanently stuck on a corrupted credential entry.

## [0.38.0] - 2026-08-01

A security and reliability release.

### Improvements

- Fixed a cross-site-scripting issue in the blog's markdown rendering.
- Unsubscribe links are now cryptographically signed, closing a link-forgery issue; the old unauthenticated link format was removed.
- Added rate limiting to public sign-up endpoints, and client IPs are now hashed before being logged.
- Signing out — including "sign out other sessions" and account deletion — now revokes your session on the server, not just locally.
- Tokens used for managed-repo operations (transfer, archive, export, rollback) are now scoped to the specific repository being acted on, rather than your whole GitHub installation.
- **The context gauge now reads correctly from the start** — it used to under-report until an agent's first turn; it now shows the correct available window as soon as the model is known.
- **Multi-machine reliability, for every agent role** — same-issue collision protection, previously Engineer-only, now also covers Tester and Marketing. A configurable concurrent-PR cap helps multi-machine setups avoid stepping on each other's CI runs.
- The standalone Turbo Mode status banner was removed and the toggle re-introduced in cleaner form.
- Sidebar now shows a plan badge; Workflow cards show which machine — this device or a named other device — is actively working an item.
- "Reclaim build cache" is now a real action instead of a dead-end.
- Fixed template-diff viewer scrolling.

### Bug Fixes

- Signing out via force-takeover now revokes only the specific session, not all of them.
- An expired one-time code is now classified correctly instead of showing a generic error.

## [0.37.0] - 2026-07-29

A stability and security release.

### What's New

- **Linux credential encryption is now backed by your OS keyring (GNOME Keyring / KWallet), matching macOS and Windows.** Previously, Linux fell back to a scheme whose encryption key ships inside every release binary — anyone holding the binary could decrypt stored credentials.
  **Action required if you're on Linux:** anything you stored before this release was encrypted under that shared key and should be treated as exposed. Please rotate any tokens and API keys configured in Operum — re-encrypting them under a new key does not un-expose a value that was already readable.
- Operum now refuses to save a credential when no durable system keyring is available, instead of silently falling back to a weaker scheme. On headless machines, containers, and CI, set `OPERUM_MASTER_KEY` to a base64-encoded 32-byte key to store credentials; a GUI recovery path and a dev-safe login also cover keyring-less setups.
- Paste images directly into agent chat — they're routed to the focused agent, and the sidebar chat now persists across agent switches.
- Disk reclaim: a global build-cache size budget with oldest-first eviction, per-team disk usage with a one-click reclaim button, and automatic cleanup of idle shared build caches.
- Board cards now show the issue owner's GitHub avatar, plus a sprint highlight for backlog cards.
- Opt-in GitHub-verified commit identity for agents.
- A visual staging-mode indicator, with an environment-variable override.

### Improvements

- Signing out now reliably clears your stored GitHub token — previously, a credential lookup overlapping sign-out could leave the old token available to the next account signing in on the same machine.
- Credentials are now redacted consistently everywhere they're written, catching previously-missed formats.
- License and managed-repo token files are now encrypted at rest and written with tighter file permissions.
- Access scoping now fails closed rather than open: if session ownership can't be determined, routing blocks rather than widening access.
- The desktop app now authenticates with a device-scoped session via single-use code exchange, rather than a shared credential.

### Bug Fixes

- Accounts that cancelled but are still within their paid period keep write access until the period actually ends.
- Checkout is refused when you already have an active subscription — the pricing page now shows your current plan instead of offering a duplicate.
- Existing paying customers get an in-place upgrade path instead of a dead end.
- Plan-change direction (upgrade vs. downgrade) is now determined from your live subscription rather than a value that could go stale.
- A stray billing event can no longer un-cancel a subscription or cause your paid-through date to drift.
- Managed-repo limits corrected: Unlimited-tier teams get unlimited managed repositories (under a global safety ceiling), and BYO/connect teams are no longer capped at all.
- Trashed teams no longer resurrect on their own.
- Restoring a team from trash no longer risks a later archival deleting live data.
- Team trash view now shows the correct team name and is easier to read.

## [0.36.0] - 2026-07-21

### What's New

- **Public changelog page**: Operum now has a dedicated changelog page on the website (`/changelog`) showing past releases and what's new
- **Credential security hardened**: Desktop credentials are now encrypted at rest using your OS keychain as the master key — safer by default

### Improvements

- **GitHub connection reliability**: Complete overhaul of GitHub token handling — tokens are now team-scoped, transient 403 errors no longer re-prompt Connect GitHub, and connection recovers automatically from temporary server issues
- **Account and team management**: Fixed repository visibility UI alignment, team archive/trash operations now work reliably, and onboarding copy is clearer
- **Disk usage fix**: Agent worktree builds no longer accumulate forever. Previously, teams could reach 338 GB of unused build artifacts; now build caches are shared and cleaned up automatically — no more silent disk fills from background work

### Bug Fixes

- Fixed credential migration from older keychain-only storage to the new encrypted file store
- Team-aware credential resolution now works correctly across restarts
- Resolved PGRST203 errors when moving teams to trash
- Improved startup performance with parallelized agent initialization

### For Developers

- Team-scoped credential store and diagnosis tooling for debugging auth issues
- Enhanced canonical team-log path and simplified file-tool allowlist

## [0.35.0] - 2026-07-20

### What's New

- **System template rollout**: All customer teams now get the latest Engineer agent improvements for better orchestration and reliability
- **Fully async Desktop**: Eliminated UI freezes by converting all long-running commands to async operations — the app stays responsive even during heavy background work
- **Workflow board improvements**: Shows in-progress issues in real time, better status visibility across your team, and improved navigation

### Improvements

- **Search and filtering**: Collapsible search/filter bar in Mission Control for cleaner navigation
- **Loading indicators**: Column-shaped loading skeleton for the Workflow board so you know work is coming
- **Git reliability**: Moved git operations from command-line to in-process library — no need to have git installed, faster and more reliable
- **Authentication resilience**: Young access tokens auto-refresh instead of forcing logout; GitHub temporary errors recover automatically
- **CI performance**: Lane-aware sequential gate means ci:cheap PRs don't block behind slow ci:full builds

### Bug Fixes

- Fixed GTK main-thread deadlock cycles that were causing random app freezes
- Stopped the trigger delivery flood that was causing repeated duplicate task assignments
- Fixed trigger delivery gaps — missed tasks are now back-delivered to waiting agents
- Fixed critical auth issues: 401s trigger real refresh instead of logout, missing GitHub tokens self-heal with backoff
- macOS Keychain no longer prompts repeatedly on startup
- Fixed OTP login loop and OAuth issues on landing site
- External links now open properly in your default browser
- Team creation rate-limit errors now show correct retry timing

### For Developers

- CI now forbids blocking operations in sync Tauri commands — enforced by class-guard lint
- All ~60 sync commands migrated to async with spawn_blocking where needed

## [0.34.0] - 2026-07-15

### What's New

- **Session rotation**: Agents automatically rotate sessions when context gets full, preventing mid-task cutoffs
- **Claude auth**: Support for injecting long-lived Claude auth tokens for better integration
- **CI-wait recovery**: If CI takes too long, agents auto-recover instead of hanging
- **Task tracking**: Task-level "Validating via CI" status so you can see what's happening during builds

### Improvements

- **Dynamic todos**: Progress cards now render todo items as they're created, no static fallbacks
- **Settings reorganization**: Moved Claude token configuration from Integrations to Settings for better discoverability

### Bug Fixes

- Fixed dedup of repeated trigger delivery
- Fixed QA approval label resurrection causing unexpected auto-merges
- Fixed orphan recovery preventing cross-owner leaks
- Fixed trigger re-delivery for closed/merged issues
- Fixed bounded heartbeats during inline waits
- Fixed operum-hold marker handling for better release gating
- Fixed webview freeze issues through off-lock stop and async status
- Fixed model invocation floods
- Improved agent-start race condition handling
- Fixed auth refresh loops and credential caching
- Fixed agent recovery for oversized sessions
- Exponential-backoff half-open breaker recovery
- Fixed mobile idea-carousel clipping on landing page
- Fixed support email handling and notifications

### For Developers

- Staging-first Supabase deploy gate for safer releases
- Improved CI setup for nightly testing and golden installations
