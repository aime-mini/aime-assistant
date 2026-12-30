<div align="center">

<img src="images/logo.svg" width="104" alt="Aime Assistant logo">

# Aime Assistant

**A personal assistant that does the work on your own computer.**<br>
Write to it from your phone or at your desk, as you would to a person.

[![Latest version](https://img.shields.io/github/v/release/aime-mini/aime-assistant?label=version&color=0f766e)](https://github.com/aime-mini/aime-assistant/releases/latest)
![Windows 10 and 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0f766e)
![English and Vietnamese](https://img.shields.io/badge/languages-English%20%7C%20Ti%E1%BA%BFng%20Vi%E1%BB%87t-0f766e)
[![Guide](https://img.shields.io/badge/guide-wiki-0b3f3b)](https://github.com/aime-mini/aime-assistant/wiki)

[**Download for Windows**](https://github.com/aime-mini/aime-assistant/releases/latest) · [Guide](https://github.com/aime-mini/aime-assistant/wiki) · [Report a problem](https://github.com/aime-mini/aime-assistant/issues) · [Tiếng Việt](README.vi.md)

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

| | |
|---|---|
| **Works in your apps** | Operates windows, web pages and files the way a person does |
| **Asks before it matters** | Sending, paying, deleting and anything hard to undo needs your approval, with three levels to choose from |
| **Goes on while the screen is locked** | On Windows it keeps working in your apps and opens those that are closed |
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

```mermaid
flowchart LR
    You["You<br/>Telegram or the app"] <--> A
    subgraph PC["Your computer"]
        A["Aime Assistant"] --> R{"Safety rules"}
        R -->|everyday steps| W["Apps, browser, files"]
        R -->|sends, pays, deletes| Q["Asks you first"]
        W -->|checks the result| A
    end
    A <--> AI["The AI you have chosen"]
```

The AI proposes each step. Rules built into the app, not the AI, decide whether it may be done or whether you are asked. After a step, the assistant looks at the result before it goes on.

## Requirements

| | |
|---|---|
| System | Windows 10 or 11, 64 bit |
| Account | Telegram. The app shows you how to make your own bot |
| AI | Claude Code or Codex signed in on the computer, or an API key. Its costs are charged by that provider; limits can be set in the app |
| Optional | Tailscale (free), to operate the computer from your phone |

## Installation

1. Download `aime-assistant-windows-x86_64-setup.exe` from the [latest release](https://github.com/aime-mini/aime-assistant/releases/latest).
2. Open it. Administrator rights are not needed.
3. Follow the setup in the app: language, PIN, bot, AI, name and how much it may do by itself.

> [!NOTE]
> This early version has no Windows certificate yet, so SmartScreen may warn you. Make sure that the file comes from this page, then choose **More info** and **Run anyway**.

New versions are installed by themselves while the computer is idle. This can be switched off in **Settings**.

## First steps

Write to your bot, or on the page **Home** of the app:

```text
take a picture of the screen and send it to me
```

Say what result you want rather than how to get there. More examples are in the [guide](https://github.com/aime-mini/aime-assistant/wiki/User-guide).

## Privacy and security

- **Your data stays on your computer.** Aime Mini Studio runs no server that receives it.
- **What is on the screen it works with is sent to the AI you have chosen.** Exclude apps and folders under **Never to be touched**.
- **Only your Telegram account** can give it orders.
- **Passwords** are filled in without the AI seeing them, and the message with the password is removed.
- **Updates are signed** and checked before they are installed. If a new version does not start, the app goes back to the one before.

> [!IMPORTANT]
> On a computer of your company, ask your IT department before you install it.

## Status

This is an early version. Start with the level **Careful** or **Balanced**, and with tasks that do no harm when something goes wrong.

| System | |
|---|---|
| Windows 10 and 11 | Early version |
| Linux, macOS | Not offered yet |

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
