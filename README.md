# Goodu

**See all your Claude Code work in one place.** Goodu shows every session you have run, in any folder: what is running, what is waiting for you, and what you did last week. Search all of it, and pick any session up again in a built-in terminal.

**Free to use. Closed source.** This repository is for help and information. It does not contain Goodu's code.

![Goodu's Now page, showing sample data](pictures/now.jpg)

## Get Goodu

**Mac with an Apple chip (M1 or later), macOS 13.3 or later:** [download the Mac app](https://goodu.falconmastery.ai/test.html). It is signed and notarized by Apple. This is a test version, free until January 31, 2027, and goes on sale later. Its [privacy policy](https://goodu.falconmastery.ai/privacy.html) is separate.

**Windows, Linux and other Macs:** use the browser version below. It still works but gets no new features. A Windows app comes later.

The rest of this page is about the browser version.

## Try the browser version

You need [Node.js](https://nodejs.org) 22 or later, on a Mac, Windows or Linux.

With made-up sample data, without reading your sessions:

```
npx goodu-cc@latest --demo
```

With your own Claude Code sessions:

```
npx goodu-cc@latest
```

It opens in your browser and runs on your computer. There is no account to create.

## What it does

- **Now:** which sessions need you, which are working, and what to pick up again.
- **Search:** every prompt, reply, note and plan, across all projects.
- **Projects:** each project's sessions, prompts, changed files, notes and decisions.
- **Continue:** resume a session, or start a new one with the right context.
- **Backup:** Claude Code deletes old sessions, after 30 days unless you change it. Goodu can keep a copy you can restore. It asks before making the first one, and you can set a time limit.
- It also reads Codex sessions, and ChatGPT conversations you import.

![One session, with the list beside it](pictures/session.jpg)

![One project](pictures/project.jpg)

## Good to know

- **Your data:** Goodu has no server and no tracking. It reads your sessions and can open a terminal, so read [Security and privacy](SECURITY.md) to see what it can do and what leaves your computer.
- **License:** free for personal use and at work. You may not copy, change or resell it. Later versions may cost money; the version you have will not start charging you.
- **Versions 1.2.0 and earlier** were released under the MIT License and stay under it. Do not use them: they have a [serious security problem](SECURITY.md#security-fixes).
- **Who makes it:** Rama Kattunga. Goodu is not made by or affiliated with Anthropic. Claude and Claude Code are trademarks of Anthropic, PBC.

## Get help

- **A question, a problem or an idea:** [open an issue](https://github.com/swingsystems/goodu-support/issues). Issues are public, so leave out private details.
- **A security problem:** [message me privately on LinkedIn](https://www.linkedin.com/in/ramakattunga), please not in a public issue.

© 2026 Rama Kattunga
