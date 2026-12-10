# Licky_T Trust Meter

**Live site: [licky-t-trust.vercel.app](https://licky-t-trust.vercel.app/)**

Is Licky T late today? This site tracks every stream from **Licky_T**, the Twitch streamer known for being greedy, the Zoink raid controversy, and showing up late to his own streams.

## What it does

- **Live countdown** to the scheduled start, with a live/late status pulled from the Twitch API
- **Trust meter** that stacks forever, from SAINT to CERTIFIED LIAR
- **Community bets** on whether he's on time and how long he'll stream (resets daily)
- **Prediction engine** that guesses his late chance, start time and stream length from past data
- **Hall of shame** with his record lateness and longest stream

As of December 2026, Licky_T has been late on **195 of 258** tracked streams.

## Who is Licky T?

Licky T (Licky_T) is a Twitch streamer who started in January 2025 and plays Fortnite, Geometry Dash and Deltarune. Since the Zoink raid, chat calls him Greedy_T. His favorite game is secretly MFR, which he won't admit to chat, and his favorite character is Aerith. In December 2026 he canceled COMM Day for good.

Full bio and lore: **[Who is Licky T?](https://licky-t-trust.vercel.app/who-is-licky-t)**

## The Licky T universe

| Site | What it is |
| --- | --- |
| [Licky T Wiki](https://gyatshorts3-debug.github.io/licky-t/) | The full encyclopedia page |
| [LickyT Fandom Wiki](https://lickyt.fandom.com/wiki/LickyT_Wiki) | The community wiki on Fandom |
| [Licky_T Trust Meter](https://licky-t-trust.vercel.app/) | Live lateness tracker (this repo) |
| [Who is Licky T?](https://licky-t-trust.vercel.app/who-is-licky-t) | Bio, lore and FAQ |
| [Make Licky_T Play MFR](https://mfr-petition.vercel.app/) | The petition, 437 days and counting ([repo](https://github.com/gyatshorts3-debug/Mfr-petition)) |
| [The Licky_T Files](https://lickt-t-files.onrender.com/) | The classified report on the Zoink raid ([repo](https://lickt-t-files.onrender.com/)) |
| [Licky_T on Twitch](https://www.twitch.tv/licky_t) | The man himself |

## Stack

- `public/` static frontend (plain HTML, CSS, JS)
- `api/index.py` FastAPI on Vercel serverless (Twitch status, votes, stream history)
- Upstash Redis for votes and the stream log

Community fan site. Not affiliated with Twitch.
