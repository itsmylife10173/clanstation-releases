# ClanStation: free family organizer, family calendar and chore chart

ClanStation is a **free family organizer** for a screen on the wall and everyone's phones, tablets
and computers: a shared **family calendar** synced with Google Calendar, a **chore chart** where
chores are quests that earn XP and coins for rewards, **screen time** kids earn, **meal planning and
recipes**, shared **grocery lists**, and household **projects**.

**Free, with no subscription, no ads and no account.** Your family's information stays on your own
devices. In English and Spanish.

**[clanstation.com](https://clanstation.com)** (screenshots and install steps)
· [Try it in your browser](https://clanstation.com/demo/)
· [Guides](https://clanstation.com/guides/)
· [What's new](https://clanstation.com/whats-new)
· [En español](https://clanstation.com/es/)

This page has the finished apps for download, not the source code.

![ClanStation on a wall screen: today's and tomorrow's events, the weather, tonight's dinner and the grocery list](https://clanstation.com/img/wall.png)

## What it does

- **Family calendar:** everyone's events in one place, colored by person, with two-way Google
  Calendar sync. Day, week and month views.
- **Chores with rewards:** chores become quests that earn XP and coins. Streaks, levels, streak
  shields and a reward shop with rewards you choose. Each kid, take turns, together, or first one
  gets it.
- **Screen time:** kids spend coins on screen time, and their Android tablet unlocks for that long.
- **Wall mode:** an always-on family display on an old tablet, a laptop or PC, or a TV with a
  Raspberry Pi: the day, the weather, chores, dinner and family photos.
- **Meals and recipes:** save recipes from websites, plan the week, and the ingredients go straight
  to the grocery list. Cook step by step.
- **Shared lists:** grocery and shopping lists, updated on every device, sorted by store aisle.
- **Projects and maintenance:** home projects with tasks, who's doing what, and chores that come
  back by themselves.
- **Parent controls:** settings and approvals behind a parent PIN, fingerprint or face.
- **Works with Claude:** a parent can let Claude, the AI assistant, help with the calendar, chores,
  meals, recipes, lists and projects ([how](https://clanstation.com/llms.txt)).
- **Private by design:** no account and no email. Devices sync over your home Wi-Fi, and through
  an end-to-end encrypted relay when away from home. No ads, no tracking, nothing sold
  ([privacy policy](https://clanstation.com/privacy)).

Guides: [a free family wall calendar from an old tablet, laptop or TV](https://clanstation.com/guides/family-wall-calendar)
· [Raspberry Pi family calendar](https://clanstation.com/guides/raspberry-pi-family-calendar)
· [chore chart app with rewards](https://clanstation.com/guides/chore-chart-app)
· [chores by age, with printable charts](https://clanstation.com/guides/chores-by-age)
· [kids earn screen time with chores](https://clanstation.com/guides/screen-time-for-chores)
· [a free alternative to paid wall calendars](https://clanstation.com/guides/free-family-organizer)

## Install

Install it on the wall screen (or the main computer) first, then add the other devices.

**Windows** (10 or 11, 64-bit): download [`clanstation-windows-x64.zip`](https://github.com/itsmylife10173/clanstation-releases/releases/latest/download/clanstation-windows-x64.zip), unzip it and run `clanstation.exe`.
If Windows says "Windows protected your PC", click **More info**, then **Run anyway**.

**Android** (7 or newer, phones and tablets): on the phone or tablet, download [`clanstation-android.apk`](https://github.com/itsmylife10173/clanstation-releases/releases/latest/download/clanstation-android.apk) and open it. Allow installing from your browser if asked.

**iPhone and iPad** (iOS 15 or newer): [ClanStation on the App Store](https://apps.apple.com/app/id6838613315).

**Linux and Raspberry Pi** (Raspberry Pi OS 64-bit on a Pi 4 or 5, Ubuntu, Debian, Mint, Fedora). Open a Terminal and run:

```
curl -fsSL https://clanstation.com/install | bash
```

It installs for your user only (no password needed), adds ClanStation to the app menu and opens it.
Run the same line again to reinstall. To remove it: `curl -fsSL https://clanstation.com/install | bash -s -- --uninstall`

Computers keep themselves up to date; phones and tablets tell you when there's a new version.

## Using it on several devices

All the devices share one family. On a device that already has the family, open **Settings**, then
**Add a device** (parent PIN). On the new device, tap **Join a family** and scan the code (phones and
tablets) or paste it (computers). For a TV or a Pi, choose **Join with a 6-digit code** and type the
code it shows on the other device.

## Questions and problems

In the app: **Settings**, **Updates and about**, **Report a problem or suggest a feature**. Made by Overclocked Otter LLC.
