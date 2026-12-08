# Dark Hour Radio

A fan-made music page for popular **Persona 3 / Persona 3 Reload** soundtracks, styled after the Reload menus (slanted blue panels, giant italic type, a date and moon-phase display).

- 15 tracks: Full Moon Full Life, It's Going Down Now, Color Your Night, Mass Destruction -Reload-, Kimi no Kioku and more
- **Audio** plays from YouTube uploads. Each track has backup uploads ("Other source"), and you can paste any YouTube link to use as a track's source.
- **Lyrics** load live from [LRCLIB](https://lrclib.net), an open lyrics database. When the lyrics are time-synced, the current line is highlighted as the song plays. There's an offset control in case an upload has a different intro.
- **Translation** is done live by Google Translate (falling back to MyMemory) into Arabic, English, Japanese, French, Spanish, German, Turkish, Urdu, Indonesian or Korean. You can show both side by side, only the original, or only the translation.
- Between 00:00 and 01:00 the page turns green for the Dark Hour.

No music or lyrics are stored in this repository. Everything streams from those services, so you need an internet connection.

## Run it

YouTube won't play inside a page opened as a `file://`, so serve the folder:

```bash
cd persona3-music
python3 -m http.server 8000
```

Then open http://localhost:8000. It also works on any static host, such as GitHub Pages.

Persona 3 and all music © ATLUS / SEGA. This is an unofficial fan project.
