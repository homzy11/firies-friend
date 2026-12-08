# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

The public support site for **Firies Friend**, an independent iOS roster, logbook, leave and pay-estimate app for ACT firefighters. The repo holds only the website (`index.html` support/FAQ page, `privacy.html` privacy policy, shared `style.css`). **The iOS app's source code is not in this repository.**

A sibling repo, `firies-friend-support`, contains an older near-duplicate of these same three files (e.g. its privacy policy is dated 4 November 2026 and lacks the iCloud backup, location-pin, calendar-access and Handy apps sections). Treat `firies-friend` as the current version; if a change should go live in both, ask the user which repo actually serves the site rather than assuming.

## Commands

There is no build, lint or test tooling. All files are plain static HTML/CSS with no JavaScript or external dependencies. To preview locally:

```sh
python3 -m http.server 8000   # then open http://localhost:8000
```

## Structure and conventions

- Both pages share the same shell: `<main>` → `<header>` (🚒 icon tile, `h1`, `.sub` line) → one or more `.card` blocks → `<nav>` link to the other page → `<footer>© 2026 Stephen Holmes</footer>`. Keep new pages to this shell.
- `style.css` is minified one-rule-per-line CSS. Colours are tokens on `:root` (`--bg`, `--card`, `--ink`, `--muted`, `--line`, `--accent` amber `#E39E0C`) and are redefined under `prefers-color-scheme: dark`; use the tokens rather than hard-coded colours.
- Copy is Australian English (`lang="en-AU"`), short and plain, written in the first person from the developer. In-app navigation paths are written in bold with arrows, e.g. `<b>Settings → Backup &amp; data</b>`, and must match the app's actual labels.
- Support contact is the `mailto:` link with a `subject=` prefilled (`Firies%20Friend%20support` / `Firies%20Friend%20privacy`); keep subjects when adding links.
- Every page carries the "Not an official app" disclaimer (not endorsed by ACT Fire & Rescue, ESA, ACT Government or the UFU). Don't remove or soften it.
- Pay estimates in the app are described as based on the **ACT Fire & Rescue Enterprise Agreement 2024–2026**; update that reference if the app moves to a new agreement.

## Privacy policy

`privacy.html` is the app's App Store privacy policy, so it must describe what the app really does (on-device storage only, no accounts/servers/analytics, and each optional feature that touches location, notifications, calendar, photos/files, iCloud backups, tips and feedback email). When app behaviour changes, update the relevant section and bump the **"Last updated"** date in the header `.sub` line.

## Before the next app release (open reminders)

Remind the user of these whenever an app update or new App Store version is discussed:

- **Change the Privacy Policy URL** in App Store Connect (App Privacy → Privacy Policy → Edit) from `https://homzy11.github.io/firies-friend/` (the support page) to `https://homzy11.github.io/firies-friend/privacy.html`. It can only be changed once a new app version has been created. The Support URL stays as is.
- **Archive the unused `firies-friend-support` repo** if not done yet; App Store Connect points only at `firies-friend`.
