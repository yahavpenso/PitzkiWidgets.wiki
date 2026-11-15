# Privacy

**There is no account and no server.** Pitzki Widgets has nowhere to send anything about you. Each card reads only what it needs, and only while it is on your desktop.

## What stays on your PC

| Card | What it reads |
|---|---|
| **Copied** | The clipboard, kept **in memory only**: never written to disk, gone when the card closes. Anything a password manager marks as private is skipped. |
| **Screen time** | The name of the program in front, and minutes. Saved in your own folder. It never sees what is inside a window. |
| **Pitzki** | Counts key presses to know you type fast, but never which keys. For new messages it looks only at which app sent a notification, never at the text. |
| **What's next** | Your Windows calendar, read only. |
| **Clips, Photos** | Your Videos and Pictures folders, Steam screenshots, the folder you pick. |
| **Sound** | Which app uses the microphone or camera, and app volumes. |
| **Steam, Game updates** | Steam's own files: your games and downloads. |
| **This PC, Drives, Batteries** | Windows. |

## What a card asks online

| Card | Asks | What it sends |
|---|---|---|
| Weather | Open-Meteo | Your city |
| Find my location (only when you press it) | GeoJS | Your internet address, like any website |
| Stocks, Chart, Portfolio, Indexes, Market hours, Pretend portfolio, Higher or lower, Market news, Crypto, Dollar & euro, Money converter | Yahoo Finance | The stock symbols |
| Calculator (money) | Frankfurter | The currencies |
| Music (timed lyrics) | LRCLIB | The song name and artist |
| CS2 inventory, Steam items, All my Steam | Steam Community | Your Steam ID (public) |
| Skin cards, Is opening worth it? | Skinport, GitHub (case odds) | Nothing about you |
| Game updates | Steam news | The game numbers |
| Claude usage | Anthropic | Claude Code's own sign-in, to read your usage |
| Discord | Discord, through its app on your PC | Pitzki's sign-in |

## Sign-ins

- **Claude usage** uses the sign-in Claude Code saved on your PC. It only reads your usage, and never changes or renews that sign-in.
- **Discord** uses the sign-in Pitzki made, and never renews it, so Pitzki is never signed out.

## Your files

Your cards and settings: `%LocalAppData%\PitzkiWidgets\board.json`. Screen time: `%LocalAppData%\PitzkiWidgets\screentime.json`. Delete them any time.
