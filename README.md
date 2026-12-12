# Work Room (مكتب الشغل)

An office-floor board for every project in flight. Each project sits on a floor, each task sits on a desk, and the desk shows whether the task is waiting, being worked, or done. Arabic on mobile, English on desktop, from the same build.

Live: https://amr-ayman356.github.io/work-room/

## How it works

- `index.html` is the whole app: markup, styles, the board, and the client logic. No framework, no build step, no dependencies.
- The board reads its tasks from the Telegram bridge (`workroom-bridge.channel-x.workers.dev`). The bridge talks to the bot @Office_work_dashboard_bot, so a message to the bot becomes a task on the board and a task on the board can be reported back in the chat.
- The board token is kept in `localStorage` after the first pairing, so the installed app opens straight onto the board.
- `sw.js` caches the shell for offline opening and stays out of the way of bridge calls, so a stale service worker never serves an old task list.
- Installable to the home screen on both iPhone and Android (`manifest.webmanifest` plus the icons).

## Files

| File | What it is |
| --- | --- |
| `index.html` | The board: layout, styles, state, bridge calls, Arabic and English copy |
| `sw.js` | Service worker: shell cache only, bridge requests always go to the network |
| `manifest.webmanifest` | PWA manifest: name, colours, icons |
| `icon-192.png`, `icon-512.png`, `icon-maskable.png` | App icons |

## Status

- Board, language switch and Telegram pairing are live.
- The bridge is a separate Worker; its source is not in this repo yet.
