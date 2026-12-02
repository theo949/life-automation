# Task Muncher by Theo

Task Muncher fills your Trello board from your inbox and walks you through a daily review with Claude. You put tasks on Trello, Claude finds more in your email, and each morning you go through them together. Claude can set up meetings, draft emails for your approval and do research for you.

## Install in 5 steps

About 10 minutes. Task Muncher runs in the Claude desktop app, on claude.ai and in the Claude in Chrome side panel. On mobile, reviews work but setup is easier on a computer. Claude Code is not supported.

### Step 1: Get Trello

**Skip this if you already use Trello.** Otherwise sign up at [trello.com](https://trello.com). The free plan works. Make sure you have a workspace (it's free to create one): the Trello connector needs it, and being a guest on someone else's board isn't enough.

### Step 2: Turn on Claude's memory

In Claude, open **Settings → Your Claude → Memory** and switch on **Generate memory from chats**. Task Muncher saves your settings and what it learns about you there. See [Claude memory](#claude-memory) for what is kept and how to limit it.

### Step 3: Connect Trello, Gmail and Google Drive

**Skip any you have already connected.** In Claude, open **Settings → Customize → Connectors**, find each one in the list and press **Connect**:

- **Trello**
- **Gmail**
- **Google Drive**
- **Google Sheets** (a separate connector from Google Drive)
- Optional: **Google Calendar**, so tasks can become calendar events

Each connector asks you to approve what Claude may do. See [Permissions to allow](#permissions-to-allow) for what to tick and why.

### Step 4: Install Task Muncher

Open [claude.ai/plugins](https://claude.ai/plugins) (or click **Plugins** in Claude's left sidebar). Click **Add** at the top right, choose **Add marketplace**, then choose **Add from a repository** and enter `theo949/taskmuncher`. Then find **Task Muncher** and install it.

### Step 5: Run setup

Type `/todo` in Claude. Setup runs once: it checks your connectors, asks a few questions, then builds your Trello board, a Google Sheet log and (on paid plans) the daily schedule. If setup stops part-way, type `/todo` again, or `/todo setup`, and it picks up where it left off.

## Plans

A paid Claude plan is recommended. Task Muncher does a lot of reading and checking on every run, and the scheduled helpers that do the prep ahead of time need a plan with scheduled tasks. It can run on a free plan, but the first email scan and each review can use up your free message limit, so you may be stopped part-way and have to wait for the limit to reset. Your place is saved when that happens. We can't promise a free plan will run without problems.

### Claude memory

Task Muncher needs Claude's memory turned on. It keeps two things there.

- **Your settings:** your review time and days, time zone, email lookback, home address (if you give one), whether you're on a plan with scheduled tasks, and which setup step you reached, so an interrupted setup can continue.
- **What it learns about you:** senders to ignore, people who matter most, the language to use with a recipient, and how you like cards handled. This is what makes the reviews better over time.

The scheduled helpers on paid plans run on their own, in a new session each time, and read the same saved settings. Without memory they can't know your review time or lookback.

To turn it on, open **Settings → Your Claude → Memory** and switch on **Generate memory from chats**. Then type `/todo`, or `/todo setup` if setup already started.

That switch lets Claude generate memory from all your chats, not only Task Muncher. To limit it, open **Your memory → Manage** to see, edit or delete anything Claude has saved. Task Muncher only needs its own entries, named "Life Automation settings" and "Life Automation learnings". Your home address is saved there, never in Trello or your sheet.

### Permissions to allow

Each connector asks you to approve what Claude may do. Here is what to tick and why.

- **Trello:** pick your workspace, and leave both **Read** ("Let AI agents view your existing work and use it as context, without creating or changing anything") and **Write** ("Let AI agents create and update work on your behalf, using the same permissions you already have") checked. Setup needs both to build your board. If the workspace list says "No workspace available", create a free workspace at trello.com first. Being a guest on someone else's board isn't enough.
- **Gmail:** tick the first two boxes.
  - "View your email messages and settings." Used to find to-dos in your email.
  - "Manage drafts and send emails." Used to send the emails you approve.

  The third box, "Read, compose and send emails from your Gmail account", isn't needed. It appears because the Gmail connector is general-purpose, with actions like labeling and trashing that Task Muncher never uses. Task Muncher never labels, archives or deletes email, and never sends without showing you the exact text first.
- **Google Drive:** tick both boxes.
  - "See and download all your Google Drive files." Read-only. Used to open Google Docs, Sheets and files linked on your Trello cards, so the review can tell you what changed in them and prepare the card ahead of time. It reads these files and never changes them.
  - "See, edit, create and delete only the specific Google Drive files that you use with this app." Limited to files Claude itself creates or opens. Used to create your Life Automation Log sheet and keep it up to date, and to create the Google Docs that longer `#offline` research results are saved in. It doesn't touch your other files, and Task Muncher never deletes anything.

  The second box alone is enough for setup and the daily run, and is the more private choice. Without the first, Claude can't read Google files linked on your cards, so the review skips them and you open those files yourself. For the full experience, tick both.
- **Google Sheets:** a separate connector from Google Drive. Google shows one screen, titled "Claude for Google Drive wants additional access to your Google Account" (the Sheets connector uses the same Google app as Drive), with one permission: "See, edit, create and delete all your Google Sheets spreadsheets." Allow it. Task Muncher uses it to read and write your Life Automation Log sheet, which keeps its records. Without it setup stops at the log sheet, because the scan has nowhere to save what it found. Google words this permission broadly (all your spreadsheets), and Task Muncher only reads and writes its own log sheet.

## After setup

1. Open your new Trello board. You'll see a list called **Proposed** with tasks found in your email. They are only suggestions. Nothing happens until you approve them in your first `/todo` review.
2. Type `/todo` in Claude and go through your tasks.

**Tip:** the Claude browser extension makes this smoother. With your Trello board open, press Cmd+E (Mac) or Ctrl+E (Windows), or click the Claude icon at the top right of your browser, to open Claude beside your board. Without the extension, keep a browser window with Trello next to the Claude app.

## How the daily run works

On a plan with scheduled tasks, three helpers run in the hour before the review time you choose, so your review is ready when you sit down:

1. **Prioritizer:** ranks your cards and wakes snoozed ones.
2. **Discovery:** scans your recent email for new to-dos and adds them to your Proposed list.
3. **Prep:** reads ahead on each card so the walkthrough is fast.

At your review time, Claude shows a short brief. Type `/todo` to go through your tasks, then or any time you like. Without scheduled tasks there are no helpers, so each `/todo` run does this prep first and takes a minute or two longer.

## How the email scan works

Most of your inbox is newsletters, notifications and promotions, and reading all of it would use a lot of your Claude usage for almost no tasks. So the scan is selective, the same way on every plan.

- **Primary:** Claude reads every email in the window.
- **Updates:** Claude only looks at emails that mention words like invoice, bill, payment, due, appointment, deadline, order, receipt or confirmation, plus emails from senders you've turned into tasks before.
- **Never searched:** Promotions, Social and Forums.
- **Your replies:** Claude also looks at what you sent, so it doesn't propose a task you've already answered.

How far back it looks depends on your plan.

- **Paid plan:** setup asks how far back to look (1 week, 2 weeks or 1 month) for the first scan, with up to 15 proposals. After that the daily helper looks at the last 3 days (more if a day was missed), up to 10 new proposals a run.
- **Free plan:** nothing to choose. The first scan looks at the last 7 days, and every later `/todo` looks back to your last review (at least 1 day, at most 7 days), up to 8 new proposals a run.

Two limits to know about:

- **English only.** The Updates keywords are English words. Other languages work at your own risk, and bills or appointments written in another language can be missed in Updates.
- **Misses are possible.** A bill in Updates with none of those words, from a sender you haven't used before, won't be found. On a free plan, mail older than 7 days that an earlier run didn't catch isn't proposed later. Add the card yourself in Trello.

## If it feels slow

- A paid plan is recommended (see [Plans](#plans)). On a free plan the email scan is already kept small: see [How the email scan works](#how-the-email-scan-works).
- Review a few cards at a time and stop when you like. Your place is saved.
- A paid plan with scheduled tasks does the prep before you sit down, so the review opens quickly.

## What Claude writes on your cards

Open a card in Trello after a review and you'll see two kinds of notes from Claude. They make each review faster and show you what happened and why.

**The metadata block.** At the bottom of a card's description, Claude keeps a block of what it has learned about the card: the people involved, linked documents, calendar events, related emails and other links. Your own notes stay above it. Claude only changes what is inside the block and never the text above it. For example:

```
--- 🤖 Claude metadata ---
Last updated: 2026-11-18
People:
- Dr. Petrova <clinic@example.com>, dentist
Events:
- 2026-11-25 11:00: Dentist follow-up | https://calendar.google.com/...
Emails:
- Dentist confirmed the follow-up (Nov 17): https://mail.google.com/...
--- end ---
```

The sections are People, Documents, Events, Emails and Others, always in that order. A section with nothing in it is left out. While a card is snoozed, the block also holds the snooze date and the list the card returns to. On a paid plan the prep helper fills the block in ahead of time. Without it, the review fills it in as you reach each card. Leave the block to Claude and write your own notes above it, because Claude rewrites the block when it next updates the card.

**Comments.** When something happens to a card, Claude adds a short dated comment. For example, "Snoozed until 2026-11-25", "Meeting happened, work done", or a note on what is still left to do. You get a history of the card in Trello itself.

**What stays under your control.** Titles, due dates, checklists, labels and lists change only when you say yes during a review. Claude shows you what it wants to change and waits for your answer.

## Commands

| Command | What it does |
| --- | --- |
| `/todo` | Starts your daily review (the first run does setup) |
| `/todo card` or "review this card" | Reviews just the card you have open |
| `tc: <text>` | Files a text message, chat reply or call note onto the right Trello card |

## What it reads, creates and never does

- **Reads:** your recent email (on a paid plan you choose how far back for the first scan, on a free plan it's the last 7 days), your Trello board and, optionally, your calendar. See [How the email scan works](#how-the-email-scan-works).
- **Creates:** a Trello board with cards and comments, a Google Sheet log and, on paid plans, a daily schedule.
- **Never:** sends an email without showing you the exact text first.

## Privacy

- Task Muncher has no server of its own. Everything runs in your Claude account, through the connectors you approved. Nothing is sent to anyone else, and the plugin makes no network calls of its own.
- **What it reads:** your recent email (Gmail), your Trello board, the Google Docs, Sheets and Slides linked on your cards (Google Drive, read only) and, if you connect it, your calendar. It reads them to find tasks, to prepare your daily review and to tell you what changed.
- **What it saves, and where:** your settings and what it learns about how you like cards handled are kept in Claude's memory. Your cards, comments and links are kept in Trello. A log sheet, called "Life Automation Log", is kept in your own Google Drive. It holds IDs, dates and short generic codes, not email text.
- **How long:** until you delete it. Delete the Trello board, the log sheet and the entries named "Life Automation settings" and "Life Automation learnings" in Claude's memory (Settings → Your Claude → Memory) and nothing is left.
- Your home address, if you give one for travel times, is saved in your Claude memory, never in Trello or your sheet. You can enter the nearest metro or bus stop instead.
- It never sends an email without showing you the exact text first, and it never labels, archives or deletes your email.
- It is meant for adults and is not intended for people under 18.

## Usage

On a paid plan, Task Muncher uses your Claude plan's usage, so check Settings → Usage now and then. The first email scan is the biggest. On a free plan you can't see your usage. You'll know you've hit the limit when Claude says you're out of messages until a set time. Your place is saved: setup and reviews pick up where they stopped, so wait for the reset and type `/todo`.

## Skills in this plugin

`todo` (entry point), `todo-setup`, `todo-review`, `todo-card`, `todo-capture`, and the helpers `todo-prioritizer`, `todo-discovery`, `todo-prep`, `todo-review-rules`, `todo-review-actions`, `todo-review-scan`, `todo-review-meetings`, `todo-review-debug`, `todo-offline`, `todo-missed` and `todo-logged`.

## License

MIT
