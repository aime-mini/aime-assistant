<div align="center">

<img src="images/logo.svg" width="104" alt="Aime Assistant logo">

# Aime Assistant

**A personal assistant that does the work on your own computer.**<br>
Write to it from your phone or at your desk, as you would to a person.

![Early version](https://img.shields.io/badge/status-early%20version-b45309)
![Windows, Linux and macOS](https://img.shields.io/badge/Windows%20%7C%20Linux%20%7C%20macOS-0f766e)
![English and Vietnamese](https://img.shields.io/badge/languages-English%20%7C%20Ti%E1%BA%BFng%20Vi%E1%BB%87t-0f766e)
[![Guide](https://img.shields.io/badge/guide-wiki-0b3f3b)](https://github.com/aime-mini/aime-assistant/wiki)

[**Download**](https://github.com/aime-mini/aime-assistant/releases/latest) · [Guide](https://github.com/aime-mini/aime-assistant/wiki) · [Report a problem](https://github.com/aime-mini/aime-assistant/issues) · [Tiếng Việt](README.vi.md)

<img src="images/home-busy-en.png" width="820" alt="The home page: the assistant asks for approval before it sends an email">

</div>

## Contents

[Overview](#overview) · [Features](#features) · [How it works](#how-it-works) · [Requirements](#requirements) · [Installation](#installation) · [First steps](#first-steps) · [Privacy and security](#privacy-and-security) · [Status](#status) · [Support](#support)

## Overview

Aime Assistant opens apps, clicks, types, fills in web pages and works with your files, then reports back. It uses the apps and the browser you already use, so there is nothing to log in to again. You give tasks and approve them on Telegram or in the app.

| You write | The assistant |
|---|---|
| "Find the latest electricity bill and send it to me" | Searches the computer and sends you the file |
| "Collect the orders from my mail in an Excel file" | Reads the mail, makes the file and shows it to you |
| "I have to send the quote to An Phat this Friday" | Notes it down and reminds you in time |
| "Open the sales report every Monday at 8" | Does it by itself, on schedule |

## Features

| Feature | What it means for you |
|---|---|
| **Works in your apps** | Operates windows, web pages and files the way a person does |
| **Asks before it matters** | Sending, paying, deleting and anything hard to undo needs your approval, with three levels to choose from |
| **Goes on while the screen is locked** | It keeps working in your apps and your browser, and opens those that are closed |
| **Keeps track of your matters** | Notes tasks and deadlines you mention, reminds you, and reports every morning and evening |
| **Learns how you work** | Remembers people, places and preferences; you can see, correct and remove all of it |
| **Schedules and workflows** | Runs tasks at set times and repeats saved ones faster and at next to no cost |
| **Lets you take over** | When only a person can go on, for example at a CAPTCHA, you do that step from your phone |
| **Stops at once** | `/stop`, one button, or a touch of the mouse |

<table>
<tr>
<td width="50%"><img src="images/matters-en.png" alt="My matters: what is to be done and whom you are waiting for"></td>
<td width="50%"><img src="images/memory-en.png" alt="Memory: what the assistant knows, with the words it comes from"></td>
</tr>
<tr>
<td align="center"><sub>My matters: what is to be done, and whom you are waiting for</sub></td>
<td align="center"><sub>Memory: what it knows, and the words it comes from</sub></td>
</tr>
</table>

## How it works

<p align="center"><img src="images/how-it-works-en.svg" width="820" alt="How it works: safety rules decide which steps are done and which need your approval"></p>

The AI proposes each step. Rules built into the app, not the AI, decide whether it may be done or whether you are asked. After a step, the assistant looks at the result before it goes on.

## Requirements

| What | Details |
|---|---|
| System | Windows 10 or 11 (64 bit), a Linux desktop (64 bit), or macOS 14 or newer |
| Account | Telegram. The app shows you how to make your own bot |
| AI | Claude Code or Codex signed in on the computer, or an API key. Its costs are charged by that provider; limits can be set in the app |
| Optional | Tailscale (free), to operate the computer from your phone |

## Installation

1. Download the file for your system from the [latest release](https://github.com/aime-mini/aime-assistant/releases/latest).

| System | File | How to install it |
|---|---|---|
| Windows 10 and 11 | `aime-assistant-windows-x86_64-setup.exe` | Open it. Administrator rights are not needed |
| Debian, Ubuntu | the file ending in `_amd64.deb` | Open it, or run `sudo apt install ./<file>` |
| Other Linux desktops | the file ending in `.AppImage` | Make it executable and open it |
| Mac with an Apple chip | `aime-assistant-macos-aarch64.dmg` | Open it and drag the app to Applications |
| Mac with an Intel chip | `aime-assistant-macos-x86_64.dmg` | Open it and drag the app to Applications |

2. Open the app and follow the setup: language, PIN, bot, AI, name and how much it may do by itself.

> [!NOTE]
> This early version has no certificates from Microsoft and Apple yet, so your system may warn you. Make sure that the file comes from this page. On Windows choose **More info** and **Run anyway**. On a Mac open **System Settings > Privacy & Security** and choose **Open Anyway**.

New versions are installed by themselves while the computer is idle. This can be switched off in **Settings**.

## First steps

Write to your bot, or on the page **Home** of the app:

```text
take a picture of the screen and send it to me
```

Say what result you want rather than how to get there. More examples are in the [guide](https://github.com/aime-mini/aime-assistant/wiki/User-guide).

## Privacy and security

- **No data collected, no server in between.** The app collects no usage data, and Aime Mini Studio runs no server that receives yours. Everything it knows stays on your computer; it connects directly to Telegram, to the AI you choose, and to GitHub for updates.
- **What is on the screen it works with is sent to the AI you have chosen.** Exclude apps and folders under **Never to be touched**.
- **Only your Telegram account** can give it orders.
- **Passwords** are filled in without the AI seeing them, and the message with the password is removed.
- **Updates are signed** and checked before they are installed. If a new version does not start, the app goes back to the one before.

> [!IMPORTANT]
> On a computer of your company, ask your IT department before you install it.

## Status

This is an early version. Start with the level **Careful** or **Balanced**, and with tasks that do no harm when something goes wrong.

| System | Status |
|---|---|
| Windows 10 and 11 | Early version. Goes on working while the screen is locked |
| Linux | Early version. Goes on working while the screen is locked |
| macOS | Trial version. Orders from Telegram, also while the screen is locked, were tried on rented Macs with macOS 15 and 26, but not yet on a Mac with System Integrity Protection switched on, as it is on yours. Watching and operating it from your phone was not tried on a Mac yet |

## Support

- **Questions:** read the [guide](https://github.com/aime-mini/aime-assistant/wiki) and its [answers](https://github.com/aime-mini/aime-assistant/wiki/Safety-and-questions).
- **Problems and wishes:** [open an issue](https://github.com/aime-mini/aime-assistant/issues). Leave out passwords, bot tokens and private pictures, because everybody can read it.
- **Security problems:** write to <duylinh191@gmail.com> instead of opening an issue.

---

<div align="center">

Made by [**Aime Mini Studio**](https://aimeministudio.com)<br>
Linh Pham, Solution Architect · <duylinh191@gmail.com>

<sub>Copyright © 2026 Aime Mini Studio. All rights reserved. The source code is not public.</sub>

</div>
