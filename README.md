# EHHS Chrome Extension

[![Check links and calendar](https://github.com/adrimayy/EHHS-Chrome-Extension/actions/workflows/check.yml/badge.svg)](https://github.com/adrimayy/EHHS-Chrome-Extension/actions/workflows/check.yml)

School links and a period timer for East Hampton High School, **[on the Chrome Web Store](https://chromewebstore.google.com/detail/blcpgphidnljbfgncoaafbjhokeanaic)**.

![The extension open in Chrome](https://www.adrianorangel.org/img/ehhs/chrome-1-links.jpg)

[How I built it, in real screens →](https://www.adrianorangel.org/ehhs.html)

Developed as a part of the EHHS Coding and Computer Science curriculum by Adriano Rangel and Urban Reininger.

## What it does

- **Links:** 117 school links (Classroom, SchoolTool, the bell schedules, clubs and more), one click from the toolbar. Students drag, hide and add their own.
- **Period timer:** minutes left in the period, always on the toolbar icon, for 9 bell schedules including delays.
- **Snow days:** one line in [`announcements.json`](announcements.json) switches every student's timer to the delay schedule within about 15 minutes.

## How it works

- Links, bell times and the school calendar live in plain data files in `extension/data/`. A check script (run on every push, and on every link each Monday) catches typos, so a teacher can update it without reading the code.
- Chrome wakes an extension only on its own schedule, so the badge counts 30 seconds ahead and sleeps at night and over breaks.
- Future school years are worked out from rules that held in every past one, so the timer keeps working after I graduate.
- The package went from 8.7 MB to 1.6 MB, and it asks for no permission it doesn't need.

## Working on it

- **`extension/`** is the extension itself. Load it in Chrome (Developer mode → Load unpacked), or zip it for the Chrome Web Store with `npm run release`.
- **Updating links, the school calendar or bell times:** see [DEVELOPING.md](DEVELOPING.md). Everything you edit is in `extension/data/`.
- **Posting a delay or snow day:** edit [`announcements.json`](announcements.json) on GitHub. Every student's extension picks it up within about 15 minutes.
