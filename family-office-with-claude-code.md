---
title: "Running a family office with Claude Code"
---

Most of what gets written about Claude Code is about writing software. I use it for something else: it runs a family office.

By family office I mean the work that a family's finances and affairs generate once they span several people, entities and countries: investments to follow, companies and properties to administer, tax returns to prepare, accountants, banks and advisers to answer, and the paperwork of each family member. Traditionally that takes a small team. In my case it takes one person and Claude Code, running on a small cloud server, one terminal session per project, plus the infrastructure the whole thing depends on.

Some of that work touches code, most of it does not: reading a letter and filing it, checking a figure before an email goes out, noticing that a renewal is due, fixing a container that stopped answering.

After a few months of daily use, my conclusion is that the model is not the hard part. The hard part is everything around it: a memory that stays true over weeks, and an agent that never does the wrong thing quietly. This post describes how I solved both, what I would do again, and what I chose not to install.

Nothing here is a product. It is a set of conventions, a few small scripts and some hooks. If you use Claude Code for more than one project, you may find one or two ideas worth stealing.

## The setup at a glance

- **One server, many sessions.** Claude Code runs in tmux on the server. Each project gets its own named session, so I can attach from a laptop or from my phone and find the work where I left it.
- **Connectors for the outside world.** Google Workspace (mail, Drive, Docs, Sheets, Calendar, Tasks) and a few messaging bridges are wired in as MCP servers. Most are read-only by design.
- **A memory store in plain Markdown.** Claude Code's file-based memory, organised with the conventions below.
- **Everything in git.** A small sync script commits and pushes the configuration and the memory store every five minutes to a private repository. Permanence comes from git history, not from the agent being careful.

The rest of this post is about the conventions that sit on top of that.

## Why a server, not a laptop

Running Claude Code on an always-on server instead of on my laptop changed what it could do more than any configuration did.

- **Sessions outlive the device.** A session keeps running when I close the laptop. I can start a task at my desk, check it from my phone on the train and finish it in the evening, in the same conversation, with the same context.
- **The phone becomes a real client.** Over SSH and tmux, my phone is a full terminal on the same sessions. Approving a draft or answering a question from the agent takes a few taps, not a return to the desk.
- **Everything the agent needs is local.** The services it manages (containers, databases, the mail and messaging bridges) run on the same machine. It reads their logs, checks their state and restarts them directly, instead of through a remote tunnel.
- **Connectors stay connected.** The MCP servers and messaging bridges run as services around the clock. Mail, chat and documents are captured as they arrive, so a session starts with what is new instead of fetching it.
- **Scheduled work sits next to interactive work.** Routines, cron jobs and monitors run on the same host, write to the same files and use the same memory. When a scheduled job finds a problem, the next session already has it in front of it.
- **One copy of the truth.** The memory store, scripts and configuration live in one place and are backed up and versioned there, instead of being spread over several laptops that drift apart.
- **A fixed blast radius.** The server is a box I control: its own user, its own firewall, its own permissions. What the agent can reach is defined by that machine, not by whatever happens to be on my personal laptop.

The cost is a machine to maintain. In practice, the agent does most of that maintenance itself, under the same rules as everything else.

## Memory as clusters

Claude Code loads one memory index file into every session. That file is precious: everything in it costs context in every conversation, and everything not in it is effectively invisible unless something points to it.

I keep that index small (a hard budget of 20 KB) and give it only two kinds of content:

1. **Rules that must apply everywhere**, one line each, with a link to the full rule body.
2. **Pointers to project indexes.** Each project has its own index file listing its memories, grouped by task.

A project index is the manifest of that project's memory. There is no folder structure and no database; membership is simply "listed in the index". A pointer line in the main index looks like this:

```
- **Car** → [car-INDEX.md](car-INDEX.md) (6 memories). State [[car-state]] first.
```

And the project index tells the agent what to read for which task:

```
# Car: memory sub-index
> Read ONLY the section matching your task.

## Insurance and registration
- [Car state, read first](car-state.md): current policy, renewal date, open questions.
- [Insurance claims history](car-claims.md): past claims and how each was settled.

## Maintenance
- [Service log](car-service-log.md): what was done, when, by whom.
```

Two skills turn this into a routine:

- **`/project load <name>`** is the pre-flight. It checks that the connectors still authenticate, reads the project index and the current-state memory, lists the project's open items, and lists anything new that arrived for the project (mail, chat, documents) since the last session. It ends with one proposed next step and then waits.
- **`/project wrap`** is the closing ritual. It harvests what changed in the session (decisions, dates, figures, status changes), proposes exactly which memory each fact belongs in, writes only after I say go, runs a consistency check, and cleans up the scratch files.

Starting and ending every session the same way turned out to matter more than any clever retrieval. The agent always begins from a known state and always leaves one behind.

## Skills: procedures written once

A Claude Code skill is a folder with a `SKILL.md` file: a named procedure the agent loads when I type its slash command, or when a task matches its description. My rule is simple: **if I have explained a procedure twice, it becomes a skill.** The second explanation is the signal that it will come up again.

What lives in skills:

- **The session rituals.** `/project load` and `/project wrap` above are one skill with several operations (load, verify, update, wrap, rename, merge). It also owns the memory conventions, so they are applied the same way every time instead of being remembered.
- **Recurring kinds of work.** Mail triage and drafting (read the thread first, draft, never send without my go, then prove what landed in Sent). Renaming documents to a canonical `date - issuer - subject` form, with the date read inside the document, not from the filename. A periodic tidy of the Claude Code configuration itself.
- **Project playbooks.** A project with a fixed way of working (a tax return, for example) gets a playbook memory that the load step follows instead of the generic one: which documents to open, which figures are locked, which rules apply.

Skills keep the always-loaded index small: the index says *that* a procedure exists, the skill holds *how*. They are also easy to improve. When a run goes wrong, the fix goes into the skill, with a one-line comment saying why, and every later run benefits.

One thing I avoid is a skill for every small chore. A skill that is never triggered is just more text to keep correct.

## Routines for the repetitive admin

Some admin comes back on a calendar: preparing a company's yearly accounts, filing taxes, monthly bookkeeping, recurring declarations. That work does not wait for me to open a session. It runs as **routines**: scheduled Claude Code runs with a fixed prompt.

A routine does the gathering and the preparation, not the deciding. Typically it collects the period's documents from mail and Drive, checks them against the previous period and the open-items sheet, prepares the working file (the ledger extract for the accountant, the tax worksheet with every figure linked to its source document) and reports what is missing. Anything that leaves the house, a submission, a payment, an email to the accountant, still waits for my go in an interactive session.

Three rules make routines safe to leave running:

1. **The prompt is versioned.** Each routine's prompt lives in a repository, and a change to it is a reviewed commit, never a quick edit in a web form.
2. **Routines report, they do not act outside.** Their output is a file, a draft and a message telling me it is ready. Sending is a separate, human step.
3. **Every routine has a watchdog.** If a scheduled run does not happen, or fails, I get an alert. A silent routine is assumed broken.

The result is that the yearly and monthly admin arrives prepared: by the time I sit down, the documents are gathered and the questions are listed.

## Keeping memory true

A memory store fails slowly. Nothing breaks; it just drifts until a confident sentence in it is wrong. Four conventions keep mine honest.

**One holder per fact.** Every volatile value (a date, an amount, an ID, a status) lives in exactly one memory, its holder. Every other place that needs it links to the holder instead of repeating it. When a fact changes, there is one place to edit and no second copy to contradict it.

**Split living files, freeze history.** A memory that tracks current state is split once it passes about 25 KB: a small current-state file that is read first, and a dated archive that is frozen word for word. History is never deleted to save space. And because a file that refills right after a split will just be split again, there is a rule called *refill is baseline*: if a file fills back up within a week, it is not split again. Instead, the topic that keeps changing moves to its own holder.

**Strike, then purge.** Superseded text is first struck through with the date, and only purged after seven days. That gives every reader (human or agent) a window to notice that something changed.

**Verify mechanically.** A small script checks dangling links, orphan files, index counts against the main index, timestamps and refill patterns. It runs after every memory change and once a week on its own. It cannot judge meaning, so the consistency check also asks the model to read the members and flag contradictions, but the script is the hard gate.

The single most useful rule I wrote is this one: **a stale pending action executes.** If memory says "still to do: send X", a later session will happily send X, long after it was done another way. So anything memory calls pending is re-checked against the live source before acting on it, and the memory records how to check.

## Why check consistency, and where conflicts hide

<!-- Section added 2026-12-08 (Eric: "add benefits of checking memory consistency, identify potential areas of conflict"). -->

An agent reads its memory as fact. It does not hedge a sentence because the sentence is three weeks old. So a contradiction in memory does not stay a typo: it becomes an action. That is the case for checking consistency on a schedule rather than when something looks wrong.

### What checking buys

- **Fewer confident mistakes.** The most expensive error is not a missing fact, it is a wrong one stated with certainty: an old amount quoted in an email, a closed task reopened, a renewal date that moved. A check catches the disagreement before the agent acts on either side of it.
- **Cheaper fixes.** Drift found the week it appears is one edit. Found three months later, it has been copied into drafts, documents and other memories, and each copy needs finding.
- **Trust in the short path.** When I know the store is checked, I can let a session act on what memory says instead of re-verifying every figure by hand. Consistency is what makes the memory worth having.
- **A smaller, sharper context.** Checking surfaces duplicates as well as contradictions. Merging them shrinks what every session has to read, and the agent stops having to choose between two versions of the same rule.
- **Safe publishing.** Some documents are generated from memory (a documentation map, a runbook). A check upstream keeps a contradiction from being published downstream.
- **Early warning on structure.** A file that keeps refilling after each split, or an index that keeps drifting from its files, is a sign that the organisation itself is wrong, not just one fact.

### Where conflicts come from

After a few months, the conflicts I find fall into a small number of families. Knowing them tells you where to look first.

1. **A value restated outside its holder.** The classic one. A date or amount is copied "for convenience" into a second memory, the holder is updated, the copy is not. The fix is a link instead of a copy.
2. **Counts and summaries in index lines.** "Rules file, 18 rules" is true until rule 19 is added. Any number that describes another file is a snapshot and goes stale silently. My last check found exactly this.
3. **Status that moved elsewhere.** A memory says "waiting for the reply" while the reply arrived in the mailbox, or the open-items sheet says done while the memory still says pending. Status belongs in one place, and every other mention links to it.
4. **Memory against the live system.** Paths, command names, flags, permissions and configuration change in code, and the memory describing them does not follow. Renaming one internal tool recently touched about 80 memories, several scripts, two permission entries and the desktop shortcuts on a laptop. Anything missed would have kept pointing at a path that no longer exists.
5. **History that must not be "fixed".** The opposite trap. Frozen archives and machine-written session summaries record what was true at the time. A bulk find-and-replace that updates them rewrites history and makes old decisions look like they were taken under today's names. A consistency pass has to know which files are allowed to change.
6. **Cross-project facts.** The same person, account or company appears in several projects, each written in its own session. Two projects can each hold a correct but different version of the same thing because they were updated on different days.
7. **Relative time.** "Next week", "yesterday", "still pending" are true only on the day they were written. Every date in memory is absolute, and every pending item carries how to re-check it.
8. **Superseded text left in place.** A new rule is written below an old one without striking the old one. Both read as current. Strike first, purge later, never leave two live versions.
9. **Concurrent sessions.** Two sessions editing the same file a few minutes apart can each overwrite the other's change. The loss is invisible unless something compares the result with git history.
10. **Duplicated rules with drift.** The same rule written in two files in slightly different words. Over time the wording diverges and the agent follows whichever one it read last.

### How the check is layered

- **Mechanical, every time.** A script checks links, orphans, index counts, timestamps and refill patterns after every memory write. It is fast and it never gets tired.
- **Semantic, on demand.** The model reads the members of one project and flags contradictions and overlaps. It proposes fixes; nothing is applied without a yes.
- **Cross-project, occasionally.** A deeper pass lists every date, amount and identifier that appears in more than one memory and checks that each copy agrees with its holder. It only looks at what changed since the last pass, so it stays affordable.
- **Checked after fixing.** When a pass changes many files, a fresh reader that did not apply the fixes diffs the result against git. The first time I did this, it caught a wrong fix and a dozen sentences damaged by the cleanup itself.

None of this makes memory true. It makes disagreement visible, which is the part a model cannot do for itself while it is busy acting on what it read.

## Open items live outside memory

For a while, open items lived as "OPEN" lines inside memories. It did not work. They went stale, they were restated in several places, and nobody could see them all at once.

Now every project's open items live in one shared spreadsheet: one row per item, with an ID, owner, status, next check date and a "how to verify" column. The pre-flight reads it filtered to the project; the wrap updates it.

One more lesson came from that sheet. Early on, the agent wrote to it by row number, and row numbers go stale the moment someone else adds a row. Rows got overwritten. Today the only write path is a small script that finds a row by its ID in a fresh read, writes it and reads it back. A hook blocks every other way of writing to that sheet.

## Guardrails as hooks, not as instructions

Instructions in a prompt are requests. Hooks are enforcement. Anything that must never happen gets a hook, and a hook says why when it refuses. Some examples from my setup:

- **No shell access to message stores.** Chat history is read only through its MCP server, which has a narrow interface. A hook refuses shell commands that would read the raw stores.
- **Never print a secret.** Secrets live in a password manager. Scripts read them from it at run time. A hook refuses commands that would print a value. Memory records *where* a secret lives, never what it is.
- **One write path for the open-items sheet**, as described above.

Then there are rules that do not need a hook because the harness already enforces them:

- **Permission changes go through me.** The agent cannot widen its own permissions. When it needs something new, it says so and hands me the command.
- **Sends, payments and deletes always wait for an explicit go.** Drafting an email is fine; sending it needs my yes, every time.
- **A data boundary for outside model APIs.** I use a separate API key for a couple of small tools that call other models. Only public data may ever go through it: no personal data, no infrastructure details, no financial material.

## Rules learned from mistakes

Most of my rules exist because something went wrong once. A few that generalise well:

- **A filename is not evidence.** A file called "signed contract.pdf" may not be signed, and "final" rarely is. Open the document and check.
- **A test suite can write the live state file.** If a module's default output path is production, its tests will write to production unless they are pointed elsewhere.
- **A persistent alarm reads as normal.** A check that has been red for a week stops being read. A red check on the main branch is an incident, not background.
- **Verify before send.** Before asking me to approve an email to a third party, every figure and every attachment is checked against an independent source.
- **Counts are snapshots.** "There are 12 of them" is true only on the day it was written. Re-list before relying on a count.

Each of these is one line in the always-loaded index, with a short body behind it that says why and how to apply it.

## Small comforts

A few things that are not essential but make the setup pleasant to live with:

- **A status line with context left.** It shows the model, the folder and how much context remains. Below 25% it turns yellow and suggests running the wrap; below 10% it turns red. Saving state before the conversation is compacted beats reconstructing it afterwards.
- **A terminal runbook.** One page that explains how to attach from a laptop or a phone, which session is which, and the handful of keys I actually use.
- **Reminders as calendar-style tasks, not as agent jobs.** A dated reminder goes into my task list with a link to the memory it concerns. I tried scheduled agent runs for this and they were the wrong tool.

## What I chose not to install

There is a growing ecosystem of Claude Code frameworks: complete agent harnesses, memory servers with ranked retrieval, tools that refresh an agent's context automatically, orchestrators that run parallel agents in separate git worktrees. I evaluated several. I installed none.

The reasons were usually the same two:

1. **They duplicate the curated store.** Most keep their own plan files, task lists or memory database. A second place for the same facts breaks the one-holder rule, and the two copies will disagree.
2. **They add code that acts on live sessions.** A daemon that types into a running session, or a plugin that rewrites settings, is a trust surface I would have to audit and keep auditing.

What I did instead was borrow single ideas and write them for my own setup. The status-line reminder above came from one of those tools: the idea was good, the tool was more than I needed.

My advice: do not install a framework until your own workflow is clear enough that you can say exactly what it would replace.

## Costs and what does not work yet

This is not free. The upkeep is real:

- **Rules accumulate.** Every lesson becomes a rule, and the always-loaded index keeps pushing against its budget. Keeping it under 20 KB means regularly moving detail out of it and consolidating near-duplicates.
- **Hygiene needs a schedule.** A weekly script checks the store's structure, new permissions, old scheduled jobs and overdue strikes, and alerts me when something is off.
- **Consistency checks catch structure, not truth.** The verify script can tell me a link is broken. It cannot tell me a date in a memory is wrong. That still depends on the holder rule and on re-checking live sources.

## Takeaways

If you use Claude Code across several projects, these are the ideas I would start with:

1. **A small always-loaded index plus on-demand project files** beats one large memory file.
2. **One holder per fact**, and open items in a table, not in prose.
3. **Guardrails as hooks**, not as instructions the model may or may not follow.
4. **Start and end every session with a ritual**, so the agent always begins from a known state.
5. **Say no to frameworks** until your own workflow is clear; then borrow single ideas.

None of this needs anything beyond Claude Code itself, a few short scripts and the discipline to write things down in one place.
