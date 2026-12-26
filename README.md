# TimeRunner MCP server

[![TimeRunner on the Mac App Store](https://kvmind.github.io/timerunner/badges/en.svg)](https://apps.apple.com/app/id6834576295)
[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/kvmind/timerunner-mcp)

**TimeRunner** is a time tracker for the Mac — timers, time records, clients, projects, tasks, PDF invoices,
goals, reminders and a Pomodoro focus timer — with an **MCP server built into the app**. Switch it on and
Claude, ChatGPT desktop, Codex, Cursor, VS Code or any other MCP client can track time, log hours, plan tasks
and draft invoices for you, in your own words.

Everything stays on your Mac: the server speaks MCP over standard input/output, opens no network port and
sends nothing anywhere.

> This repository holds the documentation and ready-made configurations. The server itself is part of the
> TimeRunner app from the Mac App Store (a paid app with a free trial); there is nothing to build or install
> from here.

- Website and setup guide: https://kvmind.github.io/timerunner/mcp.html
- Mac App Store: https://apps.apple.com/app/id6834576295
- Official MCP Registry: `io.github.kvmind/timerunner`

## Requirements

- macOS 14 Sonoma or later, Apple silicon or Intel
- [TimeRunner](https://apps.apple.com/app/id6834576295) from the Mac App Store
- In TimeRunner: **Settings → MCP → switch the connector on**

## Setup

TimeRunner → Settings → MCP has a button for each tool that does the setup for you. To do it by hand:

**Claude Desktop** — press *Claude Desktop* in Settings → MCP: TimeRunner saves `TimeRunner.mcpb` and opens it
in Claude, which offers to install it. Or add the JSON below to `claude_desktop_config.json`.

**Claude Code**

```bash
claude mcp add --scope user timerunner -- /Applications/TimeRunner.app/Contents/MacOS/TimeRunner --mcp
```

**Codex**

```bash
codex mcp add timerunner -- /Applications/TimeRunner.app/Contents/MacOS/TimeRunner --mcp
```

**VS Code**

```bash
code --add-mcp '{"name":"timerunner","type":"stdio","command":"/Applications/TimeRunner.app/Contents/MacOS/TimeRunner","args":["--mcp"]}'
```

**Cursor, Windsurf, LM Studio, ChatGPT desktop and most other clients** — the `mcpServers` block
([examples/mcpServers.json](examples/mcpServers.json)):

```json
{
  "mcpServers": {
    "timerunner": {
      "command": "/Applications/TimeRunner.app/Contents/MacOS/TimeRunner",
      "args": ["--mcp"]
    }
  }
}
```

Then ask in your own words: *“start the timer on the landing page task”*, *“log 2 hours yesterday on Mobile App
for the API review”*, *“how many hours did I bill Fernhill this month?”*, *“draft the December invoice for
Mossgrove”*, *“remind me to send the report on Friday at 10”*.

## Tools

46 tools and one prompt (`daily_review`: turns the day's Claude Code and Codex sessions into time records,
asking before it adds anything).

**Overview and records**

| Tool | What it does |
|---|---|
| `get_overview` | Lists the clients and every project with its key, client and tasks: ids, task codes (the project's key and the task's number, as WEB-12), place on the Tasks page, when a task was done, names, hourly rates with their currency, status (TODO, IN PROGRESS, PAUSE, DONE), time tracked in total and today, income, the currencies the user offers for rates, and the timer that is running now, if any. |
| `get_time_records` | Lists time records, newest first, with project, task, start, end, duration, rate, cost, currency and comment, plus totals for the selection (costs per currency). |
| `add_time_record` | Adds a finished time record to a task, for work that was not tracked with the timer. |
| `update_time_record` | Changes a time record's comment, start or end; give only what should change. |
| `delete_time_record` | Deletes a finished time record for good. |
| `get_statistics` | Hours and income for a period, per client, project or task, and by day, week or month. |
| `get_daily_review_guide` | How to run the evening review: turn the day's Claude Code and Codex sessions on this Mac into time records, asking the user before each new client, project or task and before adding the records, then sum up the day. |

**Clients, projects and tasks**

| Tool | What it does |
|---|---|
| `create_client` | Creates a new client, the level above projects, and returns its id. |
| `update_client` | Changes a client's name, contact or billing details; give only what should change, an empty text clears a detail. |
| `archive_client` | Puts a client in the archive with its projects, stopping their timers, or brings it back with them. |
| `create_project` | Creates a new project, optionally under a client, and returns its id and the key its tasks' codes begin with. |
| `update_project` | Changes a project's name, description, client or key; give only what should change. |
| `archive_project` | Puts a project in the archive, stopping the timers of its tasks, or brings it back. |
| `delete_project` | Deletes a project for good with its tasks, their time records and its goals. |
| `create_task` | Creates a new task in a project, or in no project, and returns its id and its code (as WEB-12; X-4 for a task in no project). |
| `update_task` | Changes a task's name, description, hourly rate or currency, or moves it to another project or out of every project; give only what should change. |
| `move_task` | Moves a task to another project, or out of every project, with to_project; or puts it just before another on the Tasks page and in its To Do list, or at the end, with before (or neither). |
| `set_task_done` | Marks a task done (status DONE), stopping its timer if it runs, or reopens a done task; the same as checking it off in the To Do list. |
| `delete_task` | Deletes a task for good with every time record it has. |

**Timers**

| Tool | What it does |
|---|---|
| `start_timer` | Starts the timer of a task: its status becomes IN PROGRESS and a running time record begins now. |
| `stop_timer` | Pauses the timer of a task, ending its running time record now; the task's status becomes PAUSE. |
| `set_parallel_tracking` | Switches parallel tracking on or off. |

**Focus timer**

| Tool | What it does |
|---|---|
| `get_focus` | The interval (focus) timer as it stands: phase (focus, short or long break), round, whether it runs, is paused or waits to be told to go on, time left, its task, the profile in use and the profiles there are, and today's rounds. |
| `focus_start` | Starts a new focus session from round one, ending one that is on. |
| `focus_pause` | Pauses the focus session that runs, and the task's timer with it. |
| `focus_resume` | Resumes a paused focus session. |
| `focus_skip` | Moves on to the next phase now: skips what is left of this one, or starts the phase the timer waits for. |
| `focus_stop` | Ends the focus session; the task's timer it was running stops with it. |
| `focus_link` | Points the focus session at another task, or at none; the timers change hands if focus is running. |

**Invoices**

| Tool | What it does |
|---|---|
| `get_invoices` | Lists invoices with number, client, status (DRAFT, ISSUED, OVERDUE, PAID), issue, due and paid dates, lines, subtotal, discount, tax and total, with totals per currency: invoiced, received (paid), outstanding and overdue. |
| `create_invoice` | Makes a draft invoice to a client, as the invoice form in the app does: with the business's tax and notes, the client's currency and payment terms, and the client's rated time that is on no issued invoice yet (all of it, a period, or none), plus any lines typed by hand. |
| `update_invoice` | Changes a draft invoice; give only what should change. |
| `issue_invoice` | Issues a draft: gives it the next number and fixes its lines, totals, client and sender; its time records count as invoiced. |
| `set_invoice_paid` | Marks an issued invoice paid on a day, or takes the payment back (paid false), leaving it issued and unpaid. |
| `reopen_invoice` | Takes an issued, unpaid invoice back to a draft: it keeps its number, its time records are free to be invoiced again, and it follows the records until it is issued again. |
| `delete_invoice` | Deletes an invoice for good; its time records become free to be invoiced again. |

**Goals**

| Tool | What it does |
|---|---|
| `create_goal` | Sets a goal for a project: so many hours or so much income per day, week or month on the days that count, or by a deadline. |
| `update_goal` | Changes a goal; give only what should change. |
| `delete_goal` | Deletes a goal; time records are not touched. |

**Reminders and attachments**

| Tool | What it does |
|---|---|
| `set_reminder` | Adds a reminder to a task or a reminder of no task, or changes one (give its id from get_overview). |
| `delete_reminder` | Removes a reminder, of a task or of no task. |
| `list_attachments` | Lists the files and photos attached to a task, with their sizes and the path of the copy TimeRunner keeps, which can be read. |
| `add_attachment` | Attaches a file to a task: TimeRunner keeps its own copy. |
| `delete_attachment` | Removes a file from a task and deletes TimeRunner's copy of it; the original, wherever it is, is not touched. |

**Settings**

| Tool | What it does |
|---|---|
| `get_settings` | How the app is set: the theme and the themes there are, the loudness of the interface sounds, the window's transparency, Reduce Motion, Increase Contrast and parallel tracking. |
| `set_settings` | Changes how the app looks and sounds; give only what should change. |

## Safety

- The connector is **off** until you switch it on in Settings → MCP.
- **Read only** in the same place turns every tool that changes data off.
- **Deleting** works only with **Allow deleting** on (off by default), and deleting anything or issuing an
  invoice always waits for your explicit yes in the conversation first.
- The server runs inside the app's macOS sandbox, as a process the AI client starts and stops; it opens no
  port and makes no network requests.

## Glama

[![kvmind/timerunner-mcp MCP server](https://glama.ai/mcp/servers/kvmind/timerunner-mcp/badges/score.svg)](https://glama.ai/mcp/servers/kvmind/timerunner-mcp)

On the [Glama listing](https://glama.ai/mcp/servers/kvmind/timerunner-mcp) you can browse the server's tools
and its quality score.

## Support

Questions and requests: [open an issue](https://github.com/kvmind/timerunner/issues/new) or see the
[support page](https://kvmind.github.io/timerunner/support.html).

## Licence

The documentation and configuration files in this repository are under the MIT licence. TimeRunner itself is
proprietary software distributed through the Mac App Store.
