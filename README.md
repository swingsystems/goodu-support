# Is Goodu safe to install?

Goodu shows your Claude Code work in your own browser. To do that, it reads your sessions and can open a terminal on your computer. You should know exactly what it does before you run it.

This page describes Goodu 1.3.1. **If you have an older version, update now:** versions before 1.3.1 have a serious security problem, described below. Goodu is made by Rama Kattunga. It is not affiliated with Anthropic.

![Goodu's Now page, showing sample data](pictures/now.jpg)

## The short version

- Goodu runs on your computer. It has no account, no analytics and no crash reports. I receive nothing from it.
- Goodu's own code makes no calls to the internet. Other programs on your computer, such as Claude Code, do so in the cases listed below.
- Only your computer can open it. Other devices on your network cannot.
- Every new version must pass more than 900 automated attack checks before release.
- The source code is not public. You can still check a lot yourself: see "Check it yourself".

## What it reads

- Claude Code's files: sessions, prompt history, plans, memory, background sessions, earlier file versions and settings.
- Your Claude account profile, as saved by Claude Code: name, email, organization and plan. Goodu shows it on your screen. It does not use or show your password or sign-in tokens.
- The Claude desktop app's session list.
- Codex sessions, if you use Codex. You can turn this off.
- Git records, such as branch, commits and changed files, for folders you worked in.
- Each project's CLAUDE.md, MCP server list, skills and hooks, to show what is set up.
- Folders you choose for notes, and ChatGPT exports you import.

## What it writes

Goodu keeps its own data in one folder, `.goodu`, in your home folder. This includes compressed copies of your sessions. **The files are not encrypted**, so anyone who can sign in as you can read them.

It changes files elsewhere only when you ask it to:

| When you... | Goodu... |
|---|---|
| Change how long Claude Code keeps sessions | Updates Claude Code's settings file, after making a backup |
| Restore a deleted session | Puts the file back, and never overwrites an existing one |
| Delete a session, note or memory | Moves it to a recycle bin for 30 days, unless you change that |
| Clear past prompts while deleting | Removes them from Claude Code's prompt list |
| Save a handoff note | Adds a new file to that project's folder |

Sessions and terminals you start can also change files, just as they would outside Goodu.

## What leaves your computer

| When | What | Goes to |
|---|---|---|
| You read, search or export | Nothing | Nowhere |
| You start, resume or answer a session | What you type and what Claude Code reads | Anthropic, or the provider you set up, through your own Claude Code |
| You turn on AI summaries (off at first) | Your prompts and Claude's replies, plus the folder, branch and edited file names | Anthropic, or the provider you set up, through your own Claude Code |
| You start or attach a cloud session | The task and what it needs | Anthropic |
| You press "Check connections" | A connection test | The MCP servers you set up |
| You press "Check GitHub" | The repository and branch name | GitHub, through your own `gh` command |
| You add another computer | Requests for its session list, repeated while Goodu runs | That computer, over ssh |

To show background agents, Goodu also runs the `claude agents` command on your computer. Claude Code may make its own connections whenever it runs. Its data policies cover those.

## How it is protected

| Risk | What Goodu does |
|---|---|
| Another device on your network | Listens only on `127.0.0.1`, which only your own computer can reach |
| A website you visit | Refuses requests that come from other sites |
| Another program on your computer | Needs both a sign-in cookie and a separate key. The sign-in link works once |
| Harmful text in a session or note | Cleans it before showing it, and loads no scripts from other sites |
| A project folder that carries harmful settings | Asks git questions only, with the project's own programs and all network access switched off |
| Passwords in a file you export | Hides common kinds of passwords and keys. It cannot catch them all, so check before you share |
| Accidental deletion | Moves files to a recycle bin and checks each copy first |

Terminals have the same access to your computer as you do. That is what makes them useful, and why the sign-in matters.

## How it is tested

Before each release, automated checks attack the finished program the way a website or another program would. They try every address Goodu answers, both plainly and in disguise, without signing in. They run on Windows, Mac and Linux, and a release waits until they pass.

These are my own tests. **No outside company has audited Goodu yet.** I plan to have an independent audit done before I sell a paid version.

## Security fixes

**1.3.1 (December 2026).** Update if you have any earlier version.

- **Serious:** another program or user account on the same computer could get past the sign-in, read your sessions and open a terminal as you. I found this in my own review and know of no case where it was used.
- **Serious:** a project folder copied from someone else could carry git settings that ran a program when Goodu looked at it.
- **Serious, Windows:** some text passed to Claude Code could have been run as a command.
- Smaller fixes to exports, linked files, notes and file permissions.

To update, stop Goodu and run `npx goodu-cc@latest`.

## What it does not protect against

- Someone, or a program, that can already use your computer as you.
- Browser extensions that you allow to read every site.
- What Claude Code does in a session. Its own permission settings still apply.

## Check it yourself

**Try it without your data.** The demo uses made-up sessions and does not read your real ones:

```
npx goodu-cc@latest --demo
```

**See what is in the package before you run it.** This downloads it without installing or running anything, then lists the files:

```
npm pack goodu-cc@latest
tar -tzf goodu-cc-*.tgz
```

The program files are minified, so they are hard to read. The npm page also lists the other packages Goodu uses. One of them, `node-pty`, runs the terminal and has its own install step.

**Watch its connections.** While Goodu is running, on a Mac or Linux:

```
lsof -nP -i -a -p $(lsof -nP -tiTCP:4777 -sTCP:LISTEN)
```

This shows Goodu's own connections, and every line should say `127.0.0.1`. If Goodu opened on a different port, use that number instead of 4777. Claude Code runs as a separate program, so its connections are not in this list. On Windows, use Resource Monitor, Network tab.

## Remove it

Stop Goodu with Ctrl+C, then delete the `.goodu` folder in your home folder. If you installed it with `npm install -g`, also run `npm uninstall -g goodu-cc`. Your Claude Code sessions stay where they are.

Deleting `.goodu` also deletes Goodu's backups. If Claude Code has already removed an old session, restore it first if you want to keep it.

## What it looks like

All pictures show made-up sample data.

![One session](pictures/session.jpg)

![One project](pictures/project.jpg)

![Settings](pictures/settings.jpg)

## Report a problem

Please report security problems privately, not in a public post: [message Rama on LinkedIn](https://www.linkedin.com/in/ramakattunga). You will get a reply within 7 days.

For other questions, open an issue here. Do not include private details: issues are public.

Install Goodu from [its npm page](https://www.npmjs.com/package/goodu-cc). Goodu is free to use but not open source. This page and its pictures are © 2026 Rama Kattunga.
