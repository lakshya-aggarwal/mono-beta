<div align="center">

# Mono

**A calm place for your projects, tasks and notes. Your work is kept on your Mac.**

[**Download the latest beta**](https://github.com/lakshya-aggarwal/mono-beta/releases/latest) · [Report a bug or share an idea](https://github.com/lakshya-aggarwal/mono-beta/issues/new) · [What's new](https://github.com/lakshya-aggarwal/mono-beta/releases)

<picture>
  <source media="(prefers-color-scheme: light)" srcset="media/today-light.jpg">
  <img alt="Mono's Today screen: a Daily brief, Focus streak, Project progress, Due today and Habits (from an earlier beta) arranged as widgets" src="media/today-dark.jpg" width="900">
</picture>

<sub>Screenshots are from an earlier beta. Habits have since moved out of Mono.</sub>

</div>

Mono (The Mono System) brings Boards and Notes together in one quiet app. Group them into Projects, see what matters on a Today screen you arrange yourself, and keep your notes as plain Markdown files on your own disk. No account is needed; signing in is optional, and nothing syncs yet.

> [!NOTE]
> Mono is in **public beta**. It is stable enough for daily use, but keep a backup of anything important, and please [tell us](#feedback) when something feels off.

## Contents

- [Install](#install)
- [A tour](#a-tour)
  - [Today, arranged your way](#today-arranged-your-way)
  - [Projects](#projects)
  - [Boards](#boards)
  - [Notes](#notes)
  - [Written on your Mac](#written-on-your-mac)
  - [Everything else](#everything-else)
  - [Connecting an AI tool](#connecting-an-ai-tool)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Your data and privacy](#your-data-and-privacy)
- [Updating](#updating)
- [Feedback](#feedback)
- [Known limits](#known-limits)
- [FAQ](#faq)

## Install

**You need** a Mac running macOS 12 Monterey or later. The on-device writing features need macOS 26 with Apple Intelligence turned on.

1. Download `Mono-<version>-macos.zip` from the [latest release](https://github.com/lakshya-aggarwal/mono-beta/releases/latest).
2. Open the zip and drag **Mono** into your **Applications** folder.
3. Open it. The beta is not notarised by Apple yet, so the first time macOS may say it cannot check the app:
   - open **System Settings > Privacy & Security**,
   - scroll down to the message about Mono,
   - choose **Open Anyway**, then confirm.

You only do this once. After that, Mono opens like any other app.

> [!IMPORTANT]
> **On a work Mac** managed by your company, Open Anyway may be missing or greyed out, because only notarised apps are allowed. Ask your IT team, or use a personal Mac for the beta.

### First run

- **Choose a Notes Folder** in **Settings > Notes Folder**, and every Note becomes a Markdown file there.
- **Bring notes in** with **Settings > Import Folder**, or by dragging a folder of Markdown files onto the window. You see what it holds before anything is written, and importing it again makes no copies.
- **Start a Project** from Flow with **New Project**. It comes with a Board and an Overview.

## A tour

### Today, arranged your way

Today is a grid of widgets. Keep the ones you use, drop the rest, and drag them into the order that suits your morning. Choose **Edit Today** from the View menu, or press and hold any widget.

Each widget can be resized and customised: pick which Board or Project it follows, how many rows it shows, its title and its tint. Widgets you can add:

| Widget | What it shows |
| :-- | :-- |
| **Daily brief** | Two sentences on your day, written on your Mac |
| **Due today** | Cards due today, overdue ones first |
| **Up next** | What is still open, by due date or by priority |
| **Day timeline** | Today by the clock: timed cards and reminders, with a line for now |
| **Week ahead** | The next seven days and what is due on each |
| **Project progress** | A Project's Boards and how much of each is done |
| **Project digest** | A Project's week, written on your Mac |
| **Board glance** | One Board's columns at a glance |
| **Upcoming reminders** | The next reminders to fire, and what they are for |
| **Done today** | What you finished today |
| **Recent notes**, **Pinned note**, **Scratchpad**, **Tag** | Your writing, a tap away |
| **Quick capture** | A new card or note in one click |

### Projects

A Project holds everything for one piece of work: its Boards, a folder of Notes, and an Overview that says what it is for. The Project page shows how the week went at a glance.

<p align="center"><img alt="The Website relaunch Project page with its Overview, Boards and Notes" src="media/project-dark.jpg" width="820"></p>

### Boards

Boards are simple kanban: columns, cards, priorities, due dates, tags and repeating cards. Drag a card to another column and it springs into place. Drop it in Done and it is done.

<p align="center"><img alt="Dragging a card from one column to another on a Board" src="media/drag-card.gif" width="820"></p>

<details>
<summary>More about cards</summary>

- **Priority** (low, medium, high) and **due dates**, with overdue cards called out on Today.
- **Repeating cards**: complete one and the next appears.
- **Reminders** that notify you, with Complete and Snooze right in the notification.
- **#tags** shared with Notes; open a tag to see everything that carries it.
- **Filter** a Board as you type, and archive what you are finished with. Archive keeps it, and you can restore it later.

</details>

<p align="center"><img alt="The Launch Board with To Do, Doing and Done columns" src="media/board-dark.jpg" width="820"></p>

### Notes

Notes are Markdown. Choose a folder in **Settings > Notes Folder** and every note becomes a real `.md` file there, so it opens in any editor and backs up with anything you already use. Link notes with `[[double brackets]]`, see what links back, and tag them with `#tags`.

**Linked to-dos** turn a checklist line into a Card on a Board, and keep the two in step: tick either one and the other follows.

<p align="center"><img alt="A note with a checklist, a linked note and a tag, and the Send to board buttons" src="media/note-dark.jpg" width="820"></p>

The **Scratchpad** is always one click away for anything you want to jot down before deciding where it goes.

### Habits

Habits and their reminders left Mono in 0.9.8. Habits you already had stay stored in the app, and **Export Everything** includes your check-ins. The separate habits app is not released yet.

### Written on your Mac

Where Apple Intelligence is available, Mono writes two things for you, entirely on your Mac:

- a **Daily brief** on Today that says what matters first and what can wait,
- a **Project digest** that sums up a Project's week: which cards moved, what got done and which notes changed.

<p align="center"><img alt="A Project digest describing the week's completed cards and edited notes" src="media/digest-dark.jpg" width="820"></p>

With Apple Intelligence, nothing you write is sent anywhere to do this. If you choose another AI provider for them (see [privacy](#your-data-and-privacy)), what they read goes to that provider. Where Apple Intelligence is off, or does not support your language yet, these features stay hidden.

### Everything else

- **Search** everything (notes, cards and boards) with <kbd>⌘</kbd> <kbd>K</kbd>. Add `#tag` to narrow it down.
- **Lists and Trackers**: in the Vault, the arrow beside **New note** also makes a Checklist, Watchlist, Collection or Tracker.
- **Two themes**: High Clarity (light) and Espresso (dark), or follow your Mac.
- **Import** a folder of Markdown notes; **export** your notes, a Board as Markdown, or everything as JSON.
- **Shortcuts and Siri** can open a Project or summarise one.
- **AI tools on your Mac** (anything that speaks MCP, such as Claude Code, Claude Desktop or Cursor) can work with your Projects through a local connection. See [Connecting an AI tool](#connecting-an-ai-tool).

### Connecting an AI tool

1. Open **Settings > AI** and turn on **Let AI tools use Mono**.
2. Choose **Connect a tool**, pick yours and copy its set-up:
   - **Claude Code:** paste the `claude mcp add …` command into a terminal.
   - **Cursor:** paste the block into `~/.cursor/mcp.json`.
   - **Claude Desktop:** paste the block into `~/Library/Application Support/Claude/claude_desktop_config.json`. It needs [Node](https://nodejs.org).
3. Restart the tool.

The connection only listens on your own Mac and needs the pairing token. The tool asks you in Mono before it deletes anything, and every change it makes can be undone from **Settings > AI > Agent activity**. The tool you connect may send what it reads to its own provider.

## Keyboard shortcuts

| Shortcut | Does |
| :-- | :-- |
| <kbd>⌘</kbd> <kbd>1</kbd> to <kbd>⌘</kbd> <kbd>3</kbd> | Today, Flow, Vault |
| <kbd>⌘</kbd> <kbd>N</kbd> | New card, note or Project, depending on where you are |
| <kbd>⌘</kbd> <kbd>K</kbd> | Search |
| <kbd>⌘</kbd> <kbd>,</kbd> | Settings |
| <kbd>Esc</kbd> | Leave Edit Today, close a sheet |

## Your data and privacy

- Your Boards and Notes are stored on your Mac. There are no analytics, and nothing syncs.
- Boards and cards live in a database inside the app's own sandbox. Notes live there too, until you pick a folder in **Settings > Notes Folder**; from then on they are Markdown files in that folder.

**Accounts are optional.** Mono works fully without one. If you sign in with Google or email, Mono's server (Supabase, in Tokyo) stores your email address, your name and picture link if Google provides them, a scrambled form of your password if you use email, and sign-in records including IP address and device details. It does not receive your Boards or Notes. To delete your account, sign in and choose **Settings > Account > Delete account**. This permanently deletes your account and sign-in details from Mono's server; your Boards and Notes stay on your Mac. If you cannot sign in, email lakshya.aggarwal.007@gmail.com from the address you signed up with. Signing up with email is not reliable yet: the confirmation message may never arrive.

**When Mono goes online:**

- **Updates:** it asks before the first check, then checks GitHub once a day.
- **Link previews:** on by default, Mono visits the web addresses you put in cards and notes. Turn this off in Settings.
- **Exchange rates:** fetched from open.er-api.com when the Tracker holds another currency.
- **Accounts:** when you sign in, and to keep you signed in.
- **AI, if you set it up:** a cloud provider you add with your own key, or a model server on another computer, receives what each feature reads. AI tools you connect may do the same.
- **When you ask:** Send feedback and other links open in your browser, and Email privately opens your mail app.

Any server Mono contacts can see your IP address.

## Updating

Mono updates itself. It checks once a day after asking you, and you can check any time with **Mono > Check for Updates…**. Your data stays where it is.

## Feedback

This is a beta, and your feedback shapes what comes next.

- In the app: **Settings > About > Send feedback**, or **Help > Send feedback**. It opens a new issue here with your app and macOS versions filled in. Nothing is sent until you press Submit.
- For anything private, choose **Settings > About > Email privately**. It opens an email with your app and macOS versions filled in, and nothing is sent until you send it. Or write to lakshya.aggarwal.007@gmail.com yourself.
- Or [open an issue](https://github.com/lakshya-aggarwal/mono-beta/issues/new) yourself. Please say what you did, what you expected and what happened instead. A screenshot helps a lot.

You need a free GitHub account to open an issue, but not to email. Issues here are public, so leave out anything private.

## Known limits

- Mac only for now: no iPhone app, and no sync between devices.
- The app is not notarised yet, hence the one-time **Open Anyway**.
- Signing up with email may not work, and there is no password reset yet.

## FAQ

<details>
<summary><b>macOS says the app "cannot be opened" or is "damaged".</b></summary>

That is macOS being careful with an app that is not notarised yet. Use **System Settings > Privacy & Security > Open Anyway**, as in [Install](#install). If it says "damaged", move the app to Applications first, then try again.

</details>

<details>
<summary><b>I don't see the Daily brief or Project digest.</b></summary>

They need macOS 26 with Apple Intelligence turned on, in a language it supports. Without that, Mono hides them rather than offer something that cannot work.

</details>

<details>
<summary><b>Where are my notes?</b></summary>

If you have chosen a folder in **Settings > Notes Folder**, they are ordinary `.md` files there. If not, they are kept inside the app until you choose one.

</details>

<details>
<summary><b>Is the source code available?</b></summary>

Not at the moment. This repository is where the beta builds, release notes and feedback live.

</details>

<div align="center">
<sub>The Mono System beta · made with care on a Mac</sub>
</div>
